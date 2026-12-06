# Command Documentation

This project is Docker-first (CLAUDE.md standing decision 2): every command runs
inside this repo's own compose stack. Nothing invokes `php`/`composer`/`npm` on the
host. The `Makefile` is the entry point; the commands below are what it wraps.

## Prerequisites

- Docker + Docker Compose v2 (BuildKit).
- `make` (optional — every target is a one-line `docker compose` call you can run directly).

## Initial setup

```bash
# Create var/.env from .env.example (the Makefile does this automatically on first run)
make up            # builds images and starts nginx, php, pgsql, redis
# or, without make:
cp .env.example var/.env
docker compose up -d --build nginx php pgsql redis
```

`var/.env` is the single environment file for the whole stack (every service mounts
it). Review it before first run — the `POSTGRES_PASSWORD=pgsql` default is local-only.

## Build & verify

```bash
make build         # build every image (runtime + test)
make build-test    # build only what verification needs (test, composer, pgsql, nginx, redis)
make verify        # build-test + test + lint  (this is what CI runs)
```

## Running the stack

```bash
make up            # start nginx, php, pgsql, redis (detached)
make down          # stop and remove containers (volumes preserved)
make restart       # down + up
make ps            # container status
make logs          # tail logs from nginx, php, pgsql, redis
```

## Composer / artisan

```bash
make composer ARGS="require foo/bar"     # run composer in the composer container
make artisan ARGS="route:list"           # run an artisan command
make shell                                # bash in the php-fpm (runtime) container
make shell-root                           # root shell (e.g. to chown vendor/)
```

## Database

```bash
make migrate         # run pending migrations
make migrate-fresh   # drop every table and re-run all migrations (destroys local data)
make seed            # seed the database (DatabaseSeeder)
```

## Tests & lint

```bash
make test            # PHPUnit suite in the test-stage container
make lint            # Pint in check-only mode
```

## Cache

```bash
make cache-clear     # config:clear + route:clear + view:clear + cache:clear
```

## API documentation

Swagger UI is served at `/swagger/documentation` (or the path in
`config/l5-swagger.php`). Regenerate the spec after changing `@OA` docblocks:

```bash
make artisan ARGS="l5-swagger:generate --all"
```

## Services (docker-compose.yml)

| Service    | Role                       | Notes |
|------------|----------------------------|-------|
| `nginx`    | Web server                 | ports 80/443; depends on php, pgsql (health) |
| `php`      | PHP-FPM runtime            | `runtime` target; depends on pgsql (health) |
| `composer` | Composer                   | `cli` target; working dir `/var/www/html/be` |
| `artisan`  | Laravel CLI                | `runtime` target; entrypoint `php artisan` |
| `test`     | PHPUnit (test stage)       | profile `test`; entrypoint `composer test` |
| `lint`     | Pint (test stage)          | profile `test`; entrypoint `vendor/bin/pint --test` |
| `pgsql`    | PostgreSQL 19              | port 6432→5432; healthcheck `pg_isready` |
| `redis`    | Redis                      | port 8002→6379; local build |

All services are on the `blockchain` network. Every bind mount lives under `var/`
(R92); no named volumes.

## Troubleshooting

1. `make ps` — confirm containers are up.
2. `make logs` — inspect a service's logs.
3. Permission problems on `vendor/`/`storage` → `make shell-root` then
   `chown -R www-data:www-data /var/www/html/be`.
4. Database connection issues → check `var/.env` `DB_*` / `POSTGRES_*` values match.
5. Cache-related problems → `make cache-clear`.
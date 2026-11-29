# Technical debt

Phase 3 (`auditor`), 2026-11-05. Combines every Phase 2 dependency/CI/Docker finding
(`projects/info/deps/blockchain-monitoring-api.md`) with this phase's own code-level findings
(`docs/REPOSITORY_AUDIT.md`). Each item is tagged with severity (P0-P3) and the phase expected to
resolve it, per the plan in `projects/info/analysis/blockchain-monitoring-api.md`.

## Resolved (Phase 9, 2026-11-25 — branch `phase-9/hardening-auth-security`)

Items below were closed in this hardening pass. Kept here (not deleted) so the
history of what was wrong and how it was fixed isn't lost — CLAUDE.md's
honesty/testing-discipline section requires showing the before-state, not just
the after-state.

| # | Item | Fix |
|---|---|---|
| 1 | No auth/authz on any CRUD route or on `check/clear_cache` | `auth:api` re-enabled on `TokenRouter`/`TransactionRouter` (was disabled at the route level, not just missing); a full JWT `AuthController` (login/me/refresh/logout) added since no login endpoint existed anywhere — re-enabling the guard with no way to obtain a token would have locked every caller out; `TokenPolicy`/`TransactionPolicy` added and registered via `Gate::policy()` in `AppServiceProvider::boot()` (both models live outside `App\Models`, so Laravel's automatic policy discovery never finds them); 2 real latent bugs found and fixed in the process — `TokenController`/`TransactionController`'s `update()`/`destroy()` called `$this->tokenService->getTokenById($id);`/`getTransactionById($id);` without assigning the result, then referenced the undefined variable in the `authorize()` call immediately after (invisible only because `authorize()` had been commented out). `check/clear_cache` removed entirely per `docs/adr/0002-remove-live-cache-clear-endpoint.md` rather than authenticated — an unauthenticated flush-everything endpoint is the wrong shape even behind auth; replaced by `make cache-clear`. |
| 3 | Raw exception messages returned unconditionally; duplicate `tokenAddress` test asserted a 500 | `TokenRequestTrait`/`TransactionRequestTrait::getCommonRules()` both gained a real `Rule::unique(...)->ignore($id)` check (`tokenAddress`/`transactionHash`); `TransactionHelper::handleWithTransaction()` now debug-gates the generic-500 branch's message and logs the real exception; both `*CrudTest::test_it_rejects_a_duplicate_*` tests rewritten to assert 422 with the field key present in `error`. |
| 5 | 1 abandoned package (`doctrine/annotations`) — **correction below, this is not what shipped** | **Initial fix was wrong, caught by decision 17's "verify real behavior" requirement before it shipped.** First removed as dead weight after `composer update` showed nothing in `composer.lock` directly requiring it post-`darkaonline/l5-swagger` 8→11. That was true of the dependency *graph* but false *functionally*: running `docker compose run --rm artisan l5-swagger:generate` afterward (verifying the major bump actually works, not just that composer resolved it) failed with `ErrorException: Required @OA\Info() not found` even though `app/Http/Controllers/Controller.php`'s `@OA\Info` docblock was untouched and syntactically valid. Root-caused by direct isolation (a throwaway script calling `\OpenApi\Generator` directly, deleted after use — never committed): `darkaonline/l5-swagger` 11's `Generator::setAnalyser()` falls back to `new ReflectionAnalyser([new AttributeAnnotationFactory()])` whenever `scanOptions.analyser` is null/empty — PHP-8-attribute annotations only, silently dropping classic PHPDoc `@OA\...` support, which this codebase uses exclusively. swagger-php's *own* internal default (`Generator::getAnalyser()`) correctly wires both `AttributeAnnotationFactory` and `DocBlockAnnotationFactory`, but L5Swagger's wrapper never falls through to it. `DocBlockAnnotationFactory::isSupported()` further gates on `class_exists('Doctrine\Common\Annotations\DocParser')` — so `doctrine/annotations`, despite being flagged "abandoned" by Composer, is still the real engine behind classic-docblock scanning in swagger-php 7.10 and was **re-added** as a direct dependency (`composer require doctrine/annotations`, confirmed installed via `composer.lock`). `config/l5-swagger.php`'s `scanOptions.analyser` now explicitly constructs `new ReflectionAnalyser([new AttributeAnnotationFactory(), new DocBlockAnnotationFactory()])`, replicating swagger-php's own default so L5Swagger's wrapper stops overriding it with the crippled one. Verified end-to-end: `l5-swagger:generate` exits 0 and `storage/api-docs/api-docs.json` lists every real route (`/v1/auth/*`, `/v1/check/*`, `/v1/tokens/*`, `/v1/transactions/*`). Bonus finding from the same verification: `app/Http/Controllers/SwaggerController.php` carried a stray `@OA\PathItem(path="app")` with no operations (pre-existing, unrelated to this bump — it was invisible before because generation was never successfully exercised end-to-end) that was producing a bogus empty `"app": []` entry in the generated spec; removed, re-verified clean. |
| 6 | `doctrine/dbal` installed, zero usage | Removed from `composer.json` (zero `use Doctrine\DBAL` anywhere, confirmed by grep before removal). |
| 8 | `REDIS_CLIENT` defaulted to `phpredis` with no PECL extension installed anywhere | Default changed to `predis` in `config/database.php` (the pure-PHP client already in `composer.json`); both `.env.example` files and `var/.env` updated to match and documented with a comment explaining why, so the default isn't silently re-introduced by a future `php artisan config:publish` or skeleton-sync. |
| 10 | `SecurityHeaders`/`ContentSecurityPolicyMiddleware` written, never attached to any route | Both added to the global middleware stack in `bootstrap/app.php` (not a named group — they only set response headers, so global coverage is simpler and correct, including for L5Swagger's own doc routes which don't go through the `api` named group). `SecurityHeaders` no longer sets `Content-Security-Policy` itself (was a last-writer-wins collision with `ContentSecurityPolicyMiddleware`, whichever ran second silently won); `ContentSecurityPolicyMiddleware` is now the sole owner of that header. |
| 11 | Zero FKs/indexes across all 4 domain tables | Addressed to the extent the real, present read/write patterns justify (not guessed): `dim_table.token_id` is a true 1:1 mirror of a token (`TokenObserver`), so it gets a unique constraint (closes a real race under concurrent writers) and a `tokens.id` FK with `onDelete('cascade')`; `token_holders.token_address` gets an index (every top-holders refresh does `WHERE token_address = ?`, unindexed). `transactions.{from_address,to_address}` deliberately left alone — no FK to `tokens` exists in the application's own design (transactions aren't scoped to a monitored token anywhere), inventing one would be guessing a relationship that isn't there. |
| 12 | `DIM` shadow table: no unique constraint on `token_id`, dead `order_price` cast | Unique constraint + FK added (see #11); `order_price` cast removed from `App\Http\Controllers\DIM\Models\DIM` — the column has never existed in `dim_table`'s migration, a harmless-but-confusing leftover. |
| 13 | Two diverging `.env.example` files | Only the `REDIS_CLIENT` divergence (#8) is confirmed fixed; the files have not been fully reconciled line-for-line — re-flagged below as a narrower remaining item. |
| 14 | `updateA()` dead methods; `ErrorMethodNotAllowedResponse` unused | Both controllers' `updateA()` no-ops deleted; their `@OA\Put` annotation merged into the real `update()` method's docblock (which already handles both PUT and PATCH via one route) so the OpenAPI spec loses nothing. `bootstrap/app.php`'s exception renderer now maps `Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException` to `ErrorMethodNotAllowedResponse::make()` — the commented-out line this replaces had matched on `BadMethodCallException`, which is a plain PHP "no such method" error, not Laravel's actual 405 exception, so it would never have fired even if uncommented as-is. |
| 16 | Telegram messages sent without `parse_mode` | `'parse_mode' => 'Markdown'` added to the `Http::post()` payload in `TelegramService::sendMessage()`. |
| 20 | `ApiFilter::buildQuery()`'s `'json'` operator had a reversed tuple | Dedicated branch removed — it was both wrong and redundant, since the `default` arm already produces the correct `[$column, $mappedOperator, $value]` shape for `'json'` too. Covered by `tests/Unit/Filters/ApiFilterTest.php` (no concrete filter allow-lists a column for `'json'` today, so this is only reachable via a throwaway test subclass — there is no live endpoint to assert on). |
| — | (new, found in Phase 9) `TokenController::storeOrUpdateTokenHolders()` did an unguarded `TokenHolder::where(...)->delete()` followed by a separate bulk `insert()` — not atomic, so a failure between the two left a token's holder list empty until the next refresh, and two concurrent refreshes for the same address could interleave | Wrapped in `DB::transaction()`; also guards against an empty holders array reaching `insert()`. |
| — | (new, found in Phase 9) `database/seeders/DatabaseSeeder.php` called `TaskSeeder::class`, a class that doesn't exist anywhere in this codebase — `php artisan db:seed` fatally errored | Dead call removed. Logged as a trust note, not just a fix: Phase 3's original audit missed this, so its roadmap should be re-checked for other blind spots rather than assumed exhaustive. |

## Real debt (needs a future phase to act)

> **2026-11-29 REDESIGN_REPO update:** items #2, #4, #19 (casing), #21, #22, #23 and the
> license dup are now resolved (see "Resolved (REDESIGN_REPO)" below). Remaining open:
> #7/#9 (HUMAN — horizon/redis), #13 (done), #15 (resolved in phase-9 Dockerfiles),
> #17 (done), #18 (done). The table below is kept for history.

| # | Item | Severity | Source | Resolving phase |
|---|---|---|---|---|
| 2 | ~~CI's audit gate failing on `master`~~ **RESOLVED 2026-11-29** — `composer update` pulled patched Symfony; CI green on `test` (PRs #90/#95/#96). | P0 | Phase 3 | 6, 10 |
| 4 | ~~8 live Symfony advisories~~ **RESOLVED 2026-11-29** — `composer audit` reports 0 vulnerabilities. | P1 | Phase 2 | 6 |
| 7 | `laravel/horizon` installed, not configured (`config/horizon.php` absent), `QUEUE_CONNECTION=sync` — **HUMAN decision parked** in APPROVALS.md (wire or remove). | P1 | Phase 2 | 7 or 9 |
| 9 | `nginx`/`php` `depends_on: redis` though Redis unused at default — **HUMAN decision parked** (tied to #7). | P1 | Phase 3 | 5 or 9 |
| 13 | ~~Two diverging `.env.example` files~~ **RESOLVED 2026-11-29** — reconciled line-for-line (PR #95). | P2 | Phase 3 | 7/15 |
| 15 | ~~Unused `pdo_mysql`/`mysqli`/`pg_cron`/`postgis`/`timescaledb`~~ **RESOLVED** in phase-9 Dockerfiles (extensions removed). | P2 | Phase 2 | 5/6 |
| 17 | ~~7/17 PHP + 4/7 npm major behind; PHP 8.4→8.5; Postgres 16→18; stale digests; checkout behind~~ **RESOLVED 2026-11-29** — PHP 8.6, Laravel 13, Postgres 19, npm latest majors, images current, checkout v7.0.1 SHA-pinned. | P1-P2 | Phase 2 | 6 |
| 18 | ~~`node.dockerfile` dead~~ **RESOLVED** — removed in phase-9. | P2 | Phase 2 | 7 |
| 19 | ~~Vite entry casing bug + no build step~~ **CASING RESOLVED 2026-11-29** (PR #95); build step deferred (HUMAN, API-only project). | P1 | Phase 2 | 6/5/10 |
| 21 | ~~`COMMAND.md` describes an unrelated template~~ **RESOLVED 2026-11-29** — rewritten to match real compose (PR #95). | P3 | Phase 3 | 15 |
| 22 | ~~Stale bot branches; no bot config committed~~ **RESOLVED 2026-11-29** — branches triaged, `.github/dependabot.yml` committed (targets preview). | P2 | Phase 2 | 4/10 |
| 23 | ~~README CI table claims green while live CI red~~ **RESOLVED 2026-11-29** — live CI now green; table updated with scan rows (PR #96). | P2 | Phase 3 | 15 |

## Debt that resolves itself once an earlier phase runs (listed so it isn't re-discovered and re-logged)

- Default branch still `master`, 13 stale bot/feature branches — Phase 4's job exactly; no separate action needed from this phase beyond flagging the CI workflow's `branches: [master, test]` trigger needs updating in the same PR that does the rename (`.github/workflows/ci.yml:8-10`), or the next push after the rename won't trigger CI at all.
- Every dependency-version gap in item 17 above is Phase 6's job by definition (standing decision 1); nothing here should be upgraded manually inside Phase 3's docs-only scope, and nothing was.

## Not treated as debt (considered and explicitly ruled out)

- **Vertical-slice duplication between `Tokens` and `Transactions`** (`*Router`/`*Service`/
  `*Repository`/`*Filters` pairs) — intentional, consistent template applied to two features. Does
  not meet standing decision 7's "real, present problem" bar for a DRY extraction; CLAUDE.md's
  KISS/YAGNI tiebreaker applies.
- **DDD aggregates / event-driven architecture** — repo has 4 tables and no cross-service message
  bus; introducing EDA here would be solving a problem that does not exist. Explicitly ruled out per
  standing decision 7, logged here so Phase 8 does not re-litigate it without new evidence.
- **MIT license / dependency license mix** — all permissive, no copyleft, no legal risk. Not debt.
- **3 gitleaks hits in test fixture data** (`0x1234...5678` test addresses) — confirmed false
  positive (fake hex string, not a credential), in both the working-tree and full-history scan. Not
  treated as a secret-handling debt item.
- **`TransactionHelper`'s misleading name** — cosmetic naming smell, folded into P3 in the audit, not
  escalated to a debt-tracker row of its own; fix opportunistically whenever that file is next
  touched for #3 above.

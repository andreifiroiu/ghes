<!-- dev-flow project profile — read by the dev-flow:ship-it skill. -->

# ship-it profile — Ghes

Personalized local event discovery for Timișoara: scrapes events, classifies them with
Claude, recommends them per user. **Governing concern: query correctness across the
sqlite/PostgreSQL split.** Tests run on sqlite in-memory while production runs Postgres,
so a green suite is not proof a query works — and a wrong query's user-facing symptom is
a silently empty event list.

**Stack:** Laravel 13.48 · PHP 8.6 · Inertia v3 + React 19 + Tailwind v4 (hand-rolled
shadcn-style primitives in `resources/js/Components/ui/`) · PostgreSQL + Redis/Horizon ·
Meilisearch via Scout · Pest 5 · Sanctum for the versioned `/api/v1` (see `openapi/v1.yaml`).

**CI runs on every PR** (`.github/workflows/ci.yml`). Four jobs, **all blocking**:
Pint on the branch's changed files plus PHPStan at zero errors; Pest on sqlite;
`npm run build`; and Pest again against PostgreSQL 16. That last one is the real answer
to the sqlite/production split below — a query or a swallowed error that only
misbehaves on Postgres now fails the build instead of reaching production. The local
gates are still the fast loop; CI is the backstop, and `gh pr checks` reports.

## Branch and PR policy

- Feature branch required. Never commit to `main`.
- PR base: **`main`** — 10 of the 11 PRs to date target it (only #4 targeted `dev`).
  CLAUDE.md documents a `main`/`develop` split, but no `develop` exists. The observed
  base wins.
- `dev` still exists but is now **identical to `main`** (PR #5 promoted it, and
  everything since has been branched off `main`). It is not a staging branch in
  practice — do not base work on it.
- Work also arrives from Superset worktrees in parallel, so `origin/main` can move
  mid-session. `git fetch` and rebase before pushing; a branch cut an hour ago may
  already be stale.
- Remote `andreifiroiu/ghes` (SSH). Merge style: merge commits
  (`Merge pull request #N from andreifiroiu/<branch>`), not squash.

## Format

`vendor/bin/pint --dirty --format agent` — no `pint.json`, so the default `laravel` preset.

**Never run Pint repo-wide.** 13 pre-existing files fail it (six `0001_01_01_*`
migrations, `NotificationFactory`, `bootstrap/providers.php`, `HorizonServiceProvider`,
the three DTOs, `ProfileScorer`). `--dirty` is the only way to get a meaningful result.

## Static analysis and frontend gates

- `vendor/bin/phpstan analyse --memory-limit=1G` — **the flag is not optional.** At PHP's
  default 128M the parallel worker dies with *"Child process error: PHPStan process
  crashed because it reached configured PHP memory limit: 128M"* and prints
  `[ERROR] Found 1 error`. That line is a crash, not a result.
- Level 6, larastan, `paths: app/` only — `tests/` and `database/` are not analysed.
- **The bar is zero errors.** The 4 pre-existing ones (`RunScraperJob.php:72`,
  `OnboardingAgent.php:136,138,147`) live in `phpstan-baseline.neon`, which
  `phpstan.neon` includes. Regenerate that file only when the underlying code is
  genuinely fixed — never to silence a fresh error, which is exactly what CI is there
  to catch.
- Frontend: no ESLint, Prettier, or TypeScript. `npm run build` (Vite) is the only gate.

## Tests

**Database safety:** `phpunit.xml` forces `DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`,
`SCOUT_DRIVER=null`, and those lines are **active** — `RefreshDatabase` cannot reach the
dev Postgres database (`bf_ghes`). Safe, but it is the source of the first trap below.

- Pest 5 exclusively. PHPUnit 13 is installed only as Pest's engine — never PHPUnit syntax.
- `tests/Pest.php` applies `RefreshDatabase` to `Feature` only; `tests/Unit` gets no DB.
- Affected: `php artisan test --compact <path>` or `--filter=<name>`.
- Full: `php artisan test --compact` — ~100s, currently **1545 passed, 1 skipped** on `main`. One
  long-standing skip is expected; "1 skipped" is green.
- `phpunit.xml` also forces `MAIL_MAILER=array`, so no test can send real mail.
- Fixtures: seven factories (Event, User, UserEventReaction, ChatMessage, DiscoveryLog,
  Notification, ScraperRun); no `tests/Concerns` or `tests/Support`. Copy
  `tests/Feature/Admin/AdminEventTest.php` for an admin-gated test (it shows the
  `config(['eventpulse.admin_emails' => [$admin->email]])` idiom) or
  `tests/Feature/Api/EventsIndexTest.php` for Inertia prop assertions.
- Project-wide gate: none locally. `composer test` is `config:clear` + `artisan test`;
  there is no `composer ci:check`. CI is the closest thing.
- **A test that deliberately provokes a database error must wrap it in
  `DB::transaction(...)`.** That is a SAVEPOINT inside the one `RefreshDatabase` holds,
  so the rollback is scoped to the failing statement. Without it the constraint fires as
  intended and then *every later statement in the test* dies with `25P02` on Postgres —
  sqlite carries on regardless, so it reads as unnecessary until CI runs it.
  `ReminderComposerTest` "rejects a duplicate reminder" is the worked example. The same
  hazard applies in `app/`: swallowing a `QueryException` does not undo the abort, which
  is why `ActivityLogger` wraps its writes the same way.
- **A test that renders an Inertia page needs `$this->withoutVite()`, or it passes only
  on a machine with `public/build` present.** `MinimumAppVersionTest` shipped without it
  and was invisible locally for exactly that reason; CI has no build directory, so this
  now fails loudly there instead.

## Records

None. No `CHANGELOG.md`, no `docs/`. `SPEC.md` is the 558-line product spec, not updated
per change. The PR body is the record — do not invent a contributor changelog.
User-facing notes go to `public-changelog.md` via that skill.

## Commit style

- Conventional Commits, no scope, lowercase after the type.
- Body: `fix:` commits **name the root cause first** ("Filter chips sent capitalized
  values … so the query matched nothing") — explain why it broke, not what changed.
  `feat:` commits are often subject-only.
- Trailer: this repo **does** carry `Co-Authored-By: Claude <model> <noreply@anthropic.com>`.
- Footer: **no** "Generated with Claude Code" line — zero occurrences in 100 commits. One
  old commit carries a bare `https://claude.ai/code/session_…` URL; do not copy that.

## After the PR

Run the `dev-flow:public-changelog` skill — `public-changelog.md` is the user-facing
record and `.claude/public-changelog.md` carries its rules (Romanian; admin, scraper,
queue and index work is internal and gets no entry). A change that turns out to be
internal-only writes nothing, which is a valid outcome.

## What breaks in this codebase

- **JSON-column predicates pass on sqlite, misbehave on Postgres.** Two instances so
  far. `DiscoveryEngine::collaborativelyPopularCategories` was rewritten off
  `where('interest_profile->'.$category, '>=', $threshold)` onto a reactions join,
  commented *"portable (no JSON column queries)"*. And `ProfileDecayer::decayAll()`
  filtered with `where('interest_profile', '!=', '{}')` — sqlite compares it as text,
  Postgres has no equality operator for `json` and throws *"operator does not exist:
  json <> unknown"*, so the weekly decay had never once run. Before any
  `where('json_col…')`, `whereJsonContains`, or a bare `!=` on a json column, assume the
  suite will lie; filter in PHP or join instead.
- **API-Resource pagination shape.** `Resource::collection($paginator)` resolves to
  `{data, links:{first,last,prev,next}, meta:{current_page,…,links:[…]}}`. `links` is an
  *object*, so `links.map(...)` is truthy then throws, white-screening the page — two
  admin index pages shipped exactly that. Use `Components/Pagination.jsx` (reads
  `meta.links`); for prev/next use `x.links.prev` and `x.meta.last_page`.
- **Inertia shared props are minimal** — `HandleInertiaRequests::share()` carries only
  `auth` and `flash`, and `flash` was absent entirely until recently, so every
  `->with('success', …)` was silently invisible. Adding a redirect-with-message means
  checking the layout you land on renders `flash`.
- **Enum-backed filter values are lowercase** — `EventCategory` is backed by `technology`,
  not `Tech`; capitalized chip values once matched nothing.
  `resources/js/lib/categories.js` is the frontend's single source.
- **A `match` on a validated string still needs a `default`.** PHPStan level 6 cannot
  narrow `$request->validate([… Rule::in([…])])` to literals, so deleting the
  "unreachable" arm is a *new* error. Throw in `default` instead.
- **Tests never reveal a pending migration** — sqlite rebuilds per run, so a migration
  unapplied to `bf_ghes` stays invisible. Run `php artisan migrate:status` before
  assuming a column exists.
- **Removing a reaction is `DELETE /feedback`** — POST requires a non-null reaction;
  `reaction: null` 422s.
- **`.env.example` drifts behind `config/`, and the gap is invisible locally.** Google
  OAuth and web push both shipped with no entry in `.env.example`, so a deploy seeded
  from it came up misconfigured — and `PushSender` no-ops when its VAPID keys are
  absent, so that half failed *silently*. When adding an `env()` call with no default,
  add the key to `.env.example` in the same commit. To audit:
  `comm -23 <(grep -rhoE "env\('[A-Z0-9_]+'" config/ | sed -E "s/env\('//; s/'//" | sort -u) <(grep -oE "^[A-Z0-9_]+" .env.example | sort -u)`
- **`Mail::fake()` proves nothing about the digest.** `NotificationDispatcher` sends
  via `Mail::html()`, a raw message, and `MailFake` only records *mailables* — so
  `assertSentCount()` reports 0 and `assertNothingSent()` passes even on a real send.
  Assert on the notification's own `sent_at`, which only a real dispatch writes.
- **Digest delivery needs a worker now.** `eventpulse:send-notifications` queues one
  `SendNotificationJob` per digest (tries 3, backoff, `notifications` queue) instead of
  sending inline; with Horizon stopped, nothing is delivered at all. `--sync` restores
  the inline path for verifying credentials without a worker.
- **Mailgun is in the EU region.** `services.mailgun.endpoint` defaults to
  `api.eu.mailgun.net`; an EU domain queried against the US host answers **401**, which
  reads like a bad key. `MAIL_FROM_ADDRESS` must also sit on the verified sending
  domain or Mailgun 403s it.
- ~~**`RecommendationEngineTest::it ranks higher-scored events first` is flaky and fails
  silently.**~~ **Fixed.** Its `expect()` used to sit behind
  `if ($musicPos !== false && $techPos !== false)`, so when discovery displaced an event
  from the batch the test reported **risky** (zero assertions) instead of failing — seen
  in ~2 of 6 runs. The cause was `UserFactory`'s random `discovery_openness` (0.1–0.9):
  at high openness `round($limit * $openness)` claimed almost every slot, leaving one of
  the two events out of `recommendedEventIds`. The test now pins `discovery_openness`
  and asserts unconditionally. **`1 risky` in `tests/Feature/Services/Recommendation` is
  no longer expected** — if you see it, it is a new one. The underlying trap stands: a
  test whose only assertion is inside an `if` reports risky, not failed.

- **The app refuses to boot on a PHP older than composer's `php` floor (`^8.6`).**
  Composer's `vendor/composer/platform_check.php` fatals with *"Your Composer
  dependencies require a PHP version >= 8.6.0"* — every `artisan` call and every
  request, not just `composer install`. Locally that means Herd's global PHP (or the
  site's isolated version) must be 8.6; in production, Forge's CLI, FPM and the Horizon
  daemon must all be on 8.6 before the deploy. CI runs the suite with `--parallel`
  (paratest), so a paratest that does not accept the runtime PHP blocks the whole job.

## Conventions worth knowing

- Every class in `app/Console/Commands` uses the `LogsConsoleOutput` trait, which
  mirrors terminal output into the log channels. An arch test in
  `tests/Feature/Console/ConsoleOutputLoggingTest.php` fails if a new command omits it,
  so add the trait rather than deleting the assertion.

## Frozen surfaces

- `config/eventpulse.php` and every `eventpulse.*` key keep the old product name. The
  product is now Ghes; the keys are read in dozens of places and in tests. Not cleanup.
- The 4 baselined PHPStan errors and 13 Pint-dirty files above — fixing them inflates every diff
  and hides the real change.

# simonjamesrowe / simonrowe.dev

This section applies when working in repos under the `simonjamesrowe` GitHub
org (the simonrowe.dev monorepo and its satellites). Ignore it in other repos.

## Environment map

- https://simonrowe.dev — the site (React frontend)
- https://api.simonrowe.dev — Spring Boot backend (`/api/blogs`, `/api/profile`; `/actuator/health` is on the separate management port, 8081 in prod, 8082 default locally)
- https://console.simonrowe.dev — Portainer (container management)
- https://langfuse.simonrowe.dev — Langfuse (both prod and local run v3 with Alloy; explicitly target the correct host/project when verifying traces)
- Grafana Cloud Loki — prod container logs (`logs-prod-035.grafana.net`, query by `container` label)
- Production host: Raspberry Pi (ARM64) running `docker-compose.prod.yml`, ingress via Cloudflare → pinggy tunnel → nginx. Use Playwright MCP → Raspberry Pi Connect → Remote shell for host commands (`prod-triage` has the access procedure). Direct SSH is unavailable; manual copy-paste is the fallback when Connect cannot be used.
- Images: `ghcr.io/simonjamesrowe/simonrowe-dev-monorepo-{backend,frontend}` — pushed by the "Publish" GitHub Actions workflow on merge to main; the Pi pulls (no push deploy).

## Non-negotiables

- **Credentials come from env files** (`.env` in the repo, sourced from `~/workspace/simonjamesrowe/env`). Reuse Simon’s Google/Auth0 browser session for admin access and verify `DEV_PORTAL_ADMIN`; use configured env credentials when a password login is needed. Never ask for or echo credential values.
- **Mongock-first**: any production data change ships as a Mongock change unit in the backend, not an ad-hoc script.
- **Data restores go through the admin Data Ops UI** (browser automation), not raw mongorestore against prod data.
- **Backups**: full-with-media only; retain the last 7.
- **Check nginx and upstream health before a production restart.** Current nginx resolves upstreams at runtime; older static configurations abort at boot when an upstream is absent. Verify the deployed config and follow `prod-triage`.
- **Renumbering documentation sections**: after renumbering, grep the whole doc (and any files that reference its section numbers) for stale references — manual inspection misses them.
- **Regexes over unbounded input** (logs, error traces, batched data), especially in error-detection paths: test against a 100k+ char string shaped to trigger worst-case matching, and use possessive quantifiers (`++`, `*+`) to rule out catastrophic backtracking — a `StackOverflowError` there can cascade to complete system failure.

## Code quality

- **Clean up root causes even when guards prevent them from triggering.** Cancel
  timers, close resources, dispose observers, or clear state when the async
  operation completes — don't just guard against stale effects later.
- **Prefer mechanical constraints over enumerating failure modes.** Instead of
  checking every way something might be hidden or fail, apply a constraint
  (clamping, clipping, bounding) that inherently handles all cases without
  requiring knowledge of every possible edge case.
- **Validate URL allowlists by parsed origin, not string prefix.** Use the
  `URL()` constructor and compare origins; `startsWith('https://example.com')`
  is forgeable by suffix (`https://example.com.attacker.example/phish`).
- **Revalidate redirect targets before following them.** Disable automatic
  redirect-following on HTTP clients doing security-sensitive fetches, then
  validate each hop's destination before requesting it, to prevent SSRF via
  redirect chains.
- **Classify by final destination, not the requested URL.** When a fetch
  follows redirects, attribute resource properties (source type, host origin,
  etc.) based on the resolved destination after redirects — attributing them
  from the initial URL misattributes third-party content to the original
  source.
- **Apply constraints at the operation boundary, not in a one-off
  post-processing pass.** A scope or constraint that must always hold on a
  resource belongs inside the core operation that produces it, so it persists
  across every invocation instead of being lost on re-fetches that skip the
  post-processing step.
- **When a fix would create a worse problem, document the tradeoff instead of
  leaving it implicit.** State the constraint and why it's accepted directly
  in the code or PR so future maintainers know the fragility exists before
  they touch the surrounding code.
- **Match the tool to the actual problem.** Don't reach for an optimization
  technique built for a different problem class; use the simplest solution
  that directly addresses the performance or correctness issue at hand.
- **Keep defensive null checks on third-party library return values** even if
  static analysis flags them unreachable — third-party behavior varies by
  version, and the check is cheaper than the NPE from a future dependency
  upgrade.
- **Test layered configuration flags (request-level + global) in asymmetric
  combinations**, not just both-true/both-false. A test suite that never sets
  them in opposite states will miss a code path that checks one flag but not
  the other.
- **Don't assume similar operations share dry-run semantics.** When adding a
  preview/dry-run mode across multiple operations, decide independently what
  each should expose — don't just copy the guard conditions from a similar
  operation.
- **Scope bug fixes to your PR's new code.** When a finding applies to both new
  and pre-existing code, fix only the new occurrences and raise pre-existing
  instances as a separate, focused technical-debt PR.
- **Enforce query cardinality invariants at the database layer**, not in
  application code. If a query method like `findFirst()` assumes a field is
  unique, back that assumption with a unique (sparse) index rather than trusting
  callers to maintain it, and add a test that verifies both duplicate rejection
  and valid multi-record operations.
- **Design indexes to match actual query patterns.** Before adding a compound
  index, check which fields are actually queried together; don't include a
  field in the index "for completeness" if it's not filtered on in every
  relevant query — unused fields grow the index without helping lookups.
  Consider filtering in application code instead if the field rarely narrows
  the result set.
- **Critical verification checks in scripts must exit non-zero on failure**, not
  just warn — a warning is invisible to automation. In a multi-step installer,
  put the verification last and let earlier successful steps stay installed
  rather than rolling everything back when the final check fails.
- **Scope test assertions to the specific code path under test**, not a global
  search. A bare `grep 'exit 1'` also matches unrelated error handlers and hides
  a failure; use sed ranges, line numbers, or variable-scoped patterns instead.
- **When a script probes tools across container images with different
  toolsets, distinguish exit codes 126/127 (tool not found) from genuine
  failures.** Treat a missing tool as "cannot probe" rather than a failure, and
  verify every probe tool actually exists in each target image before relying
  on it.
- **Domain objects holding sensitive byte arrays (e.g. images) need
  content-based `equals()`/`hashCode()` and a `toString()` that redacts the
  field.** The default identity/array behavior leaks raw bytes into logs and
  breaks equality; add a regression test asserting the sensitive data appears
  in neither the string output nor equality checks.
- **Attach an `.on('error', ...)` listener to every Node `spawn()` child
  process.** An unhandled `error` event from a failed spawn crashes the parent
  process; log or gracefully degrade instead.
- **Document actual implementation behavior for calculated or timed
  operations.** When docs describe a formula or timing rule, make sure it
  matches every code path, not just the common one; use the same formula for
  estimates/validations as the one execution actually applies.
- **Prefer runtime feature detection over bumping a minimum version** when
  code wants a newer optional API. Detect the feature and fall back
  gracefully instead of raising `engines`/`package.json` version constraints,
  so the package still works for users on older runtimes.
- **When a guard flag protects against an incomplete/partial data state, audit
  every code path that can leave data incomplete**, not just the interruption
  cases found first — including a resource limit being hit while work is still
  queued. Test that boundary directly.
- **Preserve exact regex semantics when replacing with string operations**
  (`indexOf`, `startsWith`, etc.). A regex encodes implicit ordering,
  quantifier, and anchor constraints that must be reproduced explicitly in the
  string logic; pin behavioral equivalence with tests for every matching path,
  not just the happy path.
- **Verify accessibility before reflexively fixing a linter warning.** A
  `<label htmlFor="...">` whose text is split across nested child elements
  still establishes the control's accessible name — a linter flagging "missing
  label text" there is a false positive; confirm with the accessibility tree
  before "fixing" it.
- **When splitting a multi-day record into per-day pieces, a reused field can
  mean different things per piece.** A multi-day event's `startTime` is the
  real start on the first day's span but a midnight artifact on later days —
  check the part/position (e.g. `span.part === 'first'`) before rendering it,
  and show a day-only label otherwise.
- **Apply the same case normalization to every branch of a search/filter
  comparison.** Don't rely on unstated backend data conventions (e.g. "the API
  always lowercases this field") for case handling — normalize consistently at
  the call site so matching works regardless of upstream data format.
- **Route every code path that mutates client-submitted data through the same
  validation function.** If one entry point (e.g. `applyChanges()`) validates
  before mutating, every alternate entry point (e.g. `cooked()`) must call that
  same validator rather than reimplementing or skipping it — validate all
  inputs first, then fail atomically if any are invalid.
- **When declining a security finding or automated linter/quality warning, say
  why in a code comment**, not just in the PR thread. Record the reasoning
  (e.g. why a CSRF or null check doesn't apply, or an assumption like
  stateless auth or a library guarantee, or a constraint that makes the
  linter's suggestion inapplicable) so it survives across reviewers and future
  library upgrades, and prevents the same finding being re-raised later.
- **Add a regression test for every security or sensitive-data fix** (raw data
  exposure, memory/byte handling, auth bypass, etc.) that exercises the fix and
  would fail if the original defect were reintroduced — not just a test that
  the feature works.
- **Keep timer-based and ref-based tracking of the same concept in sync** (e.g.
  a suppression window held in both React state and a ref). Refresh both on
  every trigger event, or derive the visible UI state from the single
  authoritative source, so the displayed state can't outlive the real one.
- **Account for post-fetch visibility filtering when limiting results.** When a
  query applies filters after fetching (visibility checks, soft deletes),
  over-fetch or load results in windows so the returned set still meets the
  requested limit after filtering — filtering a page fetched at the limit can
  silently under-return.
- **Verify new constants against existing references before committing them.**
  When introducing a constant or config value representing a real-world entity
  (name, title, identifier), grep specs, comments, and backend code for
  existing references to that entity and ensure the value matches — mismatches
  are user-visible accuracy regressions.
- **Implement compensating rollback or state restoration at every entry point
  of a multi-step operation**, not just the one found first. Audit all code
  paths that can trigger the operation and confirm each restores state on
  failure the same way.
- **Provide a safe fallback for titles sourced from external feeds or
  generative models.** Content containing control sequences, markup, or other
  problematic characters shouldn't reach the title as-is — fall back to a
  sanitized or default value.
- **Initialize time-series windows per entity, not globally.** When tracking
  per-entity windows (e.g. uptime gaps per hostname), initialize from each
  entity's first event, not a global start — otherwise entities added after
  system startup get incorrect tracking. Test that a newly-added entity shows
  no data before its own first event.
- **Never expose raw exception bodies in API responses.** Sanitize to
  exception type and operation path only (e.g. "JsonParseException from
  /api/v1/project"); log full exception details separately. Add a test
  asserting exception bodies never leak into the response payload.
- **Avoid time-bounded filters in batch processing that must support
  re-configuration** (e.g. theme list updates, rule changes). A pre-filter
  that excludes already-processed items breaks full reprocessing when the
  configuration changes — reconfiguration requires reprocessing the entire
  dataset, not just new items. Defer that optimization until actual scale
  demonstrates the need.

## Git conventions (this org)

Conventional commits and branch prefixes (`feat/`, `fix/`, `chore/`). No Jira
ticket references. CI must be green before merge; branches auto-delete on merge.

## Installed skills

Reach for these before improvising:

- `prod-data-restore` — restore the latest prod backup into a local environment
- `prod-deploy` — ship a merge to production and verify it
- `prod-logs` — fetch prod logs (Loki, Portainer, docker compose)
- `prod-triage` — site down / broken page runbook
- `prod-backup-ops` — trigger and verify backups
- `local-env` — start/stop/verify the local stack (Conductor port contention)
- `backend-test` — gradle test/checkstyle incantations and the pre-commit hook
- `mongock-migration` — scaffold a data migration the right way
- `content-source-add` — add a content-aggregation scraper source
- `chat-e2e-verify` — browser-driven chatbot quality pass
- `langfuse-verify` — check LLM trace plumbing end-to-end
- `honeycomb-verify` — verify deployed Honeycomb traces using Playwright MCP
- `pr-review-loop` — **open a pull request and drive it to green.** Owns the whole
  sequence: pre-flight locally, open the PR, wait on all four signals (CI, reviewer check,
  review threads, SonarQube Cloud), triage findings, push, re-wait, bounded. Use it
  whenever you are about to create a pull request or shepherd one to merge — do not
  improvise the loop.
- `code-review-triage` — when the reviewer bot posted nothing at all
- `dependency-cve-fix` — patch a Dependency-Track CVE finding and drive CI green
- `spring-boot-upgrade` — cross-version backend upgrades via OpenRewrite/Moderne
- `blog-publish` — research, draft, illustrate and publish a first-party post
- `frontend-design` — visual direction when building or restyling UI
- `embabel-guide` — run the Embabel docs MCP server when authoring agent code
- `demo-plan` — grill for a product demo's aim and messages, draft the script, get approval
- `demo-record` — turn an approved demo script into a narrated MP4 (Google TTS + Playwright + ffmpeg), including hand-drawn Excalidraw diagram walkthroughs

## Planning before building

`grill-me` (from `mattpocock-skills`, installed for all three agents) replaced
superpowers' brainstorming flow. Reach for it before work that is not yet pinned
down: it walks the design tree in rounds, asking every question whose
prerequisites are already settled and waiting for answers before the next round.
It plans only — it never writes code. `grill-me` is user-invoked (type it);
`grilling` is the half an agent can reach for itself.

**Creating a pull request in this org means using `pr-review-loop`.** The four
signals each have their own way of being misread, and a red `Static Analysis` check
is a broken scanner rather than a cosmetic advisory failure. The skill records both.

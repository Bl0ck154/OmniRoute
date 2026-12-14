# Upstream port status — Bl0ck154/OmniRoute

Verified snapshot: 2026-12-12 UTC. Source and PR status verified through GitHub and Git ancestry. Production deployment verified separately.

## Current installed release

- Installed **3.8.56-custom.57**; packaged source `ff6cccf5a8221dd6b4db1b164ff9f830f12daec6` has the identical Git tree `0e3de7fca0c64239fbef15da2c297d2efb6f5d4c` as fork production merge `a9ea2f656bb89feff16e1d5a8ce9fd8a55c4ea03`.
- [Release CI](https://github.com/Bl0ck154/OmniRoute/actions/runs/48962776173) passed runtime regressions, Next/CLI builds, packaged launcher/dashboard smoke, manifest and checksums. [Selected regression CI](https://github.com/Bl0ck154/OmniRoute/actions/runs/48962773231) passed including core typecheck and historical fork migration rehearsal.
- Updater returned INSTALL_OK=1, active service, HTTP 200 auth status, HTTP 401 unauthenticated API guard. New SQLite ledger has 273 entries (262 before); token metric and quota metadata columns exist. Separate synthetic rehearsal from previous installed source verified all 11 new migrations, preservation of token limits/counters/reset records, and idempotent reopen.
- Rollback package: `3.8.55-custom.56`. Installer DB snapshot: `/var/lib/omniroute-production-update/database-backups/20261212T105429Z`. Independently retained checked snapshot: `/var/lib/omniroute-production-update/pre-upgrade-custom.56-to-57-s_fijq8u`. Package rollback alone does not reverse schema changes.
- Early equal-length observation windows: 67 successful calls before, 77 after; after deployment 17 Codex Luna 503 overload responses and 12 OpenRouter rate limits. No matching SQLite/migration/fatal-process errors in the startup journal; zero service restarts at inspection. Small samples do not establish comparative reliability or provider overload causality.

## Source integration

- [#167](https://github.com/Bl0ck154/OmniRoute/pull/167) preserves successful partial Codex image batches without replaying ambiguous submissions.
- [#168](https://github.com/Bl0ck154/OmniRoute/pull/168) integrated upstream v3.8.56; [#164](https://github.com/Bl0ck154/OmniRoute/pull/164) adds shared admission runtime, atomic queued handoff and explicit model-overload retry avoidance; diagnostic expansion #21928 deliberately excluded.
- [#165](https://github.com/Bl0ck154/OmniRoute/pull/165), [#169](https://github.com/Bl0ck154/OmniRoute/pull/169), [#170](https://github.com/Bl0ck154/OmniRoute/pull/170) reconcile Gemini routes, free-catalog evidence and native Decisions. [#162](https://github.com/Bl0ck154/OmniRoute/pull/162) reduces duplicate CI; #163 was already an ancestor and closed.
- [#171](https://github.com/Bl0ck154/OmniRoute/pull/171) integrates upstream through `d3983541c8a`, restores the continuation TTL regression and corrects idle-loop test cancellation and the generated catalog card. [#172](https://github.com/Bl0ck154/OmniRoute/pull/172) fixes two new authenticated image-route fixtures. All merged. Focused off-host #171 tests 115/115; #172 release checks passed with REQUIRE_API_KEY=true.
- The next upstream tip `68b36bec98bfa031d391f89472a7f9b1d0182e0d` changes only an OIDC test fixture and its changelog; no runtime difference. Integrate it with this documentation refresh, not a second production build.

## Open upstream contributions

All 13 open PRs by Bl0ck154 are mergeable, not draft, with green latest CI and awaiting maintainer decisions:

| PR | Scope |
|---|---|
| [#22697](https://github.com/cheaper-inference/OmniRoute/pull/22697) | Partial image batches; authenticated regression fixtures |
| [#21928](https://github.com/cheaper-inference/OmniRoute/pull/21928) | Diagnostic expansion (intentionally not included in fork release) |
| [#21926](https://github.com/cheaper-inference/OmniRoute/pull/21926) | Atomic admission handoff |
| [#21925](https://github.com/cheaper-inference/OmniRoute/pull/21925) | Skip same-account model-overload replay |
| [#21922](https://github.com/cheaper-inference/OmniRoute/pull/21922) | Shared admission controller |
| [#21900](https://github.com/cheaper-inference/OmniRoute/pull/21900) | Image credential replay guard |
| [#21851](https://github.com/cheaper-inference/OmniRoute/pull/21851) | SQLite migration compatibility |
| [#20525](https://github.com/cheaper-inference/OmniRoute/pull/20525) | Codex OAuth identity guard |
| [#20079](https://github.com/cheaper-inference/OmniRoute/pull/20079) | Gemini Decisions |
| [#19940](https://github.com/cheaper-inference/OmniRoute/pull/19940) | Gemini free catalog and regenerated card |
| [#19874](https://github.com/cheaper-inference/OmniRoute/pull/19874) | Pending continuation expiry |
| [#19167](https://github.com/cheaper-inference/OmniRoute/pull/19167) | Codex image quota snapshots |
| [#19132](https://github.com/cheaper-inference/OmniRoute/pull/19132) | Adaptive Antigravity health; maintainer hold, fork implementation retired; do not reintroduce |

Historical snapshots are retained in Git history and [fork patch register](maintenance/FORK_PATCH_REGISTER.md). Check current upstream status before the next update; do not manipulate maintainer holds or queue.

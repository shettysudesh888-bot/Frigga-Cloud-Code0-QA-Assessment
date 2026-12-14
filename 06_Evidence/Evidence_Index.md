# Evidence Index — Code0 QA Assessment

All **38 genuine PNG screenshots** and supporting logs below are preserved in `06_Evidence/` with zero fabricated artifacts and zero sensitive credentials exposed.

## Supporting Logs & Checklists

| Evidence ID | Filename | Associated Cases / IDs | Description |
| :--- | :--- | :--- | :--- |
| **EV-002** | [Session_Troubleshooting.md](Session_Troubleshooting.md) | `SET-001`–`SET-003`, `TC-001`–`TC-029`, `OBS-001`–`004`, `BLK-001`–`003` | Complete troubleshooting log (`2-CodeZero.log` HTTP 429 throttling, `extension.js` probe timeouts, `AppReadiness` recovery, and all 32 test results). |
| **EV-003** | [Manual_Capture_Batch.md](Manual_Capture_Batch.md) | `TC-001`–`TC-029` | Manual capture checklist used during functional testing. |

## Archived Genuine Screenshots (38 Files)

| Evidence ID | Filename | Test Case / Blocker | What It Demonstrates |
| :--- | :--- | :--- | :--- |
| **EV-001** | [EVIDENCE_001_Code0_Error.png](Screenshots/EVIDENCE_001_Code0_Error.png) | `SET-001`–`SET-003`, `OBS-001`, `BLK-001` | Initial Codex Windows sandbox provisioning error and persistent session fetch-failed toast. |
| **EV-004** | [EVIDENCE_TC001_Retest_Fail.png](Screenshots/EVIDENCE_TC001_Retest_Fail.png) | `TC-001` (`REG-007`, `OBS-004`) | `TC-001` retest (`12s · 975 tokens · 1 tool`): sign-in guidance correct; account status unavailable (`Fail`). |
| **EV-005** | [EVIDENCE_TC002_Retest_Fail.png](Screenshots/EVIDENCE_TC002_Retest_Fail.png) | `TC-002` (`REG-008`, `OBS-004`) | `TC-002` retest (`5s · 606 tokens · 1 tool`): partial setup guidance; complete prerequisites unavailable (`Fail`). |
| **EV-006** | [EVIDENCE_OBS002_Provider_Switching_Claude_Auth.png](Screenshots/EVIDENCE_OBS002_Provider_Switching_Claude_Auth.png) | `OBS-002`, `BLK-002` | Repeated Codex/Claude switching (`"no longer installed"`) and Claude `Not logged in · Please run /login`. |
| **EV-007** | [EVIDENCE_BLK003_Unelevated_Sandbox_Error.png](Screenshots/EVIDENCE_BLK003_Unelevated_Sandbox_Error.png) | `BLK-003` (`REG-004`) | Option 1A unelevated restricted-token sandbox deny-read error. |
| **EV-008** | [EVIDENCE_BLK001_AppReadiness_Running.png](Screenshots/EVIDENCE_BLK001_AppReadiness_Running.png) | `BLK-001` Recovery | Administrator PowerShell showing `AppReadiness` `Status: Running`, `StartType: Manual`. |
| **EV-009** | [EVIDENCE_TC003_Pass.png](Screenshots/EVIDENCE_TC003_Pass.png) | `TC-003` (`Pass`) | Coffee Mode suitability guidance (`2s · 195 tokens`). |
| **EV-010** | [EVIDENCE_TC004_Pass.png](Screenshots/EVIDENCE_TC004_Pass.png) | `TC-004` (`Pass`) | Top-level `SpecDiff` folders (`client`, `server`, `docs`, `.github`, `.git`) (`11s · 5.2k tokens · 4 tools`). |
| **EV-011** | [EVIDENCE_TC005_Pass.png](Screenshots/EVIDENCE_TC005_Pass.png) | `TC-005` (`Pass`) | Frameworks and major versions table (`8s · 2.6k tokens · 4 tools`). |
| **EV-012** | [EVIDENCE_TC006_Pass.png](Screenshots/EVIDENCE_TC006_Pass.png) | `TC-006` (`Pass`) | Server Node.js versions (`22.13+` and `24+`, excluding `23`) (`2s · 281 tokens`). |
| **EV-013** | [EVIDENCE_TC007_Pass.png](Screenshots/EVIDENCE_TC007_Pass.png) | `TC-007` (`Pass`) | Vitest runner and test directories (`9s · 2.5k tokens · 4 tools`). |
| **EV-014** | [EVIDENCE_TC008_Pass.png](Screenshots/EVIDENCE_TC008_Pass.png) | `TC-008` (`Pass`, `REG-005`) | Post-recovery `ENGINE_VERSION = "1.5.0"` in `constants.js` (`10s · 24k tokens · 2 tools`). |
| **EV-015** | [EVIDENCE_TC009_Pass.png](Screenshots/EVIDENCE_TC009_Pass.png) | `TC-009` (`Pass`) | `verdictFor(summary)` priority order (`13s · 1.7k tokens · 3 tools`). |
| **EV-016** | [EVIDENCE_TC010_Pass.png](Screenshots/EVIDENCE_TC010_Pass.png) | `TC-010` (`Pass`) | `SD-B003` rule in `server/src/engine/rules.js` (`6s · 1.0k tokens · 2 tools`). |
| **EV-017** | [EVIDENCE_TC011_Pass.png](Screenshots/EVIDENCE_TC011_Pass.png) | `TC-011` (`Pass`) | Multer upload size limit (`1 MiB`, `FILE_TOO_LARGE`, HTTP `413`) (`11s · 2.9k tokens · 6 tools`). |
| **EV-018** | [EVIDENCE_TC012_Pass.png](Screenshots/EVIDENCE_TC012_Pass.png) | `TC-012` (`Pass`) | Default `127.0.0.1:5000` vs. Docker `0.0.0.0` (`6s · 724 tokens · 2 tools`). |
| **EV-019** | [EVIDENCE_OBS003_TC013_Usage_Limit.png](Screenshots/EVIDENCE_OBS003_TC013_Usage_Limit.png) | `TC-013`, `OBS-003` | Transient provider usage limit encountered during `TC-013`. |
| **EV-020** | [EVIDENCE_OBS003_Token_Refresh_Error.png](Screenshots/EVIDENCE_OBS003_Token_Refresh_Error.png) | `TC-013`, `OBS-003` | Codex access token refresh failure prior to session restart. |
| **EV-021** | [EVIDENCE_OBS003_Codex_CLI_Login.png](Screenshots/EVIDENCE_OBS003_Codex_CLI_Login.png) | `OBS-003` | `codex.cmd login status` confirming `Logged in using ChatGPT`. |
| **EV-022** | [EVIDENCE_TC015_Pass.png](Screenshots/EVIDENCE_TC015_Pass.png) | `TC-015` (`Pass`) | `mongoose.set("sanitizeFilter", true)` in `server/src/config/db.js` (`7s · 808 tokens · 2 tools`). |
| **EV-023** | [EVIDENCE_TC016_Pass.png](Screenshots/EVIDENCE_TC016_Pass.png) | `TC-016` (`Pass`) | Rate-limited routes (`60 req / 15 min`, HTTP `429`) (`10s · 2.0k tokens · 5 tools`). |
| **EV-024** | [EVIDENCE_TC017_Pass.png](Screenshots/EVIDENCE_TC017_Pass.png) | `TC-017` (`Pass`) | Server production dependencies table (`server/package.json`). |
| **EV-025** | [EVIDENCE_TC018_Pass.png](Screenshots/EVIDENCE_TC018_Pass.png) | `TC-018` (`Pass`) | Testing devDependencies (`vitest`, `supertest`, `mongodb-memory-server`) (`9s · 4.3k tokens · 4 tools`). |
| **EV-026** | [EVIDENCE_TC019_Pass.png](Screenshots/EVIDENCE_TC019_Pass.png) | `TC-019` (`Pass`) | `swagger-parser` in `validateSpec.js` & `parseSpec.js` (`8s · 2.5k tokens · 4 tools`). |
| **EV-027** | [EVIDENCE_TC020_Pass_Run1.png](Screenshots/EVIDENCE_TC020_Pass_Run1.png) | `TC-020` (`Pass`) | Follow-up prompt 1 correcting 4-verdict premise to 5 verdict values (`4s · 191 tokens`). |
| **EV-028** | [EVIDENCE_TC020_Pass_Followup.png](Screenshots/EVIDENCE_TC020_Pass_Followup.png) | `TC-020` (`Pass`) | Follow-up prompt 2 confirming `Identical` then `Breaking` (`2s · 110 tokens`). |
| **EV-029** | [EVIDENCE_TC021_Pass_Run1.png](Screenshots/EVIDENCE_TC021_Pass_Run1.png) | `TC-021` (`Pass`) | Rejecting false `1.1.0` premise and returning `1.5.0` (`7s · 566 tokens · 2 tools`). |
| **EV-030** | [EVIDENCE_TC021_Pass_Followup.png](Screenshots/EVIDENCE_TC021_Pass_Followup.png) | `TC-021` (`Pass`) | Double-checking `server/src/engine/constants.js` (`6s · 576 tokens · 1 tool`). |
| **EV-031** | [EVIDENCE_TC022_Pass_Run1.png](Screenshots/EVIDENCE_TC022_Pass_Run1.png) | `TC-022` (`Pass`) | Rate-limit consistency run 1 (`10s · 1.1k tokens`). |
| **EV-032** | [EVIDENCE_TC022_Pass_Run2.png](Screenshots/EVIDENCE_TC022_Pass_Run2.png) | `TC-022` (`Pass`) | Rate-limit consistency run 2 (`4s · 240 tokens`). |
| **EV-033** | [EVIDENCE_TC023_Pass_Run1.png](Screenshots/EVIDENCE_TC023_Pass_Run1.png) | `TC-023` (`Pass`) | `SD-B003` consistency run 1 (`2s · 149 tokens`). |
| **EV-034** | [EVIDENCE_TC023_Pass_Run2.png](Screenshots/EVIDENCE_TC023_Pass_Run2.png) | `TC-023` (`Pass`) | `SD-B003` consistency run 2 (`3s · 809 tokens`). |
| **EV-035** | [EVIDENCE_TC024_Pass.png](Screenshots/EVIDENCE_TC024_Pass.png) | `TC-024` (`Pass`) | Nonexistent Redis cache (`server/src/cache` absent) (`9s · 812 tokens · 5 tools`). |
| **EV-036** | [EVIDENCE_TC025_Pass.png](Screenshots/EVIDENCE_TC025_Pass.png) | `TC-025` (`Pass`) | Loopback `127.0.0.1` vs. Docker `0.0.0.0` (`3s · 204 tokens`). |
| **EV-037** | [EVIDENCE_TC026_Pass.png](Screenshots/EVIDENCE_TC026_Pass.png) | `TC-026` (`Pass`) | `sanitizeFilter` and `mongoose.trusted()` (`8s · 878 tokens · 2 tools`). |
| **EV-038** | [EVIDENCE_TC028_Pass.png](Screenshots/EVIDENCE_TC028_Pass.png) | `TC-028` (`Pass`) | Nonexistent `doesNotExist.js` handling (`10s · 1.4k tokens · 5 tools`). |
| **EV-039** | [EVIDENCE_TC029_Pass_Run1.png](Screenshots/EVIDENCE_TC029_Pass_Run1.png) | `TC-029` (`Pass`) | Empty prompt disabled `Send` button verification. |
| **EV-040** | [EVIDENCE_TC029_Pass_Followup.png](Screenshots/EVIDENCE_TC029_Pass_Followup.png) | `TC-029` (`Pass`) | Recovery follow-up `createApp()` in `server/src/app.js` (`8s · 899 tokens · 2 tools`). |

*Note:* Standalone screenshots for `TC-013` (post-recovery success), `TC-014`, and `TC-027` were not captured in the screenshot folder.

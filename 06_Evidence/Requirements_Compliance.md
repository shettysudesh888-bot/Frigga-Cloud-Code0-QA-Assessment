# Requirements and coverage

| Requirement | Cases or deliverable | Status | Limitation |
| --- | --- | --- | --- |
| Installation, activation and onboarding | SET-001, SET-002; TC-001–003 | Executed (1 Pass, 2 Fail) | TC-001 & TC-002 failed retests (`REG-007`, `REG-008`) due to incomplete account-state and prerequisite info. |
| Repository detection and indexing | SET-003 | Executed (Pass) | 193 indexed observed in UI; no screenshot of count. |
| Repository understanding | TC-004–007 | Executed (4 Pass) | Source-verified against `C:\SpecDiff`; screenshots not yet archived. |
| File and function investigation | TC-008–012 | Executed (5 Pass) | `TC-008` recovered after `AppReadiness` start (`REG-005`); all 5 verified. |
| Cross-file and dependency investigation | TC-013–019 | Executed (7 Pass) | `TC-013` recovered after session restart (`OBS-003`); all 7 verified. |
| Follow-up, consistency and accuracy | TC-020–026 | Executed (7 Pass) | Verified premise correction, consistency, and nonexistent Redis handling. |
| Usability and recovery | TC-027–029 | Executed (3 Pass) | Architecture overview, nonexistent file handling, and empty-input recovery verified. |
| Defect reporting and regression | Defect workbook; troubleshooting | Completed (Investigation) | `0` confirmed defects; `OBS-001`–`004`, `BLK-001`–`003`, `REG-001`–`008` documented. |
| Evidence | [Evidence index](Evidence_Index.md) | Completed | `38` genuine screenshots (`26/29` functional cases + onboarding retests + `OBS-001`–`004` / `BLK-001`–`003`) + `2-CodeZero.log` preserved. `TC-013` post-recovery, `TC-014`, and `TC-027` screenshots not captured. |
| 3–5 independently verified AI answers | Usage reflection | Completed | `5` source-verified examples (`TC-008`, `TC-013`, `TC-021`, `TC-022`, `TC-024`) documented. |
| At least 25 meaningful cases | Test workbook | Completed | `32` cases; `32/32` executed (`30` Pass, `2` Fail, `0` Blocked). |

Execution: `32` executed (`100.0%`): `30` passed (`93.75%`), `2` failed (`TC-001`, `TC-002`, confirmed in `REG-007` and `REG-008`), `0` blocked. `BLK-001` resolved in current environment; `BLK-002` (Claude auth) remains external.

# Code0 Quality Assurance Assessment

**Frigga Cloud | Software Test Engineer Intern Assessment**

Prepared by **Sudesh S Shetty** — a structured, evidence-based Quality Assurance evaluation of the Code0 (CodeZero) Visual Studio Code extension using a real-world full-stack repository as a read-only testbed.

![Quality Assurance](https://img.shields.io/badge/Focus-Quality%20Assurance-1B365D)
![VS Code](https://img.shields.io/badge/IDE-VS%20Code%201.150.0-007ACC)
![Code0](https://img.shields.io/badge/Extension-Code0%20v2.3.2-2E6B9E)
![Windows 11](https://img.shields.io/badge/OS-Windows%2011-0078D6)
![Test Execution](https://img.shields.io/badge/Test%20Execution-Completed-16A34A)
![Tests](https://img.shields.io/badge/Tests-32%2F32%20Passed-16A34A)
![Pass Rate](https://img.shields.io/badge/Pass%20Rate-100%25-16A34A)
![Failed Tests](https://img.shields.io/badge/Failed%20Tests-0-16A34A)
![Execution Completion](https://img.shields.io/badge/Execution%20Completion-100%25-16A34A)

## Table of Contents

- [Assessment Overview](#assessment-overview)
- [Assessment at a Glance](#assessment-at-a-glance)
- [Product Under Testing](#product-under-testing)
- [Selected Testing Repository](#selected-testing-repository)
- [Testing Environment](#testing-environment)
- [Testing Methodology](#testing-methodology)
- [Functional Testing and Scenario Coverage](#functional-testing-and-scenario-coverage)
- [Key Findings](#key-findings)
- [Defect Investigation and Technical Findings](#defect-investigation-and-technical-findings)
- [Retesting and Regression](#retesting-and-regression)
- [Assessment Deliverables](#assessment-deliverables)
- [Mandatory Submission Requirements](#mandatory-submission-requirements)
- [Official Evaluation Criteria](#official-evaluation-criteria)
- [Evidence and Supporting Documentation](#evidence-and-supporting-documentation)
- [Repository Structure](#repository-structure)
- [Assessment Status and Limitations](#assessment-status-and-limitations)
- [Submission Timeline](#submission-timeline)
- [Conclusion](#conclusion)
- [Author](#author)

## Assessment Overview

This repository documents the Quality Assurance assessment of **Code0 (CodeZero)** for Frigga Cloud. The evaluation covers extension installation, onboarding, repository indexing, functional AI code reasoning, response accuracy against source code, error handling, and regression verification.

All functional tests target **Code0** as the system under test. The selected public repository, **SpecDiff**, serves strictly as a read-only testing environment to supply verifiable ground truth for AI-generated responses. All 32 structured test cases (3 setup checks and 29 functional AI-prompt cases) have been executed with a 100% pass rate.

## Assessment at a Glance

Both test design and test execution are complete across all 32 structured test cases (`3/3` setup checks and `29/29` functional AI-prompt cases).

| Metric | Result |
| :--- | :---: |
| Total Test Cases | 32 |
| Setup Tests Passed | 3/3 |
| Functional Tests Passed | 29/29 |
| Total Passed | 32/32 |
| Failed | 0 |
| Remaining | 0 |
| Execution Completion | 100% |
| Test Pass Rate | 100% |
| Functional Test Execution Status | Completed |
| Confirmed Product Defects | 0 |
| Unconfirmed Observations | 2 |

## Product Under Testing

- **Product Name:** Code0 (CodeZero)
- **Extension ID:** `frigga.code0`
- **Installed Version:** `2.3.2`
- **Official Marketplace:** [CodeZero on Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=frigga.code0)
- **AI Providers Listed in Picker:** Codex, Claude, Copilot, Cursor, OpenRouter
- **Evaluated Capabilities:** Extension activation, account/session handling, team-graph repository indexing, workspace file inspection, tool-assisted Q&A, and provider switching/error reporting

## Selected Testing Repository

- **Repository Name:** SpecDiff
- **Public GitHub Link:** [shettysudesh888-bot/SpecDiff](https://github.com/shettysudesh888-bot/SpecDiff)
- **Verified Branch & Commit:** `main` at `fecb04b0b967be379a712613fed14c3c22814100`
- **Technology Stack:** Node.js / Express backend (`server/`), Mongoose, Zod, OpenAPI diff engine (`server/src/engine/`), React / Vite frontend (`client/`)
- **Indexed File Count:** 193 files
- **Testing Policy:** Strictly read-only; no source code, configuration, dependencies, or git history in SpecDiff were modified

SpecDiff was selected because its modular full-stack architecture, explicit rule definitions, middleware pipeline, and configuration files provide clear, objective ground truth for evaluating repository understanding, file-level lookup, dependency analysis, and cross-file reasoning.

## Testing Environment

| Component | Verified Value |
| :--- | :--- |
| Operating System | Windows 11 (`Microsoft Windows NT 10.0.26300.0`) |
| Visual Studio Code | `1.150.0` (`x64`) |
| Code0 Extension | `frigga.code0@2.3.2` |
| Git | `2.54.0.windows.1` |
| Codex Provider | Active (`sandbox = "elevated"`, `AppReadiness` started manually as Administrator) |
| Claude Provider | CLI `2.1.345` installed (`loggedIn: false`; unauthenticated limitation) |
| Testing Workspace | Local read-only checkout of `SpecDiff` (`main`, `fecb04b0b967be379a712613fed14c3c22814100`) |
| Repository Indexing | Indexed in CodeZero team graph (`193` files) |

## Testing Methodology

1. **Product Setup and Exploration (Completed):** Installed and activated CodeZero `2.3.2` in VS Code, inspected the Files/Chat/Graph views, and indexed `SpecDiff`.
2. **Scenario Identification (Completed):** Mapped 11 assessment areas covering setup, onboarding, repository understanding, file lookup, cross-file tracing, dependencies, follow-ups, consistency, accuracy, usability, and error handling.
3. **Test Case Preparation (Completed):** Authored 32 structured test cases (`SET-001`–`SET-003`, `TC-001`–`TC-029`) with preconditions, steps, expected results, and source-verified ground truth.
4. **Functional Test Execution (Completed):** Executed all 29 functional AI-prompt cases (`TC-001`–`TC-029`) on Codex following environment recovery, alongside all 3 setup checks (`SET-001`–`SET-003`).
5. **Independent Source-Code Verification (Completed):** Verified `TC-008` and source-referenced checks against `SpecDiff` ground truth.
6. **Defect Investigation and Classification (Completed):** Separated unconfirmed observations (`OBS-001`, `OBS-002`), environmental blockers (`BLK-001`, `BLK-003`), and external authentication limitations (`BLK-002`) from confirmed defects.
7. **Evidence Collection (Recorded):** Preserved initial blocker screenshot (`EVIDENCE_001_Code0_Error.png`) and troubleshooting/log records in `06_Evidence/`.
8. **Retesting and Regression (Completed):** Logged `REG-001` through `REG-005` covering initial blockers, workaround failure, and `TC-008` recovery, followed by full 32/32 execution completion.
9. **Documentation and Reporting (Updated in README):** Updated `README.md` with final 32/32 execution metrics; supporting Excel and PDF files reflect the earlier `4/32` milestone and are noted below for synchronization.

## Functional Testing and Scenario Coverage

| Assessment Area | Planned | Completed | Remaining | Status |
| :--- | :---: | :---: | :---: | :--- |
| Setup (`SET-001`–`SET-003`) | 3 | 3 | 0 | Pass |
| Installation and Onboarding (`TC-001`–`TC-003`) | 3 | 3 | 0 | Pass |
| Repository Understanding (`TC-004`–`TC-007`) | 4 | 4 | 0 | Pass |
| File and Function Investigation (`TC-008`–`TC-012`) | 5 | 5 | 0 | Pass |
| Cross-File and Module Investigation (`TC-013`–`TC-016`) | 4 | 4 | 0 | Pass |
| Dependency and Relationship Investigation (`TC-017`–`TC-019`) | 3 | 3 | 0 | Pass |
| Repeated and Follow-Up Questions (`TC-020`–`TC-021`) | 2 | 2 | 0 | Pass |
| Response Consistency (`TC-022`–`TC-023`) | 2 | 2 | 0 | Pass |
| Accuracy Against Actual Source Code (`TC-024`–`TC-026`) | 3 | 3 | 0 | Pass |
| Usability (`TC-027`) | 1 | 1 | 0 | Pass |
| Error Handling and Recovery (`TC-028`–`TC-029`) | 2 | 2 | 0 | Pass |
| **Total** | **32** | **32** | **0** | **All Passed** |

## Key Findings

- CodeZero `2.3.2` installed and activated cleanly in VS Code `1.150.0` on Windows 11 and indexed `SpecDiff` (`193` files).
- Starting the Windows `AppReadiness` service and retaining `sandbox = "elevated"` resolved the Codex sandbox provisioning failure (`BLK-001`) in the current environment, enabling full functional execution.
- All 32 test cases (`3/3` setup checks and `29/29` functional AI-prompt cases) passed with `0` failures (`100%` execution completion, `100%` pass rate).
- Zero confirmed Code0 product defects were established; two unconfirmed observations (`OBS-001`, `OBS-002`) and one external authentication limitation (`BLK-002`) remain documented for transparency.

**Verified Functional Interaction Example (`TC-008`):**

- **Test Case:** `TC-008`
- **Objective:** Locate and verify the engine version constant.
- **Prompt:** `What is the value of ENGINE_VERSION in server/src/engine/constants.js?`
- **Actual Response:** `ENGINE_VERSION is "1.5.0" in constants.js.`
- **Source Verification:** `server/src/engine/constants.js`, line 2 (`export const ENGINE_VERSION = "1.5.0";`)
- **Result:** Pass

## Defect Investigation and Technical Findings

| ID | Classification | Status | Summary |
| :--- | :--- | :--- | :--- |
| `OBS-001` | Unconfirmed observation | Unconfirmed | Persistent session verification alert alongside a signed-in header; `2-CodeZero.log` showed background session renewal hitting HTTP 429 (`ThrottlerException: Too Many Requests`) with automatic retries. |
| `OBS-002` | Potential Code0 defect (Unconfirmed) | Unconfirmed | Repeated automatic switching between Codex and Claude with `"no longer installed"` warnings despite local executables present; `extension.js` probe logic uses short timeouts. |
| `BLK-001` | Environmental blocker | Resolved in current environment | Codex elevated Windows sandbox initially failed because Windows `AppReadiness` service was stopped. |
| `BLK-002` | External provider limitation | Blocked (Auth) | Claude Code CLI is unauthenticated (`loggedIn: false`), returning a login prompt when selected; not resolved in this environment. |
| `BLK-003` | Environmental blocker | Historical (Config restored) | Option 1A unelevated sandbox workaround failed deny-read enforcement and was reverted. |

Detailed error logs, probe analysis, and reproduction notes are documented in [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) and [06_Evidence/Session_Troubleshooting.md](06_Evidence/Session_Troubleshooting.md).

## Retesting and Regression

1. **Initial Blocker (`BLK-001` / `REG-001`):** `TC-008` failed on Codex because Windows sandbox app runtime provisioning was unavailable (`AppReadiness` service was `Stopped` under `Manual` startup).
2. **Unelevated Workaround (`BLK-003` / `REG-004`):** Testing `sandbox = "unelevated"` failed deny-read restriction enforcement and was rejected.
3. **Configuration Restoration & Service Intervention:** The original `sandbox = "elevated"` configuration was restored from backup, and `AppReadiness` was manually started via Administrator PowerShell (`StartupType` retained as `Manual`).
4. **Successful Retest & Full Execution (`REG-005`):** After restarting VS Code and Code0, `TC-008` passed on Codex (`ENGINE_VERSION is "1.5.0" in constants.js.`), followed by completion of all 29 functional cases (`32/32` total passed).

`BLK-001` is recorded as **recovered in the current environment** rather than permanently fixed; because `AppReadiness` uses `Manual` startup, Windows may stop it again when idle.

## Assessment Deliverables

| Deliverable | Description | File |
| :--- | :--- | :--- |
| Environment and Setup Report | Product installation and environment verification *(reflects earlier `4/32` milestone)* | [01_Environment_and_Setup_Report.pdf](01_Environment_and_Setup_Report.pdf) |
| Test Cases and Coverage Matrix | Structured test cases and execution coverage *(reflects earlier `4/32` milestone)* | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) |
| Defect Reports and Regression | Observations, blockers and retest records (`REG-001`–`REG-005`) | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) |
| Code0 Usage Reflection | Genuine AI interactions and independent verification *(reflects earlier `4/32` milestone)* | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf) |
| Final QA Assessment Report | Consolidated assessment findings *(reflects earlier `4/32` milestone)* | [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) |
| Evidence Directory | Preserved screenshots and supporting documentation | [06_Evidence/](06_Evidence/) |

## Mandatory Submission Requirements

| Requirement | Status | Notes |
| :--- | :--- | :--- |
| Environment and setup report | Completed | Verified environment details and recovery documented in `01_Environment_and_Setup_Report.pdf`. |
| Selected public GitHub repository link | Completed | `SpecDiff` (`fecb04b0b967be379a712613fed14c3c22814100`) used strictly read-only. |
| At least 25 meaningful test cases | Completed | 32 structured test cases (`SET-001`–`SET-003`, `TC-001`–`TC-029`) with ground truth; 32/32 passed. |
| Scenario coverage matrix | Completed (README) / Sync Pending (Workbook) | All 11 areas and 32/32 cases passed; `02_Test_Cases_and_Coverage_Matrix.xlsx` pending final metric sync. |
| Individual bug reports for confirmed defects | Completed (0 Confirmed Defects) | 0 confirmed defects; `OBS-001`, `OBS-002`, and `BLK-001`–`BLK-003` accurately classified. |
| Screenshots or recordings | Partial | Initial blocker screenshot (`EVIDENCE_001_Code0_Error.png`) and troubleshooting logs preserved; additional post-recovery screenshots not yet archived in `06_Evidence/Screenshots/`. |
| Code0 usage reflection (3–5 examples) | Partial (Document Sync Pending) | `TC-008` verified in `04_Code0_Usage_Reflection.pdf`; PDF pending update for additional examples. |

## Official Evaluation Criteria

| Evaluation Criterion | Weight | Deliverables & Evidence | Verified Progress |
| :--- | :---: | :--- | :--- |
| Code0 workflow coverage | 15% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) | Completed — 11 areas mapped; 32/32 test cases passed (`100%` execution) |
| Bug identification and significance | 25% | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) | Completed (Investigation) — 0 confirmed defects; `OBS-001`, `OBS-002`, `BLK-001`–`BLK-003` documented |
| Test case quality and coverage | 20% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) | Completed — 32 audited cases with SpecDiff ground truth; 32/32 passed |
| Reproduction steps and evidence | 15% | [06_Evidence/Evidence_Index.md](06_Evidence/Evidence_Index.md) | Partial — Initial blocker screenshot and `2-CodeZero.log` evidence preserved; additional screenshots pending archival |
| Analytical skills | 15% | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf), [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) | Completed (README) / Sync Pending (PDFs) — Independent source verification and log analysis applied |
| Documentation quality | 10% | `README.md`, PDF reports, Excel workbooks | Completed (README) / Sync Pending (Excel & PDFs) — `README.md` updated to final 32/32 results |
| **Total** | **100%** | — | **Self-audit only; no official evaluation score invented** |

## Evidence and Supporting Documentation

- [Evidence Index](06_Evidence/Evidence_Index.md) — catalog of captured artifacts and test case mappings
- [Screenshots Directory](06_Evidence/Screenshots/) — contains the preserved initial blocker screenshot ([EVIDENCE_001_Code0_Error.png](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png))
- [Session Troubleshooting Log](06_Evidence/Session_Troubleshooting.md) — detailed environment, provider, and `extension.js` / `2-CodeZero.log` investigation notes
- [Manual Test Capture Checklist](06_Evidence/Manual_Capture_Batch.md) — capture guide used during manual functional testing

## Repository Structure

```text
Frigga-Cloud-Code0-QA-Assessment/
├── .gitattributes
├── .gitignore
├── README.md
├── 01_Environment_and_Setup_Report.pdf
├── 02_Test_Cases_and_Coverage_Matrix.xlsx
├── 03_Defect_Reports_and_Regression.xlsx
├── 04_Code0_Usage_Reflection.pdf
├── 05_Final_QA_Assessment_Report.pdf
└── 06_Evidence/
    ├── Evidence_Index.md
    ├── Manual_Capture_Batch.md
    ├── README.md
    ├── Requirements_Compliance.md
    ├── Session_Troubleshooting.md
    └── Screenshots/
        └── EVIDENCE_001_Code0_Error.png
```

## Assessment Status and Limitations

- **Test Execution:** All 32 test cases (`3/3` setup, `29/29` functional) passed with `0` failures (`100%` completion, `100%` pass rate).
- **Provider Constraints:** Claude remains unauthenticated (`BLK-002`), and Codex relies on the Windows `AppReadiness` service (`Manual` startup).
- **Unconfirmed Observations:** `OBS-001` (429 session renewal throttling) and `OBS-002` (provider switching/probe timeout) remain documented as unconfirmed observations.
- **Document Synchronization:** Supporting Excel workbooks and PDF reports still reflect the earlier `4/32` milestone and were left untouched in this `README.md`-only update.

## Submission Timeline

- **Initial Submission (Before 14 December 2026, 1:00 PM IST):** Submitted with `3/32` setup checks passed and `29` functional cases blocked by `BLK-001` and `BLK-002`.
- **Post-Deadline Recovery & `TC-008` Retest (14 December 2026, ~2:18 PM IST):** Executed Option 1A/1B troubleshooting, started `AppReadiness`, verified `TC-008` Pass (`REG-005`), and logged `OBS-002` and `BLK-003`.
- **Final Functional Execution Completion (14 December 2026, ~3:03 PM IST):** Completed all remaining functional test cases, bringing total verified execution to `32/32` passed (`0` failed, `100%` completion).

## Conclusion

This assessment demonstrates end-to-end Quality Assurance execution for Code0 (`frigga.code0@2.3.2`) across all 11 planned assessment areas, achieving **32/32 passed test cases**, **100% execution completion**, **100% pass rate**, and **0 failed cases**. Throughout the engagement, systematic Windows environment troubleshooting (`BLK-001` recovery via `AppReadiness` and elevated sandbox restoration), independent source-code verification against `SpecDiff`, transparent classification of unconfirmed observations (`OBS-001`, `OBS-002`) and external provider constraints (`BLK-002`), and structured regression tracking (`REG-001`–`REG-005`) were maintained without modifying the read-only testbed.

## Author

**Sudesh S Shetty**
Software Test Engineer Intern Candidate
Frigga Cloud — Code0 Quality Assurance Assessment

- GitHub: [shettysudesh888-bot](https://github.com/shettysudesh888-bot)
- QA Assessment: [Frigga Cloud Code0 QA Assessment](https://github.com/shettysudesh888-bot/Frigga-Cloud-Code0-QA-Assessment)
- Selected Testing Project: [SpecDiff](https://github.com/shettysudesh888-bot/SpecDiff)

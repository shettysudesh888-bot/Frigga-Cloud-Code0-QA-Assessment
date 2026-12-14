# Code0 Quality Assurance Assessment

**Frigga Cloud | Software Test Engineer Intern Assessment**

Prepared by **Sudesh S Shetty** — a structured, evidence-based Quality Assurance evaluation of the Code0 (CodeZero) Visual Studio Code extension using a real-world full-stack repository as a read-only testbed.

![Quality Assurance](https://img.shields.io/badge/Focus-Quality%20Assurance-1B365D)
![VS Code](https://img.shields.io/badge/IDE-VS%20Code%201.150.0-007ACC)
![Code0](https://img.shields.io/badge/Extension-Code0%20v2.3.2-2E6B9E)
![Windows 11](https://img.shields.io/badge/OS-Windows%2011-0078D6)
![Assessment Status](https://img.shields.io/badge/Assessment%20Status-Partial-D97706)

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

All functional tests target **Code0** as the system under test. The selected public repository, **SpecDiff**, serves strictly as a read-only testing environment to supply verifiable ground truth for AI-generated responses.

## Assessment at a Glance

Test design is complete across 32 structured test cases (3 setup checks and 29 functional AI-prompt cases). Test execution is currently partial: 4 cases have passed and 28 functional cases remain queued.

| Metric | Result |
| :--- | :---: |
| Total Test Cases | 32 |
| Setup Tests Passed | 3 |
| Functional Tests Passed | 1 |
| Total Passed | 4 |
| Failed | 0 |
| Remaining | 28 |
| Execution Completion | 12.5% |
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
4. **Functional Test Execution (In Progress):** Executed `TC-008` on Codex following environment recovery; 28 remaining prompt cases are queued for coordinated execution.
5. **Independent Source-Code Verification (Ongoing):** Verified `TC-008` directly against `SpecDiff` source code; ground truth for remaining cases is prepared.
6. **Defect Investigation and Classification (Ongoing):** Separated unconfirmed observations, environmental blockers, and external authentication limitations from confirmed defects.
7. **Evidence Collection (Partial):** Preserved initial blocker screenshot and troubleshooting logs; retest screenshots are pending placement.
8. **Retesting and Regression (Ongoing):** Logged `REG-001` through `REG-005` covering initial blockers, workaround failure, and `TC-008` recovery.
9. **Documentation and Reporting (Ongoing):** Maintained synchronized Excel workbooks, PDF reports, and this README.

## Functional Testing and Scenario Coverage

| Assessment Area | Planned | Completed | Remaining | Status |
| :--- | :---: | :---: | :---: | :--- |
| Setup (Install, Activation, Account, Indexing) | 3 | 3 | 0 | Pass (`SET-001`–`SET-003`) |
| Installation and Onboarding | 3 | 0 | 3 | Remaining (`TC-001`–`TC-003`) |
| Repository Understanding | 4 | 0 | 4 | Remaining (`TC-004`–`TC-007`) |
| File and Function Investigation | 5 | 1 | 4 | 1 Pass (`TC-008`); 4 Remaining (`TC-009`–`TC-012`) |
| Cross-File and Module Investigation | 4 | 0 | 4 | Remaining (`TC-013`–`TC-016`) |
| Dependency and Relationship Investigation | 3 | 0 | 3 | Remaining (`TC-017`–`TC-019`) |
| Repeated and Follow-Up Questions | 2 | 0 | 2 | Remaining (`TC-020`–`TC-021`) |
| Response Consistency | 2 | 0 | 2 | Remaining (`TC-022`–`TC-023`) |
| Accuracy Against Actual Source Code | 3 | 0 | 3 | Remaining (`TC-024`–`TC-026`) |
| Usability | 1 | 0 | 1 | Remaining (`TC-027`) |
| Error Handling and Recovery | 2 | 0 | 2 | Remaining (`TC-028`–`TC-029`) |
| **Total** | **32** | **4** | **28** | **4 Passed / 28 Remaining** |

## Key Findings

- CodeZero `2.3.2` installed and activated cleanly in VS Code `1.150.0` on Windows 11 and indexed `SpecDiff` (`193` files).
- Starting the Windows `AppReadiness` service and retaining `sandbox = "elevated"` resolved the Codex sandbox provisioning failure (`BLK-001`) in the current environment.
- `TC-008` executed cleanly via Codex and matched source-code ground truth.
- Zero confirmed Code0 product defects have been established to date; two observations (`OBS-001`, `OBS-002`) remain unconfirmed pending independent reproduction.

**Verified Functional Interaction (`TC-008`):**

- **Test Case:** `TC-008`
- **Objective:** Locate and verify the engine version constant.
- **Prompt:** `What is the value of ENGINE_VERSION in server/src/engine/constants.js?`
- **Actual Response:** `ENGINE_VERSION is "1.5.0" in constants.js.`
- **Source Verification:** `server/src/engine/constants.js`, line 2 (`export const ENGINE_VERSION = "1.5.0";`)
- **Result:** Pass

## Defect Investigation and Technical Findings

| ID | Classification | Status | Summary |
| :--- | :--- | :--- | :--- |
| `OBS-001` | Unconfirmed observation | Unconfirmed | Persistent session verification alert observed alongside a signed-in header in a restricted environment. |
| `OBS-002` | Potential Code0 defect (Unconfirmed) | Unconfirmed | Repeated automatic switching between Codex and Claude with `"no longer installed"` warnings despite local executables present; extension probe logic uses short timeouts. |
| `BLK-001` | Environmental blocker | Resolved in current environment | Codex elevated Windows sandbox initially failed because Windows `AppReadiness` service was stopped. |
| `BLK-002` | External provider limitation | Blocked (Auth) | Claude Code CLI is unauthenticated (`loggedIn: false`), returning a login prompt when selected. |
| `BLK-003` | Environmental blocker | Historical (Config restored) | Option 1A unelevated sandbox workaround failed deny-read enforcement and was reverted. |

Detailed error logs, probe analysis, and reproduction notes are documented in [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) and [06_Evidence/Session_Troubleshooting.md](06_Evidence/Session_Troubleshooting.md).

## Retesting and Regression

1. **Initial Blocker (`BLK-001` / `REG-001`):** `TC-008` failed on Codex because Windows sandbox app runtime provisioning was unavailable (`AppReadiness` service was `Stopped` under `Manual` startup).
2. **Unelevated Workaround (`BLK-003` / `REG-004`):** Testing `sandbox = "unelevated"` failed deny-read restriction enforcement and was rejected.
3. **Configuration Restoration & Service Intervention:** The original `sandbox = "elevated"` configuration was restored from backup, and `AppReadiness` was manually started via Administrator PowerShell (`StartupType` retained as `Manual`).
4. **Successful Retest (`REG-005`):** After restarting VS Code and Code0, `TC-008` passed on Codex (`ENGINE_VERSION is "1.5.0" in constants.js.`).

`BLK-001` is recorded as **recovered in the current environment** during the retest rather than permanently fixed; because `AppReadiness` uses `Manual` startup, Windows may stop it again when idle.

## Assessment Deliverables

| Deliverable | Description | File |
| :--- | :--- | :--- |
| Environment and Setup Report | Product installation and environment verification | [01_Environment_and_Setup_Report.pdf](01_Environment_and_Setup_Report.pdf) |
| Test Cases and Coverage Matrix | Structured test cases and execution coverage | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) |
| Defect Reports and Regression | Observations, blockers and retest records | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) |
| Code0 Usage Reflection | Genuine AI interactions and independent verification | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf) |
| Final QA Assessment Report | Consolidated assessment findings | [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) |
| Evidence Directory | Screenshots and supporting documentation | [06_Evidence/](06_Evidence/) |

## Mandatory Submission Requirements

| Requirement | Status | Notes |
| :--- | :--- | :--- |
| Environment and setup report | Completed | Verified environment details and recovery documented in `01_Environment_and_Setup_Report.pdf`. |
| Selected public GitHub repository link | Completed | `SpecDiff` (`fecb04b0b967be379a712613fed14c3c22814100`) used strictly read-only. |
| At least 25 meaningful test cases | Completed | 32 structured test cases (`SET-001`–`SET-003`, `TC-001`–`TC-029`) with ground truth. |
| Scenario coverage matrix | Partial | All 11 areas mapped; 4 cases passed, 28 remaining. |
| Individual bug reports for confirmed defects | Partial | 0 confirmed defects; 2 unconfirmed observations and 3 blockers logged. |
| Screenshots or recordings | Partial | Initial blocker screenshot preserved; retest screenshots pending placement. |
| Code0 usage reflection (3–5 examples) | Partial | 1 verified AI answer (`TC-008`) plus setup/blocker examples; additional AI examples queued. |

## Official Evaluation Criteria

| Evaluation Criterion | Weight | Deliverables & Evidence | Verified Progress |
| :--- | :---: | :--- | :--- |
| Code0 workflow coverage | 15% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) | Partial — 11 areas mapped; 4/32 passed (`SET-001`–`SET-003`, `TC-008`), 28 remaining |
| Bug identification and significance | 25% | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) | Partial — 0 confirmed defects; `OBS-001`, `OBS-002` (potential defect), `BLK-001`–`BLK-003` |
| Test case quality and coverage | 20% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) | Design Complete / Execution Partial — 32 audited cases with SpecDiff ground truth |
| Reproduction steps and evidence | 15% | [06_Evidence/Evidence_Index.md](06_Evidence/Evidence_Index.md) | Partial — Blocker screenshot and logs preserved; `TC-008` retest screenshot pending |
| Analytical skills | 15% | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf), [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) | In Progress — Independent source verification applied; 28 functional cases remain |
| Documentation quality | 10% | `README.md`, PDF reports, Excel workbooks | In Progress — Consistent structure and metrics; final update pending remaining tests |
| **Total** | **100%** | — | **Self-audit only; no official evaluation score invented** |

## Evidence and Supporting Documentation

- [Evidence Index](06_Evidence/Evidence_Index.md) — catalog of captured artifacts and test case mappings
- [Screenshots Directory](06_Evidence/Screenshots/) — contains the preserved initial blocker screenshot ([EVIDENCE_001_Code0_Error.png](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png))
- [Session Troubleshooting Log](06_Evidence/Session_Troubleshooting.md) — detailed environment, provider, and `extension.js` investigation notes
- [Manual Test Capture Checklist](06_Evidence/Manual_Capture_Batch.md) — capture guide for remaining manual functional tests

*Note:* Genuine screenshot evidence for the successful `TC-008` Codex retest and provider-switching observations has not yet been placed into `06_Evidence/Screenshots/`.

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

- **Completed:** Test design (32 cases), environment setup (`SET-001`–`SET-003`), Codex elevated sandbox recovery (`BLK-001`), and `TC-008` functional verification.
- **Remaining:** 28 functional test cases (`TC-001`–`TC-007`, `TC-009`–`TC-029`), independent reproduction of `OBS-001`/`OBS-002`, placement of retest screenshots in `06_Evidence/Screenshots/`, and completion of 3–5 successful AI usage examples.
- **Provider Constraints:** Claude remains unauthenticated (`BLK-002`), and Codex relies on the Windows `AppReadiness` service (`Manual` startup).

## Submission Timeline

- **Initial Submission (Before 14 December 2026, 1:00 PM IST):** Submitted with 3/32 setup checks passed and 29 functional cases blocked by `BLK-001` and `BLK-002`.
- **Post-Deadline Recovery & Testing (14 December 2026, after 2:00 PM IST):** Executed Option 1A/1B troubleshooting, started `AppReadiness`, verified `TC-008` Pass (`REG-005`), and logged `OBS-002` and `BLK-003`.

## Conclusion

This assessment establishes a structured 32-case QA suite, independent source-code verification against `SpecDiff`, transparent defect classification, and verified regression recovery for Code0's Codex provider (`4 / 32` cases passed, `12.5%` execution completion). The assessment remains partial until the remaining 28 functional test cases and supporting retest evidence are completed.

## Author

**Sudesh S Shetty**
Software Test Engineer Intern Candidate
Frigga Cloud — Code0 Quality Assurance Assessment

- GitHub: [shettysudesh888-bot](https://github.com/shettysudesh888-bot)
- QA Assessment: [Frigga Cloud Code0 QA Assessment](https://github.com/shettysudesh888-bot/Frigga-Cloud-Code0-QA-Assessment)
- Selected Testing Project: [SpecDiff](https://github.com/shettysudesh888-bot/SpecDiff)

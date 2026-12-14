# Code0 Quality Assurance Assessment — Frigga Cloud

## Candidate Information

- **Candidate:** Sudesh S Shetty
- **Assessment:** Software Test Engineer Intern Assessment
- **Company:** Frigga Cloud
- **Status:** Partial (Setup & Test Design Complete; AI Prompt Execution Blocked)

## Assessment Overview

This repository contains the Quality Assurance assessment for **Code0 (CodeZero)**, Frigga Cloud's AI-powered VS Code extension. The assessment evaluates installation, onboarding, repository indexing, functional AI capabilities, error handling, and reliability using a real-world public GitHub repository as the testing environment.

## Product Under Testing

- **Extension:** CodeZero (`frigga.code0`)
- **Installed Version:** `2.3.2`
- **Official Marketplace Link:** https://marketplace.visualstudio.com/items?itemName=frigga.code0

## Selected Testing Repository

- **Repository:** https://github.com/shettysudesh888-bot/SpecDiff
- **Branch & Commit:** `main` (`fecb04b0b967be379a712613fed14c3c22814100`)

SpecDiff is a full-stack JavaScript application (React/Vite client and Node.js/Express server with an OpenAPI diff engine) containing 193 indexed files. Its modular structure makes it suitable for testing repository understanding, file/function investigation, cross-file API tracing, and dependency analysis. SpecDiff is used strictly as a read-only testing environment.

## Testing Scope

- **Planned Coverage:** Installation and onboarding, repository understanding, file and function investigation, cross-file and module relationships, dependency investigation, repeated/follow-up questions, response consistency, source-code accuracy, usability, and error handling.
- **Actual Execution:** Environment setup, extension activation, repository detection, and team-graph indexing (193 files) were executed and passed. All 29 AI-prompt test cases were blocked by external provider and environment issues (TC-008 was attempted on both Codex and Claude; 28 remaining cases were not executed).

## Testing Environment

| Component | Verified Value |
| :--- | :--- |
| **Operating System** | Windows 11 (`Microsoft Windows NT 10.0.26300.0`) |
| **Visual Studio Code** | `1.150.0` (`c1c08d4bc39acf595a956a93846b9cd257d466af`, `x64`) |
| **Code0 Extension** | `frigga.code0@2.3.2` |
| **Git** | `2.54.0.windows.1` |
| **Claude Code CLI** | `2.1.345` (`loggedIn: false`, `authMethod: none`) |
| **Testing Workspace** | `C:\SpecDiff` (read-only) |

## Testing Methodology

1. **Product Exploration:** Installed and activated CodeZero in VS Code, inspected the Files/Chat/Graph panes, and indexed `SpecDiff`.
2. **Test Case Design:** Authored 32 structured test cases (29 AI-prompt cases `TC-001`–`TC-029` + 3 setup checks `SET-001`–`SET-003`) with ground-truth source references.
3. **Functional Testing:** Attempted `TC-008` (engine version query) across both Codex and Claude providers.
4. **Independent Source-Code Verification:** Verified ground truth directly in `C:\SpecDiff` (e.g., `ENGINE_VERSION = "1.5.0"` in `server/src/engine/constants.js` line 2).
5. **Defect Investigation:** Classified observed issues into confirmed defects, unconfirmed observations, environmental blockers, and external provider limitations.
6. **Evidence Collection:** Captured genuine VS Code screenshot evidence and troubleshooting logs.
7. **Retesting and Regression:** Re-verified environment versions, `TC-008` blockers, and `SpecDiff` read-only integrity.

## Test Execution Summary

| Metric | Count / Value | Notes |
| :--- | :---: | :--- |
| **Total Test Cases** | 32 | 29 original prompt cases + 3 setup checks |
| **Passed** | 3 | `SET-001`, `SET-002`, `SET-003` |
| **Failed** | 0 | No confirmed failures |
| **Blocked (Total)** | 29 | 1 attempted (`TC-008`), 28 unexecuted due to blocker |
| **Execution Percentage** | 9.4% | 3 executed / 32 total |
| **Pass Rate (of Executed)** | 100.0% | 3 passed / 3 executed (setup checks only) |
| **Confirmed Product Defects** | 0 | 3 blockers/observations documented |

## Scenario Coverage

| Assessment Area | Planned Cases | Executed | Blocked | Status |
| :--- | :---: | :---: | :---: | :--- |
| Setup: Install, Activation, Account, Indexing | 3 | 3 | 0 | Pass (`SET-001`–`SET-003`) |
| Installation and Onboarding (AI) | 3 | 0 | 3 | Blocked |
| Repository Understanding | 4 | 0 | 4 | Blocked |
| File and Function Investigation | 5 | 0 | 5 | Blocked (TC-008 attempted) |
| Cross-File and Module Investigation | 4 | 0 | 4 | Blocked |
| Dependency and Relationship Investigation | 3 | 0 | 3 | Blocked |
| Repeated and Follow-Up Questions | 2 | 0 | 2 | Blocked |
| Response Consistency | 2 | 0 | 2 | Blocked |
| Accuracy Against Actual Source Code | 3 | 0 | 3 | Blocked |
| Usability | 1 | 0 | 1 | Blocked |
| Error Handling and Recovery | 2 | 0 | 2 | Blocked |

## Key Findings

- CodeZero `2.3.2` activates cleanly in VS Code `1.150.0` on Windows 11 and indexes `SpecDiff` (193 files).
- No confirmed Code0 product defects were established.
- Functional AI testing could not be completed because neither Codex nor Claude could execute a prompt in this environment.

## Technical Blockers

1. **Codex Provider (`BLK-001`):** Thread creation failed with `failed to prepare Windows sandbox: app runtime provisioning service is unavailable; refusing helper fallback`.
2. **Claude Provider (`BLK-002`):** Returned `Not logged in · Please run /login`. `claude auth status` confirmed `loggedIn: false` and no credentials were available.
3. **Session Alert (`OBS-001`):** A persistent `Could not check your session — fetch failed` toast appeared alongside a signed-in header in the restricted environment.

## Defect Investigation

| ID | Category | Summary | Status |
| :--- | :--- | :--- | :--- |
| `OBS-001` | Unconfirmed observation | Persistent session fetch-failed toast alongside signed-in header | Unconfirmed |
| `BLK-001` | Environmental blocker | Codex Windows sandbox provisioning service unavailable | Blocked (Environment) |
| `BLK-002` | External provider limitation | Claude Code CLI not authenticated (`loggedIn: false`) | Blocked (Auth) |

## Evidence

- [Evidence Index](06_Evidence/Evidence_Index.md)
- [Session Troubleshooting Log](06_Evidence/Session_Troubleshooting.md)
- [Manual Capture Checklist](06_Evidence/Manual_Capture_Batch.md)
- [EVIDENCE_001_Code0_Error.png](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png)

![CodeZero Provider and Session Error](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png)

## Assessment Deliverables

| Deliverable | Description | File Link |
| :--- | :--- | :--- |
| **Environment & Setup Report** | Verified OS, VS Code, Code0, Git, and SpecDiff setup | [01_Environment_and_Setup_Report.pdf](01_Environment_and_Setup_Report.pdf) |
| **Test Cases & Coverage Matrix** | 32 test cases, live summary formulas, coverage & compliance | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) |
| **Defect Reports & Regression** | Blocker/observation log, classification, and regression log | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) |
| **Code0 Usage Reflection** | Observed interactions, TC-008 attempts, and source verification | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf) |
| **Final QA Assessment Report** | Consolidated execution summary, findings, and compliance | [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) |
| **Evidence Directory** | Genuine screenshot, troubleshooting logs, and evidence index | [06_Evidence/Evidence_Index.md](06_Evidence/Evidence_Index.md) |

## Repository Structure

```text
Frigga-Cloud-Code0-QA-Assessment/
├── README.md
├── .gitignore
├── .gitattributes
├── 01_Environment_and_Setup_Report.pdf
├── 02_Test_Cases_and_Coverage_Matrix.xlsx
├── 03_Defect_Reports_and_Regression.xlsx
├── 04_Code0_Usage_Reflection.pdf
├── 05_Final_QA_Assessment_Report.pdf
└── 06_Evidence/
    ├── Evidence_Index.md
    ├── Manual_Capture_Batch.md
    ├── README.md
    ├── Session_Troubleshooting.md
    ├── Recordings/
    └── Screenshots/
        └── EVIDENCE_001_Code0_Error.png
```

## How to Review the Assessment

1. Read this `README.md` for the executive summary and verified metrics.
2. Open [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) and [01_Environment_and_Setup_Report.pdf](01_Environment_and_Setup_Report.pdf).
3. Inspect [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) (including `Status Summary`, `Coverage Matrix`, and `Requirements Compliance`).
4. Review [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) and [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf).
5. Verify genuine evidence in [06_Evidence/Evidence_Index.md](06_Evidence/Evidence_Index.md).

## Code0 Usage Reflection

Three genuine interactions were documented in [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf): workspace detection & indexing (`193` files), `TC-008` attempted on Codex (`BLK-001`), and `TC-008` attempted on Claude (`BLK-002`). Independent inspection of `C:\SpecDiff\server\src\engine\constants.js` (line 2) confirmed `ENGINE_VERSION = "1.5.0"`.

## Retesting and Regression

Retesting on 14 December 2026 confirmed that `SET-001`–`SET-003` remain passing, while `TC-008` remains blocked on both Codex (`BLK-001`) and Claude (`BLK-002`). See [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) (`Regression Log`).

## Assessment Requirements Compliance

| Requirement | Status | Notes |
| :--- | :--- | :--- |
| **Req 1: Product Setup & Exploration** | Completed | Environment verified; 193 files indexed |
| **Req 2: Functional Testing** | Blocked | 29 AI-prompt cases blocked by `BLK-001` & `BLK-002` |
| **Req 3: Test Case Preparation (>= 25)** | Completed | 32 structured test cases with ground truth |
| **Req 4: Bug Identification & Reporting** | Partial | 0 confirmed defects; 3 blockers/observations logged |
| **Req 5: Retesting & Regression** | Partial | Environment & `TC-008` retested; no fix to verify |
| **Req 6: AI Product Exploration (3–5 examples)** | Partial | Setup & error examples documented; AI answers blocked |

## Official Evaluation Criteria & Compliance

| Evaluation Criterion | Weight | Deliverables & Evidence | Completion Status |
| :--- | :---: | :--- | :--- |
| **Code0 workflow coverage** | 15% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) (`Coverage Matrix`) | Partial (Setup Complete; AI Blocked) |
| **Bug identification and significance** | 25% | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) (`OBS-001`, `BLK-001`, `BLK-002`) | Partial (0 Confirmed Defects) |
| **Test case quality and coverage** | 20% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) (32 audited cases) | Completed (Design) / Partial (Execution) |
| **Reproduction steps and evidence** | 15% | [06_Evidence/Evidence_Index.md](06_Evidence/Evidence_Index.md), [EVIDENCE_001_Code0_Error.png](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png) | Partial (Blocker Evidence Captured) |
| **Analytical skills** | 15% | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf), [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) | Completed (Analysis & Source Verification) |
| **Documentation quality** | 10% | `README.md`, PDF reports, Excel workbooks | Completed |

## Conclusion

The assessment delivers a complete, verified test suite (32 test cases), environment setup, independent source-code ground truth, and honest blocker documentation. Functional AI testing remains outstanding until an authenticated, sandbox-capable AI provider is available.

## Author

- **Sudesh S Shetty**
- **GitHub:** https://github.com/shettysudesh888-bot

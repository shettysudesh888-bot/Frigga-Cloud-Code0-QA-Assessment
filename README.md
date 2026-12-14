# Code0 Quality Assurance Assessment — Frigga Cloud

## Candidate Information

- **Candidate:** Sudesh S Shetty
- **Assessment:** Software Test Engineer Intern Assessment
- **Company:** Frigga Cloud
- **Status:** Partial — Environment Recovered; `4 / 32` Cases Passed (`SET-001`–`SET-003`, `TC-008`), `0` Failed, `28` Remaining
- **Timeline Transparency:** Initial assessment was submitted before the `14 December 2026, 1:00 PM IST` deadline while AI functional testing was blocked (`3 / 32` setup checks passed). Environment recovery and `TC-008` functional execution occurred on `14 December 2026` after `2:00 PM IST`.

## Assessment Overview

This repository contains the Quality Assurance assessment for **Code0 (CodeZero)**, Frigga Cloud's AI-powered VS Code extension. The assessment evaluates installation, onboarding, repository indexing, functional AI capabilities, error handling, and reliability using a real-world public GitHub repository (`SpecDiff`) as a strictly read-only testing environment.

## Product Under Testing

- **Extension:** CodeZero (`frigga.code0`)
- **Installed Version:** `2.3.2`
- **Official Marketplace Link:** https://marketplace.visualstudio.com/items?itemName=frigga.code0

## Selected Testing Repository

- **Repository:** https://github.com/shettysudesh888-bot/SpecDiff
- **Branch & Commit:** `main` (`fecb04b0b967be379a712613fed14c3c22814100`)

SpecDiff is a full-stack JavaScript application (React/Vite client and Node.js/Express server with an OpenAPI diff engine) containing 193 indexed files. Its modular structure supports testing repository understanding, file/function investigation, cross-file API tracing, and dependency analysis. SpecDiff is used strictly as a read-only testing environment.

## Testing Scope

- **Planned Coverage:** Installation and onboarding, repository understanding, file and function investigation, cross-file and module relationships, dependency investigation, repeated/follow-up questions, response consistency, source-code accuracy, usability, and error handling.
- **Actual Execution:** Setup checks (`SET-001`–`SET-003`) and `TC-008` (Codex provider, post-recovery) were executed and passed (`4 / 32`). The remaining `28` AI-prompt test cases (`TC-001`–`TC-007`, `TC-009`–`TC-029`) are queued for coordinated manual execution.

## Testing Environment

| Component | Verified Value |
| :--- | :--- |
| **Operating System** | Windows 11 (`Microsoft Windows NT 10.0.26300.0`) |
| **Visual Studio Code** | `1.150.0` (`c1c08d4bc39acf595a956a93846b9cd257d466af`, `x64`) |
| **Code0 Extension** | `frigga.code0@2.3.2` |
| **Git** | `2.54.0.windows.1` |
| **Codex Provider** | Active (`sandbox = "elevated"`; `AppReadiness` started manually as Administrator) |
| **Claude Code CLI** | `2.1.345` (`loggedIn: false`, `authMethod: none`) |
| **Testing Workspace** | `C:\SpecDiff` (read-only, clean git state) |

## Testing Methodology

1. **Product Exploration:** Installed and activated CodeZero in VS Code, inspected the Files/Chat/Graph panes, and indexed `SpecDiff` (`193` files).
2. **Test Case Design:** Authored `32` structured test cases (`29` AI-prompt cases `TC-001`–`TC-029` + `3` setup checks `SET-001`–`SET-003`) with ground-truth source references.
3. **Environment Recovery & Functional Execution:** Diagnosed and resolved the Windows Codex sandbox provisioning blocker (`BLK-001`) by restoring `sandbox = "elevated"` and starting the Windows `AppReadiness` service (`Manual` startup retained), then executed `TC-008` on Codex.
4. **Independent Source-Code Verification:** Verified `TC-008` (`ENGINE_VERSION = "1.5.0"`) directly against `C:\SpecDiff\server\src\engine\constants.js` line 2.
5. **Defect Investigation:** Classified observed issues into confirmed defects, potential defects/observations, environmental blockers, and external provider limitations.
6. **Evidence & Regression:** Captured genuine VS Code screenshot evidence, troubleshooting logs, and regression records (`REG-001`–`REG-005`).

## Test Execution Summary

| Metric | Count / Value | Notes |
| :--- | :---: | :--- |
| **Total Test Cases** | 32 | 29 original prompt cases + 3 setup checks |
| **Passed** | 4 | `SET-001`, `SET-002`, `SET-003`, `TC-008` |
| **Failed** | 0 | No confirmed failures |
| **Remaining / Not Executed** | 28 | `TC-001`–`TC-007`, `TC-009`–`TC-029` |
| **Execution Percentage** | 12.5% | 4 executed / 32 total |
| **Pass Rate (of Executed)** | 100.0% | 4 passed / 4 executed |
| **Confirmed Product Defects** | 0 | 2 unconfirmed observations, 1 resolved blocker, 2 historical/auth blockers |

## Scenario Coverage

| Assessment Area | Planned Cases | Executed | Remaining | Status |
| :--- | :---: | :---: | :---: | :--- |
| Setup: Install, Activation, Account, Indexing | 3 | 3 | 0 | Pass (`SET-001`–`SET-003`) |
| Installation and Onboarding (AI) | 3 | 0 | 3 | Remaining (`TC-001`–`TC-003`) |
| Repository Understanding | 4 | 0 | 4 | Remaining (`TC-004`–`TC-007`) |
| File and Function Investigation | 5 | 1 | 4 | 1 Pass (`TC-008`); 4 Remaining (`TC-009`–`TC-012`) |
| Cross-File and Module Investigation | 4 | 0 | 4 | Remaining (`TC-013`–`TC-016`) |
| Dependency and Relationship Investigation | 3 | 0 | 3 | Remaining (`TC-017`–`TC-019`) |
| Repeated and Follow-Up Questions | 2 | 0 | 2 | Remaining (`TC-020`–`TC-021`) |
| Response Consistency | 2 | 0 | 2 | Remaining (`TC-022`–`TC-023`) |
| Accuracy Against Actual Source Code | 3 | 0 | 3 | Remaining (`TC-024`–`TC-026`) |
| Usability | 1 | 0 | 1 | Remaining (`TC-027`) |
| Error Handling and Recovery | 2 | 0 | 2 | Remaining (`TC-028`–`TC-029`) |

## Key Findings

- CodeZero `2.3.2` activates cleanly in VS Code `1.150.0` on Windows 11 and indexes `SpecDiff` (`193` files).
- After starting the Windows `AppReadiness` service (`Manual` startup) and retaining `sandbox = "elevated"`, `TC-008` succeeded via Codex (`ENGINE_VERSION is "1.5.0" in constants.js.`, 10s, 2 tools) and matched source ground truth.
- No confirmed Code0 product defects have been established yet; `OBS-002` (repeated provider switching with `"no longer installed"` warnings) is logged as an unconfirmed potential defect pending independent reproduction.

## Technical Blockers & Troubleshooting History

1. **Codex Provider — Elevated (`BLK-001`, Resolved in Current Environment):** Initially failed with `failed to prepare Windows sandbox: app runtime provisioning service is unavailable; refusing helper fallback`. Resolved on `2026-12-14` by restoring `sandbox = "elevated"` and starting the Windows `AppReadiness` service as Administrator (`REG-005` Pass). This does not claim a permanent software fix in Code0/Codex.
2. **Codex Provider — Unelevated (`BLK-003`, Historical):** Option 1A retest with `sandbox = "unelevated"` failed with `windows unelevated restricted-token sandbox cannot enforce deny-read restrictions directly; refusing to run unsandboxed`. Original `sandbox = "elevated"` configuration was restored.
3. **Claude Provider (`BLK-002`, External Auth Limitation):** Returned `Not logged in · Please run /login`. `claude auth status` confirmed `loggedIn: false`. Retained as an external provider limitation.
4. **Session Alert (`OBS-001`, Unconfirmed):** A persistent `Could not check your session — fetch failed` toast appeared alongside a signed-in header in the restricted environment.
5. **Provider Switching (`OBS-002`, Potential Defect — Unconfirmed):** Repeated automatic switching between Codex and Claude with `"no longer installed"` warnings despite local executables being present. Inspection of `frigga.code0-2.3.2` `extension.js` (`q4t`/`sa`) shows short executable probe timeouts (`2000ms`/`8000ms`) that omit providers on timeout/failure.

## Defect Investigation

| ID | Category | Summary | Status |
| :--- | :--- | :--- | :--- |
| `OBS-001` | Unconfirmed observation | Persistent session fetch-failed toast alongside signed-in header | Unconfirmed |
| `OBS-002` | Potential Code0 defect (Unconfirmed) | Repeated Codex/Claude switching with false `"no longer installed"` warnings (`extension.js` `q4t`/`sa` probe timeout) | Unconfirmed (Potential Defect) |
| `BLK-001` | Environmental blocker | Codex Windows sandbox provisioning service (`AppReadiness`) stopped/unavailable | Resolved in Current Environment |
| `BLK-002` | External provider limitation | Claude Code CLI not authenticated (`loggedIn: false`) | Blocked (Auth) |
| `BLK-003` | Environmental blocker | Option 1A unelevated sandbox refuses to run without deny-read enforcement | Historical (Config Restored) |

## Evidence

- [Evidence Index](06_Evidence/Evidence_Index.md)
- [Session Troubleshooting Log](06_Evidence/Session_Troubleshooting.md)
- [Manual Capture Checklist](06_Evidence/Manual_Capture_Batch.md)
- [EVIDENCE_001_Code0_Error.png](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png)

![CodeZero Provider and Session Error](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png)

## Assessment Deliverables

| Deliverable | Description | File Link |
| :--- | :--- | :--- |
| **Environment & Setup Report** | Verified OS, VS Code, Code0, Git, SpecDiff setup, and recovery | [01_Environment_and_Setup_Report.pdf](01_Environment_and_Setup_Report.pdf) |
| **Test Cases & Coverage Matrix** | 32 test cases, live summary formulas, coverage & compliance | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) |
| **Defect Reports & Regression** | Blocker/observation log, classification, and regression log (`REG-001`–`REG-005`) | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) |
| **Code0 Usage Reflection** | Observed interactions, `TC-008` Codex execution, and source verification | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf) |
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

## Code0 Usage Reflection

Genuine interactions documented in [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf) include workspace detection & indexing (`193` files), historical provider blockers (`BLK-001`, `BLK-002`, `BLK-003`), and the successful post-recovery `TC-008` Codex execution returning `ENGINE_VERSION is "1.5.0" in constants.js.` (`10s`, `2` tools), independently verified against `C:\SpecDiff\server\src\engine\constants.js` (line 2).

## Retesting and Regression

Retesting on `14 December 2026` confirmed that `SET-001`–`SET-003` remain passing (`REG-003`), Option 1A unelevated sandbox failed (`REG-004`), and Option 1B (`sandbox = "elevated"` + `AppReadiness` `Running`) resolved `BLK-001` in the current environment with `TC-008` passing (`REG-005`). See [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) (`Regression Log`).

## Assessment Requirements Compliance

| Requirement | Status | Notes |
| :--- | :--- | :--- |
| **Req 1: Product Setup & Exploration** | Completed | Environment verified; `193` files indexed; Codex operational |
| **Req 2: Functional Testing** | Partial | `TC-008` passed (`1 / 29` prompt cases); `28` remaining queued |
| **Req 3: Test Case Preparation (>= 25)** | Completed | `32` structured test cases with ground truth |
| **Req 4: Bug Identification & Reporting** | Partial | `0` confirmed defects; `OBS-001`, `OBS-002`, `BLK-001` (Resolved), `BLK-002`, `BLK-003` |
| **Req 5: Retesting & Regression** | Partial | `REG-001`–`REG-005` logged; `TC-008` passed on retest |
| **Req 6: AI Product Exploration (3–5 examples)** | Partial | `1` successful AI answer (`TC-008`) + setup/blocker examples; `2–4` more queued |

## Official Evaluation Criteria & Compliance

| Evaluation Criterion | Weight | Deliverables & Evidence | Completion Status |
| :--- | :---: | :--- | :--- |
| **Code0 workflow coverage** | 15% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) (`Coverage Matrix`) | Partial (`4 / 32` Passed; `28` Remaining) |
| **Bug identification and significance** | 25% | [03_Defect_Reports_and_Regression.xlsx](03_Defect_Reports_and_Regression.xlsx) | Partial (`0` Confirmed; `2` Observations; `BLK-001` Resolved) |
| **Test case quality and coverage** | 20% | [02_Test_Cases_and_Coverage_Matrix.xlsx](02_Test_Cases_and_Coverage_Matrix.xlsx) (`32` audited cases) | Completed (Design) / Partial (`4 / 32` Executed) |
| **Reproduction steps and evidence** | 15% | [06_Evidence/Evidence_Index.md](06_Evidence/Evidence_Index.md), [EVIDENCE_001_Code0_Error.png](06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png) | Partial (Blocker Evidence + `TC-008` Verified; Retest Screenshot Pending) |
| **Analytical skills** | 15% | [04_Code0_Usage_Reflection.pdf](04_Code0_Usage_Reflection.pdf), [05_Final_QA_Assessment_Report.pdf](05_Final_QA_Assessment_Report.pdf) | Completed (Analysis & Source Verification) |
| **Documentation quality** | 10% | `README.md`, PDF reports, Excel workbooks | Completed |

## Conclusion

The assessment delivers a complete, verified test suite (`32` test cases), environment setup and recovery (`BLK-001` resolved in the current environment), independent source-code ground truth, and honest defect/blocker classification. `4 / 32` cases (`12.5%`) have passed (`SET-001`–`SET-003`, `TC-008`), and the remaining `28` AI functional test cases are queued for coordinated execution.

## Author

- **Sudesh S Shetty**
- **GitHub:** https://github.com/shettysudesh888-bot

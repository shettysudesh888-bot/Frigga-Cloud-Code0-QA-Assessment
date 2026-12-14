# Code0 QA Assessment - Partial Submission

**Candidate:** Sudesh S Shetty  
**Product under test:** Code0 (CodeZero VS Code extension)  
**Testing repository:** [SpecDiff](https://github.com/shettysudesh888-bot/SpecDiff)

## Objective and methodology

Assess installation, authentication, indexing, repository understanding, accuracy, reliability and usability using VS Code and the public SpecDiff checkout. Observations were checked against the application UI, extension and Git output, and independently inspected source. SpecDiff is the testing environment.

## Results

| Total cases | Passed | Failed | Blocked or unexecuted |
| ---: | ---: | ---: | ---: |
| 32 | 3 | 0 | 29 |

The three passes cover installation and activation, the signed-in account display, and repository detection and indexing. The original 29 prompt cases remain blocked or unexecuted. TC-008 was attempted but no source-analysis answer was obtained. No product defects were confirmed. Setup passes do not establish functional accuracy or reliability.

## Blockers and limitations

Codex reported that Windows sandbox provisioning was unavailable. Claude returned a sign-in request and credentials were unavailable. The functional cases depended on a working provider. The genuine screenshot shows the Codex and earlier session errors; successful account display and the 193 indexed indication were observed in the UI but not captured as screenshots. Some inherited expectations require rechecking against the current source. No fix verification or regression was completed. This is a partial assessment.

## Contents

```text
01_Environment_and_Setup_Report.pdf
02_Test_Cases_and_Coverage_Matrix.xlsx
03_Defect_Reports_and_Regression.xlsx
04_Code0_Usage_Reflection.pdf
05_Final_QA_Assessment_Report.pdf
06_Evidence/
  Screenshots/EVIDENCE_001_Code0_Error.png
  Manual_Capture_Batch.md
  Session_Troubleshooting.md
  README.md
```

The evidence notes distinguish observed behavior and unconfirmed issues from confirmed defects.

# Code0 QA Assessment - Partial Submission

**Candidate:** Sudesh S Shetty  
**Product under test:** [Code0 (CodeZero VS Code extension)](https://marketplace.visualstudio.com/items?itemName=frigga.code0)  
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

## Testing environment

| Item | Observed value |
| --- | --- |
| VS Code / CodeZero | 1.150.0 / 2.3.2 |
| Git | 2.54.0.windows.1 |
| Workspace | `C:\SpecDiff`, `main`, `fecb04b0b967be379a712613fed14c3c22814100` |
| Index | 193 indexed in CodeZero UI |

## Scenario coverage and evidence

Setup was completed; repository understanding, file investigation, cross-file reasoning, consistency and recovery remain blocked. See the [requirements and coverage matrix](06_Evidence/Requirements_Compliance.md) and [evidence index](06_Evidence/Evidence_Index.md).

## Deliverables and review order

1. [Final assessment report](05_Final_QA_Assessment_Report.pdf): findings and limitations.
2. [Test cases and coverage](02_Test_Cases_and_Coverage_Matrix.xlsx): 32 cases, execution state and corrected source references.
3. [Defects and regression](03_Defect_Reports_and_Regression.xlsx): no confirmed product defects.
4. [Environment and setup](01_Environment_and_Setup_Report.pdf).
5. [Usage reflection](04_Code0_Usage_Reflection.pdf): four observed interactions, not four successful AI answers.
6. [Troubleshooting](06_Evidence/Session_Troubleshooting.md) and [manual prompts](06_Evidence/Manual_Capture_Batch.md).

## Retesting and conclusion

The engine-version question was attempted with both Codex and Claude. Neither returned a substantive answer. These attempts are troubleshooting, not verification of a confirmed fix. Complete the remaining tests using an authenticated, working provider and compare its actual answers to the cited source before drawing accuracy conclusions.

**Author:** Sudesh S Shetty · [GitHub](https://github.com/shettysudesh888-bot)

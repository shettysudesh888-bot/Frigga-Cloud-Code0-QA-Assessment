# CodeZero session investigation

Date: 14 December 2026 (IST). Workspace: `C:\SpecDiff`, CodeZero 2.3.2, VS Code 1.150.0.

## Observations

1. The chat header displayed a signed-in account and showed a prior conversation. This alone does not establish that the extension host has a valid current session.
2. The Files pane showed `specdiff open here · not indexed by CodeZero`. A persistent alert showed `Could not check your session` / `fetch failed`.
3. Running `Code Zero: Add a Repository to Your Team's Graph` produced `Sign in to Code Zero to share repositories with your team's graph.` No repository was added. A second command-palette attempt also produced the same prompt; the exact selected command was not verified. This does not prove a product defect.
4. The provider selector showed Codex, Claude, Copilot and Cursor as not found, while `Get-Command` located `codex.cmd` and `claude.exe` on this machine. Provider availability to the extension's process was not established.
5. Restricted-shell HTTPS attempts to `auth.frigga.cloud`, `api.code0.frigga.cloud`, and `github.com` all failed DNS resolution. An unrestricted HTTPS HEAD request reached `auth.frigga.cloud` (HTTP 404 on `/`) and `github.com` (HTTP 200). This supports a restricted-process network explanation; the authentication host's 404 is not evidence of an outage and does not test the actual session endpoint.

## Assessment

The inconsistent sign-in display and indexing prompt are a potential usability or session-state issue, but the restricted environment is a plausible cause and no independent reproduction in a normal VS Code process has been completed. Do not report a confirmed product defect or infer a fix. No new CodeZero chat response or screenshot was captured. Retry in a normally launched VS Code instance, check account state, add the public SpecDiff checkout to the team graph, select a working provider, and then execute the prepared cases.


## Latest follow-up

Latest follow-up, 14 December 2026: CodeZero displayed a signed-in account and, after the SpecDiff index was shared with the team graph, the Files view reported 193 indexed. An old session fetch-failed alert remained visible; its persistence is not evidence of a new failure. TC-008 was attempted with the prepared engine-version prompt, but CodeZero returned a Codex thread creation error saying Windows sandbox provisioning service was unavailable. It did not answer the question. Local source server/src/engine/constants.js line 2 independently gives 1.5.0. TC-008 remains blocked; the other 28 prompt cases are unexecuted. There are no confirmed product defects. Screenshot: 06_Evidence/Screenshots/EVIDENCE_001_Code0_Error.png. The screenshot shows the error, not the 193 count, which was observed in the accessibility state.

## Claude provider retry

CodeZero's provider picker lists Claude, Codex, Copilot, Cursor and OpenRouter. Claude was selected and the original TC-008 question was submitted again; CodeZero returned `Not logged in · Please run /login`. It also repeatedly switched between Claude and Codex with messages that the respective executable was no longer installed. The local executable `C:\Users\shett\.local\bin\claude.exe --version` reported `2.1.345 (Claude Code)`; `claude auth status` in the restricted process reported `loggedIn: false`. Authentication in the user's normal process was not established. No source-analysis answer was obtained; TC-008 remains blocked. The mismatch and repeated switching are unconfirmed observations, not established product defects.

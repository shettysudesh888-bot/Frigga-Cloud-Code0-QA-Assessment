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

## Option 1A Retest and Option 1B Investigation (14 December 2026)

1. **Option 1A Manual Retest (`TC-008`, Codex):** Executed manually in VS Code with `sandbox = "unelevated"`. Failed with:
   `Codex: error creating thread: failed to load AGENTS.md instructions for environment 'local': failed to prepare fs sandbox: failed to prepare Windows sandbox: windows unelevated restricted-token sandbox cannot enforce deny-read restrictions directly; refusing to run unsandboxed.`
   (Screenshot evidence pending placement in `06_Evidence/Screenshots/`.)
2. **Option 1B Configuration Restore:** Restored `C:\Users\shett\.codex\config.toml` from `config.toml.backup_20261214`; verified `sandbox = "elevated"` at line 66.
3. **Windows `AppReadiness` Service Check:** Inspected `Win32_Service` for `AppReadiness` (`DisplayName: App Readiness`, `State: Stopped`, `StartMode: Manual`, `StartName: LocalSystem`, `PathName: C:\WINDOWS\System32\svchost.exe -k AppReadiness -p`). Starting this built-in Windows service is appropriate and safe, and requires Administrator privileges.
4. **Provider Switching Investigation (`OBS-002`, Potential Defect):** Inspected `frigga.code0-2.3.2` `extension.js` (line 908, functions `q4t` and `sa`). `sa()` probes provider executables with short timeouts (`2000ms` / `8000ms`); if a probe fails or times out, `sa()` omits the provider and `q4t()` emits `CodeZero: <Provider> is no longer installed on this machine, so this chat is still using <OtherProvider>.` even when `codex.cmd` and `claude.exe` are installed. Logged as an unconfirmed potential Code0 defect pending independent reproduction.
5. **Option 1B Recovery & `TC-008` Pass (14 December 2026, ~14:18 IST):** Windows `AppReadiness` service was started manually via Administrator PowerShell (`Status: Running`, `StartType: Manual` retained). VS Code was restarted on `C:\SpecDiff`, Code0 was opened with Codex selected (`sandbox = "elevated"`), and `TC-008` (`What is the value of ENGINE_VERSION in server/src/engine/constants.js?`) succeeded: `ENGINE_VERSION is "1.5.0" in constants.js.` (10 seconds, 2 tools). Independently verified against `C:\SpecDiff\server\src\engine\constants.js` line 2. `BLK-001` is marked Resolved in Current Environment (`REG-005` Pass); 28 functional cases remain queued.
6. **CodeZero Log Investigation (`OBS-001` & GUI Automation Check, 14 December 2026, ~14:44 IST):**
   - Inspected `C:\Users\shett\AppData\Roaming\Code\logs\20261214T140308\...\2-CodeZero.log`.
   - `OBS-001` evidence: Background session renewal against `https://auth.frigga.cloud/api/v1/identity` logged `429: ThrottlerException: Too Many Requests` with exponential backoff (`1s`, `4s`, `10s`). At `08:55:00.060 UTC`, renewal succeeded on try 4 (`auth: session renewed (on try 4)`). At `09:09:54 UTC` and `09:14:56 UTC`, after retries hit 429, CodeZero kept the existing session and logged `Could not renew your CodeZero session: the sign-in server did not answer. CodeZero will try again.`
   - Also observed `08:45:15.733 UTC`: `naming: session s1797061010829904 — spawn EINVAL` immediately after `TC-008` telemetry (`08:45:15.075 UTC`).
   - Verified `codex-cli 0.177.1` and `Claude 2.1.345 (Claude Code)` are installed; `AppReadiness` auto-stopped (`Stopped / Manual`) when idle.
   - Checked `UIAutomation` from this terminal session: no interactive desktop window handles are exposed to this background shell, so direct GUI automation of the VS Code CodeZero webview is not possible from here.
7. **Full Manual Functional Execution Completion (`TC-001`–`TC-029`, 14 December 2026, ~15:59 IST):**
   - All 29 functional test cases were manually executed in CodeZero (Codex provider).
   - **Results:** `27` Pass (`TC-003`–`TC-029`), `2` Fail (`TC-001` could not determine account state from chat; `TC-002` could not confirm complete prerequisites/VS Code version). Combined with `SET-001`–`SET-003`: `32 / 32` executed (`100%`), `30` Pass (`93.75%`), `2` Fail, `0` Blocked.
   - **Additional Observations (`OBS-003`):** During `TC-013`, encountered provider usage limits and a Codex access token refresh failure after authentication changes despite CLI login; recovered by restarting VS Code/provider processes and starting a fresh session.
   - **Graceful Handling Verified:** Nonexistent files (`TC-028`), absent Redis cache (`TC-024`), misleading premises (`TC-020`, `TC-021`), and empty input (`TC-029`) were all handled cleanly without fabrication or crashes.
8. **Onboarding Retests (`REG-007` & `REG-008`, 14 December 2026, ~16:19–16:20 IST):**
   - `REG-007` (`TC-001` Retest, `12s · 975 tokens · 1 tool`): Sign-in guidance (`CodeZero: Sign In`) was correct, but current account status remained unavailable from chat (`Fail`). Evidence: `06_Evidence/Screenshots/EVIDENCE_TC001_Retest_Fail.png`.
   - `REG-008` (`TC-002` Retest, `5s · 606 tokens · 1 tool`): Sign-in, AI Provider, CLI install, and `Locate a CLI...` guidance were correct, but complete installation, VS Code version, and account prerequisites remained unavailable (`Fail`). Evidence: `06_Evidence/Screenshots/EVIDENCE_TC002_Retest_Fail.png`.

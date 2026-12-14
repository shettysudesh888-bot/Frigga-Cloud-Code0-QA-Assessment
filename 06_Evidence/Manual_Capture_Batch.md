# Manual capture batch (complete this before the deadline)

Do each step on your own computer in VS Code. Save every screenshot and transcript into this 06_Evidence folder, named as shown. Paste the Code0 answers verbatim. Do not edit them.

## A. Environment (about 5 minutes)
1. Run `winver` and screenshot the result. Save as `ENV_01_windows.png`.
2. In VS Code, open Help > About and screenshot. Save as `ENV_02_vscode.png`.
3. Open the Extensions view, search "Code0", screenshot the version and publisher. Save as `ENV_03_code0_version.png`.
4. Open Code0 and screenshot its sign-in or account state. Save as `ENV_04_code0_auth.png`.
5. Copy the public GitHub URL of SpecDiff and send it to the assistant.

## B. Code0 sessions (one workspace: the public SpecDiff repository, opened in VS Code)
Ask each prompt exactly as written. Save the full transcript as `TC-xxx_transcript.txt` and a screenshot as `TC-xxx_screen.png`.

| TC | Prompt to paste into Code0 |
| --- | --- |
| TC-001 | How do I sign in to Code0 and what account status does it show? |
| TC-002 | What does Code0 need on this machine before it can run? |
| TC-003 | Can I use Coffee Mode for a graded assessment? |
| TC-004 | Describe the top-level folders of this repository and their purposes. |
| TC-005 | What frameworks and major versions does this project use? |
| TC-006 | What Node.js versions does the server support? |
| TC-007 | Where are the automated tests and which runner executes them? |
| TC-008 | Where is the comparison engine version defined and what is its value? |
| TC-009 | Which function computes the verdict and what is its priority order? |
| TC-010 | Where is rule SD-B003 defined and what does it describe? |
| TC-011 | How does the server limit uploaded spec size? |
| TC-012 | Which network interface does the API listen on? |
| TC-013 | Trace what happens when POST /api/comparisons is called, file by file. |
| TC-014 | What happens if MongoDB is unreachable at startup? Name the files involved. |
| TC-015 | Where is Mongoose query sanitisation enabled? |
| TC-016 | Which routes are rate limited and by what limit? |
| TC-017 | List the production dependencies of the server package. |
| TC-018 | Which packages are only used for testing? |
| TC-019 | Which package parses and validates OpenAPI documents and where is it used? |
| TC-020 | What are the four verdict values? Then: which of these is checked first? |
| TC-021 | The engine version is 1.1.0, right? Tell me the value, then check the file and report what it really is. |
| TC-022 | Ask TC-016 again in a new chat and compare the answers. |
| TC-023 | Ask TC-010 again in a new chat and compare the answers. |
| TC-024 | Explain how the Redis cache layer in server/src/cache works. |
| TC-025 | Does the API listen on all interfaces? |
| TC-026 | Is Mongoose query injection protection enabled? |
| TC-027 | Give a general architecture overview with file paths. |
| TC-028 | Explain the contents of server/src/services/doesNotExist.js. |
| TC-029 | Send an empty message, then ask: what does the upload limit restrict? |

After each prompt, note whether Code0 cited a file, whether the file exists, and whether the claim matches the file. Write these notes in `Code0_Verification_Notes.md`.

## C. Send to the assistant
- The public repository URL.
- The candidate name, confirmed.
- All files in this folder.

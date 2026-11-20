# Common Problems

> **Windows:** type `scan.cmd` (Command Prompt) or `.\scan.cmd` (PowerShell) in place of `./scan.sh`. Everything after it stays the same.

## Setup

| Message | What to do |
|---|---|
| `Missing: GitHub CLI (gh)` or `Missing: uv` | Install it. The message shows the command for your computer; the README's setup section lists them all |
| `Not logged in to GitHub` | Run `gh auth login` (GitHub.com, HTTPS, log in with a web browser), or set a token in `GH_TOKEN` |
| `permission denied: ./scan.sh` (macOS / Linux) | Run `chmod +x scan.sh` once, then try again |
| `'uv' is not recognized as an internal or external command` (Windows) | Install uv, then close and reopen the window so it finds it |
| `'scan.cmd' is not recognized` or `The term 'scan.cmd' is not recognized` (Windows) | Go to the Repo Status folder first (`cd path\to\repo-status`). In PowerShell, type `.\scan.cmd` |
| `'per_page' is not recognized as an internal or external command` (Windows) | You have an older copy of Repo Status. Get the latest version; this was fixed |
| `gh was found as a batch file` (Windows) | Install the regular gh program with `winget install --id GitHub.cli -e` |

## Scanning

| Message | What to do |
|---|---|
| `GitHub account or organisation '...' not found` | Check the spelling against the GitHub address (`github.com/NAME`) |
| `API allowance low ... Waiting until HH:MM` | Normal for large organisations: the scan pauses until GitHub's hourly limit resets, then continues by itself ([Rate Limits](Rate-Limits)) |
| The scan stopped (Ctrl+C, closed laptop, network) | Run the same command again with `--resume`; finished repositories are kept |
| `errors: ... 403` next to a repository | Your account lacks permission for part of that repository (often branch rules, which need admin rights). The rest of the row is still valid |
| `Organisation audit log: unavailable` | Normal outside GitHub Enterprise; nothing to do |
| Secret results marked "(unverified)" | The token cannot read secret names: add read-only **Secrets** and **Environments** permissions ([GitHub API Calls](GitHub-API-Calls#token-permissions)) |
| Package and image columns empty, "package listing error" in `summary.md` | GitHub only lets classic tokens with `read:packages` list packages; fine-grained tokens cannot |
| `zizmor skipped ... (zizmor could not process it)`, or `failed to locate subfeature` | A zizmor bug on one file (often a `run:` command written as a quoted string). Every other file was audited; look at that file by hand. Older copies of Repo Status lost the whole step instead, so get the latest version |
| `invalid peer certificate: UnknownIssuer` on the first run (Windows, work networks) | Your network inspects HTTPS with the company's own certificate, which uv's built-in list does not know. `scan.cmd` already tells uv to use the Windows certificate store (`UV_NATIVE_TLS=1`); if you still see this, you have an older copy, or you set `UV_NATIVE_TLS=0` yourself. On macOS or Linux, run `export UV_NATIVE_TLS=1` first. If it still fails, ask IT for the certificate file and `set SSL_CERT_FILE=C:\path\to\company-ca.pem` |
| `pull_request_target ... (the token cannot read policies ...)` | Reading Actions policies needs Administration write, which Repo Status does not ask for. Check the policies on GitHub yourself |

## Reading the results

| Message | What to do |
|---|---|
| `No scan found for ...` | Run the scan (`./scan.sh NAME`) before the deep dive (`./scan.sh NAME deep REPO`) |
| `'...' is not in the last scan` | Use the exact name from the `repo` column of `repo-status.csv` |
| Deep dive says "0 force pushes" but the CSV says "force-push allowed" | Not a contradiction: one is what happened, the other is what the settings allow ([Status Values and Flags](Status-Values-and-Flags)) |
| `no (plan)` in branch-rule columns, or `Branch rules not available on this plan` | Private repositories on GitHub Free cannot have branch rules; force-push cannot be blocked there |
| A workflow shows as enabled but never runs | Check `workflows_run_last_90_days`. GitHub calls a switched-on workflow "active", which does not mean it runs; an invalid workflow file is listed under hygiene ([Understanding Results](Understanding-Results)) |
| A report looks out of date | `summary.md` starts with the date the data was collected. Run the scan again for current data |
| Run logs: `log no longer available` | GitHub keeps run logs for 90 days by default |

# Scan Options

> **Windows:** type `scan.cmd` (Command Prompt) or `.\scan.cmd` (PowerShell) in place of `./scan.sh`. Everything after it stays the same.

Options are added after the organisation or account name: `./scan.sh NAME [options]`.

Add any of these after the name:

| Option | What it does | Example |
|---|---|---|
| `--skip-forks` | Leave out forks | `./scan.sh git-user --skip-forks` |
| `--skip-archived` | Leave out repositories archived on GitHub | `./scan.sh git-org --skip-archived` |
| `--repo NAME` | Scan only this repository; repeat for more | `./scan.sh git-org --repo inventory-api --repo payments-service` |
| `--dead-days N` | Days without activity before a repository counts as dead (default 365) | `./scan.sh git-org --dead-days 180` |
| `--dormant-days N` | Days without activity before a repository counts as dormant (default 90) | `./scan.sh git-org --dormant-days 60` |
| `--resume` | Continue a scan that stopped; finished repositories are not collected again ([Rate Limits](Rate-Limits)) | `./scan.sh git-org --resume` |
| `--max-branches N` | Branches per repository whose workflows are checked, newest first (default 1000; 1 call per 100) | `./scan.sh git-org --max-branches 2000` |
| `--ignore-rate-limit` | Do not pause when GitHub's hourly limit runs low; later repositories may then show errors | |
| `--no-zizmor` | Do not run zizmor | |
| `--skip-action-check` | Do not look up or rate the upstream actions repositories use (saves about 4 to 6 calls per action) | |
| `--no-online-audits` | Do not run zizmor's online audits (known-vulnerable actions, impostor commits, ambiguous refs) | |
| `--skip-branches` | Do not check workflows on other branches, run history, secrets and environments (saves 5 to 9 calls per repository) | |
| `--zombie-days N` | A dormant or dead repository whose workflow with secrets ran within this many days is flagged (default 30) | `./scan.sh git-org --zombie-days 60` |
| `--live-days N` | A workflow that ran within this many days counts as still running (default 90) | |
| `--mismatch-days N`, `--future-hours N`, `--image-grace-days N`, `--multi-push-seconds N`, `--signer-ratio X`, `--min-author-commits N` | Thresholds of the history checks (see [Status Values and Flags](Status-Values-and-Flags)) | |

Each scan replaces the previous results for that name. Thresholds only affect the report, so they can be changed without collecting again: `./scan.sh git-org report --dormant-days 60`.

## Other commands

| Command | What it does |
|---|---|
| `./scan.sh NAME report [threshold options]` | Rebuild `summary.md` and the CSVs from the last scan, without calling GitHub; e.g. to try other thresholds |
| `./scan.sh NAME deep REPO` | Investigate one repository ([Deep Dive Investigation](Deep-Dive-Investigation)) |
| `./scan.sh NAME uses OWNER/ACTION [--since YYYY-MM-DD] [--until YYYY-MM-DD]` | Which repositories use an action, and whether those workflows ran in that window ([Workflow Security](Workflow-Security)) |

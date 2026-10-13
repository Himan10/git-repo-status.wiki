# Status Values and Flags

## Why two dates

Every change (a "commit") carries a date written by the computer that made it. **Anyone can set that date to anything.** GitHub separately records when the change actually arrived, and **that record cannot be faked.** Repo Status uses GitHub's record to decide whether a repository is alive, and compares the two to spot tampering.

## Settings and events are different things

Some columns describe what the settings **allow**; others describe what has **actually happened**. A repository can allow something that has never happened.

| Allowed by the settings | Actually happened |
|---|---|
| `force-push allowed on default branch` (hygiene note), `force_push_blocked` = no | `FORCE_PUSH_DEFAULT` (warning flag), `force_pushes_default` = number of times |

Example: `inventory-api` shows `force-push allowed on default branch`, but `force_pushes_default` is 0. Nobody has overwritten its history; nothing would stop them. A deep dive on it reports "nothing to investigate" for that reason.

## Status

| Status | Meaning (default) |
|---|---|
| `active` | A person sent changes in the last 90 days |
| `dormant` | Last change by a person was 90 to 365 days ago |
| `dead` | No change by a person for over 365 days |
| `archived` | Marked as archived (read-only) on GitHub |
| `empty` | Repository has no content |

## Warning flags (shown under "Needs a closer look" and in `deep_dive_reasons`)

| Flag | Level | In plain words | What to do |
|---|---|---|---|
| `DATE_MISMATCH` | high | A change claims to be old but reached GitHub much later (over 7 days) | Ask the author; run a deep dive |
| `FUTURE_DATED_COMMIT` | high | A change claims a date after it reached GitHub | Ask the author; computer clock or tampering |
| `FORCE_PUSH_DEFAULT` | high on inactive repos, medium on active | Someone overwrote the main branch history | Run a deep dive ([Deep Dive Investigation](Deep-Dive-Investigation)) |
| `SIGNING_BREAK` | high | Someone who always signs their changes suddenly did not | Check with that person; their account may be misused |
| `BAD_SIGNATURE` | high | A change carries a signature that does not check out | Treat as suspicious; run a deep dive |
| `VSCODE_AUTORUN` | high | Opening the project in VS Code runs a command automatically | Do not open the project; ask Security to review `.vscode/tasks.json` |
| `PUBLISHED_AFTER_INACTIVITY` | high | An image was published long after anyone last worked on the repository | Check who or what published it |
| `COMMITTED_BEFORE_AUTHORED` | medium | The dates inside a change are in an impossible order | Ask the author |
| `NEW_TIMEZONE` | medium | The latest change comes from a timezone this person has never used | Usually travel; confirm with the person |
| `MULTI_BRANCH_PUSH` | medium | The same change was sent to several branches within seconds, as a script would | Check whether a known tool did this |

A flag is a reason to look, not proof of an attack. In testing, every flag on real repositories had an innocent explanation once investigated.

## Informational notes (not warnings)

| Note | Meaning |
|---|---|
| `LATE_ARRIVAL_GITHUB_COMMIT` | A change created on GitHub's website arrived in this repository later, e.g. when a fork was updated. GitHub set its date, so it cannot be faked |
| `LATE_ARRIVAL_FAST_FORWARD` | A change was on another branch first and merged later. Normal |
| `INITIAL_IMPORT_BACKDATED` | An existing project was uploaded to GitHub, carrying its older dates. Normal |

## Hygiene notes (settings worth fixing)

Shown in the `hygiene` column and counted in the summary, exactly as below:

| Note | Meaning |
|---|---|
| `force-push allowed on default branch` | Anyone with write access can overwrite the main branch history. It has not necessarily happened (see above) |
| `force-push allowed on default branch (private repo on GitHub Free: branch rules not available)` | Same, and it cannot be fixed with settings: GitHub Free offers no branch rules for private repositories. Options: make the repository public, or upgrade the plan |
| `no PR required on default branch` | Changes can go straight in without review (same plan note may appear) |
| `branch rules could not be read (...)` | GitHub refused to show the rules, usually because your account is not an admin of the repository. The rule columns are left blank |
| `no CODEOWNERS` | Nobody is named as responsible for the code |
| `CODEOWNERS errors (N)` | The CODEOWNERS file names people or teams GitHub cannot find, or has mistakes |
| `CODEOWNERS not enforced` | Code owners are named but their approval is not required |
| `workflows have no code owner` | Nobody must approve changes to the automated jobs |
| `scheduled workflow still running: <file> with secrets <names>` | A dormant or dead repository still runs a timed job, possibly with secrets |
| `self-hosted runner used by <file>` | A dormant or dead repository still runs jobs on the organisation's own machines |
| `last pusher has no access now: <user>` | The last person to change the main branch has left or lost access; the repository may have no owner |

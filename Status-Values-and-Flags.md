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

## When a repository needs a deep investigation

A repository is on the **Deep investigation needed: N of M repositories** list in `summary.md` when it has **at least one flag of level high or medium**. It is counted once, however many reasons it has; its priority is its most severe reason. Informational notes and hygiene notes never put a repository on the list. In `repo-status.csv`: `deep_dive` (yes/no), `deep_dive_priority`, `deep_dive_reason_codes` (codes only, for filtering) and `deep_dive_reasons` (with details).

`summary.md` shows a deep dive command next to a repository when `deep` can investigate one of its reasons; for the others, the "How to check" column says what to do.

The history checks look at the last 50 commits of the default branch, the last 100 activity events (30 for the default branch) and every recorded force push.

## Warning flags: history and packages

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

## Warning flags: workflows

See [Workflow Security](Workflow-Security) for how these checks work.

| Flag | Level | In plain words | What to do |
|---|---|---|---|
| `WORKFLOW_ONLY_PUSH_AFTER_IDLE` | high | A quiet repository woke up with a push that changed only workflow files (the GhostAction / Shai-Hulud pattern) | Run a deep dive: who pushed, what changed, what ran afterwards |
| `WORKFLOW_CHANGED_AFTER_IDLE` | medium | The first push after a long quiet period changed a workflow, among other files | Run a deep dive and review the workflow change |
| `WORKFLOW_BY_NEW_ACTOR` | medium | The latest workflow change came from someone with no other recent commits | Run a deep dive; confirm with that person |
| `WORKFLOW_EXFIL_PATTERN` | high | A workflow step sends secrets or the environment to an outside address | Read the step now; if unexpected, disable the workflow and rotate its secrets |
| `ZOMBIE_WORKFLOW_WITH_SECRETS` | medium | A dormant or dead repository still runs a workflow that holds secrets (ran within 30 days) | Disable the workflow, or delete the secrets if nobody needs them |
| `ZIZMOR_HIGH_IN_LIVE_WORKFLOW` | high | zizmor found a serious flaw (injection, dangerous checkout, impostor commit, ...) in a workflow that still runs or holds secrets | Run a deep dive (zizmor online, every finding) and fix the workflow |
| `SECRET_IN_RUN_LOG` | high | Deep dive with `--logs` only: a secret is readable in a run log, unmasked or encoded | Rotate it now, delete the run's logs, stop the step from printing it |
| `IOC_MATCH` | high | Something matches an indicator of a known GitHub Actions supply-chain campaign (`iocs.yml`) | Treat the repository as compromised: read the match, disable affected workflows, rotate every secret they could read |
| `SELF_HOSTED_ON_PUBLIC_REPO` | high | A public repository runs workflows on self-hosted runners: anyone's pull request can run code on your machines | Use GitHub-hosted runners, or limit the runner group to private repositories |
| `AI_AGENT_UNTRUSTED_TRIGGER` | medium | An AI agent action runs on issues, comments or outside pull requests, so outsiders' text can steer it | Limit who can trigger it and what its token can do |
| `BRANCH_WORKFLOW_EXFIL` | high | A workflow copy on a non-default branch sends secrets or the environment to an outside address | Run a deep dive; delete the branch and rotate the secrets it could read |
| `DELETED_BRANCH_WORKFLOW_RAN` | high | A workflow that is not on the default branch ran recently on a branch that has since been deleted | Run a deep dive; open the runs and read their logs while GitHub still keeps them |
| `RUN_BY_NON_COLLABORATOR` | medium | A push or manual run was started by someone with no access to the repository now | Check who it is; revoke any token or app still acting for them |
| `OUTDATED_WORKFLOW_ON_BRANCH` | medium | An older workflow copy on another branch has a serious flaw the default branch fixed, can still be started there, and can read secrets | Delete or update the branch; move the secrets into an environment restricted to the default branch |

## Warning flags: upstream actions

| Flag | Level | In plain words | What to do |
|---|---|---|---|
| `ACTION_OWNER_GONE` | high | An action's owner account no longer exists, so anyone can register the name and publish code under it | Replace or copy the action before someone claims the name |
| `ACTION_OWNER_RENAMED` | high | An action's owner was renamed; the old name can be registered by someone else | Update `uses:` to the new name |
| `ACTION_REPO_REPLACED` | high | `actions.lock` recorded a different repository id than GitHub has now under that name | Do not relock; find out who owns the new repository |
| `TAG_MOVED` | high (lockfile) / medium (version comment) | A version tag now points to a different commit than the one pinned or locked | Run a deep dive; compare the two commits before running the workflow again |
| `ACTION_REPO_GONE` | medium | An action's repository no longer exists or is not visible | Workflows using it fail; replace it |

A flag is a reason to look, not proof of an attack. In testing, every flag on real repositories had an innocent explanation once investigated.

## Informational notes (not warnings)

| Note | Meaning |
|---|---|
| `LATE_ARRIVAL_GITHUB_COMMIT` | A change created on GitHub's website arrived in this repository later, e.g. when a fork was updated. GitHub set its date, so it cannot be faked |
| `LATE_ARRIVAL_FAST_FORWARD` | A change was on another branch first and merged later. Normal |
| `INITIAL_IMPORT_BACKDATED` | An existing project was uploaded to GitHub, carrying its older dates. Normal |
| `IOC_EXPOSURE_WINDOW` | The repository uses, by tag, an action that a known campaign compromised for a while; runs in that window ran the attackers' code. Check them with `./scan.sh NAME uses OWNER/ACTION --since ...` |
| `BRANCH_ONLY_WORKFLOW_RAN` | A workflow that is not on the default branch ran on a branch that still exists. Usually a feature branch trying out a new workflow before merging |
| `ACTION_RENAMED` | An action's repository was renamed under the same owner; GitHub redirects to it |
| `LOCK_BEHIND_TAG` | A major-version tag (v4) moved on since `actions.lock` was written. Normal; relock to pick up the update |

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
| `CODEOWNERS not enforced (private repo on GitHub Free: branch rules not available)` | Same, and it cannot be fixed with settings on this plan. On GitHub Free, CODEOWNERS has no effect at all in private repositories |
| `workflows have no code owner` | Nobody must approve changes to the automated jobs |
| `scheduled workflow still running: <file>` | A dormant or dead repository still runs a timed job without secrets (with secrets it is the flag `ZOMBIE_WORKFLOW_WITH_SECRETS`) |
| `self-hosted runner used by <file>` | A dormant or dead repository still runs jobs on the organisation's own machines |
| `last pusher has no access now: <user>` | The last person to change the main branch has left or lost access; the repository may have no owner |
| `no actions.lock` | Workflows use actions, but there is no `.github/workflows/actions.lock` pinning them ([Workflow Security](Workflow-Security)) |
| `workflows not in actions.lock: <files>` | A lockfile exists but these workflows are not covered |
| `actions.lock could not be read (...)` | The lockfile is not valid YAML |
| `workflow token can write by default (repo setting)` | Workflows that do not set `permissions:` get a token that can change the repository |
| `workflows can approve pull requests (repo setting)` | A workflow can approve its own pull request, getting around required reviews |
| `invalid workflow file (GitHub cannot run it): <file>` | The file fails GitHub's workflow schema; it never runs |
| `script pipes a download into a shell: <file>` | `curl ... \| sh`: whatever the server sends runs in the job |
| `pip install without pinned versions: <file>` | Packages are installed at whatever version is newest at run time |
| `go install @latest: <file>` | Same, for Go tools |
| `secret passed through an encoder (log masking misses it): <file>` | `base64` and similar change the secret's text, so GitHub cannot hide it in logs |
| `shell tracing (set -x) in a step with secrets: <file>` | Every command is printed to the log, values included |
| `secrets any branch can read (repository or organisation secret, not in an environment): <names>` | Any workflow on any branch, including one pushed by an attacker, can read these. Move them into an environment restricted to the default branch |
| `older workflow copies on other branches: N branch(es) (A active, S stale), e.g. ...` | Branches carry older versions of workflows that can still run there; stale ones have had no commit or run within the dormant threshold ([Workflow Security](Workflow-Security)) |
| `approvals stay valid after new commits are pushed (dismiss stale approvals is off)` | Someone can add a commit after approval and merge it unreviewed |
| `whoever pushed last can approve their own changes (require approval of the most recent push is off)` | Someone can push to a pull request and approve that push themselves |
| `any action from any author may be used (allowed-actions policy is 'all')` | Restrict to GitHub-created and verified actions plus an allowlist; a `!owner/action` entry blocks one action during an incident |
| `pinning to a commit is required, so workflows with unpinned actions fail` | The repository requires actions pinned to a commit, and some workflows are not |
| `fork pull request workflows run without approval for most outside contributors (...)` | Public repository: set approval for all outside contributors |
| `fork pull request workflows receive the repository's secrets` / `get a token that can write` / `run without approval` | Private repository settings for fork pull requests |
| `environments hold secrets without required reviewers: ...` | Nobody has to approve before a job uses those secrets. Below GitHub Enterprise, only public repositories can have required reviewers |
| `environments do not protect pull_request_target workflows, which run as the default branch: ...` | Since 8 December 2025 such workflows count as the default branch, so an environment limited to it does not keep its secrets from them |
| `static cloud keys stored as secrets (an OIDC login stores none): ...` | Long-lived AWS, Azure or Google Cloud keys; an OIDC login gets short-lived credentials instead |
| `pull_request_target will be blocked from 2026-12-02 / is blocked by GitHub's default rule for public repositories unless a policy allows it: ...` | GitHub's default rule (from 2 December 2026) blocks this trigger in public repositories without an Actions policy that allows it. Reading policies needs Administration write, so with a read-only token the note says it could not check |
| `uses actions with known problems (see Actions used): ...` | One or more actions this repository uses have a problem in the action health table ([Workflow Security](Workflow-Security#action-health)) |
| `workflow files only on other branches: N branch(es) (A active, S stale), e.g. ...` | Branches carry workflows the default branch does not have |

## "(plan)" in branch-rule columns

For private repositories on GitHub Free, `force_push_blocked`, `pr_required`, `approvals`, `code_owner_review` and `signatures_required` read `no (plan)` / `0 (plan)`: no rule is set because none can be on that plan. A plain `no` means a rule could be set and is not.

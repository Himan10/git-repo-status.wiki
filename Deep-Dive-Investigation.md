# Deep Dive Investigation

> **Windows:** type `scan.cmd` (Command Prompt) or `.\scan.cmd` (PowerShell) in place of `./scan.sh`. Everything after it stays the same.

When `summary.md` shows a deep dive command next to a repository, run it. Use `deep` and the repository name from the `repo` column:

Command: `./scan.sh git-user deep cli-tool`

Output:

```
Reasons this repository is on the list:
  - FORCE_PUSH_DEFAULT: 1 force push(es); latest 2026-09-08T03:41:00Z by dev (a1b2c3d -> e4f5a6b)
cli-tool: 1 force push(es), 3 workflow change(s) and 12 zizmor finding(s) investigated (31 API calls).
Report: out/git-user/deep-dive/cli-tool.md
```

Run the normal scan first; the deep dive builds on it. It reads GitHub only; nothing is cloned or run.

## Two files

| File | For | Contents |
|---|---|---|
| `deep-dive/<repo>.html` (the same as text: `<repo>.md`) | Anyone who needs to know whether the repository is OK and what to do | Opens in a browser; `report.html` links to it. The verdict line, then the findings as a numbered list (Fix ones open, each with where it is, who can use it, what it means, what to do and the GitHub page to fix it), the eight areas marked Fix, Review or OK, and what was checked and what the check cannot see |
| `deep-dive/<repo>-evidence.md` | Whoever needs to verify a claim | Everything the deep dive looked at: commits (as links to GitHub), runs, every zizmor finding, branch copies. The report links to its sections |

The console prints the verdict and the table too:

```
1 to fix, 3 to review. No sign of tampering.

  History                 OK           No force push to the default branch; commit dates match push times
  Workflow changes        OK           14 change(s) to .github/ in the last 365 days, by Himan10, ehayushpathak; none after a quiet period
  Workflow flaws          Fix          Command injection in deploy.yml
  Old copies on branches  OK           14 branch(es) carry older copies; none can read secrets
  Secrets                 Review       AWS_DEPLOY_ROLE_ARN limited by environment production, but admins can bypass it
  Upstream actions        OK           All 7 action(s) exist; no moved tags
  Repository settings     Review       branch rules not available on this plan
  Workflow hygiene        Review       10 actions not pinned; no actions.lock
```

## The report

### Results

| Result | Meaning |
|---|---|
| Fix | Act now: a serious flaw in something that still runs, or a sign of tampering |
| Review | Look at it and decide: a weaker signal, a risky setting, or hygiene |
| OK | Checked, nothing found |
| Not checked | The scan skipped it (`--skip-branches`, `--skip-action-check`) |

### The eight areas

| Area | What it covers | Fix when | Review when |
|---|---|---|---|
| History | Force pushes, commit dates against push times, signatures, packages published after inactivity | High history flags | Medium history flags |
| Workflow changes | Changes to `.github/`: after a quiet period, by someone new, steps sending secrets out, inactive repos still running workflows with secrets | Workflow-only push after a quiet period, exfiltration step | The other flags |
| Workflow flaws | Serious zizmor findings (online, ignore comments disregarded), AI agents on untrusted triggers, VS Code auto-run | Serious finding in a workflow that still runs | Same in a workflow that no longer runs; AI agent |
| Old copies on branches | Workflow versions on other branches | A copy that sends secrets out; runs from deleted branches | An old copy with a fixed flaw that can still run and read secrets |
| Secrets | Where each secret is stored and which branches can read it | | Secrets every branch can read; admins can bypass an environment's branch rule |
| Upstream actions | Actions that disappeared, changed hands or whose tags moved | Owner gone or renamed, repository replaced, locked tag moved | Commented tag moved, action gone |
| Repository settings | Branch rules, CODEOWNERS, workflow token, who has access | | Anything worth changing |
| Workflow hygiene | Unpinned actions, `actions.lock`, risky install commands, invalid files, zizmor's common findings | | Anything worth changing |

The verdict says "Possible tampering" when History, Workflow changes or Old copies on branches has an item.

### Each item in "What to do"

| Part | Example (from a real report) |
|---|---|
| The exact lines or setting | `line 54: TAG="${{ github.event.inputs.tag }}"`, in `.github/workflows/deploy.yml`, step "Resolve the tag and git ref to deploy" |
| What it means | Text from outside the workflow is pasted into a shell script before it runs ... |
| Who can exploit it | anyone with write access, or a stolen token. This workflow still runs and can read: AWS_DEPLOY_ROLE_ARN and an OIDC cloud login |
| Fix | Pass the value through an environment variable and quote it ... |
| Where on GitHub | Settings > Secrets and variables > Actions: https://github.com/org/repo/settings/secrets/actions |
| Evidence | Link to the section of the evidence file |

Lines that only use values GitHub generates (commit hashes, ids, numbers) are marked low risk: they cannot carry code.

## The evidence file

| Section | What it answers | Covers these reasons |
|---|---|---|
| Why this repo is on the list | The warnings from the last scan | all |
| Force pushes | For each time history was overwritten: see below | `FORCE_PUSH_DEFAULT` |
| Workflow changes (last 365 days) | Every commit that changed `.github/`: author, the date it claims, when GitHub received it and from whom, whether it is signed, a link to the commit on GitHub (which shows its changes), and every run of the changed workflows since then (trigger, who, result, link), with the secrets those workflows can read | `WORKFLOW_ONLY_PUSH_AFTER_IDLE`, `WORKFLOW_CHANGED_AFTER_IDLE`, `WORKFLOW_BY_NEW_ACTOR`, `WORKFLOW_EXFIL_PATTERN` |
| Workflows on other branches | Each workflow version on other branches: which branches carry it (flagged and active first, then stale), when it last ran there and whether it is running now, how it can be started there, which secrets it can read (environments taken into account), zizmor findings on it, and links to the copy on each branch and to GitHub's comparison with the default branch; runs of workflows not on the default branch | `BRANCH_WORKFLOW_EXFIL`, `OUTDATED_WORKFLOW_ON_BRANCH`, `DELETED_BRANCH_WORKFLOW_RAN` |
| Run logs (only with `--logs`) | Secrets GitHub's masking missed and attack indicators in the logs of recent runs | `SECRET_IN_RUN_LOG` |
| Runs worth a look | The repository's runs with something unusual about them, the commit each ran, and whether that commit changed the workflow itself | `RUN_BY_NON_COLLABORATOR`, `DELETED_BRANCH_WORKFLOW_RAN` |
| zizmor: every finding | zizmor online with every audit (impostor commits, actions with known vulnerabilities, ref confusion), the auditor persona, and `# zizmor: ignore` comments disregarded | `ZIZMOR_HIGH_IN_LIVE_WORKFLOW` |
| Upstream actions | Pinned or locked commits whose version tag now points elsewhere, with a link comparing the two commits; actions that disappeared | `TAG_MOVED` |

The `--since-days N` option changes how far back workflow changes go (default 365).

## Run logs (`--logs`, optional)

`./scan.sh git-org deep REPO --logs` also reads the logs of up to 20 runs: the repository's runs worth a look, and the latest run of each workflow that holds secrets. In each job's log it looks for what GitHub's masking misses:

| Found | Example (masked) |
|---|---|
| A token-shaped string GitHub did not mask (GitHub, AWS, Slack, npm, Google API keys, private keys) | `AWS access key AKIA...MNOP, not masked by GitHub` |
| A secret hidden in base64 or double-base64 text, which log masking cannot recognise (the tj-actions attack did this) | `GitHub token ghp_...XyZw hidden in base64 twice text` |
| An attack indicator from `iocs.yml` (`log_strings`) | `'scan.aquasecurtiy.org' (known attack indicator, iocs.yml)` |

Logs are downloaded one job at a time, scanned in memory and dropped; nothing is written to disk, and findings show only the first and last 4 characters. A secret raises `SECRET_IN_RUN_LOG` (Fix, under Secrets: rotate it, then delete the run's logs); an indicator raises `IOC_MATCH`. GitHub keeps logs for 90 days by default, so older runs show "log no longer available". Logs come from GitHub's log storage (`*.blob.core.windows.net`) through a short-lived link GitHub hands out; some corporate networks block that host. Costs one call per run plus one per job.

If history was never overwritten, the console says so and explains the settings:

```
GitHub has no record of anyone overwriting the history of 'master' (0 force pushes).
Note: it has not happened, but nothing prevents it. The CSV shows this as 'force-push allowed on default branch'. Branch rules are not available for private repositories on GitHub Free.
```

## Force pushes

The report answers, for each time history was overwritten:

- Was history really rewritten, or replaced entirely?
- Which changes disappeared and which appeared?
- Was an existing change secretly altered (same description, different content)?
- Do the dates inside the new changes fit when GitHub received them?
- Were automation, build or auto-run files changed?
- For a fork: does the new history match the original project (a harmless fork update)?
- What else happened in the repository a day either side?

Example findings from the report file (`out/git-user/deep-dive/cli-tool.md`):

```
- Entire history replaced: old and new heads share no common ancestor (6 old commit(s), 3 new commit(s)).
- Repository is a fork of upstream-owner/cli-tool and the new head a1b2c3d exists upstream:
  consistent with syncing the fork after upstream rewrote its history.
- Auto-run / CI / build files changed: run.bat, run.sh
```

Read together: history was replaced, but this repository is a fork and the new history matches the original project. It was a fork update, not an attack.

## Commit links and the FINDING: keyword

Neither file copies commit contents or diffs. Every commit is a link to GitHub, which shows its changes. Commits that are themselves part of a finding carry the keyword `FINDING:` and the reason code, so they stand out from the other links and can be searched for:

```
[f5185fe](https://github.com/org/repo/commit/f5185fe...)
[a1b2c3d](https://github.com/org/repo/commit/a1b2c3d...) FINDING: WORKFLOW_ONLY_PUSH_AFTER_IDLE
```

Pushes after a quiet period link to GitHub's comparison of everything the push changed. Old workflow copies on other branches link to the file on that branch and to the comparison with the default branch.

## Example: an old workflow copy on feature branches

From a real evidence file: `deploy.yml` version 676fc81 was on four feature branches. It could be started by hand there (`workflow_dispatch`), but its secrets column read `none: environment production allows only main`, because the AWS role was an environment secret. Its comparison link showed only comment and script changes compared with the default branch, and the template injection zizmor found was in both copies, so it was not flagged as an outdated flaw. Conclusion: the old copies add no extra risk; the injection itself still needs fixing on the default branch, which is the report's Fix item.

For reasons without a deep-dive section (for example `VSCODE_AUTORUN`, `PUBLISHED_AFTER_INACTIVITY`, `ZOMBIE_WORKFLOW_WITH_SECRETS`), `summary.md` says how to check.

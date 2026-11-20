# Workflow Security

> **Windows:** type `scan.cmd` (Command Prompt) or `.\scan.cmd` (PowerShell) in place of `./scan.sh`. Everything after it stays the same.

GitHub Actions workflows run with the repository's secrets, so they are a favourite target: tags of popular actions get moved to malicious commits (trivy-action, March 2026), stolen accounts push workflows that send secrets out (GhostAction, Shai-Hulud), and pull requests from outsiders inject commands into privileged workflows (prt-scan, 2026). Repo Status checks workflows in two ways that complement each other.

## Who checks what

| | [zizmor](https://docs.zizmor.sh) | Repo Status |
|---|---|---|
| Looks at | What a workflow file says, at one moment | What happened around it, across the whole organisation |
| Examples | Command injection (`template-injection`), risky triggers, unpinned actions, too broad token permissions, impostor commits, actions with known vulnerabilities, cache poisoning | Workflows changed after a repo went quiet or by someone new, workflows that send secrets to outside addresses, dead repos still running workflows with secrets, old workflow copies on other branches, runs from deleted branches, upstream actions that disappeared or whose tags moved, which branches can read which secret |
| Runs | During the scan: offline per repository on the workflow files Repo Status already read, then **once online for the whole organisation** (known-vulnerable actions, impostor commits, ambiguous refs; each action is asked about once). In a deep dive: online with every audit | Always |

zizmor's online audits send GitHub's API only the name and version of each action used, never the workflow files; nothing goes anywhere but `api.github.com`. `--no-online-audits` skips the online step.

Repo Status does not repeat zizmor's checks. It combines them with what it knows: a zizmor finding only puts a repository on the deep-investigation list when the rule is serious **and** the workflow still runs or holds secrets (`ZIZMOR_HIGH_IN_LIVE_WORKFLOW`). Common findings such as unpinned actions are counted in the summary but do not. zizmor is pinned to one version (1.32.0) and installed by `scan.sh` / `scan.cmd`.

An action pinned to a commit is checked against published vulnerabilities as the version it stands for: the version comment after the commit (`uses: owner/action@<commit> # v4.2.0`), or else the entry for that commit in `actions.lock`. Only when neither exists does the report say the commit cannot be matched to a version.

If zizmor fails on one file (zizmor 1.32.0 can stop with `failed to locate subfeature` on some `run:` commands written as a quoted string), Repo Status audits the repository's other files one by one, so only that file goes unaudited. The file is named in the console, under collection errors, in `summary.md` (for the online audits) and in the deep dive; check it by hand.

## Workflows on other branches

Which copy of a workflow runs depends on the trigger:

| Trigger | Copy that runs | Can an old copy on another branch run? |
|---|---|---|
| `push` | The pushed branch's copy | Yes: anyone with write access, or a stolen token, pushes to that branch |
| `pull_request` from a branch of the same repository | The pull request's copy | Yes, with secrets |
| `workflow_dispatch` (manual) | The copy on the branch chosen | Yes: anyone with write access picks the old branch |
| `schedule`, `issue_comment`, `workflow_run`, `pull_request_target` | The default branch's copy | No |

Organisation and repository secrets reach **every branch**. A workflow fixed on the default branch can therefore still run in its old form on a forgotten branch, and a workflow added to a new branch never shows up on the default branch at all; Shai-Hulud worked this way.

For every branch (up to 1,000 per repository, newest first; `--max-branches` changes it), Repo Status compares the workflow files with the default branch's by content hash, fetches each differing version once, and works out:

- how the copy can be started on that branch (from its triggers and `branches:` filters);
- which secrets it can read (below);
- zizmor findings on that version that the default branch's copy does not have.

It also reads the last 100 runs: a run of a workflow file that is not on the default branch shows that such a copy was used, and a run on a branch that no longer exists is a strong sign someone covered their tracks.

For each branch carrying a differing copy, it reads that branch's latest runs (one call per branch, up to 50 per repository) to tell when the copy last ran and whether it is running now. Copies are then grouped, so a large organisation's report stays readable:

| Group | Rule | Where it appears |
|---|---|---|
| Flagged | A finding on the copy: it sends secrets out, or has a serious flaw the default branch does not, can be started and can read secrets | Always listed, and on the deep-investigation list |
| Active | The branch got a commit, or the copy ran, within the dormant threshold (90 days, `--dormant-days`), or it is running now | Listed in `summary.md` |
| Stale | Neither | One line per repository in `summary.md`. Still startable by anyone with write access, so deleting the branch is the fix |

`summary.md` shows one row per repository (flagged, active, stale, running now, copies that can read secrets); `branch-workflows.csv` lists every copy with a link to it.

## Runs worth a look

From the last 100 runs of each repository (within 90 days, `--live-days`), `summary.md` lists only the runs with something unusual about them, each with its reason; `runs-worth-a-look.csv` has all of them.

| Reason | What it means | Not counted |
|---|---|---|
| Not on the default branch | It ran a workflow file the default branch does not have | Pull requests from forks |
| Branch deleted | ...and the branch it ran on no longer exists. A deleted branch on its own is normal (pull request branches are deleted after merging), so it only counts together with the reason above | Tags: a run started by pushing a tag reports the tag's name as its branch, so the tag names are checked too |
| Not a collaborator | A push or manual run started by someone with no access to the repository now. Raises the flag `RUN_BY_NON_COLLABORATOR` (medium) | Bots, the organisation account itself (it appears when a repository is created from a template), and on public repositories the events outsiders may start (issues, comments, fork pull requests). Not checked when the access list could not be read |
| Re-run by someone else | A later attempt started by someone other than who started the first | |
| Ran a flagged change | It ran a commit that is part of another finding | |
| Inactive repository | It ran in a dormant or dead repository | |

The deep dive also opens the commit of each listed run (up to 20) and adds **"the commit it ran changed this workflow file"** when it did: a workflow edited and run in the same push is how planted workflows are used.

Not checked: whether a run's commit still exists on any branch. GitHub's API has no cheap way to ask that; runs on deleted branches are covered by the reasons above.

## Which secrets a branch can read

| Where the secret is stored | Readable by |
|---|---|
| Organisation secret | Workflows on any branch of the repositories it is shared with |
| Repository secret | Workflows on any branch |
| Environment secret | Only jobs that name the environment (`environment: production`), and only on refs its deployment rule allows. On any other ref GitHub refuses to start the job |

Since 8 December 2025 GitHub checks an environment's rule against the ref the run actually runs on: the branch for `push` and manual runs, `refs/pull/<n>/merge` for `pull_request` runs, and the default branch for `pull_request_target`. Repo Status follows the same rule, so a pull request from a branch cannot reach an environment limited to `main`, while a `pull_request_target` workflow can, because it runs as the default branch. ([GitHub changelog](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/))

Repo Status reads secret **names** (never values) and each environment's branch rule, and applies this table to every workflow copy. Example from a real scan: four old copies of a deploy workflow on feature branches could be started by hand, but read nothing, because the AWS role was an environment secret of `production`, which only allows `main`. In another repository, long-lived AWS keys were repository secrets: any workflow pushed to any branch could read them (hygiene note `secrets any branch can read`). Moving such secrets into an environment restricted to the default branch closes that route.

The token needs read access to **Secrets** and **Environments** for this; without it, every secret is assumed readable and results are marked "(unverified)".

### What it cannot see

| Limit | Why it matters | What to check yourself |
|---|---|---|
| Cloud logins (OIDC) | A job with `id-token: write` can ask GitHub for a login token for AWS, Azure or Google Cloud. No secret is needed; the cloud's trust policy decides which branches it accepts | The trust policy's `sub` condition should require the environment (`environment:production`) or the default branch, not the whole repository |
| Admin bypass | Environments that let admins bypass the branch rule allow an admin, or a stolen admin token, to deploy from any branch | Turn off "Allow administrators to bypass" where it is not needed. The summary lists these environments |
| `GITHUB_TOKEN` | Available on every branch with the permissions that copy asks for | Keep the repository's default token permission at read |
| Branch filters with `+` or `[ ]` | Not evaluated; such copies count as able to run | |
| Tags, branches beyond the `--max-branches` limit | Not checked | The summary names repositories over the limit |

## GitHub's own protections

GitHub has tightened Actions itself; Repo Status takes that into account rather than re-checking what GitHub now blocks:

| GitHub change | Date | What Repo Status does |
|---|---|---|
| `pull_request_target` always uses the default branch's workflow file and commit | 8 Dec 2025 | Never counts `pull_request_target` as a way to run an old copy on another branch |
| Environment rules are checked against the run's own ref (`refs/pull/<n>/merge` for pull requests, the default branch for `pull_request_target`) | 8 Dec 2025 | Follows the same rule when deciding which secrets a copy can read; notes that environments do not protect `pull_request_target` workflows |
| Workflow execution protections; a default rule blocks `pull_request_target` in public repositories without a policy allowing it | GA 17 Sep 2026, enforced 2 Dec 2026 | Notes `pull_request_target` workflows in public repositories that will be (or are) blocked. Reading the policies needs Administration write, so with a read-only token it says it could not check |
| Setting to require actions pinned to a commit | Aug 2025 | Notes when it is on and some workflows are unpinned (they fail) |
| Immutable releases | GA Oct 2025 | Shown in action health |

Settings it checks, from GitHub's and Wiz's hardening guidance: allowed actions ('all' is noted), fork pull request approval (public) and fork pull request secrets and write tokens (private), required reviewers on environments that hold secrets, dismissing stale approvals and requiring approval of the most recent push, static cloud keys stored as secrets, and self-hosted runners on public repositories (flag `SELF_HOSTED_ON_PUBLIC_REPO`). Each note says where to change it.

Sources: [GitHub changelog, 7 Nov 2025](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/), [GitHub changelog, 17 Sep 2026](https://github.blog/changelog/2026-09-17-workflow-execution-protections-in-github-actions-generally-available/), [Wiz: Hardening GitHub Actions](https://www.wiz.io/blog/github-actions-security-guide).

## Action health

Every upstream action used anywhere in the organisation is rated once per scan, in `summary.md` (only actions with a problem are listed) and in `actions-inventory.csv` (all of them). No check can prove an action safe: "no known problems" means none of these found anything.

| Problem | Result | How it is found |
|---|---|---|
| A published vulnerability affects a version you use | Fix | GitHub Advisory Database, compared with the exact version (`v45.0.7`) |
| A vulnerability affects some releases of a floating tag you use (`v45`) | Review | Same; zizmor's online audit checks the release the tag points to now |
| A vulnerability exists, but you pin a commit without a version comment | Review | The version cannot be told from a bare commit |
| The action's repository is archived, or has not changed for a year | Review | Repository data |
| The exact version you use was released less than 7 days ago | Review | Release date. Supply-chain attacks are usually found within days, so a short wait catches most |
| The action uses other actions without pinning them, or a container image without a digest | Review | Its own `action.yml` |
| Owner gone, renamed, repository replaced, tag moved | Fix / Review | See [actions.lock](#actionslock) below |

Also shown, not problems: who maintains it (GitHub, an organisation, an individual account), the latest release and whether releases are **immutable** (their tags cannot be moved, which defends against the trivy-action kind of attack), and whether you use a floating tag (every run gets the newest release, with no waiting period).

About 3 to 5 API calls per distinct action, once per scan.

## actions.lock

GitHub's workflow lockfile (`.github/workflows/actions.lock`, created with `gh actions-lock`) records the exact commit, repository id and owner id of every action a workflow uses, including actions those actions use. Repo Status reports which repositories have one and which workflows it does not cover, and uses it to detect:

| Code | Meaning |
|---|---|
| `TAG_MOVED` (high) | A full version tag (v1.2.3) now points to a different commit than the one locked. Version tags should never move; this is what a hijacked action looks like |
| `ACTION_REPO_REPLACED` (high) | GitHub now has a different repository id under the locked name: the repository was deleted and re-created, possibly by someone else |
| `LOCK_BEHIND_TAG` (info) | A major-version tag (v4) moved on since locking. Normal |

Without a lockfile, a `uses: owner/action@<sha> # v1.2.3` comment is checked the same way (`TAG_MOVED`, medium, because the comment itself may be wrong).

## Known attack indicators

`iocs.yml`, at the project root, lists indicators of compromise from published GitHub Actions supply-chain campaigns, each with its date and sources:

| Campaign | Date | Indicators |
|---|---|---|
| Shai-Hulud worm | Sep 2025 | Workflow `shai-hulud-workflow.yml`, branch `shai-hulud`, repository `Shai-Hulud`, its webhook.site address |
| Shai-Hulud 2.0 | Nov 2025 | `formatter_<number>.yml` and `discussion.yaml` on self-hosted runners, runner `SHA1HULUD`, branch `add-linter-workflow-<number>`, `setup_bun.js` / `bun_environment.js`, repository descriptions |
| GhostAction | Sep 2025, Aug to Oct 2026 | `github_actions_security.yml` (and `security-check.yml` / `security-audit.yml` together with its addresses), exfiltration domains and IPs, commit messages |
| tj-actions/changed-files | Mar 2025 | The malicious commit (now removed by GitHub); log strings |
| reviewdog/action-setup | Mar 2025 | The malicious commit; the 2-hour window and the actions that used it |
| trivy-action / setup-trivy (TeamPCP) | Mar 2026 | 82 malicious commits (the 75 for trivy-action verified on GitHub), exfiltration domains, repository `tpcp-docs`, the exposure window |

Every scan checks every repository against them, almost entirely with data it already has: workflow files on every branch (from the saved copies), branch names, the paths and branches of workflows that ran (which catches planted workflows whose branch is gone), self-hosted runner names (one call per repository), repository names and descriptions, file names in the default branch, recent commit messages on workflows, and actions pinned (in `uses:` or `actions.lock`) to a known malicious commit. A match raises `IOC_MATCH` (high). Generic names such as `security-audit.yml` only match together with an address from the campaign, so ordinary workflows are not flagged.

Repositories that use a once-compromised action by a movable tag get the informational note `IOC_EXPOSURE_WINDOW`: runs in that window ran the attackers' code, so check them with the `uses` command below.

**Keeping it current.** Append new campaigns to `iocs.yml`: date, source links, and only indicators copied from those sources. A wrong indicator is worse than none. The comments at the top of the file explain each field, and the self-test fails on a malformed entry (missing source, invalid pattern, short commit id).

## After an upstream action is compromised

```
./scan.sh git-org uses aquasecurity/trivy-action --since 2026-03-19 --until 2026-03-20
```

Lists every repository and workflow that uses the action, directly or through another action recorded in `actions.lock`, and every run in that window with a link. Saved in `out/git-org/uses/`. It answers from the last scan, so it needs no API calls unless `--since` is given. `actions-inventory.csv` lists every action used across the organisation.

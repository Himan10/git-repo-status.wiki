# Understanding Results

Everything is saved in the `out` folder, one subfolder per organisation or account:

```
out/
  git-org/
    summary.md             read this first: overview and anything that needs attention
    repo-status.csv        one row per repository; open in Excel or Numbers
    actions-inventory.csv  every action used across the organisation, and where
    branch-workflows.csv   every workflow copy on a non-default branch: group, last run, what it can read, link
    runs-worth-a-look.csv  workflow runs with something unusual about them, with the reasons and a link
    deep-dive/             <repo>.md: the one-screen report; <repo>-evidence.md: everything behind it
    uses/                  results of `uses` lookups (Workflow Security page)
    facts.json             everything collected, used to rebuild the report
    raw/                   GitHub's original answers, kept as evidence
    workflows/             copies of each repository's workflow files, as zizmor audited them
    branch-workflows/      versions of workflow files found on other branches, one folder per version
    zizmor/                zizmor's own output per repository
    zizmor-cache/          zizmor's cache of GitHub answers during deep dives
    progress/              only while a scan is running or after it stopped: finished repositories, for --resume
```

Every report starts with **Data collected YYYY-MM-DD HH:MM UTC**. If it is rebuilt from older data, it also says how many days old the data was: repositories may have changed since (visibility, workflows, settings).

`summary.md` can be opened in any text editor, or in VS Code or GitHub, which display it as formatted tables.

## summary.md

An example for an organisation called `git-org`, shortened:

```
# Repository status: git-org

| Status   | Repos | Rule                                   |
|----------|-------|----------------------------------------|
| active   | 3     | human push in last 90 days             |
| dormant  | 2     | last human push 90 to 365 days ago     |
| dead     | 2     | no human push for over 365 days        |

## Deep investigation needed: 1 of 7 repositories
| Reason                       | Source               | Severity | Repos | What it means | How to check |
| ZIZMOR_HIGH_IN_LIVE_WORKFLOW | zizmor + repo-status | high     | 1     | ...           | ...          |

| Repo     | Status | Priority | Reasons                      | Deep dive                            |
| web-api  | active | high     | ZIZMOR_HIGH_IN_LIVE_WORKFLOW | `./scan.sh git-org deep web-api`     |

## Dormant, dead and archived repos (4)
| Repo           | Status  | Last human push | Workflows enabled / ran in 90 days | Packages                            | Force-push blocked | CODEOWNERS         |
| test-sandbox   | dead    | 2025-06-09      | 0 / 0                              | -                                   | no                 | none               |
| web-portal     | dormant | 2026-06-21      | 2 / 2                              | container:web-portal (3 versions)    | yes                | .github/CODEOWNERS |

## Hygiene (all repos)
| Finding                                | Repos |
| force-push allowed on default branch   | 5     |
| no PR required on default branch       | 5     |
| no CODEOWNERS                          | 5     |
| last pusher has no access now          | 3     |
```

Sections, in order:

| Section | Contents |
|---|---|
| Status table | How many repositories are active, dormant, dead, archived or empty |
| Deep investigation needed: N of M | How many repositories need a closer look; a table of reasons (source, severity, how many repositories, what it means, how to check); one line per repository with its priority and, where `deep` can investigate it, the command; then every warning in full. See [Status Values and Flags](Status-Values-and-Flags) |
| Dormant, dead and archived repos | What is still attached to each: automated jobs, packages, branch rules, code owners |
| Known attack indicators | Matches against the campaigns in `iocs.yml`, and repositories that used a once-compromised action by tag ([Workflow Security](Workflow-Security#known-attack-indicators)) |
| Workflow security (zizmor) | Each zizmor rule that fired: findings by severity, number of repositories |
| Workflows on other branches | One row per repository (flagged, active and stale branches, copies running now, copies that can read secrets); the flagged and active copies with their last run, how they can be started, what they can read and serious zizmor findings; one line per repository for stale copies; runs of workflows not on the default branch; and what this cannot see. See [Workflow Security](Workflow-Security) |
| Runs worth a look | Workflow runs from the last 100 per repository with something unusual about them, strongest reasons first (see [Workflow Security](Workflow-Security)) |
| Actions used | How many `uses:` are not pinned to a commit, how many repositories have an `actions.lock`, the action health table (only actions with a problem; see [Workflow Security](Workflow-Security#action-health)), most used actions |
| Hygiene | Settings worth fixing, with how many repositories have each and where to fix it (the settings page or file) |
| Informational | Unusual but harmless events, so you know they were checked |
| Collection errors | Anything GitHub refused to show (usually missing permissions) |

## repo-status.csv

One row per repository. Dead and dormant repositories are listed first. An example row (a few columns):

| repo | status | last_human_push | days_since_human_push | enabled_workflows | workflow_secrets | packages | deep_dive |
|---|---|---|---|---|---|---|---|
| web-portal | dormant | 2026-06-21 | 113 | 2 | AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, EC2_INSTANCE_ID | container:web-portal (3 versions) | no |

All columns:

| Group | Column | Meaning |
|---|---|---|
| Basics | `repo`, `visibility`, `archived`, `fork` | Name; public or private; archived; copy of another project |
| Activity | `status` | active, dormant, dead, archived, empty (see [Status Values and Flags](Status-Values-and-Flags)) |
| | `last_human_push`, `days_since_human_push` | When a person last sent changes to GitHub, by GitHub's own clock. Automated bots are ignored |
| | `last_push_source` | Where that date came from (normally "activity API") |
| | `pushed_at` | Last change of any kind, including bots |
| | `head_commit_date`, `head_author`, `head_signed` | Date written in the latest change, who wrote it, whether it was digitally signed |
| | `last_default_pusher` | Account that last sent changes to the main branch |
| Branches | `default_branch`, `branch_count` | Main branch name; number of branches |
| | `branch_strategy` | single branch, feature branches off default, develop + feature branches, release branches, git-flow |
| | `branch_prefixes`, `stale_branches` | Common branch name prefixes; branches unchanged for over 90 days |
| Branch rules | `protection_source` | Where the rules come from: `classic`, `ruleset`, `classic+ruleset`, `none` (no rules set), `not available on plan` (private repository on GitHub Free, which cannot have rules), `unknown` (GitHub would not show them) |
| | `force_push_blocked` | Can someone overwrite the main branch history? "no" means they can. "no (plan)" means no rule can be set on this plan (private repository on GitHub Free). Blank means the rules could not be read, so the tool does not guess. This is a **setting**; whether it actually happened is in `force_pushes_default` |
| | `pr_required`, `approvals` | Must changes go through a pull request; how many approvals |
| | `code_owner_review`, `signatures_required` | Must code owners approve; must changes be signed |
| Code owners | `codeowners_path`, `codeowners_errors`, `codeowners_catch_all`, `workflows_owner` | CODEOWNERS file location; mistakes GitHub found in it; whether it covers every file; who owns the automation files |
| Automation | `actions_enabled`, `workflows` | GitHub Actions on for the repository; number of workflow files |
| | `enabled_workflows` | Workflows that are switched on **and** valid, so GitHub could run them. GitHub's API calls a switched-on workflow "active", which says nothing about whether it runs; a broken workflow file stays "active" there although it can never run, so it is not counted (it appears as the hygiene note `invalid workflow file`) |
| | `workflows_run_last_90_days` | Workflows that actually ran in the last 90 days (`--live-days`) |
| | `scheduled_workflows`, `last_scheduled_run` | Jobs that run on a timer, with their schedule, and when one last ran |
| | `workflow_secrets` | Names of secrets the jobs use (never the secret values) |
| | `self_hosted` | Jobs run on the organisation's own machines |
| | `registries_in_workflows`, `workflow_pushes_image`, `dockerfiles` | Container registries mentioned; whether jobs publish images; number of Dockerfiles |
| Images | `packages`, `latest_package_published`, `latest_image_tags` | Published images and packages, when the latest was published, its tags |
| Warnings | `vscode_autorun` | A file that runs a command as soon as the project is opened in VS Code |
| | `force_pushes_default`, `force_pushes_other` | How many times history was overwritten on the main branch / other branches |
| Workflow security | `lockfile` | yes, no (workflows use actions but there is no `actions.lock`), error, or blank (no actions used) |
| | `unpinned_actions` | Number of `uses:` not pinned to a commit |
| | `default_token_permission` | read or write: what a workflow's token may do when the workflow does not say |
| | `workflow_last_changed`, `workflow_last_changed_by` | Latest commit to `.github/workflows` and its author (commit metadata) |
| | `zizmor_status`, `zizmor_high`, `zizmor_medium`, `zizmor_low`, `zizmor_top_rules` | Whether zizmor ran; findings by severity; the most frequent rules |
| | `branches_with_older_workflows`, `branches_stale`, `branch_only_workflows` | Branches carrying older workflow copies, how many of those are stale (no commit or run within the dormant threshold); workflow files that exist only on other branches |
| | `secret_scopes` | For each secret the workflows use: where it is stored (organisation, repository, environment with its allowed branches) and therefore which branches can read it |
| | `runs_worth_a_look` | Number of the repository's recent runs with something unusual about them |
| | `deep_dive`, `deep_dive_priority` | "yes" if any high or medium warning was raised; the most severe level |
| | `deep_dive_reason_codes`, `deep_dive_reasons` | The warning codes only (for filtering), and with details |
| | `hygiene` | Settings worth fixing (see [Status Values and Flags](Status-Values-and-Flags)) |
| | `collection_errors` | Anything GitHub refused to show |

## actions-inventory.csv

One row per action and version used anywhere in the organisation: `action`, `ref`, `ref_type` (sha, version, floating such as v4, branch-or-other), `repos` (how many use it), `repos_with_lockfile_entry`, `upstream` (ok, archived, owner gone, repo gone), `health` (Fix, Review, OK), `problems`, `maintainer_and_releases` (who maintains it, latest release, immutable or not) and `used_in` (repository and file). Useful when an action is compromised; the `uses` command ([Workflow Security](Workflow-Security)) goes further and lists the runs.

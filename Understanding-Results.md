# Understanding Results

Everything is saved in the `out` folder, one subfolder per organisation or account:

```
out/
  git-org/
    report.html            open this first, in a browser: overview, every repository, findings by area
    summary.md             the same results as text
    repo-status.csv        one row per repository; open in Excel or Numbers
    actions-inventory.csv  every action used across the organisation, and where
    branch-workflows.csv   every workflow copy on a non-default branch: group, last run, what it can read, link
    runs-worth-a-look.csv  workflow runs with something unusual about them, with the reasons and a link
    deep-dive/             <repo>.html (and <repo>.md): the one-screen report; <repo>-evidence.md: everything behind it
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

## report.html

The same results as `summary.md` and the CSVs, as one web page for everyone who receives them: double-click it (macOS, Linux or Windows) to open it in a browser. It works offline and loads nothing from the internet, so it can be sent as a single file. It holds the same private data as the rest of `out/`: share it inside your organisation only.

| Tab | For | What it shows |
|---|---|---|
| Summary | Leaders | A short page whose length does not depend on the size of the organisation: how many repositories need a deep investigation, findings to fix and to review, activity, attack indicators; why repositories need a deep investigation; findings by area; the 10 repositories to act on first; the most common findings. Every name opens the matching filtered list |
| Findings | Security teams | Every finding, grouped by finding type ("Actions not pinned to a commit: 58 repositories, 412 findings"), Fix groups first. An open group starts with what the finding means and what to do (for zizmor findings, a link to zizmor's documentation of the rule), then its findings, 10 at a time. Each finding's **Where** is a link: the file (and lines) on the branch it is on, or the settings page that controls it. Commits named in a finding link to GitHub, marked `FINDING: CODE`. "Group by: Repository" shows one row per repository instead |
| Repositories | Developers | Every repository, Fix first, then Review, then OK, with its most serious finding, team and last push. "Areas" shows its eight areas; the name opens its deep dive, if there is one |
| Actions | Security teams | Third-party actions with a problem ([Workflow Security](Workflow-Security#action-health)), each with every place it is used: repository, workflow or action file, version, whether it is pinned to a commit or recorded in `actions.lock` (also when only another action uses it), and when that workflow last ran. Fix items are open. The Summary says how many there are |
| Settings | Everyone | Settings worth changing, how many repositories have each, and where to change it |

**Filters.** Findings and Repositories have filters on the left (verdict, area, repository status, visibility, team from CODEOWNERS), each with a count that follows the other filters, and a search box. Lists show 25, 50 or 100 rows per page, so a large organisation makes more pages, not a longer page.

**Sharing a view.** The tab and filters are kept in the page's address (`report.html#tab=findings&area=Secrets&verdict=Fix`). "Copy link to this view" copies it, for example to send a team its own Fix items. The person needs the same `report.html`; the link only selects what it shows.

**Export CSV** saves the rows that match the current filters. Values that a spreadsheet could run as a formula are written as text.

A repository's verdict here comes from the same checks as its deep dive, using the scan's data. A deep dive adds what only it looks up (force-push comparisons, the full workflow history, zizmor's online audits), so its own report can find more. The report is rebuilt by `report` and after every deep dive.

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

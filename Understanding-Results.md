# Understanding Results

Everything is saved in the `out` folder, one subfolder per organisation or account:

```
out/
  git-org/
    summary.md          read this first: overview and anything that needs attention
    repo-status.csv     one row per repository; open in Excel or Numbers
    deep-dive/          detailed investigations (Deep Dive Investigation page)
    facts.json          everything collected, used to rebuild the report
    raw/                GitHub's original answers, kept as evidence
```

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

## Needs a closer look (0)
None.

## Dormant, dead and archived repos (4)
| Repo           | Status  | Last human push | Active workflows | Packages                            | Force-push blocked | CODEOWNERS         |
| test-sandbox   | dead    | 2025-06-09      | 1                | -                                   | no                 | none               |
| web-portal     | dormant | 2026-06-21      | 2                | container:web-portal (3 versions)    | yes                | .github/CODEOWNERS |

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
| Needs a closer look | Repositories with a warning flag (see [Status Values and Flags](Status-Values-and-Flags)), with the reason |
| Dormant, dead and archived repos | What is still attached to each: automated jobs, packages, branch rules, code owners |
| Hygiene | Settings worth fixing, with how many repositories have each |
| Informational | Unusual but harmless events, so you know they were checked |
| Collection errors | Anything GitHub refused to show (usually missing permissions) |

## repo-status.csv

One row per repository. Dead and dormant repositories are listed first. An example row (a few columns):

| repo | status | last_human_push | days_since_human_push | active_workflows | workflow_secrets | packages | deep_dive |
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
| | `force_push_blocked` | Can someone overwrite the main branch history? "no" means they can. Blank means the rules could not be read, so the tool does not guess. This is a **setting**; whether it actually happened is in `force_pushes_default` |
| | `pr_required`, `approvals` | Must changes go through a pull request; how many approvals |
| | `code_owner_review`, `signatures_required` | Must code owners approve; must changes be signed |
| Code owners | `codeowners_path`, `codeowners_errors`, `codeowners_catch_all`, `workflows_owner` | CODEOWNERS file location; mistakes GitHub found in it; whether it covers every file; who owns the automation files |
| Automation | `actions_enabled`, `workflows`, `active_workflows` | GitHub Actions on; number of automated jobs; how many are switched on |
| | `scheduled_workflows`, `last_scheduled_run` | Jobs that run on a timer, with their schedule, and when one last ran |
| | `workflow_secrets` | Names of secrets the jobs use (never the secret values) |
| | `self_hosted` | Jobs run on the organisation's own machines |
| | `registries_in_workflows`, `workflow_pushes_image`, `dockerfiles` | Container registries mentioned; whether jobs publish images; number of Dockerfiles |
| Images | `packages`, `latest_package_published`, `latest_image_tags` | Published images and packages, when the latest was published, its tags |
| Warnings | `vscode_autorun` | A file that runs a command as soon as the project is opened in VS Code |
| | `force_pushes_default`, `force_pushes_other` | How many times history was overwritten on the main branch / other branches |
| | `deep_dive`, `deep_dive_reasons` | "yes" if any warning flag was raised, and which |
| | `hygiene` | Settings worth fixing (see [Status Values and Flags](Status-Values-and-Flags)) |
| | `collection_errors` | Anything GitHub refused to show |

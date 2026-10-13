# GitHub API Calls

All calls are reads. `{r}` is `owner/repo`; `{b}` is the default branch.

## Once per owner

| Call | Purpose |
|---|---|
| `GET /users/{owner}` | Organisation or user account |
| `GET /user` | Account running the tool |
| `GET /orgs/{org}/repos?type=all` (user: `GET /user/repos?affiliation=owner`) | List repositories |
| `GET /orgs/{org}/audit-log?per_page=1` | Audit log availability (Enterprise only) |
| `GET /orgs/{org}/packages?package_type=container` and `npm` | Packages and the repository each belongs to |
| `GET /orgs/{org}/packages/{type}/{name}/versions` | Version count, first and latest publish time, tags |

## Per repository

| Area | Call | Purpose |
|---|---|---|
| Commits, branches | GraphQL `repository { defaultBranchRef { history(first: 50) } refs(first: 100) }` | Last 50 default-branch commits with author and committer dates (timezone kept), emails, signature state; all branches with last commit date |
| Files | `GET /repos/{r}/git/trees/{b}?recursive=1` | Full path list in one call: CODEOWNERS location, `.vscode/tasks.json`, Dockerfiles |
| Push records | `GET /repos/{r}/activity?per_page=100` | Latest 100 events: push, force push, merge, branch create and delete, with actor and server time |
| | `GET /repos/{r}/activity?ref={b}&per_page=30` | Latest events on the default branch |
| | `GET /repos/{r}/activity?activity_type=force_push` (all pages) | Every force push with before and after commit |
| | `GET /repos/{r}/activity?direction=asc&per_page=1` | Oldest record, to show how far back history goes |
| Actions | `GET /repos/{r}/actions/workflows` | Workflows and state (active, disabled manually, disabled for inactivity) |
| | `GET /repos/{r}/actions/permissions` | Actions enabled for the repository |
| | `GET /repos/{r}/actions/workflows/{id}/runs?per_page=1` | Last run: time, event, result |
| | `GET /repos/{r}/actions/workflows/{id}/runs?event=schedule&per_page=1` | Last scheduled run (scheduled workflows only) |
| | `GET /repos/{r}/contents/{workflow path}?ref={b}` | Workflow file: triggers, cron, secrets referenced, registries, image push, `runs-on` |
| Branch rules | `GET /repos/{r}/branches/{b}/protection` | Classic protection (404 = none) |
| | `GET /repos/{r}/rules/branches/{b}` | Rules that apply to the branch from repository and organisation rulesets |
| CODEOWNERS | `GET /repos/{r}/contents/{CODEOWNERS path}?ref={b}` | Rules and owners |
| | `GET /repos/{r}/codeowners/errors?ref={b}` | GitHub's own validation: syntax errors, unknown owners |
| Auto-run | `GET /repos/{r}/contents/.vscode/tasks.json?ref={b}` | Only when the file exists: `runOn: folderOpen` |
| Access | `GET /repos/{r}/collaborators?affiliation=all` | Who has access now |

## Deep dive (per force push)

| Call | Purpose |
|---|---|
| `GET /repos/{r}/activity` (all pages) | Full push history for the timeline |
| GraphQL `object(oid: ...)` | One commit: dates with timezone, emails, signature, parents |
| `GET /repos/{r}/compare/{old}...{new}` and `{new}...{old}` | Fast-forward or rewrite; commits removed and added; files changed |
| `GET /repos/{r}/commits?sha={oid}` | Commit list per side when there is no common ancestor |
| `GET /repos/{r}/git/trees/{oid}?recursive=1` | File-level difference when there is no common ancestor |
| `GET /repos/{r}`, then `GET /repos/{parent}/commits/{new}` | Forks: whether the new head exists upstream |

## Volume

| Run | Repositories | Calls | Time |
|---|---|---|---|
| Small organisation | 8 | 108 | 24 s |
| Personal account | 40 | 472 | 48 s |
| Deep dive, one force push | 1 | 4 to 11 | a few seconds |

## Token permissions (fine-grained, read-only)

| Permission | Needed for |
|---|---|
| Metadata | Repositories, branches |
| Contents | History, files, compare, activity |
| Actions | Workflows and runs |
| Administration | Branch protection and rules |
| Packages | Packages and versions |
| Members (organisation) | Collaborators |
| Audit log (`read:audit_log`, Enterprise Cloud) | Audit log availability |

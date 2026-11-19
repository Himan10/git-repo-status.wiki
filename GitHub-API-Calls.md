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

## Once per upstream action (after all repositories)

| Call | Purpose |
|---|---|
| `GET /repos/{action owner}/{action repo}` | Still exists? Same id and owner id as in `actions.lock`? Renamed (redirect)? Archived? |
| `GET /users/{action owner}` | Only when the repository is gone: does the owner account still exist (repojacking risk)? |
| `GET /repos/{action}/git/ref/tags/{tag}`, then `GET /repos/{action}/git/tags/{sha}` for annotated tags | Where a locked or commented version tag points now |
| `GET /repos/{action}/releases/latest` | Latest release, its date, and whether releases are immutable |
| `GET /advisories?ecosystem=actions&affects={action}` | Published vulnerabilities and the affected version ranges (public data) |
| `GET /repos/{action}/releases/tags/{version}` | Release date of each exact version used (waiting-period check) |
| `GET /repos/{action}/contents/action.yml` | Does the action pin what it uses itself |
| zizmor online, once for all repositories | zizmor's own calls for known-vulnerable actions, impostor commits and ambiguous refs; the scan reports how many |

## Per repository

| Area | Call | Purpose |
|---|---|---|
| Commits, branches | GraphQL `repository { defaultBranchRef { history(first: 50) } refs(first: 100) }` | Last 50 default-branch commits with author and committer dates (timezone kept), emails, signature state; all branches with last commit date |
| Files | `GET /repos/{r}/git/trees/{head commit}?recursive=1` | Full path list in one call: CODEOWNERS location, `.vscode/tasks.json`, Dockerfiles, `action.yml` files, `actions.lock`. All files are read at the same head commit |
| Push records | `GET /repos/{r}/activity?per_page=100` | Latest 100 events: push, force push, merge, branch create and delete, with actor and server time |
| | `GET /repos/{r}/activity?ref={b}&per_page=30` | Latest events on the default branch |
| | `GET /repos/{r}/activity?activity_type=force_push` (all pages) | Every force push with before and after commit |
| | `GET /repos/{r}/activity?direction=asc&per_page=1` | Oldest record, to show how far back history goes |
| Actions | `GET /repos/{r}/actions/workflows` | Workflows and state (active, disabled manually, disabled for inactivity) |
| | `GET /repos/{r}/actions/permissions` | Actions enabled for the repository |
| | `GET /repos/{r}/actions/workflows/{id}/runs?per_page=1` | Last run: time, event, result |
| | `GET /repos/{r}/actions/workflows/{id}/runs?event=schedule&per_page=1` | Last scheduled run (scheduled workflows only) |
| | `GET /repos/{r}/contents/{workflow path}?ref={head}` | Workflow file: triggers, branch filters, jobs, secrets referenced, `uses:`, images, script checks; saved for zizmor |
| | `GET /repos/{r}/actions/permissions/workflow` | Default token permission (read or write), whether workflows can approve pull requests |
| | `GET /repos/{r}/actions/permissions/fork-pr-contributor-approval` (public) or `.../fork-pr-workflows-private-repos` (private) | Who needs approval before fork pull request workflows run; whether fork pull requests get secrets or a write token |
| | `GET /repos/{r}/actions/policies` | Actions policies (workflow execution protections) that apply, including the organisation's. GitHub requires Administration write for this; with a read-only token it fails and the report says so |
| | `GET /repos/{r}/contents/{path}?ref={head}` for `actions.lock`, `dependabot.yml`, `action.yml` (up to 25) | Lockfile, Dependabot settings and composite actions, saved for zizmor |
| | `GET /repos/{r}/commits?path=.github/workflows&sha={head}&per_page=20` | Who changed workflows, and when |
| | `GET /repos/{r}/compare/{before}...{after}` | Only for pushes after 30+ quiet days (up to 5): which files they changed |
| Other branches | GraphQL `refs(first: 100) { target { file(path: ".github/workflows") { entries { name oid } } } }` | Every branch's workflow files with content hashes, 100 branches per call (up to 1,000: `--max-branches`) |
| | GraphQL `object(oid: ...) { ... on Blob { text } }`, up to 30 per call | Each workflow version that differs from the default branch's, fetched once |
| | `GET /repos/{r}/actions/runs?per_page=100` | Last 100 runs on any branch: workflow file, branch, trigger, who; kept after a branch is deleted |
| | `GET /repos/{r}/tags` | Only when a run's branch is not among the branches: tag runs report the tag name as their branch |
| | `GET /repos/{r}/actions/runs?branch={branch}&per_page=30` | For each branch carrying an older workflow copy (up to 50): when that copy last ran, and whether it is running now |
| Secrets and environments | `GET /repos/{r}/actions/secrets`, `GET /repos/{r}/actions/organization-secrets` | Names of repository and organisation secrets (never values) |
| | `GET /repos/{r}/environments` | Environments, their deployment branch rule and whether admins can bypass it |
| | `GET /repos/{r}/environments/{env}/deployment-branch-policies` | Branches an environment allows (custom rules only) |
| | `GET /repos/{r}/environments/{env}/secrets` | Names of each environment's secrets |
| Branch rules | `GET /repos/{r}/branches/{b}/protection` | Classic protection (404 = none) |
| | `GET /repos/{r}/rules/branches/{b}` | Rules that apply to the branch from repository and organisation rulesets |
| CODEOWNERS | `GET /repos/{r}/contents/{CODEOWNERS path}?ref={b}` | Rules and owners |
| | `GET /repos/{r}/codeowners/errors?ref={b}` | GitHub's own validation: syntax errors, unknown owners |
| Auto-run | `GET /repos/{r}/contents/.vscode/tasks.json?ref={b}` | Only when the file exists: `runOn: folderOpen` |
| Access | `GET /repos/{r}/collaborators?affiliation=all` | Who has access now |
| Runners | `GET /repos/{r}/actions/runners` | Names of self-hosted runners registered to the repository, compared with `iocs.yml` (Administration read) |

## Deep dive

| Call | Purpose |
|---|---|
| `GET /repos/{r}/commits?path=.github&sha={b}&since=...` | Commits that changed `.github/` in the last year |
| `GET /repos/{r}/commits/{sha}` | Each one's changed files and signature verification (the report links to the commit instead of copying its diff) |
| `GET /repos/{r}/actions/workflows/{id}/runs?created=>=...` | Runs of the changed workflows since the change |
| `GET /repos/{r}/commits/{sha}` for runs worth a look (up to 20) | Did the commit the run executed change that same workflow file? |
| `GET /repos/{r}/actions/runs/{id}/jobs` and `GET /repos/{r}/actions/jobs/{job}/logs` (only with `--logs`, up to 20 runs) | A run's jobs, then each job's log: a redirect to GitHub's log storage, scanned in memory and never saved (Actions read) |
| zizmor, online | zizmor's own calls for impostor commits, known-vulnerable actions and ref confusion (cached in `out/<owner>/zizmor-cache`) |

Per force push:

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
| Small organisation, with workflow checks, branch checks and branch runs (November 2026) | 9 | 236 | about a minute |
| Small organisation, before workflow checks (October 2026) | 8 | 108 | 24 s |
| Personal account, before workflow checks | 40 | 472 | 48 s |
| Deep dive, repository with 14 workflow changes, no force push | 1 | 20, plus zizmor online | a few seconds |
| Deep dive, one force push | 1 | 4 to 11 more | a few seconds |

## Token permissions

Checked against GitHub's documentation ([fine-grained token permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens), [packages](https://docs.github.com/en/rest/packages/packages), [audit log](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/orgs#get-the-audit-log-for-an-organization)).

### Fine-grained token (recommended: read-only, GitHub refuses any change)

Resource owner: the organisation. Repository access: all repositories. Repository permissions, all read-only:

| Permission | Endpoints |
|---|---|
| Metadata (always included) | `orgs/{org}/repos`, `user/repos`, `activity`, `collaborators`, `rules/branches/{b}`, `rulesets` |
| Contents | `contents/{path}`, `git/trees`, `git/ref/tags`, `commits`, `compare`, `codeowners/errors`, GraphQL commit history, branch files and blobs |
| Actions | `actions/workflows`, `actions/workflows/{id}/runs`, `actions/runs`, `environments`, `environments/{env}/deployment-branch-policies` |
| Administration | `branches/{b}/protection`, `actions/permissions`, `actions/permissions/workflow` |
| Secrets | `actions/secrets`, `actions/organization-secrets` (names only) |
| Environments | `environments/{env}/secrets` (names only) |

Without Secrets and Environments, the branch checks assume every secret can be read from every branch and mark those results "(unverified)".

Not available to fine-grained tokens:

| Endpoint | Needs | Effect when missing |
|---|---|---|
| `orgs/{org}/packages`, `.../versions` | Classic token with `read:packages` | Package and image columns empty; listing error in `summary.md` |
| `orgs/{org}/audit-log` | Classic token with `read:audit_log`, organisation owner, Enterprise Cloud | Summary says the audit log is unavailable |

### Classic token (needed for packages and images)

Scopes: `repo`, `read:org`, `read:packages`; add `read:audit_log` for organisation owners on Enterprise Cloud. `repo` also grants write access, so the read-only guarantee then rests on the tool alone.

### Rules that apply to any token

| Rule | Effect |
|---|---|
| Access list (`collaborators`) needs write access to the repository | Read-only repos: `last pusher has no access now` not checked |
| Branch protection needs admin access to the repository | Non-admin repos: rule columns blank, hygiene note `branch rules could not be read` |
| Organisations with single sign-on | Token must be authorised for the organisation (Configure SSO) |

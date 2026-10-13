# Architecture

## Components

```mermaid
flowchart LR
  eng([Security engineer])

  subgraph local[Engineer's machine]
    run[run.py<br/>entry point]
    collect[collect.py<br/>gathers facts]
    deep[deep_dive.py<br/>Level 2]
    ghapi[ghapi.py<br/>GET and GraphQL only]
    gh[gh CLI<br/>holds the token]
    facts[(facts.json<br/>raw/)]
    flags[flags.py<br/>status and signals]
    report[report.py<br/>CSV and summary]
    results[(repo-status.csv<br/>summary.md<br/>deep-dive/)]
  end

  subgraph github[GitHub]
    rest[REST API]
    gql[GraphQL API]
  end

  eng -->|1 collect| run
  eng -->|2 report| run
  eng -->|3 flagged repo| deep
  run --> collect
  run --> flags
  collect --> ghapi
  deep --> ghapi
  ghapi -->|subprocess| gh
  gh -->|HTTPS| rest
  gh -->|HTTPS| gql
  collect -->|writes| facts
  facts -->|reads| flags
  flags --> report
  report -->|writes| results
  facts -->|reads| deep
  deep -->|writes| results
```

| Component | Role | Talks to GitHub |
|---|---|---|
| `scan.sh` | One-command wrapper for non-technical users: checks `gh`, `uv` and login, then calls `run.py all` or `deep_dive.py` | No |
| `run.py` | Command line: `collect`, `report`, `all`; filters (`--skip-forks`, `--skip-archived`, `--repo`); checks the hourly API allowance before starting; runs 4 repos in parallel | One call, to read the allowance |
| `repostatus/collect.py` | Asks GitHub about each repository and stores facts without judging them | Through `ghapi.py` |
| `repostatus/ghapi.py` | The only code that reaches GitHub. Allows GET and GraphQL queries, turns errors into readable messages, saves raw responses, counts calls | Yes, via `gh` |
| `gh` CLI | Authenticates and sends HTTPS requests to `api.github.com`; keeps the token in the OS keychain or `GH_TOKEN` | Yes |
| `repostatus/flags.py` | Applies rules to the facts: status, investigation signals, hygiene notes | No |
| `repostatus/report.py` | Writes the CSV and the summary | No |
| `deep_dive.py` | Investigates force pushes on one flagged repository | Through `ghapi.py` |

## Who writes what

| Output | Written by | When | Contents |
|---|---|---|---|
| `out/<owner>/raw/<repo>/*.json` | `ghapi.py` (recorder set by `run.py`) | collect | Raw API responses: history, activity, workflows, rules, CODEOWNERS errors |
| `out/<owner>/facts.json` | `run.py` from `collect.py` results | collect | One record per repository, plus owner context (packages, audit log availability, call count, time of collection) |
| `out/<owner>/repo-status.csv` | `report.py` | report | One row per repository, 48 columns |
| `out/<owner>/summary.md` | `report.py` | report | Status counts, repos needing a closer look, inactive repos, hygiene counts, collection errors |
| `out/<owner>/deep-dive/<repo>.md` and `.json` | `deep_dive.py` | on demand | Per force push: findings, removed and added commits, dates against push time, files changed, timeline |

`report` reads only `facts.json`. Thresholds can be changed and the report rebuilt with no further API calls.

## A collect run

```mermaid
sequenceDiagram
  participant E as Engineer
  participant R as run.py
  participant C as collect.py
  participant A as ghapi.py
  participant G as gh CLI
  participant H as GitHub API

  E->>R: run.py collect --owner X
  R->>C: owner_context(X)
  C->>A: users/X, user, org repos, audit log, packages
  A->>G: gh api -X GET ...
  G->>H: HTTPS GET
  H-->>G: JSON
  G-->>A: JSON
  A-->>C: data or ApiError
  loop each repository, 4 in parallel
    R->>C: collect_repo(repo)
    C->>A: GraphQL history and branches
    C->>A: file tree, activity, workflows, rules, CODEOWNERS, collaborators
    A->>A: save raw response to raw/repo/
  end
  R->>R: write facts.json with call count and collection time
```

## A report run

```mermaid
flowchart LR
  facts[(facts.json)] --> last[Last human push<br/>from activity API]
  last --> status[Status<br/>active, dormant, dead]
  facts --> sig[Investigation signals<br/>dates, force push, timezone,<br/>signing, auto-run, images]
  facts --> hyg[Hygiene notes<br/>rules, CODEOWNERS, schedules]
  status --> csv[repo-status.csv]
  sig --> csv
  hyg --> csv
  csv --> sum[summary.md]
```

## Deep dive

```mermaid
flowchart TB
  start[Force push on default branch<br/>from activity API] --> cmp{compare old...new}
  cmp -->|ahead| ff[Not a rewrite<br/>force flag on a fast-forward]
  cmp -->|diverged| rw[History rewritten<br/>list removed and added commits]
  cmp -->|no common ancestor| rep[Entire history replaced<br/>list each side, diff file trees]
  rw --> pairs[Same message and author,<br/>new hash: rewritten commit?]
  rw --> dates[Commit date vs push time]
  rep --> dates
  pairs --> files[Changed files:<br/>auto-run, CI, build scripts]
  dates --> files
  files --> fork{Fork?}
  fork -->|new head exists upstream| sync[Fork sync]
  fork -->|not upstream| own[Rewrite made in this fork]
  fork -->|not a fork| tl[Timeline: one day either side]
  sync --> tl
  own --> tl
```

## Trust boundaries

| Boundary | Control |
|---|---|
| Token | Never read by the tool; `gh` supplies it. Recommended: fine-grained, read-only, scoped to the organisation |
| Requests | REST calls are fixed to `GET`; GraphQL queries starting with `mutation` are refused. A read-only token is the actual guarantee |
| Repository content | Fetched as text through the API, never written to a working tree, never executed |
| Output | Local `out/` folder, excluded from git. Contains workflow secret names (not values), commit emails and file paths |

## Limits

| Limit | Effect | Plan for ~400 repos |
|---|---|---|
| About 12 calls per repo, plus 2 to 3 per workflow | ~5,000 calls for 400 repos, the hourly limit of a personal token | GitHub App token, or run in batches with `--repo` |
| No retry on rate limit | Affected repos show a collection error | Add wait-and-retry on HTTP 403 / 429 |
| `GET /rate_limit` was seen reporting a full allowance while request headers showed 306 calls used | A pre-flight check based on it would be wrong | Allowance is read from `X-RateLimit-*` headers of a real request |
| One `gh` process per call | ~50 s for 40 repos | Acceptable; direct HTTP if runs get large |
| Audit log git events kept 7 days | Old pushes are only visible through the activity API | Check whether audit log streaming is on |

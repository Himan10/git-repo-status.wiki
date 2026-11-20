# Architecture

## Components

```mermaid
flowchart LR
  eng([Security engineer])

  subgraph local[Engineer's machine]
    run[scan_org.py<br/>scan command]
    collect[collect/<br/>gathers facts]
    deep[deep_dive.py<br/>one repository]
    ghapi[github/api_client.py<br/>GET and GraphQL only]
    gh[gh CLI<br/>holds the token]
    facts[(facts.json<br/>raw/)]
    flags[checks/<br/>status and signals]
    report[reports/<br/>CSV and summary]
    results[(repo-status.csv<br/>summary.md<br/>actions-inventory.csv<br/>deep-dive/)]
    wf[(workflows/<br/>branch-workflows/)]
    zz[zizmor<br/>offline per repo,<br/>online once]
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
  collect -->|saves workflow files| wf
  wf -->|audits| zz
  zz -->|findings| facts
  facts -->|reads| flags
  flags --> report
  report -->|writes| results
  facts -->|reads| deep
  deep -->|writes| results
```

| Component | Role | Talks to GitHub |
|---|---|---|
| `scan.sh` / `scan.cmd` | Launchers for macOS/Linux and Windows. Check that `uv` is installed, then run `python -m repostatus` with exactly the versions in `uv.lock` | No |
| `pyproject.toml`, `uv.lock` | The single place for versions (Python, pyyaml, zizmor), and the exact versions and checksums installed | No |
| `repostatus/cli.py` | The commands: `check`, scan, `report`, `deep`, `uses`; checks `gh` and login; self-test | One call, for the login name in `check` |
| `repostatus/scan_org.py` | Scans an organisation or account: filters (`--skip-forks`, `--repo`, `--skip-branches`, ...), 4 repos in parallel, zizmor per repo, upstream action lookups once per scan; rebuilds the report; incident lookup (`uses`) | Through `api_client.py`; `uses --since` reads runs |
| `repostatus/deep_dive.py` | Investigates one repository and writes the report and the evidence file | Through `api_client.py`; zizmor online |
| `repostatus/output_paths.py` | Where results go (`out/<owner>/`) and safe file writing | No |
| `repostatus/platform_support.py` | The scan command to show on each OS; UTF-8 console output | No |
| `repostatus/github/api_client.py` | The only code that reaches GitHub. Allows GET and GraphQL queries, turns errors into readable messages, saves raw responses, counts calls, notes rate-limit refusals | Yes, via `gh` |
| `repostatus/github/rate_limit.py` | Keeps a scan inside the hourly allowance: pauses until the reset | One allowance check now and then |
| `gh` CLI | Authenticates and sends HTTPS requests to `api.github.com`; keeps the token in the OS keychain or `GH_TOKEN` | Yes |
| `repostatus/collect/repository_facts.py` | Asks GitHub about each repository and stores facts without judging them; saves workflow files for zizmor; looks up upstream actions | Through `api_client.py` |
| `repostatus/collect/workflow_parser.py` | Reads workflow files, composite actions and `actions.lock` as text: triggers, branch filters, jobs with their environments and secrets, `uses:`, images, risky script lines | No |
| `repostatus/collect/zizmor_runner.py` | Runs zizmor (version from `pyproject.toml`) on the saved files and reads its JSON. Offline during a scan; online only in a deep dive | No during a scan; zizmor itself in a deep dive |
| `repostatus/collect/run_logs.py` | Downloads job logs for the deep dive's `--logs` check, one at a time, and never saves them | Through `api_client.py` |
| `repostatus/checks/log_scanner.py` | Finds token-shaped strings, encoded secrets and attack indicators in a log's text; masks every value | No |
| `repostatus/collect/scan_progress.py` | Saves each finished repository so a stopped scan can `--resume` | No |
| `repostatus/checks/action_health.py` | Rates each upstream action: vulnerabilities in the versions used, maintenance, waiting period, immutable releases, whether it pins what it uses | No |
| `repostatus/checks/ioc_matching.py` | Matches each repository against `iocs.yml`, the list of known attack indicators kept at the project root | No |
| `repostatus/checks/repository_checks.py` | Applies rules to the facts: status, history signals, branch rules, hygiene notes | No |
| `repostatus/checks/workflow_checks.py` | Workflow rules: changes after inactivity, exfiltration, zombie workflows, zizmor findings in live workflows, upstream actions, workflow copies on other branches and which secrets they can read | No |
| `repostatus/reports/org_summary.py` | Writes `summary.md`, `repo-status.csv` and `actions-inventory.csv` | No |
| `repostatus/reports/deep_dive_verdict.py` | The deep-dive verdict: eight areas marked Fix / Review / OK, and the ordered list of what to do | No |
| `repostatus/reports/github_links.py` | Links to commits, files on a branch and comparisons, with the `FINDING:` keyword on commits that are part of a finding | No |
| `repostatus/reports/finding_explanations.py` | Plain-language text for every finding (what it means, who can exploit it, fix) and the GitHub settings page for each | No |

## Who writes what

| Output | Written by | When | Contents |
|---|---|---|---|
| `out/<owner>/raw/<repo>/*.json` | `api_client.py` (recorder set by `scan_org.py`) | collect | Raw API responses: history, activity, workflows, rules, CODEOWNERS errors |
| `out/<owner>/facts.json` | `scan_org.py` from `repository_facts.py` results | collect | One record per repository, plus owner context (packages, audit log availability, call count, time of collection) |
| `out/<owner>/workflows/<repo>/` | `repository_facts.py` | collect | The default branch's workflow files, composite actions, Dependabot settings and `actions.lock`, byte for byte |
| `out/<owner>/branch-workflows/<repo>/<version>/` | `repository_facts.py` | collect | Each workflow version found on other branches that differs from the default branch's |
| `out/<owner>/zizmor/<repo>.json`, `<repo>.branches.json` | `zizmor_runner.py` | collect | zizmor's raw output |
| `out/<owner>/repo-status.csv` | `org_summary.py` | report | One row per repository |
| `out/<owner>/summary.md` | `org_summary.py` | report | Status counts, deep-investigation list with reasons, inactive repos, zizmor findings, workflows on other branches, actions used, hygiene counts, collection errors |
| `out/<owner>/report.html` | `html_report.py` | report, and after each deep dive | The same results as one offline web page: overview, every repository, findings by area, actions, settings |
| `out/<owner>/actions-inventory.csv` | `org_summary.py` | report | Every action and version used, where, and its upstream state |
| `out/<owner>/deep-dive/<repo>.html` and `<repo>.md` | `deep_dive.py` with `deep_dive_verdict.py` and `html_report.py` | on demand | The one-screen report: verdict, eight areas, what to do, links to GitHub settings |
| `out/<owner>/deep-dive/<repo>-evidence.md` and `<repo>.json` | `deep_dive.py` | on demand | Force pushes, workflow changes with commit links and runs, branch copies with links, every zizmor finding, moved tags |
| `out/<owner>/uses/<action>.md` | `scan_org.py` (`uses`) | on demand | Which repositories use an action, and its runs in a time window |

`report` reads only `facts.json`. Thresholds can be changed and the report rebuilt with no further API calls.

## A collect run

```mermaid
sequenceDiagram
  participant E as Engineer
  participant R as scan_org.py
  participant C as repository_facts.py
  participant A as api_client.py
  participant G as gh CLI
  participant H as GitHub API

  E->>R: ./scan.sh X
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
| Command line | Query parameters go as separate `-f` fields and GraphQL queries on standard input, so no `?`, `&`, braces or line breaks reach the command line (Windows `cmd.exe` treats `&` as a command separator). Output is read as UTF-8 on every platform |
| Repository content | Only workflow, action, lockfile, Dependabot, CODEOWNERS and `.vscode/tasks.json` files are fetched, as text through the API. Workflow files are saved under `out/` for zizmor; nothing is executed |
| zizmor | Per repository it gets no token and runs with `--offline`. Its online audits (once per scan, and in a deep dive) get the token in their own environment only and send `api.github.com` the names and versions of the actions used, never workflow files |
| Output | Local `out/` folder, excluded from git. Contains secret names (not values), commit emails, file paths and copies of workflow files |

## Limits

| Limit | Effect | Plan for ~400 repos |
|---|---|---|
| About 20 calls per repo, plus 2 to 3 per workflow | ~5,000 calls for 200 repos, the hourly limit of a personal token | The scan pauses until the reset and continues; a GitHub App on Enterprise Cloud gets 15,000 per hour |
| Rate-limit refusals (403 / 429) | A repo refused mid-way is collected again after a wait, up to 3 times; if still refused it is not saved, so `--resume` collects it later | |
| `GET /rate_limit` was seen reporting a full allowance while request headers showed 306 calls used | A pre-flight check based on it would be wrong | Allowance is read from `X-RateLimit-*` headers of a real request |
| One `gh` process per call | ~50 s for 40 repos | Acceptable; direct HTTP if runs get large |
| Audit log git events kept 7 days | Old pushes are only visible through the activity API | Check whether audit log streaming is on |
| CODEOWNERS path matching is approximate | Who owns a path may be shown slightly wrong; GitHub's own validation is used for errors | |
| Registries in workflows are found by text matching | Images outside GitHub's registry are reported, not verified | |
| Timezone and signing checks need at least 5 earlier commits by the same person | New contributors are not judged on these | |
| A deep dive needs the old history to still be on GitHub | Once GitHub deletes it, only a copy taken earlier can show it | |

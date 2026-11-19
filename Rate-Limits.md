# Rate Limits

How many repositories one scan can cover, and what happens when GitHub's hourly allowance runs out.

> **Windows:** type `scan.cmd` (Command Prompt) or `.\scan.cmd` (PowerShell) in place of `./scan.sh`. Everything after it stays the same.

## The allowance

GitHub limits how many API calls an identity can make per hour:

| How Repo Status signs in | Calls per hour |
|---|---|
| Personal access token (`GH_TOKEN`), including the read-only token in the README | 5,000, on every plan |
| `gh auth login` (the GitHub CLI app) | 5,000; 15,000 for members of a GitHub Enterprise Cloud organisation that has approved the GitHub CLI app |
| GitHub App owned by a GitHub Enterprise Cloud organisation | 15,000 |

`./scan.sh check` shows yours:

```
GitHub API allowance: 4,809 of 5,000 per hour left (personal limit; see Rate Limits in the wiki for 15,000)
```

GitHub's rules: [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api).

## What a scan needs

About **26 calls per repository** (more for repositories with many workflows, branches or environments), plus about 4 to 6 per distinct upstream action (lookup and health), plus zizmor's online audits (a few per distinct action; the scan prints how many). zizmor makes no calls during a scan.

| Repositories | Calls | Personal token (5,000/hour) | Enterprise Cloud app (15,000/hour) |
|---|---|---|---|
| 9 (measured, November 2026) | 281 | one go | one go |
| 200 | about 4,700 | one go, if the hour is fresh | one go |
| 300 | about 7,000 | about 1.5 hours, one pause | one go |
| 500 | about 11,500 | about 2.5 hours, two pauses | one go |

`--skip-branches` saves 5 to 9 calls per repository, `--skip-action-check` one per upstream action.

## Large organisations: pause and continue

Before starting, the scan says what it needs:

```
Estimated API calls: about 11500. Allowance: 5000 of 5000 left this hour (resets at 14:05).
That is more than this hour's allowance. The scan will pause when it runs low and continue after GitHub's
reset (about 2 pause(s) of up to an hour). Every finished repository is saved: if the scan stops, run the
same command with --resume.
```

When fewer than 100 calls per parallel worker are left (400 by default), it waits for GitHub's reset and continues by itself:

```
  [212/500] payments-api: ok
  API allowance low (387 of 5000 left). Waiting until 14:06 for GitHub's hourly reset; finished repositories are saved.
  [213/500] reports-ui: ok
```

If GitHub refuses calls anyway (its per-minute limit, or another tool using the same token), that repository is collected again after a wait, up to three times.

The finished `summary.md` says when collection started and how often it paused: repositories were collected at different times within that span.

## If a scan stops

Ctrl+C, a closed laptop or a network failure stops the scan. Repositories finished until then are saved in `out/<owner>/progress/`; ones that were still running are not, because their data may be incomplete.

```
Stopped. 212 of 500 repositories are saved in out/git-org/progress; repositories that were still running will be collected again.
Run the same command with --resume to continue.
```

Command: `./scan.sh git-org --resume`

```
Resuming the scan started 2026-11-16 03:49: 212 repos already done, 288 to go.
```

Without `--resume`, a new scan starts from scratch. The progress folder is removed when a scan completes.

`--ignore-rate-limit` turns pausing off: the scan runs straight through, and repositories after the allowance runs out show errors.

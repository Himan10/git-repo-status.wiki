# Deep Dive Investigation

When a repository is flagged with `FORCE_PUSH_DEFAULT`, run a deep dive. Use `deep` and the repository name from the `repo` column:

Command: `./scan.sh git-user deep cli-tool`

Output:

```
cli-tool: 1 force push(es) investigated (13 API calls).
Report: out/git-user/deep-dive/cli-tool.md
```

Run the normal scan first; the deep dive builds on it.

If history was never overwritten, it says so and explains the settings:

Command: `./scan.sh git-org deep inventory-api`

Output:

```
inventory-api: GitHub has no record of anyone overwriting the history of 'master' (0 force pushes), so there is nothing to investigate.
Note: it has not happened, but nothing prevents it. The CSV shows this as 'force-push allowed on default branch'. Branch rules are not available for private repositories on GitHub Free.
No other warnings for this repository.
```

Otherwise the report answers, for each time history was overwritten:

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

The deep dive currently covers overwritten history (`FORCE_PUSH_DEFAULT`). For other flags, the reason and the commit involved are in `summary.md`.

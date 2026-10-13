# Scan Options

Options are added after the organisation or account name: `./scan.sh NAME [options]`.

Add any of these after the name:

| Option | What it does | Example |
|---|---|---|
| `--skip-forks` | Leave out forks | `./scan.sh git-user --skip-forks` |
| `--skip-archived` | Leave out repositories archived on GitHub | `./scan.sh git-org --skip-archived` |
| `--repo NAME` | Scan only this repository; repeat for more | `./scan.sh git-org --repo inventory-api --repo payments-service` |
| `--dead-days N` | Days without activity before a repository counts as dead (default 365) | `./scan.sh git-org --dead-days 180` |
| `--dormant-days N` | Days without activity before a repository counts as dormant (default 90) | `./scan.sh git-org --dormant-days 60` |
| `--ignore-rate-limit` | Start even if the hourly limit may run out | |

Each scan replaces the previous results for that name.

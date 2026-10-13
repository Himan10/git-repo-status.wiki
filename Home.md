# Repo Status

A read-only tool that answers four questions for every GitHub repository in an organisation:

1. Is anyone still working on it (active, dormant, dead)?
2. What is still attached to it: Actions, secrets, branch rules, CODEOWNERS, published images?
3. Has anyone quietly rewritten its history?
4. If so, what exactly changed, and when, by GitHub's own clock?

Questions 3 and 4 follow the method in [How to investigate a GitHub repo's real history](https://opensourcemalware.com/blog/how-to-investigate-a-github-repos-real-history) (opensourcemalware.com): commit dates and authors are written by the client and can be forged; GitHub's push records cannot.

## Pages

| Page | Contents |
|---|---|
| [Rate Limits](Rate-Limits) | How many repositories fit in GitHub's hourly allowance |
| [Scan Options](Scan-Options) | Choosing what to scan and changing thresholds |
| [Understanding Results](Understanding-Results) | Output files, `summary.md`, every CSV column |
| [Status Values and Flags](Status-Values-and-Flags) | Status meanings, warning flags, hygiene notes, what to do |
| [Deep Dive Investigation](Deep-Dive-Investigation) | Investigating a flagged repository |
| [Architecture](Architecture) | Components, how the tool talks to GitHub, who writes each output |
| [GitHub API Calls](GitHub-API-Calls) | Every endpoint used, when and why |
| [Proof of Concept](Proof-of-Concept) | First results and the rule changes made from them |

Installation and the basic run commands are in the project README.

## Principles

| Principle | How |
|---|---|
| Read-only | Only GET requests and GraphQL queries leave the tool; a read-only token is recommended so GitHub enforces it too |
| Nothing executes | No clone, no checkout, no install. Repository content is only read as text through the API |
| Server-side time decides | Status uses GitHub's push records; commit dates are only compared against them |
| Facts and judgement are separate | Collection stores facts; rules are applied afterwards, so thresholds change without re-collecting |
| Evidence is kept | Raw API responses are saved per repository |

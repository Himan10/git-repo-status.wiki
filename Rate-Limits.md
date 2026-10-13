# Rate Limits

How many repositories one scan can cover, and what happens when GitHub's hourly allowance runs low.

GitHub allows each user **5,000 requests per hour**. Repo Status needs **about 12 to 15 requests per repository**, so one hour covers roughly **330 repositories**.

| Repositories | Requests | Time |
|---|---|---|
| 8 (small organisation) | 109 | 25 seconds |
| 40 (personal account) | 473 | 50 seconds |
| 300 | about 4,500 | about 6 minutes (estimate) |

Before starting, Repo Status checks how many requests you have left. If there are not enough, it stops and tells you what to do.

Output:

```
Not enough API calls left this hour (limit resets at 14:05).
Options: wait until 14:05; scan fewer repos with --skip-forks or --repo NAME; or add --ignore-rate-limit to try anyway (some repos may then show errors).
```

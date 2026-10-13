# Proof of Concept

Results from the first runs against one organisation and one personal account, and the rules that were changed after seeing real data. Flag meanings are on [Status Values and Flags](Status-Values-and-Flags).

## Results

| | Organisation (8 repos) | Personal account (40 repos) |
|---|---|---|
| Active / dormant / dead | 3 / 2 / 2, 1 empty | 0 / 9 / 31 |
| Deep-dive list | 0 | 3 force pushes on dead repositories |
| Deep-dive outcome | | 2 fork syncs after upstream rewrote history; 1 commit replaced within minutes by the owner. None suspicious |
| Images | A dormant web application repository still has 3 images and workflows referencing AWS secrets | None |
| Common hygiene | 5 of 8: force push allowed, no PR required, no CODEOWNERS; 3 repos last pushed by people who have left | Same pattern; 2 forks with broken CODEOWNERS |

## Calibration changes made from real data

| Change | Reason |
|---|---|
| "Last pusher has left" moved from signal to hygiene | People leave; it would flood the deep-dive list across hundreds of repos |
| GitHub-created commits and fast-forward merges no longer raise DATE_MISMATCH | Four false alarms on a fork that synced upstream web merges weeks later |
| Fork check added to the deep dive | A fork sync after an upstream rewrite looks like a full history replacement |

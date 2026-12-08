---
name: ship
description: Merge the current thread's PR when green, handle post-merge data cleanup, and archive the thread. Use only when the user invokes /ship or says "ship it".
---

Ship this thread's PR. Being asked to ship authorizes the steps below.

1. Before anything else, ask whether to log time to the issue. With the question, tell Ashley:
   - how much time she has logged to the issue in total, or that she has none (use the everhour skill)
   - how much of that was logged today
   - the time range this thread was active today (from `bb thread show --self --json` and `bb thread log`)
   - a suggested amount, rounded up to the nearest 15 minutes

   If she says yes, log it with the everhour skill. Then carry on without waiting for anything else.
2. Mark the PR ready if it's a draft. If it conflicts with its base, rebase, resolve and force push with lease.
3. Wait for checks. Merge only when they're all green and required reviews are in; otherwise stop and say what's blocking.
4. If the PR notes data cleanup, watch the deploy, then run exactly that cleanup and confirm the result. If there's none, don't wait for the deploy.
5. Stop any dev servers or containers this thread started and remove its worktree if it has one.
6. Report the outcome in a few lines, then run `bb thread archive $BB_THREAD_ID` as the very last step (it ends the turn). Don't archive if anything failed or is left for the user.

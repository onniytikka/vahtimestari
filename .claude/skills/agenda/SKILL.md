---
name: agenda
description: Bring docs/AGENDA.md up to date at the end of a session - what got done, what's next, what waits on Onni.
disable-model-invocation: true
---

Update docs/AGENDA.md from this session and the repo (`git status`, `git log --oneline -10`,
docs/PLAN.md checkboxes):

1. "Now": the current stage and the item in progress, in one or two sentences.
2. "Next": the next 2-3 items, in plan order.
3. "Waiting on Onni": things only he can do (accounts, credentials, decisions, commits, running
   ATF on the PDI). Tick what's done.
4. "Open decisions": add new ones with options and a recommendation; move answered ones into
   docs/DECISIONS.md as Accepted and remove them here.
5. "Log": one dated line for this session (D.M.YYYY), newest last. Plan changes are logged too.
6. "Last updated" line.

Keep it short: the agenda is read in one minute. Show the diff and don't commit.

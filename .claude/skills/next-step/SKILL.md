---
name: next-step
description: Implement the next unchecked item of the current stage in docs/PLAN.md, in small reviewed steps.
argument-hint: "[plan item] [coach]"
disable-model-invocation: true
---

Implement the next unchecked item of the current stage in docs/PLAN.md (the stage named under
"Now" in docs/AGENDA.md), or the item in $ARGUMENTS. Items marked "Onni:" are his to do: if the
next item is one of those, say so and stop.

1. Say which item you're taking and outline the plan in 3-5 bullets: which part
   (`servicenow/`, `bridge/`, `evals/`), which tables, script includes, flows or files change,
   and which tests prove it. Check docs/SERVICENOW.md for the platform facts you need; if an API
   isn't there, look it up in the official docs first and add it with its link. Wait for Onni's
   OK.
2. Coach mode: if $ARGUMENTS contains "coach", or the item's core is a rule (eligibility,
   ranking, policy decisions), offer it. In coach mode, write the failing tests and the function
   signature with a comment on what it must do, then stop and let Onni write the body. When he
   says he's done, run the tests and review his code: what's good, what's wrong, one hint at a
   time. Don't write the solution unless he asks for it.
3. Otherwise write the test first, then the code to make it pass. Keep changes small. Respect
   the principles in CLAUDE.md: the gateway is the only door, rules decide, governance knows no
   process.
4. Run `/check`; fix anything that fails. If something was changed on the instance by hand,
   sync it back into `servicenow/` first.
5. Tick the item's checkbox in docs/PLAN.md.
6. Finish with a short explanation Onni could give in an interview: what it does, why it's
   built this way, one alternative and its trade-off, and one question an interviewer might ask.
7. Suggest a commit message. Don't commit.

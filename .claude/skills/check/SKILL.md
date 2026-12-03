---
name: check
description: Run the builds and tests that exist in this repo, and summarise the result.
disable-model-invocation: true
---

Run what exists, in this order, and skip parts that have no code yet:

1. `servicenow/`: the SDK build (the command recorded under "Commands" in CLAUDE.md).
2. `bridge/`: type check and unit tests.
3. `evals/`: the runner's own tests.
4. ATF: if Onni has run the suite on the PDI, ask him for the result; you can't run it yourself
   unless a command for it is recorded in CLAUDE.md.

Report one line per step (pass, fail, or "no code yet"). For failures, show the shortest useful
error and propose a fix, but don't apply it unless Onni says so.

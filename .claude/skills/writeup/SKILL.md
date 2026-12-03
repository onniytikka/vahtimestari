---
name: writeup
description: Draft the write-up of a released stage for the README and for job applications, in English with a short Finnish version.
disable-model-invocation: true
---

Draft the write-up for the latest finished stage (or $ARGUMENTS) from what is actually in the
repo: README.md, docs/, the code, the tests and `git log --oneline`.

1. README sections: what it does (the demo story), how it works (architecture in a few
   sentences), main choices (3-5, each with the reason and the trade-off), testing (ATF, unit
   tests, scenarios, what Onni tested by hand), what's missing and next, and "AI use" (what
   Claude Code did, what Onni did himself).
2. A short version (150-250 words) in English and the same in Finnish, for application forms.
3. Rules: only claims that are true of this code; say plainly what is a model of ServiceNow's
   own products rather than the products; plain, short sentences; no buzzwords. Mark anything
   you're unsure about with [check].
4. Show the changes and wait for Onni's edits and OK. Don't commit.

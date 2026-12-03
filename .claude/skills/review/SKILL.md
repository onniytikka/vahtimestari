---
name: review
description: Review the current changes the way a senior ServiceNow and AI consultant at Sofigate would, before Onni commits.
disable-model-invocation: true
---

Review the uncommitted changes (`git diff` and `git status`; new files included) as a senior
consultant on an AI-on-ServiceNow project would.

Check in this order:
1. Works: does it do what the plan item says? Think through edge cases: nobody fits, two
   absences, a retried call (idempotency), the kill switch flipped mid-run, an approval
   rejected.
2. Governance: can an agent reach anything except the gateway? Is every agent action checked
   and ledgered? Does governance code mention any process (it must not)? Do rules decide and the
   model only propose?
3. Platform craft: scoped and code-first; task extension used where it fits; ACLs on every new
   table; GlideRecord vs GlideRecordSecure chosen on purpose; no query per row in loops; nothing
   that exists only on the instance.
4. Tests: the rule and its failure case covered (ATF or unit tests); malicious cases where an
   agent is involved.
5. Explainable: is there anything Onni probably couldn't explain yet?

Report at most 5 findings, most important first, each with file:line, why it matters and a
concrete fix. Say plainly if it's ready to commit. Don't edit files.

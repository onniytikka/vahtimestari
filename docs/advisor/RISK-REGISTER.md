# Risk register (stage 7 fills this in)

Each risk has a control in the system and a test that proves the control works.

| Risk | What could happen | Control | Proven by | Stage |
| --- | --- | --- | --- | --- |
| Prompt injection | A customer note tells the agent to break the rules | Agents only have tools; policy and rules decide, not text | Malicious scenarios | 3, 4 |
| Wrong assignment | The agent picks an ineligible substitute | The ranker only offers eligible workers; reassign re-checks | ATF rule tests | 1, 2 |
| Customer gets a wrong message | A wrong or rude message is sent | Customer-facing tools always ask for approval | Policy tests, demo step 4 | 3 |
| Runaway agent | An agent loops or acts too much | Kill switch, rate limits, circuit breaker | Switch test; stage 9 breaker test | 3, 9 |
| Too much access | An agent reads or edits data it shouldn't | Agent users reach only the gateway; ACLs deny the rest | ATF impersonation tests | 3 |
| Lost trail | Nobody can tell what happened | Insert-only ledger | ATF: edit and delete denied | 3 |
| Data exposure | Personal data in logs | Fictional data; ledger stores summaries, not whole inputs | Review | 3, 12 |
| Cost | A model or API starts costing money | No paid APIs; zero-cost rule | Decision 006 | all |
| Instance loss | The PDI is reclaimed or down | Everything in Git; recorded demo | Rebuild from the README | 0, 7 |

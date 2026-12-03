# Operating model (stage 7 fills this in)

Who owns, approves and stops the digital workforce. This is the advisor half of the project:
the page a customer's management would read.

## Roles

| Role | Who (in the demo company) | Owns | May |
| --- | --- | --- | --- |
| Process owner | Head of field operations | The coverage process and its rules | Change rules, accept the value case |
| AI steward (agent owner) | One named person per agent | An agent's purpose, tools and test results | Request switch-on, pause, retire |
| Approver | Shift supervisor | Approvals for customer-facing and costly actions | Approve, reject with a reason |
| Platform admin | IT | The instance, roles and ACLs | Grant identities, flip the global switch |

## Lifecycle of an agent

Draft → approved (owner + process owner sign off, tests passed) → active → paused (switch, or
the circuit breaker from stage 9) → retired. Every move is a ledger row.

## Open questions

- Who may flip the global kill switch outside office hours?
- How often are agents reviewed, and by whom?

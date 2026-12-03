# Agenda

The living list of what's happening now. Claude updates it at the end of every session with
`/agenda`; Onni edits it whenever he likes. The build order and rules are in [PLAN.md](PLAN.md).

Last updated: 3.12.2026, at setup.

## Now

Stage 0, setup. The folder, docs and Claude Code setup are done; the rest of stage 0 waits on
the items below.

## Next

1. Finish stage 0: PDI, GitHub repo, SDK, an empty scoped app installed from the repo.
2. Stage 1 starts with the Visit table (extends task) and the absence flow.

## Before the Sofigate interview (Wed 9.12, 13:45)

Optional, if there are two free evenings: get the PDI, build the Visit table extending task and
one record-triggered flow. Then "I've started building it" is true, and you can talk about the
platform from your own hands. In the interview, present Vahtimestari as what you're building
next, never as finished (the 30-second Finnish pitch is in the proposal doc).

## Waiting on Onni

- [x] Unzip `vahtimestari-claude-setup.zip` (from the chat) into this folder, so `.claude/`
      (settings and the skills) sits next to CLAUDE.md. Remote tools can't write `.claude`.
- [x] ServiceNow Developer Program account and a PDI: dev495448, Brazil release; URL in `.env`.
- [x] First login to the PDI; time zone set to Europe/Helsinki.
- [ ] Keep the PDI's admin password in your password manager (never in the repo), and log in at
      least weekly so the instance isn't reclaimed.
- [ ] `git init`, first commit, public repo `onniytikka/vahtimestari`, push.
- [ ] Answer the open decisions below.

## Open decisions

| Decision | Options | Recommendation |
| --- | --- | --- |
| Language of the MCP bridge and test runner | TypeScript or Python | TypeScript: the same language as the SDK and Fluent code, the official MCP SDK is TypeScript-first, and job ads ask for it. Python is the safer choice if speed matters more. |
| Language of the app's UI | English or Finnish | English: Sofigate works in six countries and ServiceNow customers run in English. Demo people keep Finnish names. |
| License | MIT, or all rights reserved like Vuorovahti | MIT, like Monivahti: the project's point is a reusable kit, and stage 14 opens it up. |

## Log

- 3.12.2026: Proposal written (Claude doc). Repo skeleton, plan to stage 15 and Claude Code
  setup created in Personal projects.
- 3.12.2026: PDI dev495448 provisioned on the Brazil release (the current one; Australia is
  still offered). Build Agent, ServiceNow Studio and App Engine Studio come installed.
- 3.12.2026: First login; instance time zone Europe/Helsinki.

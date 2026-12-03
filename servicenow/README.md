# servicenow/

The scoped app, written with the ServiceNow SDK and Fluent, built and installed onto the PDI.
Empty until stage 0 is finished.

## Setting it up (stage 0)

1. Onni: a PDI on the latest release, its URL in `.env` (`SN_INSTANCE`).
2. Node.js LTS. The SDK is the npm package `@servicenow/sdk`; check the SDK docs for the Node
   version it needs.
3. `now-sdk auth` to connect to the PDI (Onni types the credentials himself).
4. `now-sdk init` here to create the app; it decides the scope prefix. Write the prefix into
   CLAUDE.md and ARCHITECTURE.md.
5. `now-sdk build` and `now-sdk install`; the empty app should appear on the instance.

Then fill in the "Commands" section of CLAUDE.md with what actually worked.

## What will live here

- Tables (Site, Worker, Visit, Absence, Coverage case; later Agent, Tool, Action, test results)
- Script includes (SubstituteRanker, Policy)
- The absence flow
- The gateway (Scripted REST API v1)
- ACLs and roles
- ATF tests
- The approver workspace and the portal item (stage 5)

Anything changed on the instance by hand (Studio, Table Builder) is synced back here before a
commit, so the repo is always the full truth.

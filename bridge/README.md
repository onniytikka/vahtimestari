# bridge/

The MCP bridge (stage 2): a small server that lets Claude, or any MCP client, use the gateway's
tools as one specific agent. Language: see decision 007 in docs/DECISIONS.md.

## What it does

- Reads the agent's instance URL and OAuth client credentials from `.env` (never committed).
- Gets a token with the client credentials grant; the gateway knows the agent from the token.
- Lists the gateway's tools (docs/ARCHITECTURE.md) as MCP tools with clear descriptions and
  input schemas.
- Passes each call through with a fresh idempotency key, and returns the gateway's answer as it
  is, including "waiting for approval" and refusals with their reasons.
- Holds no business logic. If a check is needed, it belongs in the gateway.

## Also here (stage 2)

- The rules-only agent: works through the same tools without a model.
- Tests against a fake gateway, so CI needs no instance.

## Using it from Claude

Claude Desktop and Claude Code both read MCP server settings; the exact config goes here once the
bridge runs. One config entry per agent identity.

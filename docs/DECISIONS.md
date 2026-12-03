# Decisions

One entry per decision that shapes the project: what, why, and what was given up. New entries go
at the bottom. Status is Accepted or Proposed (waiting for Onni).

## 001 The AI runs outside the instance (Accepted)

Free developer instances can't run Now Assist or AI Agent Studio ("cannot be activated on
Personal Developer Instances", community answer, June 2026). So the agent runs outside and comes
in through the gateway like any integration.
Given up: ServiceNow's own agent tooling until stage 13. Kept: the tools are platform-native, so a
native agent can use them later.

## 002 Code-first with the ServiceNow SDK and Fluent (Accepted)

The app lives as TypeScript in Git and is built and installed onto the PDI. PDIs are reclaimed
after 10 days without a login (if older than 90 days), so nothing may exist only on the
instance. Git also gives review, history and CI.
Given up: some speed of clicking things together in Studio. Changes made in Studio are synced
back to the source before committing.

## 003 One gateway is the only door (Accepted)

Agents call one versioned Scripted REST API; agent users can't touch tables. Every check
(identity, kill switch, policy) and every ledger row happens in one place.
Given up: the Table API's flexibility for agents, on purpose.

## 004 Own MCP bridge instead of MCP Server Console (Accepted)

ServiceNow's MCP Server Console and ready-made MCP servers need Now Assist licences. A small
bridge of our own exposes the gateway's tools to Claude or any MCP client, and shows the same
idea on a free instance.
Given up: the official product's governance features, which stage 13 adopts.

## 005 Rules decide, the model proposes (Accepted)

Eligibility, ranking and policy are deterministic and tested; the model picks among allowed
options and writes text. The demo works with the rules-only agent too.
Given up: letting the model "figure out" the rules, which would be harder to trust and test.

## 006 Fictional data, zero cost (Accepted)

Invented company and people (Finnish names), no real systems, no paid APIs, no card on file.
Claude runs through Onni's existing subscription.

## 007 Bridge and runner in TypeScript (Accepted 3.12.2026)

Same language as the Fluent code; the official MCP SDK is TypeScript-first; job ads ask for it.
Alternative: Python, Onni's strongest language.

## 008 English UI, Finnish demo names (Accepted 3.12.2026)

Sofigate works in six countries and ServiceNow customers run in English.
Alternative: Finnish UI like Vuorovahti.

## 009 MIT license (Accepted 3.12.2026)

Like Monivahti: the point is a reusable kit, and stage 14 opens it up.
Alternative: all rights reserved like Vuorovahti, while it's mainly for applications.

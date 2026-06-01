# AssistantMail

AssistantMail gives personal AI agents a real email address without giving up human control.

Every agent gets an inbox on [assistant-mail.ai](https://assistant-mail.ai), with approval controls, retention limits, spending guardrails, and auditability built in from the start.

## Why it exists

AI agents are increasingly useful for scheduling, support, research, and operations, but email is still one of the most powerful ways to reach people and systems. The problem is that normal email accounts were not designed for autonomous software.

AssistantMail is built around a simple idea: agents should be able to communicate by email, but only inside boundaries that the human owner defines.

## What makes it safe

- **Default-deny outbound** — agents can only email recipients you have explicitly approved and who have confirmed consent.
- **Automatic email expiry** — message content is deleted server-side after the retention window for your tier; no permanent archive by default.
- **Billing guardrails** — per-account send caps prevent a runaway agent from creating surprise costs.
- **Human-controlled policy** — owners stay in charge of who an agent can contact, how long data is retained, and how much it can send.
- **Audit visibility** — activity can be reviewed with logs that support accountability and debugging.

## How it fits into an agent stack

AssistantMail is intended for teams and individuals building agents that need a trustworthy communication channel for:

- inbox-based workflows
- confirmations and follow-ups
- customer and vendor coordination
- task completion that requires email as the final mile
- agent actions that need clear operational boundaries

## Design principles

- **Consent first** — no outreach without explicit approval and recipient confirmation.
- **Least privilege** — agents get only the email permissions they actually need.
- **Ephemeral by default** — keep sensitive message content for as little time as practical.
- **Operator visibility** — humans should be able to inspect usage, limits, and history.
- **Failure containment** — a bad prompt or broken agent should not become an unlimited communication or billing incident.

## Current focus

We are building the infrastructure layer for safe agent-native email: addresses, controls, retention, and policy enforcement that make autonomous messaging practical in the real world.

## Open source

- [assistantmail-mcp](https://github.com/AssistantMail/assistantmail-mcp) — MCP server for agents that need to send and receive email through AssistantMail.
- [assistantmail-skill](https://github.com/AssistantMail/assistantmail-skill) — Skill.md integration for clients such as OpenClaw and Claude.

If you are working on agent products that need email access with strong guardrails, AssistantMail is the layer we are building for that use case.
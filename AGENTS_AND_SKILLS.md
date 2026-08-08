# Agents & Skills

> **Not to be confused with `AGENTS.md`.** `AGENTS.md` is the constitution for the *coding assistant* (Cline/Roo) that builds this repo. This document indexes the AI agent(s) and skill(s) that are part of **TriageDesk's own runtime product** — the thing being built, not the tool building it.

## Custom Agent: Ticket Triage & Routing Agent

- **Definition:** [`agents/ticket-triage-agent.md`](./agents/ticket-triage-agent.md)
- **Role:** Classifies incoming tickets and drafts a grounded reply, escalating instead of guessing when confidence is low. Never sends anything — sending is a separate, human-gated action.
- **Why it's a genuine agent and not a single prompt call:** it runs a multi-step pipeline (safety screen → classify → conditional escalate → draft → grounding check), makes a routing decision at each step, and calls out to a shared multi-provider model router with fallback — not one static prompt-in/text-out call.

## Custom Skill: Input Safety & Grounding

- **Definition:** [`skills/input-safety-and-grounding/SKILL.md`](./skills/input-safety-and-grounding/SKILL.md)
- **Purpose:** A reusable step the agent above (and any future agent that touches ticket content) invokes to keep untrusted ticket text from being treated as instructions, and to keep drafted replies grounded only in real knowledge-base content.
- **Why it's a separate skill and not inlined into the agent:** it's invoked at two different points in the pipeline (pre-classification and post-draft grounding check) and is written to be reusable by any future agent that reads ticket or document content — e.g., if Epic 7 analytics or a Day-2 requirement adds a second agent, it calls this same skill rather than re-implementing the check.

## How They Connect to the Rest of the System

```
Ticket Triage Agent  ──uses──►  Input Safety & Grounding Skill
        │
        ├──calls──► AI Provider Router (ARCHITECTURE.md §6)
        │
        └──writes──► AuditLogEntry (every step, before proceeding)
```

Full pipeline detail, guardrails, and failure-mode handling live in the two linked files above — this document is the index the grading script and reviewers should start from.

## Extending This

If a Day-2 requirement calls for a second agent (e.g., an escalation-routing agent that assigns tickets to specific team members), add it under `agents/`, list it here following the same three headings (Definition / Role / Why it's a genuine agent), and reuse the Input Safety & Grounding skill wherever it touches ticket content rather than duplicating that logic.

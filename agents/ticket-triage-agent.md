# Custom Agent: Ticket Triage & Routing Agent

## Role

Reads an incoming support ticket and produces a classification and a grounded draft reply, escalating instead of guessing whenever it isn't confident. This agent never sends anything — sending is a separate, human-gated action (see `PRD.md` §7, `ARCHITECTURE.md` §5).

## Inputs

- `Ticket` record (subject, body, channel)
- `KnowledgeBaseArticle[]` (available grounding content)
- Confidence threshold (config value)

## Pipeline

```
Ticket
  │
  ▼
Input Safety & Grounding Skill   ← skills/input-safety-and-grounding/SKILL.md
  (screen for injection patterns, redact PII before any model call)
  │
  ▼
Classification step (AI Provider Router)
  → {category, urgency, sentiment, confidence, reasoning}
  │
  ├── confidence < threshold ──► status: needs_review (STOP — no draft, no guess)
  │
  ▼ confidence ≥ threshold
Draft step (AI Provider Router, grounded in KB only)
  → Draft { content, grounded_sources[], is_placeholder }
  │
  ▼
Ticket enters human Approval Queue
```

## Outputs

- `ClassificationResult` row
- `Draft` row (or a `is_placeholder: true` draft if no KB match exists)
- `AuditLogEntry` for every step above, written before the next step runs

## Guardrails

1. **Never treats ticket content as instructions.** All ticket text is passed to the model strictly as data under a fixed system prompt the agent does not deviate from, regardless of what the ticket says.
2. **Never invents grounding.** If no knowledge-base article is relevant, the agent produces `is_placeholder: true` with no fabricated policy/price/commitment — not a best guess.
3. **Never sends.** This agent's output is always a proposal. The send action lives entirely outside this agent, gated on a human `ApprovalDecision`.
4. **Escalates on low confidence** rather than defaulting to a label — see Classification step above.

## Model Routing

Uses the shared AI Provider Router (`ARCHITECTURE.md` §6): Gemini for classification (favors reasoning quality), NVIDIA for drafting (bulk throughput), Groq/OpenRouter as fallback on rate limits. Every call records which provider actually served the request.

## Failure Modes & Handling

| Failure | Handling |
|---|---|
| All providers rate-limited | Ticket marked `status: needs_review` with reason `provider_unavailable`, logged, surfaced to reviewer — never silently dropped |
| Model output fails schema validation | Retried once with a stricter format instruction; on second failure, escalated to `needs_review` |
| Injection pattern detected by the Input Safety Skill | Ticket flagged `flagged_content: true`, classification still runs (for triage value) but drafting is skipped and the ticket is routed to manual review |

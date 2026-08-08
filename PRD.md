# Product Requirements Document (PRD)

## TriageDesk — Agent-Driven Support Ticket Triage & Response Assistant

| | |
|---|---|
| **Track** | A — Business Process Automation |
| **Hackathon** | Deploy or Die (HowToAlgo × GDG on Campus KIIT) |
| **Document status** | v0.2 — revised |
| **Owner** | *[team name]* |
| **Last updated** | August 8, 2026 |
| **Position in the ADLC** | PRD → User Stories → Acceptance Criteria → **[this doc ends here]** → `ARCHITECTURE.md` → Tasks → Implementation → Testing → Deployment |

> **Track decision.** We're staying on **Track A**, building the support-ticket-triage workflow specifically. The scope-management concern that pushes teams toward Track B/C is real, but it's addressed here by keeping v1 deliberately narrow (Section 3) rather than by switching tracks — a tightly-scoped Track A product with a genuine human-approval gate and a real audit trail is a stronger, more differentiated submission than a broader Track B/C tool built in the same time. If your team decides to pivot, the Problem/Product/Users/Acceptance-Criteria structure below still applies — only Sections 2–6 need to change.

---

## 1. Problem

**Who has the problem?** Support teams (and, in a hackathon context, any small ops team) that field a steady stream of inbound tickets — billing questions, technical issues, account requests — where most tickets are repetitive but a wrong or hallucinated reply is costly.

**What exactly is painful?**
- Reading and categorizing every ticket by hand is slow and repetitive.
- Drafting a reply from scratch for common issues wastes time that should go to genuinely hard cases.
- Existing "AI auto-responder" tools either require no human check (risky — wrong or invented answers go straight to the customer) or require a human to do 100% of the work anyway (no time saved).

**Why existing solutions aren't enough:** Fully autonomous auto-responders fail the trust bar — they can hallucinate policy details or mis-handle an angry/urgent customer with no one catching it before it's sent. Fully manual triage doesn't scale. Neither gives you a *visible, auditable* record of why a given reply was sent, which is what both real support operations and this hackathon's judging criteria actually require.

## 2. Product

**What are we building?** TriageDesk: a system that ingests support tickets, classifies them, drafts a grounded reply, and puts every draft in front of a human before anything is sent — with a complete, replayable audit trail of every automated step and every human decision.

**What is the core workflow?**

```
Ticket arrives → Agent classifies (category, urgency, confidence)
              → Agent drafts a reply, grounded in a knowledge base
              → Human reviews in an approval queue
              → Approve / Edit+Approve / Reject
              → Only on approval: reply is sent
              → Every step above is logged, in order, and viewable per ticket
```

Full technical design (stack, data model, component diagram, provider routing) lives in `ARCHITECTURE.md` — this document defines *what* must be true of the product, not *how* it's implemented.

## 3. Scope — v1 Goals and Explicit Non-Goals

**In scope (v1):**
- Ticket ingestion via web form and CSV import.
- Automatic classification (category, urgency, sentiment, confidence).
- Automatic draft generation, grounded only in a provided knowledge base.
- A human approval queue: approve as-is / edit-then-approve / reject.
- A per-ticket audit trail covering every automated step and every human decision.
- Escalation of low-confidence or suspicious (possible prompt-injection) tickets to manual handling instead of a silent default.

**Out of scope (v1) — explicitly deferred, not forgotten:**
- Multi-channel ingestion (phone, chat widget, social media).
- Auto-send under any circumstance, regardless of confidence.
- Multi-language support (English only).
- Model fine-tuning.
- Full auth/SSO (a single shared reviewer login is acceptable for the demo).
- Analytics dashboards beyond what's needed to show the audit trail.
- Real customer data or real PII anywhere in the system — all demo data is synthetic (see `ARCHITECTURE.md`, Security).

## 4. Users

| Persona | Who they are | What they can do |
|---|---|---|
| **Support Agent (Reviewer)** | Reviews drafted replies | View queue, open a ticket, see classification + reasoning + draft, approve / edit+approve / reject |
| **Ops Lead** | Wants system-wide visibility | Everything a Reviewer can do, plus open the audit trail for any ticket (including rejected/escalated ones) |
| **Customer** *(indirect)* | Submits the ticket | Submits via form/CSV only; never interacts with the agent directly; only ever receives a human-approved reply |

## 5. Core User Flow (detailed)

1. Ticket submitted (web form or CSV row) → stored, `status: new`.
2. Classification runs → `{category, urgency, sentiment, confidence, reasoning}` attached to the ticket.
3. If confidence is below threshold → `status: needs_review`, prioritized in queue, **no draft is auto-generated as if it were routine**.
4. If confidence is sufficient → draft reply generated, grounded in knowledge base content only; no KB match → placeholder requesting a human draft, not an invented answer.
5. Ticket enters the approval queue, sorted by urgency.
6. Reviewer takes one action: **Approve** (send as-is) / **Edit + Approve** (send edited version, both versions kept) / **Reject** (returns to queue with a reason, not sent).
7. Only on Approve or Edit+Approve: reply is marked sent (simulated send acceptable for the demo) and `status: resolved`.
8. Every transition in steps 1–7 is written to an append-only audit log entry before the next step is allowed to proceed.

## 6. Functional Requirements — User Stories & Acceptance Criteria

Priority: **P0** = required for Day 1 gate · **P1** = should have · **P2** = stretch

### Epic 1 — Ticket Ingestion (P0)

**US-1.1** As a Support Agent, I want tickets submitted via a web form to enter the system automatically, so I don't manually create records.
- *Given* a valid submission, *when* saved, *then* it appears in the queue as `status: new` within seconds.
- *Given* a submission missing required fields, *when* submitted, *then* it's rejected with a visible validation error — never silently dropped.

**US-1.2** As an Ops Lead, I want to bulk-import a CSV of sample tickets, so I can demo and test with realistic volume.
- *Given* a CSV with expected columns, *when* imported, *then* each row becomes a ticket linked to its import batch.

### Epic 2 — Classification & Triage (P0)

**US-2.1** As the system, I want to classify each ticket's category, urgency, and confidence, so reviewers can prioritize.
- *Given* ticket text, *when* classified, *then* the ticket is tagged `category`, `urgency`, `confidence` (0–1).
- *Given* confidence is below threshold, *when* saved, *then* the ticket is flagged `needs_review: true` — never silently defaulted.

**US-2.2** As a Support Agent, I want to see *why* a ticket was classified as it was, so I can trust or override it quickly.
- *Given* a classified ticket, *when* opened, *then* the model's stated reasoning is shown alongside the label.

### Epic 3 — Draft Response Generation (P0)

**US-3.1** As the system, I want to draft a reply grounded only in the internal knowledge base, so reviewers start from a useful, trustworthy draft.
- *Given* a classified ticket, *when* a draft is generated, *then* it references only provided KB content — no invented policy, price, or commitment.
- *Given* no relevant KB content exists, *when* drafting, *then* the system outputs a "needs human draft" placeholder instead of guessing.

### Epic 4 — Human Approval Queue (P0)

**US-4.1** As a Support Agent, I want a queue sorted by urgency, so I address the most important tickets first.
- *Given* mixed-urgency tickets, *when* the queue loads, *then* high-urgency items are visually distinct and listed first.

**US-4.2** As a Support Agent, I want to approve, edit-then-approve, or reject a draft, so nothing reaches a customer without my decision.
- *Given* a draft, *when* I Approve, *then* it's marked sent and the ticket closes.
- *Given* a draft, *when* I edit and approve, *then* both the original AI draft and my final edited version are stored.
- *Given* a draft, *when* I reject, *then* the ticket returns to the queue with a reason and is not sent.
- *Given* any approval action, *when* repeated (retry/double-click), *then* it cannot cause a duplicate send (idempotent).

### Epic 5 — Audit Trail & Traceability (P0 — this is the hackathon's core "what good looks like" bar)

**US-5.1** As an Ops Lead or judge, I want to open any ticket and see a full timeline of every automated step and human decision, so I can verify nothing happened silently.
- *Given* a resolved ticket, *when* its history is viewed, *then* I see, in order with timestamps: ingestion, classification + confidence, draft generation, reviewer identity, reviewer decision, final sent content.
- *Given* an AI step ran, *when* logged, *then* the entry records which model/provider produced it.

**US-5.2** As an Ops Lead, I want escalated and rejected tickets to be just as traceable as approved ones, so failure cases aren't hidden.
- *Given* a ticket was escalated or rejected, *when* viewed, *then* the reason is recorded, not just the outcome.

### Epic 6 — Escalation & Exception Handling (P1)

**US-6.1** As the system, I want to escalate ambiguous or low-confidence tickets, so a human — not the model — makes the final call.
- *Given* confidence below threshold, *when* processed, *then* the ticket routes to a "needs attention" view rather than getting a default guess.

**US-6.2** As a Support Agent, I want tickets whose content resembles an instruction-override attempt to be flagged, so the agent never treats ticket text as anything other than data.
- *Given* ticket text matching an injection pattern, *when* classified, *then* it's flagged `flagged_content: true` for manual review, and no automated step follows any instruction embedded in the ticket.

### Epic 7 — Stretch (P2)

- Metrics view: tickets processed, average time-to-approval, escalation rate.
- Reviewer edit-rate / rejection-rate signal — a proxy for catching approval-fatigue "rubber-stamping."
- Multi-reviewer assignment.

## 7. Human-in-the-Loop Policy

| Action | Autonomy |
|---|---|
| Classify | Automatic |
| Draft reply | Automatic |
| **Send to customer** | **Always requires human approval — no exceptions, regardless of confidence** |
| Escalate | Automatic, and cannot be silently dismissed by the system |

Gating only the irreversible step (send) — rather than every classification — avoids approval fatigue while still guaranteeing a human approves every decision that actually matters.

## 8. Success Metrics

**Product-level**, tested against a small (~15–20 ticket) golden set:
- Classification accuracy vs. labeled set.
- % of tickets correctly escalated when they should be.
- Zero duplicate sends under repeated/retry testing.

**Rubric alignment:**

| Judged area | Weight | Served by |
|---|---|---|
| Specification & Architecture | 25% | This document's explicit scope/non-goals, epics with testable acceptance criteria |
| Working Software & Delivery | 30% | P0 epics 1–5 define the minimum demoable end-to-end path |
| Agent Engineering & Code Quality | 30% | Escalation logic, injection-awareness (US-6.2), custom agent/skill (`AGENTS_AND_SKILLS.md`) |
| Testing & Verification | 15% | Given/When/Then criteria map directly to Playwright test cases |

## 9. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Reviewer rubber-stamps everything | Approval only gates the irreversible "send" step; queue stays small |
| Model invents policy details | Draft grounded only in KB content; no match → placeholder, not invention |
| Ticket content attempts prompt injection | Treated as data always; pattern flagging routes to manual review |
| Free-tier LLM rate limits stall the demo | Multi-provider fallback chain (see `ARCHITECTURE.md`) |
| Day 2 surprise requirement breaks existing flow | Ingest/classify/draft/approve/log kept as separate, independently testable units |

## 10. Assumptions & Constraints

- Team of 3–4, single-day build, free-tier LLM backends only.
- "Sending" a reply may be simulated (logged as sent) rather than requiring a live email/helpdesk integration.
- Public GitHub repo; green CI/CD is a hard gate for being scored at all.

## 11. Open Questions

- Live send integration vs. simulated send for the demo?
- Source of knowledge-base content — real docs, or synthetic ones written for the demo?
- Exact confidence threshold for auto-classify vs. escalate — set once we see real model behavior on the golden set.

## 12. Glossary

- **Golden set:** small, hand-labeled sample tickets used to measure accuracy.
- **HITL:** human-in-the-loop — a person must act before a consequential step executes.
- **Idempotency key:** a token that prevents the same action (e.g., "send reply") from executing twice.

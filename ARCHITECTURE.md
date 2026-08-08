# Architecture Document — TriageDesk

| | |
|---|---|
| **Status** | v0.1 |
| **Last updated** | August 8, 2026 |
| **Companion docs** | `PRD.md` (what/why) · `AGENTS.md` (coding-agent rules) · `AGENTS_AND_SKILLS.md` (product's own agent/skill) |

> **Stack assumption flagged.** This doc assumes **Next.js 14 (TypeScript, App Router)** for frontend + API routes, **SQLite via Prisma** for storage, and **Playwright + Vitest** for testing — a stack chosen for hackathon speed (single deploy target, zero external DB service, native Playwright support). Swap freely; the component boundaries and data model below hold regardless of stack. If you swap, update this section and `.github/workflows/ci.yml` in the same commit.

## 1. Overview

TriageDesk ingests support tickets, classifies and drafts a reply automatically, and requires a human to approve before anything is sent. The architecture is built around one non-negotiable constraint from the PRD: **every automated step must be logged before the next step runs**, so any ticket's full decision history can be reconstructed after the fact.

## 2. Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 14 (App Router, TypeScript) | One deploy target for UI + API, fast to build |
| Backend | Next.js API routes (or a small Express service if the team splits frontend/backend) | Avoids a second service for a 1-day build |
| Database | SQLite via Prisma ORM | Zero setup, file-based, trivial in CI; swap `DATABASE_URL` for Postgres later with no code change |
| AI providers | NVIDIA Build, Google AI Studio (Gemini), Groq, OpenRouter — all OpenAI-compatible endpoints | Free tiers, per the hackathon's rate-limit survival guidance |
| Testing | Vitest (unit), Playwright (E2E) | Native to the Node/TS stack |
| Lint/format | ESLint + Prettier, TypeScript strict mode | Required for Agent Engineering & Code Quality scoring |
| CI/CD | GitHub Actions | Required gate |

## 3. High-Level Component Diagram

```
 ┌────────────────────┐        ┌──────────────────────────┐
 │  Web Form / CSV     │        │       Reviewer UI          │
 │  (ticket ingestion) │        │   (approval queue)         │
 └─────────┬───────────┘        └─────────────┬─────────────┘
           │                                    ▲
           ▼                                    │
 ┌─────────────────────────────────────────────────────────┐
 │                     Ingestion API                          │
 └─────────┬───────────────────────────────────────────────┘
           │
           ▼
 ┌─────────────────────────────────────────────────────────┐
 │              Ticket Triage & Routing Agent                 │
 │  (agents/ticket-triage-agent.md — see AGENTS_AND_SKILLS.md)│
 │                                                              │
 │  1. Input Safety & Grounding Skill                          │
 │     (screen for injection patterns, strip/flag PII)        │
 │  2. Classification step  → AI Provider Router               │
 │  3. Draft step (grounded in KB) → AI Provider Router        │
 └─────────┬───────────────────────────────────┬─────────────┘
           │                                     │
           ▼                                     ▼
 ┌──────────────────┐                  ┌──────────────────────┐
 │   Audit Log        │◄────every step──│   AI Provider Router   │
 │  (append-only)     │                 │ Gemini → NVIDIA →      │
 └──────────────────┘                  │ Groq → OpenRouter      │
           ▲                            └──────────────────────┘
           │
 ┌─────────┴───────────┐
 │  Approval Decision    │◄── Reviewer action (approve/edit/reject)
 │  → Send Service        │
 │  (simulated send)      │
 └───────────────────────┘
```

## 4. Data Model

```
Ticket
  id            string (pk)
  subject       string
  body          text
  channel       enum(form, csv_import)
  status        enum(new, needs_review, in_review, resolved, rejected)
  submitted_at  datetime

ClassificationResult
  id            string (pk)
  ticket_id     fk → Ticket
  category      string
  urgency       enum(low, medium, high)
  sentiment     string
  confidence    float (0–1)
  reasoning     text
  model_used    string
  created_at    datetime

Draft
  id                string (pk)
  ticket_id         fk → Ticket
  content           text
  grounded_sources  string[]        -- KB article ids used, empty if placeholder
  is_placeholder    boolean
  model_used        string
  created_at        datetime

ApprovalDecision
  id             string (pk)
  ticket_id      fk → Ticket
  reviewer_id    fk → Reviewer
  decision       enum(approve, edit_approve, reject)
  final_content  text (nullable if rejected)
  reason         text (nullable)
  idempotency_key string (unique)
  created_at     datetime

AuditLogEntry
  id          string (pk)
  ticket_id   fk → Ticket
  step        string        -- e.g. "ingested", "classified", "drafted", "flagged", "reviewed", "sent"
  actor       enum(system, human)
  payload     json           -- full input/output snapshot for that step
  created_at  datetime

KnowledgeBaseArticle
  id       string (pk)
  title    string
  content  text
  tags     string[]

Reviewer
  id     string (pk)
  name   string
  role   enum(agent, ops_lead)
```

The `AuditLogEntry` table is the backbone of the "traceable and auditable" requirement — every other table can theoretically be reconstructed from it. Nothing writes to `ApprovalDecision` or triggers a send without a corresponding `AuditLogEntry` in the same transaction.

## 5. Data Flow (technical view of PRD Section 5)

1. `POST /api/tickets` (form) or `POST /api/tickets/import` (CSV) → row created, `AuditLogEntry(step: "ingested")` written.
2. Background job / immediate call → Ticket Triage Agent classification step → `ClassificationResult` row + `AuditLogEntry(step: "classified")`.
3. If `confidence < THRESHOLD` → `status: needs_review`, `AuditLogEntry(step: "flagged_low_confidence")`, **no draft step runs automatically**.
4. Else → Input Safety & Grounding Skill runs on the ticket body before drafting (see `skills/input-safety-and-grounding/SKILL.md`) → Draft step → `Draft` row + `AuditLogEntry(step: "drafted")`.
5. `GET /api/queue` → Reviewer UI, sorted by urgency.
6. `POST /api/tickets/:id/decision` with an idempotency key → `ApprovalDecision` row + `AuditLogEntry(step: "reviewed")`.
7. On approve/edit_approve only → Send Service fires (simulated) → `AuditLogEntry(step: "sent")` → `status: resolved`.
8. `GET /api/tickets/:id/history` → returns all `AuditLogEntry` rows for that ticket, ordered by `created_at` — this is the endpoint a judge or Ops Lead uses to verify nothing happened silently.

## 6. AI Provider Routing

A single `callModel(step, payload)` interface abstracts the provider so business logic never hardcodes one vendor:

```
Router order: Gemini (planning/classification, quality-sensitive) 
           → NVIDIA (bulk drafting)
           → Groq (fast fallback on 429)
           → OpenRouter (final fallback)
```

Every call logs which provider/model actually served the request in the corresponding `AuditLogEntry.payload`, so provider fallback is itself auditable, not invisible.

## 7. Security & Guardrails

- **Untrusted input:** ticket body/subject is only ever passed as *data* in the model call, never concatenated into system/instruction text. The Input Safety & Grounding Skill screens for injection-style patterns before classification runs (US-6.2).
- **No real PII/secrets to third-party AI providers:** all demo data is synthetic; `.env` (real keys) is git-ignored, only `.env.example` is committed.
- **Idempotency:** `ApprovalDecision.idempotency_key` is unique-constrained — a retried request cannot create a second send.
- **Least privilege:** the classification step and the send step are separate functions with separate permissions; a classification call cannot itself trigger a send.

## 8. Extensibility (Day 2 readiness)

Ingestion, classification, drafting, approval, and logging are separate modules communicating through the `AuditLogEntry`-backed API, not through shared in-memory state. A new Day-2 requirement should be addable as a new module or a new step in the existing pipeline (e.g., a new channel plugs into the same Ingestion API contract; a new approval rule plugs into the existing `ApprovalDecision` flow) rather than requiring changes across the whole codebase.

## 9. Deployment / Running the Demo

- Local: `npm install && npx prisma migrate dev && npm run dev`
- Tests: `npm run test:unit` and `npm run test:e2e` (Playwright)
- CI: see `.github/workflows/ci.yml` — lint → typecheck → build → unit tests → Playwright E2E → upload Playwright report artifact
- No external services required for the demo; SQLite file ships with the repo (seed script provided) so a judge can clone and run without provisioning a database.

## 10. Testing Strategy (summary — detail in CI)

- Unit tests cover the classification threshold logic, idempotency enforcement, and the grounding fallback (no KB match → placeholder, never invention).
- One Playwright E2E test covers the full PRD core flow end to end: submit ticket → agent classifies + drafts → reviewer approves → ticket resolved → audit history is retrievable and complete.

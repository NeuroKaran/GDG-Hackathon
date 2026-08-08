# TriageDesk

Agent-driven support-ticket triage and response assistant, built for **Track A: Business Process Automation** at the *Deploy or Die* hackathon (HowToAlgo × GDG on Campus KIIT).

TriageDesk ingests support tickets, classifies them, drafts a grounded reply — and never sends anything without a human approving it first. Every automated step and every human decision is logged and viewable, per ticket, from ingestion to send.

## Why this exists

Support triage is repetitive but a wrong or hallucinated reply is costly. TriageDesk automates the repetitive parts (reading, classifying, drafting) while keeping a human in control of the one step that matters most — see [`PRD.md`](./PRD.md) for the full problem statement and scope.

## Documentation Map

This repo follows the Agent-Driven Lifecycle (ADLC): spec → stories → acceptance criteria → architecture → tasks → implementation → testing → deployment.

| Doc | What it covers |
|---|---|
| [`PRD.md`](./PRD.md) | Problem, product, users, scope, user stories & acceptance criteria |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | Tech stack, data model, component diagram, data flow, security |
| [`AGENTS.md`](./AGENTS.md) | Rules the AI coding agent (Cline/Roo) follows while building this repo |
| [`AGENTS_AND_SKILLS.md`](./AGENTS_AND_SKILLS.md) | The product's own custom AI agent and skill (not the coding assistant) |

## Core Flow

```
Ticket in → Agent classifies → Agent drafts (grounded in KB) → Human reviews
          → Approve / Edit+Approve / Reject → Only on approval: sent
          → Every step logged and viewable per ticket
```

## Tech Stack

- Next.js 14 (TypeScript, App Router) — frontend + API routes
- SQLite via Prisma — zero-setup local data store
- NVIDIA Build / Google AI Studio (Gemini) / Groq / OpenRouter — multi-provider AI backend with fallback
- Vitest (unit) + Playwright (E2E)
- ESLint + Prettier
- GitHub Actions CI/CD

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full rationale and diagram.

## Getting Started

### Prerequisites

- Node.js LTS, Git
- API keys for at least one AI provider (NVIDIA Build and/or Google AI Studio recommended — see Quick Reference in the hackathon deck)

### Setup

```bash
git clone <this-repo-url>
cd triagedesk
cp .env.example .env    # fill in your own API keys — never commit .env
npm install
npx prisma migrate dev
npm run db:seed         # loads sample tickets + a small knowledge base
npm run dev
```

### Testing

```bash
npm run lint
npm run typecheck
npm run test:unit
npx playwright install --with-deps
npm run test:e2e
```

CI runs all of the above on every push — see [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

## Project Structure

```
triagedesk/
├── README.md
├── PRD.md
├── ARCHITECTURE.md
├── AGENTS.md
├── AGENTS_AND_SKILLS.md
├── agents/
│   └── ticket-triage-agent.md
├── skills/
│   └── input-safety-and-grounding/
│       └── SKILL.md
├── src/                # application code
├── tests/              # unit + Playwright tests
├── .github/workflows/
│   └── ci.yml
├── .env.example
└── package.json
```

## Team

*[team name, members]*

## License

*[choose one, e.g. MIT]*

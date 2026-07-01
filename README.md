# teach-intent

A self-contained course on **Intent-Driven Development (IDD)** — the methodology for building production financial web applications on AWS with clarity, traceability, and AI-agent compatibility.

Built around a real example: an Alpaca brokerage dashboard with live portfolio tracking, positions, and order management.

---

## What you'll learn

Ten lessons that build one on top of the other:

| # | Lesson | What it produces |
|---|--------|-----------------|
| 1 | [IDD Overview](lessons/0001-idd-overview.html) | Intent Document for the Alpaca dashboard |
| 2 | [Architecture Decision Records](lessons/0002-architecture-decision-records.html) | ADR-001 (AWS vs Azure), ADR-002 (WebSocket vs REST) |
| 3 | [API Design Documents](lessons/0003-api-design-documents.html) | OpenAPI 3.1 spec, RFC 9457 errors, idempotency |
| 4 | [Security Intent Document](lessons/0004-security-intent-document.html) | STRIDE grid, 4 trust boundaries, Secrets Manager pattern |
| 5 | [Data Model Document](lessons/0005-data-model-document.html) | Aurora + DynamoDB schema, financial precision rules |
| 6 | [Project Structure + CLAUDE.md](lessons/0006-project-structure-and-claude-md.html) | Working CLAUDE.md for AI agents |
| 7 | [Infrastructure as Code](lessons/0007-infrastructure-as-code.html) | AWS CDK stack with ADR traceability |
| 8 | [Testing the Spec](lessons/0008-testing-the-spec.html) | Unit → contract (Schemathesis) → integration tests |
| 9 | [Runbook](lessons/0009-runbook.html) | CloudWatch alarms, 4 incident playbooks |
| 10 | [Capstone + Cheat Sheet](lessons/0010-capstone.html) | Price Alerts feature end-to-end, IDD cheat sheet |

---

## Reference materials

| File | Purpose |
|------|---------|
| [`reference/openapi-alpaca-financial-app.yaml`](reference/openapi-alpaca-financial-app.yaml) | Working OpenAPI 3.1 spec — portfolio, positions, orders |
| [`reference/adr-template.html`](reference/adr-template.html) | Blank ADR template (6-section format) |
| [`reference/security-intent-template.html`](reference/security-intent-template.html) | Blank Security Intent Document with STRIDE table |
| [`reference/data-model-template.html`](reference/data-model-template.html) | Blank Data Model template |
| [`reference/claude-md-template.html`](reference/claude-md-template.html) | Blank CLAUDE.md template (7 sections) |
| [`reference/glossary.html`](reference/glossary.html) | IDD, financial, and cloud architecture terms |

---

## Key rules covered

The course grounds these rules in real examples — not just stated as facts:

- `NUMERIC(19,4)` for money, `NUMERIC(19,8)` for quantities — never `FLOAT`
- All API monetary fields as `type: string, format: decimal` — IEEE 754 cannot represent `0.10` exactly
- `audit_events` is append-only — `INSERT` permission only, no `UPDATE` or `DELETE`, ever
- Alpaca API keys in Secrets Manager only — never in Lambda environment variables
- `TIMESTAMPTZ` (UTC) everywhere — no naive datetimes
- OpenAPI spec is the contract — divergence is a bug, not acceptable drift
- CLAUDE.md under 100 lines — pointers to `docs/`, not content summaries

---

## Stack the course builds toward

| Layer | Technology | Decided in |
|-------|-----------|------------|
| Cloud | AWS | ADR-001 |
| Backend | Python Lambda + API Gateway WebSocket | ADR-001, ADR-002 |
| Auth | AWS Cognito (JWT, 1h tokens) | ADR-003 |
| Primary DB | Aurora Serverless v2 (PostgreSQL) | ADR-004 |
| Price cache | DynamoDB (ephemeral, TTL) | ADR-004 |
| Secrets | AWS Secrets Manager | Security Intent |
| IaC | AWS CDK (Python) | Lesson 7 |

---

## How to use this repo

The lessons are standalone HTML files — open them in a browser. Each lesson links to the next and to the reference documents. Start at Lesson 1 and follow the links, or jump to any lesson directly.

The `CLAUDE.md` at the root is a working example of the agent context file taught in Lesson 6.

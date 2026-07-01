# Alpaca Financial Dashboard — Agent Context

## What This Project Is
A financial web application built on AWS that wraps the Alpaca brokerage API.
It displays real-time portfolio value, open positions with live P&L, and allows
order placement. Single-user (paper trading first, live trading later).

**Mission:** `MISSION.md`

---

## Stack
| Layer | Technology | Decision |
|---|---|---|
| Cloud | AWS (not Azure) | ADR-001 |
| Backend | Python Lambda + API Gateway WebSocket | ADR-001, ADR-002 |
| Frontend | React (TypeScript) | — |
| Auth | AWS Cognito (JWT, 1h tokens) | ADR-003 |
| Primary DB | Aurora Serverless v2 (PostgreSQL-compatible) | ADR-004 |
| Price cache | DynamoDB (ephemeral, TTL) | ADR-004 |
| Secrets | AWS Secrets Manager (never env vars) | Security Intent |
| IaC | AWS CDK (Python) | — |

---

## Document Index — Read Before Changing Anything
| Document | Location | Read when… |
|---|---|---|
| Intent Document | `docs/intent/INT-001-portfolio-dashboard.md` | Starting any feature work |
| All ADRs | `docs/adr/` | Making any architectural change |
| OpenAPI spec | `docs/api/openapi-v1.yaml` | Changing any endpoint |
| Security Intent | `docs/security/security-intent-001.md` | Touching auth, secrets, logging, IAM |
| Data Model | `docs/data-model/data-model-001.md` | Changing any database schema |

---

## Critical Rules — Never Violate These

1. **No secrets in environment variables.** Alpaca API keys live in Secrets Manager only.
   Retrieve at runtime: `secretsmanager.get_secret_value(SecretId='alpaca/finapp/keys')`.

2. **Never UPDATE or DELETE `audit_events`.** It is append-only. The Lambda role has
   INSERT permission only on this table — by design.

3. **Use `NUMERIC(19,4)` for money, `NUMERIC(19,8)` for quantities. Never FLOAT.**
   In Python use `decimal.Decimal`, never `float`, for any financial calculation.

4. **Never log the `Authorization` header or Alpaca key values.**
   Add a CloudWatch Logs Insights alert if the string `APCA-API-KEY-ID` appears in logs.

5. **The OpenAPI spec is the contract.** If implementation diverges from `openapi-v1.yaml`,
   update the spec first and treat divergence as a bug, not acceptable drift.

6. **All timestamps use `TIMESTAMPTZ` (UTC).** No naive datetimes anywhere in the stack.

---

## Development Commands
```bash
# Install dependencies
pip install -r requirements.txt
npm install --prefix frontend

# Run backend locally (SAM CLI)
sam local start-api --env-vars env.local.json

# Run frontend
npm run dev --prefix frontend

# Run tests
pytest tests/ -v
npm test --prefix frontend

# Deploy (staging)
cdk deploy --context env=staging
```

---

## Conventions
- API error responses use RFC 9457 Problem Details format (see `openapi-v1.yaml` → `ProblemDetail` schema)
- UUIDs for all primary keys — generated server-side with `uuid.uuid4()`
- The `orders.id` column doubles as the API idempotency key
- `positions` and `portfolio_summary` are never persisted — fetched live from Alpaca each request
- DynamoDB `price_cache` uses single-table design: `pk = "SYMBOL#AAPL"`
- Feature branches: `feat/INT-001-*` — prefix with the Intent Document number

---

## What This App Does NOT Do (Scope Boundaries)
- No options trading (equity only, v1)
- No historical P&L charts (next iteration)
- No order placement from the dashboard in v1 (display only for initial release)
- No multi-account support
- No real-money trading until security review sign-off

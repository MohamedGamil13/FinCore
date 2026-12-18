# FinCore — Payment Processing Engine, Double-Entry Ledger & Reconciliation Platform

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?logo=microsoftsqlserver)](https://www.microsoft.com/en-us/sql-server)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**FinCore** is a production-oriented backend payment processing engine inspired by platforms like Stripe and Paymob. Built as a **Modular Monolith** with **C#, ASP.NET Core, Entity Framework Core, and SQL Server**, it accepts payment requests from merchants, integrates with an external Payment Service Provider (simulated), records every movement of money in an **immutable double-entry ledger**, and verifies financial accuracy through **three-way reconciliation**.

> **Disclaimer:** FinCore is a controlled simulation platform using synthetic data and a built-in provider simulator. It does not process real money, connect to real banks, or store real cardholder data (PAN/CVV/PIN).

---

## Core Guarantees

Every architectural decision in FinCore serves three promises:
1. **Never lose money** — every accepted payment is durably recorded, even if the server crashes mid-request.
2. **Never create money** — every journal entry balances strictly (`Debits == Credits`).
3. **Never charge twice** — retries, duplicate webhooks, and race conditions cannot move money more than once.

### The Five Golden Invariants
- Sum of all debits equals sum of all credits, per journal entry and globally.
- Ledger rows are never updated or deleted — corrections are new reversing entries.
- A payment moves only along legal finite state-machine transitions.
- The same `Idempotency-Key` + same payload returns the same result, exactly once.
- Every external fact (webhook, provider report) is persisted raw before it is interpreted.

---

## Architecture Overview

FinCore follows a **Modular Monolith** architecture with clean layering, designed to preserve strict module boundaries without paying the operational cost of distributed microservices prematurely.

```text
FinCore/
├── src/
│   ├── FinCore.Domain/              # Zero-dependency entities, Value Objects (Money), State Machine, invariants
│   ├── FinCore.Application/         # Use cases, orchestration, FluentValidation, module contracts
│   ├── FinCore.Infrastructure/      # EF Core, SQL Server, Outbox/Inbox, Polly provider client, caching
│   ├── FinCore.Api/                 # ASP.NET Core Web API (/api/v1/...), middlewares, Swagger
│   ├── FinCore.Workers/             # Background workers (Outbox, Webhooks, Sweepers, Integrity, Reconciliation)
│   └── FinCore.ProviderSimulator/   # Separate ASP.NET service simulating PSP latency, timeouts, and chaos
├── tests/
│   ├── FinCore.UnitTests/           # Domain rules, Money, Fees, State Machine, Property-based tests (FsCheck)
│   └── FinCore.IntegrationTests/    # Real SQL Server via Testcontainers, concurrency, and failure-mode tests
└── docker-compose.yml               # Full local stack: API, Workers, Simulator, SQL Server, Seq, Prometheus, Grafana
```

### Key Architectural Decisions
| Decision | Choice | Why |
| :--- | :--- | :--- |
| **Style** | Modular Monolith | Avoids premature distributed transaction pain while keeping clear extraction boundaries |
| **Money Representation** | `long` minor units (piasters) + ISO-4217 code | Exact arithmetic with zero floating-point rounding drift (`250.00 EGP` → `25000`) |
| **Identifiers** | Internal `Guid` + public prefixed IDs (`pay_...`, `mer_...`) | Safe to expose externally and prevents enumeration |
| **Time** | `DateTimeOffset` in UTC only | Prevents timezone bugs across settlement cut-offs |
| **Errors** | RFC 7807 `ProblemDetails` with stable `code` field | Clients can branch reliably on error codes |
| **Concurrency** | `rowversion` optimistic concurrency + DB constraints | Database acts as the final line of defense |

---

## Key Features

- **Payment Lifecycle & State Machine:** Controlled transitions (`Created → Processing → Authorized → Captured → PartiallyRefunded / Refunded / Settled`) with an append-only `PaymentStatusHistory` audit table.
- **Idempotency Engine:** Insert-first `Idempotency-Key` enforcement guarded by unique DB indexes and SHA-256 request fingerprinting, safely handling 50+ parallel identical retries.
- **Immutable Double-Entry Ledger:** Append-only `JournalEntries` and `JournalLines` enforced by SQL `DENY UPDATE/DELETE` permissions and triggers, with a **SHA-256 hash chain** (`PrevHash` → `EntryHash`) for tamper detection and `AccountBalances` projections.
- **Refunds & Reversals:** Partial and full refunds implemented strictly as balanced reversing journal entries (never deletions).
- **Resilient Provider Integration & Simulator:** Separate PSP simulator with configurable chaos (`tok_success`, `tok_decline_insufficient_funds`, `tok_timeout`, `tok_success_no_response`), wrapped with **Polly** (timeout, retry with backoff/jitter, circuit breaker) and the **Two-Transaction Pattern** to handle unknown outcomes safely.
- **Secure Webhooks & Transactional Outbox:** Inbound provider webhooks verified via **HMAC-SHA256** with timestamp replay protection and deduplication. Outbound merchant webhooks delivered reliably via the **Outbox Pattern** with exponential backoff, SSRF protection, and Dead-Letter Queue (DLQ) fallback.
- **Three-Way Reconciliation Engine:** Matches internal ledger records against provider settlement CSV reports and bank statements, detecting discrepancies (`MISSING_AT_PROVIDER`, `MISSING_INTERNALLY`, `AMOUNT_MISMATCH`, `STATUS_MISMATCH`, `DUPLICATE`, `FEE_MISMATCH`, `TIMING`, `BATCH_TOTAL_MISMATCH`) and resolving them via adjusting journal entries.
- **Background Workers:** Lease-based workers (`OutboxDispatcher`, `InboundWebhookProcessor`, `StuckPaymentSweeper`, `IdempotencyKeyCleanup`, `LedgerIntegrityJob`, `DailyReconciliationScheduler`) coordinated with SQL Server `sp_getapplock`.
- **Security & Observability:** Hashed API keys (`fc_live_...`), EF Core global query filters for tenant isolation (`404` on foreign resources), Maker-Checker approval workflow, append-only `AuditLogs`, structured logging with **Serilog**, and **OpenTelemetry** metrics/traces for Prometheus & Grafana.

---

## Tech Stack

- **Backend:** C#, .NET 8, ASP.NET Core Web API, Entity Framework Core 8, FluentValidation, Polly
- **Database:** SQL Server 2022
- **Testing:** xUnit, FluentAssertions, Testcontainers, FsCheck, k6 (load testing)
- **Observability:** Serilog, Seq, OpenTelemetry, Prometheus, Grafana
- **DevOps:** Docker, Docker Compose, GitHub Actions

---

## Getting Started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Run with Docker Compose
```bash
git clone [https://github.com/MohamedGamil13/FinCore.git](https://github.com/MohamedGamil13/FinCore.git)
cd FinCore
cp .env.example .env
docker compose up --build
```

Once healthy, access:
- **API & Swagger UI:** `http://localhost:5000/swagger`
- **Provider Simulator:** `http://localhost:5001/swagger`
- **Seq (Structured Logs):** `http://localhost:5341`
- **Grafana (Metrics & Dashboards):** `http://localhost:3000`
- **Health Checks:** `/health/live` and `/health/ready`

### Quick API Flow Example
```http
# 1. Create a payment (idempotent)
POST /api/v1/payments
X-Api-Key: fc_live_...
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{
  "amount": 25000,
  "currency": "EGP",
  "customerId": "cus_8H2K...",
  "description": "Order #1042"
}

# 2. Confirm with the simulated provider
POST /api/v1/payments/pay_01J9Z.../confirm
X-Api-Key: fc_live_...
Content-Type: application/json

{ "paymentMethodToken": "tok_success" }

# 3. Capture funds (posts balanced double-entry journal entry atomically)
POST /api/v1/payments/pay_01J9Z.../capture
X-Api-Key: fc_live_...
Content-Type: application/json

{ "amount": 25000 }
```

---

## Implementation Roadmap (10 Phases)
1. **Foundation & Payment API** — Money value object, aggregates, merchant auth
2. **Idempotency & Lifecycle State Machine** — Safe retries, legal transitions, history
3. **Double-Entry Ledger Core** — Chart of accounts, journal entries, trial balance
4. **Ledger Immutability, Reversals & Balances** — Append-only triggers, SHA-256 hash chain, refunds
5. **Payment Provider Simulator & Timeouts** — Unreliable PSPs, unknown outcomes, Polly
6. **Webhook Ingestion & Outbox Pattern** — HMAC signatures, deduplication, reliable publishing
7. **Reconciliation Engine & Discrepancy Detection** — Three-way matching & adjustments
8. **Background Workers, Retries & Caching** — Leases, backoff, DLQ, safe caching rules
9. **Security & Observability** — Tenant isolation, Maker-Checker, Audit logs, OpenTelemetry
10. **Docker, CI/CD & Production Readiness** — Containers, pipelines, load & chaos tests

---

## Author
**Mohamed Gamil** — Backend Software Engineer (.NET / Flutter)
- GitHub: [@MohamedGamil13](https://github.com/MohamedGamil13)
- LinkedIn: [mohamedgamil13](https://www.linkedin.com/in/mohamedgamil13/)
- Portfolio: [mohamedgamil13.github.io](https://mohamedgamil13.github.io)

## License
This project is licensed under the MIT License.

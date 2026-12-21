# Ledger Lab

Portfolio project: money transfers with an event-sourced ledger.
Two backends (ledger-py, ledger-py-rust) MUST expose the same API contract
and produce byte-identical results. ledger-bench compares them.

## Non-negotiables

- Spec first. No code without an approved spec/ticket.
- CQRS + event sourcing; events are append-only and versioned.
- Every command is idempotent (Idempotency-Key header).
- Money is integer cents. Never floats.
- Shared contracts live in ledger-bench/contracts (OpenAPI + event schemas).
- Tests: pytest, fast and deterministic; stubs for external deps.
- Stack: Python 3.12+, FastAPI, async, uv; React + TypeScript frontend;
  Postgres; docker-compose for local runs.

## Fees are fictional, US-style

ACH, same-day ACH, domestic/international wire, card, instant/RTP.

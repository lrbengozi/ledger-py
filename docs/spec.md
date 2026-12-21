# ledger-py spec

Status: **draft, for review**. Once merged, it is the source for `[shared]` and `[py]` implementation tickets.

ledger-py is the whole Ledger Lab application: money transfers on an event-sourced (CQRS), double-entry ledger, served by FastAPI. It is the **reference implementation**: it regenerates the goldens (ADR 0005), and ledger-py-rust installs it unchanged and swaps only the replay engine (ADR 0004). Everything in this spec therefore runs in **both** backends.

**Where the shared material lives:** contracts, the glossary and the ADRs are in [ledger-bench](https://github.com/lrbengozi/ledger-bench): `contracts/`, `GLOSSARY.md`, `docs/adr/0001`–`0005`, and the bench spec `docs/spec.md`. This spec cites them and doesn't copy them. Glossary terms are used exactly as defined there.

Sources: the wayfinder map ([ledger-bench#1](https://github.com/lrbengozi/ledger-bench/issues/1)) and its closed tickets' resolution comments, cited as `(#n)` (all in ledger-bench). Anything the map left undecided is in [§17 Open questions](#17-open-questions) and is not filled in silently.

## 1. Scope

In scope: customers, USD customer accounts, deposits, fee quotes, outbound transfers on `ACH_STANDARD` and `CARD_PUSH`, the transfer lifecycle driven by a rail simulator, the inline daily-limit check, idempotent commands, the Postgres event store and asynchronous projections, projection rebuild through a pluggable replay engine (Python implementation here), admin endpoints, minimal OpenTelemetry.

Out of scope (map): auth, real rails, FX and non-USD, other rails, account closing, EOD settlement and reconciliation, batch risk rescreen, inline rules other than the daily limit, ACH R10/60-day returns and reversals, event streaming, real deploys.

## 2. Package, runtime and configuration

- Python 3.12+, FastAPI, async, `uv`. Package `ledger_py`. psycopg 3 for Postgres 17.
- Released at git tags; ledger-py-rust installs an exact tag (ADR 0004).
- `ledger-bench.ref` at the repo root pins the ledger-bench commit whose contracts and goldens this version implements (ADR 0005). The app loads fee schedules, the holiday calendar and the risk limits from that ledger-bench ref; how they get into the package or image is OQ-S21.
- Settings (environment):

| Setting | Values | Notes |
|---|---|---|
| `LEDGER_REPLAY_ENGINE` | `python` (default) \| `rust` | chosen from the `ledger_py.replay_engines` entry-point group (ADR 0004) |
| `LEDGER_PROFILE` | `demo` \| `golden` \| `bench` | clock and simulator mode (§6.4); the setting's name is drafted here |
| `OTEL_SDK_DISABLED` | `true` in measured bench runs | §15 |
| DB DSN, pool size, uvicorn workers (4 in the bench) | | see ledger-bench spec §5.2 |

## 3. Domain model

Defined by #2 (with the 2026-12-21 re-scope) and ADR 0001.

### 3.1 Accounts

The ledger is the bank's own books. Each account has a class and a normal side.

| Kind | Class (normal side) | Key |
|---|---|---|
| Customer account | liability (CR) | its UUID; one customer owns one or more; USD only; one state, Open |
| Rail clearing | liability (CR) | `CLEARING:ACH:USD`, `CLEARING:CARD:USD` |
| Rail settlement | asset (DR) | `SETTLEMENT:ACH:USD`, `SETTLEMENT:CARD:USD` |
| Fee revenue | income (CR) | `FEE_REVENUE:USD` |

Internal accounts have fixed codes and exist from the start (no event opens them). The rail segment of the code is `ACH`/`CARD`, not the rail enum (`ACH_STANDARD`/`CARD_PUSH`): see the ledger-bench spec §14.

### 3.2 Postings by moment

| Moment | Event (stream) | Postings | Hold |
|---|---|---|---|
| Deposit | `DepositReceived` (account) | DR `SETTLEMENT:ACH:USD` / CR customer (amount) | — |
| Request | `TransferRequested` (transfer) + `HoldPlaced` (account) | none | place amount + fee |
| Cancel | `TransferCancelled` (transfer) + `HoldReleased{cancelled}` (account) | none | release |
| Submission | `TransferSubmitted` (transfer) + `AccountDebited` (account) | DR customer (amount + fee) / CR `CLEARING:<R>:USD` (amount) / CR `FEE_REVENUE:USD` (fee) | released in the same event |
| Settlement | `TransferSettled` (transfer) | DR `CLEARING:<R>:USD` / CR `SETTLEMENT:<R>:USD` (amount) | — |
| Rejection (from Submitted) | `TransferRejected` (transfer) + `AccountCredited{rejection}` + `AccountCredited{fee_refund}` (account) | DR `CLEARING:<R>:USD` / CR customer (amount); DR `FEE_REVENUE:USD` / CR customer (fee) | — |
| Return (ACH, from Settled) | `TransferReturned` (transfer) + `AccountCredited{return}` + `AccountCredited{fee_refund}` (account) | DR `SETTLEMENT:ACH:USD` / CR customer (amount); DR `FEE_REVENUE:USD` / CR customer (fee) | — |

- The fee is never 0 under the 2026-12-01 schedule (ACH 25¢, card min 50¢). If a future schedule yields 0, the fee posting is left out and `fee_refund` is not appended (#2).
- The fee refund is appended only when the transfer's rule has `refund_fee_on_return_or_rejection: true` (both rails in 2026-12-01). Which rule applies is the one pinned on `TransferRequested`.
- Where the return entry lives (only on `AccountCredited{return}`, or also on `TransferReturned` as #8 lists) is **OQ-S1**. The contracts are drafted with it only on `AccountCredited`, so it is never counted twice.

### 3.3 Holds and contention (ADR 0001)

- Holds are memo reservations on the customer account's stream, never postings. The hold id is the transfer id.
- **Available balance** = ledger balance − active holds; it never goes negative.
- Holds and debits are appended to the account's stream under optimistic concurrency, so two concurrent transfers can never reserve the same money.
- **Nothing is written per internal account on the request path.** Internal postings exist only inside entry events on transfer or account streams. Internal balances are asynchronous projections with no balance check and any sign.

## 4. Invariants

**Write-time rules** (a command that would break one is rejected and writes no event) (#2):

1. Every entry has ≥ 2 postings, and debits = credits per currency.
2. Each posting's currency equals its account's currency; every amount is a positive integer in cents.
3. Entries and postings are immutable; a correction is a new entry.
4. A customer account's available balance is never negative (optimistic concurrency on its stream). Ledger balance ≥ available balance ≥ 0 follows.
5. Only customer accounts take holds; a hold amount is positive; a hold is released exactly once, at submission or on cancel.
6. A customer account is debited only by a submission entry, and credited only by deposits, rejections, returns and fee refunds.

**Audit checks** (computed from projections; run on every golden; never on the request path) (#2, #17):

- A1. The ledger sums to 0 per currency.
- A2. A finished transfer leaves its rail clearing account net 0.
- A3. Every active hold belongs to a transfer that has not been submitted.

## 5. Commands

Every command runs in **one short Postgres transaction** that appends to every stream it touches, updates `account_state` when it touches an account, and inserts the `idempotency_keys` row (#7, #8, #10). Bodies and responses are in `contracts/openapi.yaml`.

| Command | Checks (in order) | Appends |
|---|---|---|
| `POST /customers` | validation | `CustomerRegistered` |
| `POST /accounts` | validation; customer exists (OQ-S9); currency USD | `AccountOpened{daily_limit}` from `contracts/risk/limits.json` |
| `POST /deposits` | validation; account exists; amount limits (OQ-S11) | `DepositReceived{entry}` |
| `POST /fee-quotes` | validation; rail amount limits | nothing (no key, no transaction) |
| `POST /transfers` | validation (incl. beneficiary shape matches rail) → rail amount limits (`amount-out-of-range`) → daily limit (`daily-limit-exceeded`) → available balance ≥ amount + fee (`insufficient-available-balance`) | `TransferRequested` + `HoldPlaced` |
| `POST /transfers/{id}/cancel` | exists; status is Pending (else 409 `invalid-status-transition`) | `TransferCancelled` + `HoldReleased{cancelled}` |
| `POST /admin/rail-simulator/tick` | profile is not `bench` (else 404); `as_of` not before the clock (else 409, OQ-S10) | see §6.3 |
| `POST /admin/projections/rebuild` | projection names known | a job (§11.4) |

- A refused transfer is **never created**: 422, no events, but the response is stored for idempotent replay (#3, #7, #14).
- **Optimistic concurrency:** an append that hits `unique (stream_id, stream_version)` or an `account_state` version mismatch is retried server-side up to **3 times**, re-running the checks against fresh state. After that: 409 `concurrency-conflict` (#9). The retry backoff is unspecified (OQ-S20).
- Command responses come from the write model, not projections (#9).
- `TransferRequested` stores, computed on the command side (ADR 0002): `fee`, `fee_schedule_version`, `fee_rule` (OQ-S18), `business_date` (the America/New_York date of `occurred_at`), and `expected_submission_at` (§6.2). `HoldPlaced` stores `amount` (amount + fee), `transfer_amount`, and `limit_date`.

## 6. Transfer lifecycle and rail simulator (#3, #26)

### 6.1 Statuses

```
            cancel                         rail rejects
PENDING ───────────▶ CANCELLED   SUBMITTED ────────────▶ REJECTED
   │                                  │
   │ rail simulator: submission       │ rail simulator: settlement
   ▼                                  ▼
SUBMITTED                          SETTLED ──(ACH only)──▶ RETURNED
```

Card transfers are final: never returned, no recall. Return codes are `R03` and `R04` only.

### 6.2 Timing (fictional)

| Rail | Submission | Settlement |
|---|---|---|
| `ACH_STANDARD` | at the **16:00 ET** cutoff on a business date; a transfer requested after the cutoff or on a non-business date waits for the next business date's cutoff (boundary: OQ-S6) | **08:30 ET** on the next business date after submission |
| `CARD_PUSH` | on the next tick (`expected_submission_at` value: OQ-S3) | on the first tick ≥ 30 min after submission |

- Business dates: weekdays in America/New_York minus `contracts/calendar/holidays.json` (#13).
- `expected_submission_at` is stored on `TransferRequested`; `expected_settlement_at` on `TransferSubmitted` (ADR 0002).
- **Scripted outcomes** from the beneficiary (#3): ACH account number ending `0003` → returned R03, `0004` → returned R04, `9999` → rejected; card number ending `0002` → rejected; anything else settles.
- **Rejection** happens at "submission + 1 tick"; **returns** happen 1 business day after settlement. Neither is given as a time of day, and neither is stored on an event (OQ-S4).

### 6.3 The rail simulator

- An in-process component with its own clock. `tick {as_of}` moves it to `as_of` and applies every transition due up to then, **in time order, then transfer-id order** (#3). Each transition is its own command transaction with the appends in §3.2.
- The `occurred_at` of a simulator-driven event (its due time, or the tick's `as_of`) is OQ-S2. So are its envelope `metadata` values (OQ-S8).
- Response: the transitions applied, in order (`TickResult` in the contract).
- The simulator finds due transfers from the write side (it must not depend on eventually consistent projections). How it finds them (a query over `events`, or a write-model table) is OQ-S22.

### 6.4 Clock and profiles

| Profile | Clock | Simulator | Tick endpoint |
|---|---|---|---|
| `demo` | settable; tick advances it to `as_of`, forward only | a background loop ticks by real elapsed time every few seconds | enabled |
| `golden` | seeded, stepping `FixedClock`; tick advances it, forward only | ticks only by script | enabled |
| `bench` | system UTC clock | off | 404 |

## 7. Fees (#4)

- Schedules: `contracts/fee-schedules/<version>.json`, immutable; schema `contracts/fee-schedule.schema.json`. In force: the latest `effective_from` ≤ the injected clock.
- `variable = (amount * bps + 5_000) // 10_000` (integer half-up; amounts are always positive). `fee = clamp(fixed + variable, min, max)`, where an absent term is 0 and an absent bound is skipped. Round once, before the clamp. No `Decimal`, no floats.
- Rail amount limits come from the rule's `min_amount`/`max_amount` → 422 `amount-out-of-range`.
- The fee function must pass `contracts/fee-schedules/test-vectors.json`.
- A **fee quote** runs the same function and returns `{fee, schedule_version}`, pinning nothing.
- The fee is computed once at request and never recomputed.

## 8. Daily limit (#14)

- The only inline risk check, synchronous on `POST /transfers`.
- Per **customer account**, all rails combined. Default 1,000,000 cents, copied to `AccountOpened.daily_limit`.
- Counts transfer **amounts** (fees excluded) of transfers requested on the same `limit_date`: the America/New_York calendar date of the request's `occurred_at`, every day of the week.
- Cancellation (`HoldReleased`) and rejection (`AccountCredited{rejection}`, which carries `limit_date`) give the amount back. Returns don't.
- Guarded by the same optimistic-concurrency append as the hold, through `account_state`'s daily usage.
- Breach: 422 `daily-limit-exceeded` with `{limit, used, requested, limit_date}`; no event; response stored for replay.
- `GET /accounts/{id}` reports usage for today's `limit_date` by the injected clock.

## 9. Idempotency (#7)

- Required on every state-changing `POST` (including admin); missing → 400 `idempotency-key-missing`. Exempt: fee quote and `GET`s. Key: 1–255 printable ASCII.
- Scope `(method, route template, key)`. Fingerprint: SHA-256 of JCS(`{path_params, body}`).
- Same key, different fingerprint → 422 `idempotency-key-reused`.
- The `idempotency_keys` row (scope, key, fingerprint, response status, response body, created_at) is inserted **in the command's transaction**. Business rejections write the row and no events.
- A concurrent duplicate blocks on the unique index with `lock_timeout = 2s`. On the first commit it replays; on timeout → 409 `idempotency-key-in-flight`, `Retry-After: 1`.
- Stored: 2xx and business rejections (`amount-out-of-range`, `insufficient-available-balance`, `daily-limit-exceeded`, `invalid-status-transition`). Not stored: malformed requests (400, 422 `validation-failed`) and 5xx.
- Replay: same status, byte-identical body, original `Location`, `Idempotent-Replayed: true`.
- Retention 24 h from `created_at` by the injected clock; an expired row is treated as absent and purged by a periodic delete (cadence: OQ-S16).

## 10. Event store (#10, ADR 0003)

```sql
create table events (
  global_position bigint generated always as identity primary key,
  stream_id       text        not null,
  stream_version  int         not null,
  event_id        uuid        not null unique,
  type            text        not null,
  schema_version  int         not null,
  data            jsonb       not null,
  metadata        jsonb       not null,
  occurred_at     timestamptz not null,
  recorded_at     timestamptz not null default now(),
  tx_id           xid8        not null default pg_current_xact_id(),
  unique (stream_id, stream_version)
);
```

- Envelope and payloads: `contracts/events/envelope.schema.json` and `<Type>.v<N>.schema.json`. Stream ids are `customer-<uuid>`, `account-<uuid>`, `transfer-<uuid>`; `stream_version` is 1-based.
- **`account_state`** (write-model cache, one row per customer account): version, ledger balance, active holds, daily usage. It is updated in the command transaction with a version check and can be rebuilt from the account stream. It is the customer account's own row, so it doesn't conflict with ADR 0001.
- Other write-side tables: `idempotency_keys` (§9), projector checkpoints (§11), jobs (§11.4).
- Command transactions must stay short: a long transaction holds back every projector (ADR 0003).
- Indexes beyond the ones above (for example on `stream_id` for loads) are implementation choices.

## 11. Projections, projectors and rebuild

### 11.1 Projections

Projections are derived only from events (ADR 0002). The set implied by the API and the audit checks:

- account balances (customer and internal), for `GET /accounts*` and A1/A2;
- active holds, for available balance and A3;
- daily-limit usage per account and `limit_date`, for `GET /accounts/{id}`;
- transfers with status history, for `GET /transfers*`, with filters on `account_id` and `status` and a total order `(occurred_at, id)` descending for keyset pagination;
- customers (no endpoint reads them yet).

The exact tables, columns and primary keys, which become the golden dump format and what the Rust engine must write, are **OQ-S5**. Projection names in `POST /admin/projections/rebuild` are these table names.

### 11.2 Reducer rules (ADR 0002)

- Reducers read **nothing but events**: no clock, random numbers, id generation, time zone, calendar or fee schedule. Every derived value comes from an event field.
- Events are consumed in `global_position` order, after upcasting to the current schema version.
- Every projection dump is sorted by primary key. Every list endpoint has a total order with an id tie-breaker.

### 11.3 Live projectors (ADR 0003)

- Asynchronous, one projector per projection, each with a checkpoint row.
- Read `WHERE global_position > checkpoint AND tx_id < pg_snapshot_xmin(pg_current_snapshot())`, so a late-committing lower position is never skipped.
- Uses the same reducers as the Python replay engine.
- Where projectors run with 4 uvicorn workers, and their polling interval, are OQ-S12 and OQ-S16.
- `GET`s read projections and are documented as eventually consistent.

### 11.4 Rebuild

- `POST /admin/projections/rebuild {projections: "all" | [names]}` → **202** with a job; `GET /admin/jobs/{id}` → status and `RebuildMetrics` (#9).
- Steps (#10, #12):
  1. Python computes `up_to_position` with the ADR 0003 visibility guard.
  2. The selected `ReplayEngine` replays events up to that position into `<projection>__rebuild` shadow tables.
  3. Python, in one transaction, pauses the live projector, rename-swaps the tables and sets the checkpoint to `up_to_position`. The live projector then resumes from there.
- The API keeps serving during a rebuild: the engine runs on a worker thread and releases the GIL (Rust) (#12).
- Job state must be visible to any worker, so it is stored in Postgres. The jobs table shape, and what a second rebuild request gets while one runs, are OQ-S12.
- `RebuildMetrics` (same shape from both engines): `engine`, `events`, `up_to_position`, `wall_ns`, `cpu_user_ns`, `cpu_sys_ns` (`getrusage`, which includes Rust/rayon threads), `peak_rss_bytes`, `events_per_s`, `phases_ns {read, decode, reduce, write}`. The engine returns wall time, event count and phases; Python adds `getrusage` and peak RSS.

### 11.5 The `ReplayEngine` Protocol (ADR 0004, #11, #12)

```python
class ReplayEngine(Protocol):
    name: str  # "python" | "rust"
    def rebuild(self, dsn: str, projections: Sequence[str], up_to_position: int) -> Mapping[str, object]:
        """Replay events 1..up_to_position from Postgres, write <projection>__rebuild tables,
        return {"wall_ns", "events", "phases_ns": {"read","decode","reduce","write"}}."""
```

- Engines are discovered through the `ledger_py.replay_engines` entry-point group and selected by `LEDGER_REPLAY_ENGINE`. ledger-py registers `python`.
- **Python engine:** psycopg 3 `COPY` to read in `global_position` order, decode, upcast, reduce with the live projectors' reducers, single-threaded, then binary `COPY FROM STDIN` into the shadow tables.
- The engine never computes the range and never swaps. Range selection and swap are shared code.
- Upcasters exist in Python and in Rust. Both are tested against `contracts/events/upcast-fixtures/`. None exist at v1.
- Who creates the shadow tables (the engine, or Python before calling it) is OQ-S23. The ledger-py-rust spec depends on it.

## 12. Determinism (#13, ADR 0002)

- **Clock:** an injected `Clock`. Production: system UTC. Goldens and tests: a seeded, stepping `FixedClock`. Timestamps are UTC RFC 3339 with exactly 6 fractional digits and `Z`.
- **Ids:** UUIDv7 from an injected `IdGenerator`. Production: OS RNG. Goldens: timestamp from the injected clock, random bits from `random.Random(seed)`. Hold id = transfer id. Entry ids come from the generator on the command side. Reducers never generate ids.
- **Stored derived values:** fee, schedule version, `business_date`, `limit_date`, expected submission and settlement times, entry postings.
- **Canonical JSON:** RFC 8785 (JCS) for idempotency fingerprints, golden dumps and event payload comparison. No floats in payloads.
- **Calendar:** `America/New_York`; business days = weekdays minus `contracts/calendar/holidays.json`. Only command-side code reads it.
- Golden scenarios run commands sequentially.

## 13. HTTP API

`ledger-bench/contracts/openapi.yaml` is normative. Summary (#9):

- `/v1` JSON endpoints: customers, accounts (list/one), deposits, fee quotes, transfers (create, list, one, cancel), admin tick, admin rebuild, admin jobs, `/health`, `/info`.
- `/info` returns `{backend, version, replay_engine}`. How the app knows to report `ledger-py-rust` is OQ-S19.
- Errors: RFC 9457 `application/problem+json`, `type = https://ledger-bench.example/problems/<code>`, with `title`, `status`, `detail`, `instance`, `code` and per-code extensions. Codes: 400 `malformed-request`, `idempotency-key-missing`; 404 `not-found`; 409 `invalid-status-transition`, `idempotency-key-in-flight`, `concurrency-conflict`; 422 `validation-failed` (with `errors[]`), `amount-out-of-range`, `insufficient-available-balance`, `daily-limit-exceeded`, `idempotency-key-reused`.
- Pagination: keyset, opaque cursor, `limit` default 50, max 200; `{data, next_cursor}`; newest first by `(occurred_at, id)` descending.
- CORS for the frontend: OQ-S14.

## 14. Concurrency summary

| Contended thing | Guard |
|---|---|
| a customer account's money and daily usage | optimistic concurrency on the account stream + `account_state` version; 3 server-side retries |
| a transfer's status | optimistic concurrency on the transfer stream (cancel vs submission race → one wins, the other gets `invalid-status-transition` after retry) |
| duplicate requests | `idempotency_keys` unique index, 2 s lock timeout |
| internal accounts | nothing on the request path (ADR 0001) |
| projector ordering | `tx_id` visibility guard (ADR 0003) |

## 15. Observability (#27)

- FastAPI and psycopg OpenTelemetry auto-instrumentation: one server span per request with DB child spans.
- One manual span `command.<Name>` around each command transaction.
- One histogram `ledger.rebuild.duration` (seconds) with attributes `engine` (`python`|`rust`), `projections`, `events`, recorded from `RebuildMetrics`.
- OTLP export to the `otel-collector` in compose (JSON files). No dashboards.
- `OTEL_SDK_DISABLED=true` in measured bench runs. The Rust engine emits no OTel.

## 16. Tests and CI (#17, #24, ADR 0005)

- pytest, fast and deterministic, stubs for external dependencies (AGENTS.md).
- **Required checks on every PR:**
  - pytest;
  - every emitted event validates against `contracts/events` at the pinned ref;
  - OpenAPI conformance against `contracts/openapi.yaml`;
  - **golden replay** with the Python engine on the `small` corpus at `ledger-bench.ref`, by calling ledger-bench's reusable `golden.yml`;
  - the contract smoke layer (what it compares against: ledger-bench spec OQ-B3);
  - audit checks A1–A3.
- **Not blocking:**
  - nightly `medium` corpus (`schedule` + `workflow_dispatch`);
  - **mutmut** weekly + `workflow_dispatch` over the fee function, the daily-limit check and the projection reducers, with targets 90% / 90% / 80%, the score per module in the job summary and an artifact. Never a required check.
  - A failed scheduled run, or a score below target, opens or updates one `needs-triage` issue.
- Fee tests include `contracts/fee-schedules/test-vectors.json`.
- Concurrency tests (outcome-based, not byte-compared): two concurrent transfers over the same money (one wins), concurrent duplicate keys (one transfer, one replay or 409 in-flight), cancel racing submission.

## 17. Open questions

Each needs a decision before the tickets it affects are `ready-for-agent`. Ids are shared with the ledger-bench and ledger-py-rust specs.

| Id | Question | Affects |
|---|---|---|
| OQ-S1 | `TransferReturned` has an `entry` in #8, and so does `AccountCredited{return}`. One of them must not post, or the return counts twice. Drafted: the entry is **only** on `AccountCredited{return}`, as the customer-credits-on-account-stream rule in #3 implies. Confirm. | events, reducers |
| OQ-S2 | `occurred_at` of simulator-driven events: the transition's due time (for example 16:00 ET cutoff) or the tick's `as_of`? This matters for status history timestamps and for the card "≥ 30 min after submission" rule. | §6.3 |
| OQ-S3 | `expected_submission_at` for `CARD_PUSH`, where submission is "on the next tick". Proposal: the request's `occurred_at` (due at once, applied at the next tick). | §6.2, `TransferRequested` |
| OQ-S4 | When exactly rejections ("submission + 1 tick") and returns ("1 business day after settlement") are due, as times. Should those due times be stored on events (`TransferSubmitted`/`TransferSettled`), as ADR 0002 suggests for derived times? | §6.2, events |
| OQ-S5 | The projection set: table names, columns, primary keys and dump format. | §11.1, goldens, Rust engine |
| OQ-S6 | ACH cutoff boundary: is a request at exactly 16:00:00.000000 ET in today's batch or the next? | §6.2 |
| OQ-S7 | `TransferRejected.reason` values (the scripted rejection needs one). | events |
| OQ-S8 | Envelope `metadata` semantics: what `correlation_id` and `causation_id` hold for API commands and for simulator transitions, and the `idempotency_key` of simulator-driven events (the tick's key? null?). Drafted as nullable strings. | events |
| OQ-S9 | A body that names a missing resource (`customer_id` on `POST /accounts`, `account_id` on deposits and transfers): 404 `not-found` or 422 `validation-failed`? Is that response stored for replay? | §5 |
| OQ-S10 | The problem code for a tick with `as_of` in the past (409). None of the #9 codes fits. | §5, openapi |
| OQ-S11 | Deposit amount limits (ACH rail limits? none?). | §5 |
| OQ-S12 | Process model with 4 uvicorn workers: where live projectors and the rail simulator's demo loop run (one leader? a separate process?), the jobs table, and the response to a second rebuild while one runs (409? queued?). | §6, §11 |
| OQ-S13 | Card numbers: stored and returned in full, or masked in responses/projections? (Fictional data, but it shapes the contract.) | openapi, events |
| OQ-S14 | CORS for the frontend: allowed origins, and exposing `Idempotent-Replayed` and `Location`. | §13 |
| OQ-S15 | During a bench rebuild, is the live projector running (idle, since templates are caught up) or stopped? | §11.4, bench |
| OQ-S16 | Projector polling interval, idempotency purge cadence. | §9, §11.3 |
| OQ-S17 | The fee schedule's `effective_from` (drafted as midnight New York, 2026-12-01). The golden clock must start after it. | contracts |
| OQ-S18 | #4 says the rule applied is stored on the request event; #8's payload omits it. Drafted as optional `fee_rule` on `TransferRequested`. | events |
| OQ-S19 | How `/info.backend` is set (`ledger-py` vs `ledger-py-rust`): derived from the engine, or an env var set by the ledger-py-rust Dockerfile? | §13 |
| OQ-S20 | Backoff between the 3 optimistic-concurrency retries. | §5 |
| OQ-S21 | How fee schedules, the calendar and limits reach the app at the pinned ref (vendored at build time, a git submodule, a package?). | §2 |
| OQ-S22 | How the simulator finds due transfers on the write side. | §6.3 |
| OQ-S23 | Who creates the `<projection>__rebuild` tables, and from what DDL, so both engines write identical schemas. | §11.5, Rust |

Small doc fixes found while writing (in ledger-bench, not decisions): glossary/invariant 5 still say a hold is released "on cancel/rejection", but rejection is now only from Submitted, after the hold is gone. Audit checks are said to run in "golden tests and EOD", but EOD is out of scope.

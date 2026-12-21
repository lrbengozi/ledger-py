# ledger-py spec

Status: **draft, for review**. Once merged, it is the source for `[shared]` and `[py]` implementation tickets.

ledger-py is the whole Ledger Lab application: money transfers on an event-sourced (CQRS), double-entry ledger, served by FastAPI. It is the **reference implementation**: it regenerates the goldens (ADR 0005), and ledger-py-rust installs it unchanged and swaps only the replay engine (ADR 0004). Everything in this spec therefore runs in **both** backends.

**Where the shared material lives:** contracts, the glossary and the ADRs are in [ledger-bench](https://github.com/lrbengozi/ledger-bench): `contracts/`, `GLOSSARY.md`, `docs/adr/0001`–`0006`, and the bench spec `docs/spec.md`. This spec cites them and doesn't copy them. Glossary terms are used exactly as defined there.

Sources: the wayfinder map ([ledger-bench#1](https://github.com/lrbengozi/ledger-bench/issues/1)) and its closed tickets' resolution comments, cited as `(#n)` (all in ledger-bench). Points the map left open were decided while writing this spec, by the user or on the agent's recommendation. Each one is marked _(decided in spec)_ and listed in [§17](#17-decided-in-spec).

## 1. Scope

In scope:

- customers, USD customer accounts, deposits, fee quotes;
- outbound transfers on `ACH_STANDARD` and `CARD_PUSH`, with their lifecycle driven by a rail simulator;
- the inline daily-limit check and idempotent commands;
- the Postgres event store, asynchronous projections, and projection rebuild through a pluggable replay engine (the Python implementation lives here);
- admin endpoints and minimal OpenTelemetry.

Out of scope (map): auth, real rails, FX and non-USD, other rails, account closing, EOD settlement and reconciliation, batch risk rescreen, inline rules other than the daily limit, ACH R10/60-day returns and reversals, event streaming, real deploys.

## 2. Package, processes and configuration

- Python 3.12+, FastAPI, async, `uv`. Package `ledger_py`. psycopg 3 for Postgres 17.
- Released at semver git tags `vX.Y.Z`. ledger-py-rust installs an exact tag (ADR 0004).
- **`ledger-bench.ref`** at the repo root pins the ledger-bench commit whose contracts and goldens this version implements (ADR 0005).
- **Vendored contracts** _(decided in spec)_:
  - The runtime contract files are committed under `src/ledger_py/contracts/` and shipped as package data: fee schedules, `calendar/holidays.json`, `risk/limits.json` and the event schemas.
  - A required CI check fails if they differ from `contracts/` at `ledger-bench.ref`. `make sync-contracts` refreshes them.
  - Goldens are **not** vendored; CI reads them at the pin (ADR 0005).
- **Processes** (ADR 0006): one CLI, `ledger-py`, with these commands:

| Command | What it runs |
|---|---|
| `ledger-py serve` | uvicorn with N workers (4 in the bench); HTTP only |
| `ledger-py worker` | one process: live projectors, rebuild jobs, the demo auto-tick, the idempotency purge |
| `ledger-py migrate` | plain SQL migrations in `src/ledger_py/migrations/`, applied in order and recorded in `schema_migrations` |
| `ledger-py rebuild --projections all` | a rebuild run in the foreground through the same code as a job (used by goldens; prints `RebuildMetrics` as JSON) |

- **Settings** (environment):

| Setting | Values | Notes |
|---|---|---|
| `LEDGER_REPLAY_ENGINE` | `python` (default) \| `rust` | from the `ledger_py.replay_engines` entry-point group (ADR 0004) |
| `LEDGER_BACKEND_NAME` | `ledger-py` (default) \| `ledger-py-rust` | reported by `/info`; the ledger-py-rust image sets it _(decided in spec)_ |
| `LEDGER_PROFILE` | `demo` \| `golden` \| `bench` | clock and simulator mode (§6.4) |
| `LEDGER_CORS_ORIGINS` | comma-separated origins, default `http://localhost:5173` | §13 |
| `LEDGER_CARD_FINGERPRINT_KEY`, `LEDGER_CARD_FINGERPRINT_KEY_ID` | ≥ 32-byte hex key and its id | §13; required, the app refuses to start without them. The `golden` profile uses the published test key `golden-v1` (`contracts/events/examples/samples.json`); demo and bench set a dev key in compose's `.env`. |
| `LEDGER_DSN`, `LEDGER_POOL_SIZE` (default 10 per process) | | |
| `OTEL_SDK_DISABLED` | `true` in measured bench runs | §15 |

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

- Internal accounts have fixed codes and exist from the start; no event opens them.
- The rail segment of an internal code is `ACH`/`CARD`, while the rail enum is `ACH_STANDARD`/`CARD_PUSH`. `ACH_STANDARD` maps to `ACH` and `CARD_PUSH` to `CARD` _(decided in spec)_.

### 3.2 Postings by moment

| Moment | Event (stream) | Postings | Hold |
|---|---|---|---|
| Deposit | `DepositReceived` (account) | DR `SETTLEMENT:ACH:USD` / CR customer (amount) | — |
| Request | `TransferRequested` (transfer) + `HoldPlaced` (account) | none | place amount + fee |
| Cancel | `TransferCancelled` (transfer) + `HoldReleased{cancelled}` (account) | none | release |
| Submission | `TransferSubmitted` (transfer) + `AccountDebited` (account) | DR customer (amount + fee) / CR `CLEARING:<R>:USD` (amount) / CR `FEE_REVENUE:USD` (fee) | released in the same event |
| Settlement | `TransferSettled` (transfer) | DR `CLEARING:<R>:USD` / CR `SETTLEMENT:<R>:USD` (amount) | — |
| Rejection (from Submitted) | `TransferRejected` (transfer) + `AccountCredited{rejection}` + `AccountCredited{fee_refund}` (account) | DR `CLEARING:<R>:USD` / CR customer (amount); DR `FEE_REVENUE:USD` / CR customer (fee) | — |
| Return (ACH, from Settled) | `TransferReturned{entry_id}` (transfer) + `AccountCredited{return}` + `AccountCredited{fee_refund}` (account) | DR `SETTLEMENT:ACH:USD` / CR customer (amount); DR `FEE_REVENUE:USD` / CR customer (fee) | — |

- **Returns** (decided by the user): the money moves only in `AccountCredited{return}`. `TransferReturned` is a state change that references that entry by `entry_id`.
- The fee is never 0 under the 2026-12-01 schedule (ACH 25¢, card min 50¢). If a future schedule yields 0, the fee posting is left out and `fee_refund` is not appended (#2).
- `fee_refund` is appended only when the rule pinned on `TransferRequested.fee_rule`'s schedule has `refund_fee_on_return_or_rejection: true`. Both rails have it in 2026-12-01.
- Within one transaction, the order of appends is: the transfer-stream event first, then the account-stream events in the order of the table _(decided in spec)_.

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
5. Only customer accounts take holds; a hold amount is positive; a hold is released exactly once, at submission or on cancellation.
6. A customer account is debited only by a submission entry, and credited only by deposits, rejections, returns and fee refunds.

**Audit checks** (computed from projections, run on every golden, never on the request path) (#2, #17):

- A1. Σ over all accounts (customer + internal) of (debits − credits) = 0 per currency.
- A2. For every transfer in Settled, Cancelled, Rejected or Returned, its postings to `CLEARING:<R>:USD` net to 0.
- A3. Every active hold's transfer is Pending.

## 5. Commands

Every command runs in **one short Postgres transaction**. It appends to every stream it touches, updates `account_state` and `transfer_schedule` where relevant, and inserts the `idempotency_keys` row (#7, #8, #10). Bodies and responses are in `contracts/openapi.yaml`.

| Command | Checks (in order) | Appends |
|---|---|---|
| `POST /customers` | validation | `CustomerRegistered` |
| `POST /accounts` | validation; customer exists; currency USD | `AccountOpened{daily_limit}` from `risk/limits.json` |
| `POST /deposits` | validation; account exists; `ACH_STANDARD` amount limits _(decided in spec)_ | `DepositReceived{entry}` |
| `POST /fee-quotes` | validation; rail amount limits | nothing (no key, no transaction) |
| `POST /transfers` | validation (incl. beneficiary shape matches rail; account exists) → rail amount limits (`amount-out-of-range`) → daily limit (`daily-limit-exceeded`) → available balance ≥ amount + fee (`insufficient-available-balance`) | `TransferRequested` + `HoldPlaced` |
| `POST /transfers/{id}/cancel` | exists (404); status Pending (else 409 `invalid-status-transition`) | `TransferCancelled` + `HoldReleased{cancelled}` |
| `POST /admin/rail-simulator/tick` | profile not `bench` (else 404); `as_of` ≥ clock (else 409 `clock-regression`) | §6.3 |
| `POST /admin/projections/rebuild` | projection names known; no job queued or running (else 409 `rebuild-in-progress`, not stored) | a job row (§11.4) |

- **A missing resource referenced in a body** (`customer_id`, `account_id`) is 422 `validation-failed` with a JSON pointer, and is not stored. A missing path parameter is 404 `not-found` _(decided in spec)_.
- A refused transfer is **never created**: 422, no events, but the business rejection is stored for idempotent replay (#3, #7, #14).
- **Optimistic concurrency:** an append that hits `unique (stream_id, stream_version)` or a version mismatch on `account_state` is retried server-side up to **3 times**, re-running the checks against fresh state. Each retry waits a random 0–5 ms first _(decided in spec)_. After the third failure the response is 409 `concurrency-conflict` (#9).
- Command responses come from the write model, not projections (#9).
- **Derived values stored at request** (ADR 0002):
  - `TransferRequested`: `fee`, `fee_schedule_version`, `fee_rule`, `business_date` (the America/New_York date of `occurred_at`) and `expected_submission_at` (§6.2). `fee_rule` is required _(decided in spec)_; #4 asked for the rule to be stored.
  - `HoldPlaced`: `amount` (amount + fee), `transfer_amount` and `limit_date`.
  - The card beneficiary: `card_last4`, `card_fingerprint` (HMAC-SHA256 of the number's ASCII digits) and `card_fingerprint_key_id`. The full number is dropped before anything is written (§13).
- **Envelope metadata** _(decided in spec)_:
  - `correlation_id`: a UUIDv7 from the `IdGenerator`, one per API command and one per simulator transition.
  - `causation_id`: `null` for API commands. For a simulator transition, the `event_id` of the transfer-stream event it follows from (`TransferRequested` → submission, `TransferSubmitted` → settlement or rejection, `TransferSettled` → return).
  - `idempotency_key`: the request's key. For a simulator transition, the tick request's key, or `null` when the demo auto-tick drove it.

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

### 6.2 Due times _(decided in spec)_

Every transition has a **due time**, computed on the command side and **stored on an event** (ADR 0002). The simulator applies it at the first tick with `as_of` ≥ that time. All times are in America/New_York, stored as UTC.

| Transition | Due time | Stored on |
|---|---|---|
| Pending → Submitted, ACH | the first 16:00 ET cutoff on a business date that is **strictly after** the request. A request at 15:59:59.999999 makes today's batch; one at 16:00:00.000000 or later, or on a non-business date, waits for the next business date's cutoff. | `TransferRequested.expected_submission_at` |
| Pending → Submitted, card | the request's `occurred_at` (due at once, applied by the next tick) | `TransferRequested.expected_submission_at` |
| Submitted → Settled or Rejected, ACH | 08:30 ET on the next business date after submission | `TransferSubmitted.expected_settlement_at` |
| Submitted → Settled or Rejected, card | submission + 30 min | `TransferSubmitted.expected_settlement_at` |
| Settled → Returned, ACH (scripted only) | 08:30 ET on the next business date after settlement (inside the 2-business-day window) | `TransferSettled.expected_return_at` (present only for a scripted return) |

- The rail's outcome is decided at the **outcome time** (`expected_settlement_at`): it is either settlement or a scripted rejection. This makes #3's "rejection at submission + 1 tick" concrete: a rejection always comes at a later tick than its submission.
- **Business dates:** weekdays in America/New_York minus `holidays.json` (#13).
- **Scripted outcomes** from the beneficiary (#3):
  - ACH account number ending `0003` → returned R03; ending `0004` → returned R04; ending `9999` → rejected.
  - Card ending `0002` → rejected. The simulator reads `card_last4`, which is all it needs.
  - Anything else settles.
- A rejection's `TransferRejected.reason` is always `rail_rejected`, the only v1 value _(decided in spec)_.

### 6.3 The rail simulator

- A command-side component. `tick {as_of}` applies every transition with a due time ≤ `as_of`, **in due-time order, then transfer-id order** (#3). Chains run within one tick: a card transfer submitted at T and due to settle at T + 30 min both happen in a tick at T + 30 min or later.
- Each transition is its own command transaction with the appends in §3.2. Its events' `occurred_at` is the **due time**, not `as_of` _(decided in spec)_, so outcomes don't depend on how often ticks happen.
- **Due transitions are found on the write side** _(decided in spec)_ in `transfer_schedule (transfer_id pk, next_transition, due_at, version)`, with an index on `due_at`. It is updated in the same transaction as each transfer event. It is a per-transfer row, so it adds no shared hot spot (ADR 0001).
- The response lists the transitions applied, in order (`TickResult`).

### 6.4 Clock and profiles

| Profile | Clock | Simulator | Tick endpoint |
|---|---|---|---|
| `demo` | settable; tick advances it to `as_of`, forward only | the worker's auto-tick advances by real elapsed time every 2 s _(decided in spec)_ | enabled |
| `golden` | seeded, stepping `FixedClock`; tick advances it, forward only | ticks only by script | enabled |
| `bench` | system UTC clock | off | 404 |

The clock is stored in Postgres (a one-row `app_clock` table, read per command), so every process sees the same value. `/info.clock` reports it _(decided in spec)_.

## 7. Fees (#4)

- **Schedules:** `fee-schedules/<version>.json`, immutable, with schema `fee-schedule.schema.json`. The schedule in force is the one with the latest `effective_from` ≤ the injected clock.
- 2026-12-01 has `effective_from` `2026-12-01T05:00:00.000000Z`, which is midnight in New York _(decided in spec)_. No schedule in force is a 500 (a configuration error). Golden and demo clocks start after that time.
- **Formula:**
  - `variable = (amount * bps + 5_000) // 10_000` (integer half-up; amounts are always positive).
  - `fee = clamp(fixed + variable, min, max)`. An absent term counts as 0 and an absent bound is skipped.
  - Round once, before the clamp. No `Decimal`, no floats.
- Rail amount limits come from the rule's `min_amount`/`max_amount`; outside them → 422 `amount-out-of-range`.
- The function must pass `fee-schedules/test-vectors.json`.
- A **fee quote** runs the same function and returns `{fee, schedule_version}`, pinning nothing.
- A transfer's fee is computed once, at request, and never recomputed.

## 8. Daily limit (#14)

- The only inline risk check, synchronous on `POST /transfers`. Per **customer account**, all rails combined. Default 1,000,000 cents, copied to `AccountOpened.daily_limit`.
- **What counts:** transfer **amounts** (fees excluded) of transfers requested on the same `limit_date`, the America/New_York calendar date of the request's `occurred_at`, every day of the week.
- **Give-backs:** cancellation (`HoldReleased`) and rejection (`AccountCredited{rejection}`, which carries `limit_date`) give the amount back. Returns don't.
- Guarded by the same optimistic-concurrency append as the hold, through `account_state`'s usage.
- **Breach:** 422 `daily-limit-exceeded` with `{limit, used, requested, limit_date}`. No event is written, and the response is stored for replay.
- `GET /accounts/{id}` reports usage for today's `limit_date` by the injected clock.

## 9. Idempotency (#7)

- Required on every state-changing `POST`, admin included; missing → 400 `idempotency-key-missing`. Exempt: the fee quote and `GET`s. A key is 1–255 printable ASCII.
- Scope `(method, route template, key)`. Fingerprint: SHA-256 of JCS(`{path_params, body}`), where a card `card_number` in the body is **first replaced by its HMAC fingerprint**. A plain SHA-256 over a body containing a card number could be brute-forced back to the number, because card numbers have little entropy. A retry with the same card still produces the same request fingerprint.
- Same key with a different fingerprint → 422 `idempotency-key-reused`.
- `idempotency_keys` (scope, key, fingerprint, response status, response body, `Location`, created_at) is inserted **in the command's transaction**. Business rejections write the row and no events.
- A concurrent duplicate blocks on the unique index with `lock_timeout = 2s`. When the first transaction commits, the duplicate replays its response. On timeout → 409 `idempotency-key-in-flight` with `Retry-After: 1`.
- **Stored:** 2xx and business rejections (`amount-out-of-range`, `insufficient-available-balance`, `daily-limit-exceeded`, `invalid-status-transition`, `clock-regression`).
- **Not stored:** 400s, 422 `validation-failed`, `rebuild-in-progress`, `concurrency-conflict` and 5xx.
- **Replay:** same status, byte-identical body, the original `Location`, plus `Idempotent-Replayed: true`.
- Retention is 24 h from `created_at` by the injected clock. An expired row is treated as absent. The worker purges expired rows every 10 min _(decided in spec)_.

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

- Envelope and payloads: `contracts/events/envelope.schema.json` and `<Type>.v<N>.schema.json`. Stream ids are `customer-<uuid>`, `account-<uuid>` and `transfer-<uuid>`; `stream_version` is 1-based.
- **Write-side tables:**
  - `account_state` (#10): one row per customer account with version, ledger balance, active holds total and the current `limit_date` usage. Updated in the command transaction with a version check. It can be rebuilt from the account stream, and it is the customer account's own row, so it is consistent with ADR 0001.
  - `transfer_schedule` (§6.3) and `app_clock` (§6.4).
  - `idempotency_keys` (§9).
  - `projector_checkpoints (projection pk, position)` and `jobs` (§11.4).
- Command transactions stay short, because a long transaction holds back every projector (ADR 0003).

## 11. Projections, projectors and rebuild

### 11.1 Projection tables _(decided in spec)_

Money columns are `bigint` cents. Balances are reported on the account's normal side and may be negative for internal accounts.

| Table | Primary key | Columns | Written by |
|---|---|---|---|
| `customers` | `customer_id` | `display_name`, `registered_at` | `CustomerRegistered` |
| `accounts` | `account_id` | `customer_id`, `currency`, `daily_limit`, `ledger_balance`, `held`, `available_balance`, `opened_at` | `AccountOpened`, every entry posting to a customer account, `HoldPlaced`/`HoldReleased`/`AccountDebited` (held) |
| `internal_balances` | `account_code` | `class` (`asset`\|`liability`\|`income`), `currency`, `balance` | every posting to an internal account. All 5 rows always exist: the live table is seeded by a migration, and every engine's reducer starts from the 5 rows at 0 |
| `holds` | `transfer_id` | `account_id`, `amount`, `transfer_amount`, `limit_date`, `placed_at`, `released_at` (null while active), `release_reason` (`submitted`\|`cancelled`\|null) | `HoldPlaced`, `HoldReleased`, `AccountDebited` |
| `daily_usage` | (`account_id`, `limit_date`) | `used` | `HoldPlaced` (+`transfer_amount`), `HoldReleased` (− the hold's `transfer_amount`), `AccountCredited{rejection}` (− entry amount at its `limit_date`) |
| `transfers` | `transfer_id` | `account_id`, `rail`, `amount`, `fee`, `fee_schedule_version`, `beneficiary` (jsonb, copied from the event: ACH fields, or card `card_last4` + fingerprint + key id), `status`, `requested_at`, `business_date`, `expected_submission_at`, `expected_settlement_at`, `rejection_reason`, `return_code`, `updated_at` | every transfer-stream event |
| `transfer_status_history` | (`transfer_id`, `seq`) | `status`, `at` (the event's `occurred_at`) | every transfer-stream event; `seq` starts at 1 |

- Timestamps come only from event `occurred_at` and payload fields, never from a clock (ADR 0002).
- `transfers` has an index on (`requested_at` desc, `transfer_id` desc) and on (`account_id`, `status`) for the list endpoint.
- These table names are the `ProjectionName` values in the contract. DDL lives in ledger-py's migrations and is the DDL of record for both engines.

**Golden dump format:** one file per table, `<table>.jsonl`, one JCS JSON object per row, sorted by primary key.

- Keys are the column names.
- Values: integers as JSON integers; timestamps as `YYYY-MM-DDTHH:MM:SS.ffffffZ`; dates as `YYYY-MM-DD`; jsonb as nested objects; SQL NULL as `null`.

### 11.2 Reducer rules (ADR 0002)

- Reducers read **nothing but events**: no clock, random numbers, id generation, time zone, calendar or fee schedule.
- Events are consumed in `global_position` order, after upcasting to the current schema version. A reducer may look up state it has already built (for example a hold's `transfer_amount`).
- Every list endpoint has a total order with an id tie-breaker.

### 11.3 Live projectors (ADR 0003, ADR 0006)

- They run in the **worker process**: one loop per projection, each with a checkpoint row.
- Each loop reads `WHERE global_position > checkpoint AND tx_id < pg_snapshot_xmin(pg_current_snapshot())` in batches of up to 1,000. When there is nothing to read, it sleeps 100 ms _(decided in spec)_.
- They use the same reducers as the Python replay engine.
- `GET`s read projections and are documented as eventually consistent.

### 11.4 Rebuild (#10, #12, ADR 0006)

1. `POST /admin/projections/rebuild` inserts a `jobs` row (`id`, `kind`, `status`, `projections`, `created_at`, `started_at`, `finished_at`, `metrics jsonb`, `error`) with status `queued`, and returns **202**. A partial unique index allows only one job that is `queued` or `running`. A second request gets 409 `rebuild-in-progress`, which is not stored (decided by the user).
2. The worker picks the job up and takes a Postgres advisory lock for the whole rebuild.
3. Python computes `up_to_position` with the ADR 0003 visibility guard.
4. Python creates each empty `<projection>__rebuild` table with `CREATE TABLE … (LIKE <projection> INCLUDING ALL)` _(decided in spec)_.
5. The selected `ReplayEngine` replays events `1..up_to_position` and writes the shadow tables.
6. Python, in one transaction: pause the live projector for those tables, rename-swap them, and set their checkpoints to `up_to_position`. The live projector then resumes from there.
7. The job ends `succeeded` with `RebuildMetrics`. On error it ends `failed` with the message, and Python drops the shadow tables.

- `GET /admin/jobs/{id}` reads the row, so any uvicorn worker can answer.
- During a bench rebuild the live projectors keep running. They are idle because the restored templates are caught up, and the same holds for both engines _(decided in spec)_.
- **`RebuildMetrics`** has the same shape from both engines: `engine`, `events`, `up_to_position`, `wall_ns`, `cpu_user_ns`, `cpu_sys_ns`, `peak_rss_bytes`, `events_per_s`, `phases_ns {read, decode, reduce, write}`.
  - The engine returns wall time, event count and phases.
  - Python adds `getrusage` user/sys for the worker process (which includes Rust/rayon threads) and peak RSS.
  - `wall_ns` covers step 5 only.

### 11.5 The `ReplayEngine` Protocol (ADR 0004, #11, #12)

```python
class ReplayEngine(Protocol):
    name: str  # "python" | "rust"
    def rebuild(self, dsn: str, projections: Sequence[str], up_to_position: int) -> Mapping[str, object]:
        """Replay events 1..up_to_position from Postgres into the existing <projection>__rebuild tables.
        Return {"wall_ns": int, "events": int, "phases_ns": {"read","decode","reduce","write"}}.
        Raise on failure; the caller drops the shadow tables."""
```

- Engines are discovered through the `ledger_py.replay_engines` entry-point group and selected by `LEDGER_REPLAY_ENGINE`. ledger-py registers `python`.
- **Python engine:**
  - Reads with psycopg 3 `COPY (SELECT global_position, stream_id, type, schema_version, occurred_at, data FROM events WHERE global_position <= %s ORDER BY global_position) TO STDOUT`.
  - Decodes, upcasts, and reduces in memory with the live projectors' reducers, single-threaded.
  - Writes the shadow tables with binary `COPY FROM STDIN`, rows in primary-key order.
- The engine never computes the range, creates tables or swaps.
- Upcasters exist in Python and in Rust, and both are tested against `contracts/events/upcast-fixtures/`. None exist at v1.

## 12. Determinism (#13, ADR 0002)

- **Clock:** an injected `Clock`. Production uses the system UTC clock; goldens and tests use a seeded, stepping `FixedClock`. Timestamps are UTC RFC 3339 with exactly 6 fractional digits and `Z`.
- **Ids:** UUIDv7 from an injected `IdGenerator`.
  - Production uses the OS RNG. Goldens take the timestamp from the injected clock and the random bits from `random.Random(seed)`.
  - The hold id is the transfer id. Entry ids and correlation ids come from the generator on the command side.
  - Reducers never generate ids.
- **Stored derived values:** fee, fee rule and schedule version, `business_date`, `limit_date`, every due time (§6.2), entry postings.
- **Canonical JSON:** RFC 8785 (JCS) for idempotency fingerprints, golden dumps and event payload comparison. No floats in payloads.
- **Calendar:** America/New_York; business days are weekdays minus `holidays.json`. Only command-side code reads it.
- Golden scenarios run commands sequentially.

## 13. HTTP API

`ledger-bench/contracts/openapi.yaml` is normative. Summary (#9):

- `/v1` JSON endpoints: customers, accounts (list, one), deposits, fee quotes, transfers (create, list, one, cancel), admin tick, admin rebuild, admin jobs, `/health`, `/info`.
- **`/info`** returns `{backend, version, replay_engine, clock {now, settable}}`.
- **Errors:** RFC 9457 `application/problem+json` with `type = https://ledger-bench.example/problems/<code>`, `title`, `status`, `detail`, `instance`, `code`, and per-code extensions. Codes:

| Status | Codes |
|---|---|
| 400 | `malformed-request`, `idempotency-key-missing` |
| 404 | `not-found` |
| 409 | `invalid-status-transition`, `idempotency-key-in-flight`, `concurrency-conflict`, `clock-regression`, `rebuild-in-progress` |
| 422 | `validation-failed` (with `errors[]`), `amount-out-of-range`, `insufficient-available-balance`, `daily-limit-exceeded`, `idempotency-key-reused` |

  `clock-regression` and `rebuild-in-progress` were added _(decided in spec)_.
- **Pagination:** keyset with an opaque cursor; `limit` defaults to 50, max 200. The response is `{data, next_cursor}`, newest first by (`requested_at`/`opened_at`, id) descending.
- **Card numbers are never stored** (decided by the user). A full card number exists only in the request's memory:
  - it is validated, its last 4 digits are taken, and it is fingerprinted with HMAC-SHA256 under the current key;
  - then it is discarded.
  - Events, projections, `idempotency_keys` (fingerprint and stored response), logs and OTel spans never contain it. Spans record no request bodies, and the `validation-failed` messages never echo the number.
  - Responses show `card_last4` only; the fingerprint is not exposed in the API.
  - **Why:** events are immutable and can't be scrubbed, so a number written once would stay forever.
  - **Key rotation:** a new key gets a new id, and old events keep their old fingerprints and id. Fingerprints are compared only under the same key id.
- **CORS** (decided by the user): FastAPI `CORSMiddleware`.
  - Allows the origins in `LEDGER_CORS_ORIGINS` and the `Idempotency-Key` and `Content-Type` request headers.
  - Exposes `Idempotent-Replayed`, `Location` and `Retry-After`.

## 14. Concurrency summary

| Contended thing | Guard |
|---|---|
| a customer account's money and daily usage | optimistic concurrency on the account stream + `account_state` version; 3 server-side retries |
| a transfer's status | optimistic concurrency on the transfer stream + `transfer_schedule` version. If a cancel races a submission, one wins and the other gets `invalid-status-transition` after its retry. |
| duplicate requests | the `idempotency_keys` unique index, 2 s lock timeout |
| rebuilds | the partial unique index on `jobs` + an advisory lock (ADR 0006) |
| internal accounts | nothing on the request path (ADR 0001) |
| projector ordering | the `tx_id` visibility guard (ADR 0003) |

## 15. Observability (#27)

- FastAPI and psycopg OpenTelemetry auto-instrumentation: one server span per request with DB child spans.
- One manual span, `command.<Name>`, around each command transaction. No span, metric or log records request or response bodies (§13).
- One histogram, `ledger.rebuild.duration` (seconds), with attributes `engine` (`python`|`rust`), `projections` and `events`. It is recorded from `RebuildMetrics`.
- OTLP export to the `otel-collector` in compose, which writes JSON files. No dashboards.
- Measured bench runs set `OTEL_SDK_DISABLED=true`. The Rust engine emits no OTel.

## 16. Tests and CI (#17, #24, ADR 0005)

- pytest, fast and deterministic, with stubs for external dependencies (AGENTS.md).
- **Required checks on every PR:**
  1. pytest;
  2. the vendored contracts match `ledger-bench.ref` (§2);
  3. every emitted event validates against its event schema;
  4. **contract conformance** (decided by the user): Schemathesis runs `contracts/openapi.yaml` against a running ledger-py. This checks the backend against the contract, not against the other backend;
  5. **golden replay** with the Python engine on the `small` corpus at `ledger-bench.ref`, through ledger-bench's reusable `golden.yml`;
  6. audit checks A1–A3.
- **Not blocking:**
  - the nightly `medium` corpus (`schedule` + `workflow_dispatch`);
  - **mutmut**, weekly and on `workflow_dispatch`, over the fee function, the daily-limit check and the projection reducers. Targets: 90% / 90% / 80%. The score per module goes to the job summary and an artifact. Never a required check;
  - a failed scheduled run, or a score below target, opens or updates one `needs-triage` issue.
- Fee tests include `fee-schedules/test-vectors.json`.
- Concurrency tests check outcomes and are not byte-compared:
  - two concurrent transfers over the same money (one wins);
  - concurrent duplicate keys (one transfer, then a replay or 409 in-flight);
  - a cancel racing a submission;
  - two rebuild requests (one 202, one 409).

## 17. Decided in spec

The map left these open. The user decided some of them and delegated the rest to the agent's recommendation. Ids match the first draft of this PR.

| Id | Decision | By |
|---|---|---|
| OQ-S1 | The return's money moves only in `AccountCredited{return}`; `TransferReturned` references it by `entry_id` | user |
| OQ-S2 | Simulator events' `occurred_at` is the due time, not the tick's `as_of` | spec |
| OQ-S3 | Card `expected_submission_at` = the request's `occurred_at` | spec |
| OQ-S4 | Rejection due at the outcome time (`expected_settlement_at`); return due 08:30 ET the next business date, stored as `TransferSettled.expected_return_at` | spec |
| OQ-S5 | Projection tables and dump format as in §11.1 | spec |
| OQ-S6 | The ACH cutoff is exclusive: a request at 16:00:00.000000 ET or later goes to the next business date | spec |
| OQ-S7 | `TransferRejected.reason` ∈ {`rail_rejected`} | spec |
| OQ-S8 | Envelope metadata as in §5 | spec |
| OQ-S9 | A missing resource referenced in a body → 422 `validation-failed`, not stored; a missing path param → 404 | spec |
| OQ-S10 | New code 409 `clock-regression`, stored | spec |
| OQ-S11 | Deposits use the `ACH_STANDARD` amount limits | spec |
| OQ-S12 | A separate worker process; one rebuild at a time via an advisory lock; a second request → 409 (ADR 0006) | user |
| OQ-S13 | **Revised:** card numbers are never stored anywhere; events hold `card_last4` + an HMAC-SHA256 `card_fingerprint` + `card_fingerprint_key_id`; the idempotency fingerprint is computed over the body with the card number replaced by its HMAC; responses show `card_last4` only. (The first decision stored full numbers; the user overruled it for data protection.) | user |
| OQ-S14 | CORS from `LEDGER_CORS_ORIGINS`, exposing `Idempotent-Replayed`, `Location`, `Retry-After` | user |
| OQ-S15 | Live projectors keep running (idle) during bench rebuilds | spec |
| OQ-S16 | Projectors: 100 ms idle sleep, batches of 1,000; idempotency purge every 10 min | spec |
| OQ-S17 | `effective_from` 2026-12-01T05:00:00Z (midnight New York) | spec |
| OQ-S18 | `fee_rule` is required on `TransferRequested` | spec |
| OQ-S19 | `/info.backend` from `LEDGER_BACKEND_NAME` | spec |
| OQ-S20 | Random 0–5 ms wait before each optimistic-concurrency retry | spec |
| OQ-S21 | Runtime contracts vendored in the package, with a CI check against `ledger-bench.ref` | spec |
| OQ-S22 | Due transitions in a write-side `transfer_schedule` table | spec |
| OQ-S23 | Python creates the shadow tables (`LIKE … INCLUDING ALL`); engines only write rows | spec |

**Still open:** nothing. The one-way door is the v1 event contract. Once a ledger-py tag has written events anywhere that matters, a payload change needs a new `schema_version` and upcasters in both languages. Review the event schemas with that in mind.

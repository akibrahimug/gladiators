# P02 capture integrity and recovery design

[Task](../../tasks/TASK-P02-004.md) · [Event contract](event-contract.md) · [Capture validation plan](capture-validation-plan.md) · [Acceptance objectives](../P01/acceptance-objectives.md) · [P02 phase](../../phases/02-event-capture/README.md)

**Status: proposed design, 2026-10-28, for the G02 reviewer (the user, DEC-034). G02 passed on 2026-12-04 with this design among its evidence (DEC-097, [gate record](g02-gate-record.md)).** This file is the P02 deliverable "a capture integrity and recovery design covering gaps, reconnects, duplicates, persistence, retention, and auditability". It authorises no capture and contains no code.

Thresholds in this file are of two kinds:
- **approved P01 values**, cited by their ID;
- **proposed values**, marked **Proposed**. These are listed in the [capture validation plan](capture-validation-plan.md#3-thresholds), and each must be approved before any measurement.

## 1. Retrieval modes

| Mode | Sources | Authorised? | Trigger |
| --- | --- | --- | --- |
| **A. Archive pull** | Binance Vision files; Kraken OHLCVT ZIPs | Only the P01 sample plan's files (DEC-035). Further pulls need a task that names them and their authorisation, and run under DEC-044 | Explicit invocation only |
| **B. REST pull** | Kraken `OHLC`, `AssetPairs`, `SystemStatus` | Only the sample plan's three calls (DEC-035). Further REST calls need a task that names them, and run under DEC-044. The **scheduled** 30-day pull is authorised (DEC-057) and runs from a launchd job (DEC-061, DEC-068) since 2026-10-29; see the [validation plan](capture-validation-plan.md#4-f-4h-closure-route). *Updated 2026-11-14 (TASK-P02-014)* | Explicit invocation; the scheduled pull is triggered by launchd daily at 00:15 UTC (DEC-061) |
| **C. Live stream** | Kraken WebSocket v2 `book`, `trade` and `status` (W-4) | **Yes**, within W-J's scope (`book` depth 10 plus `trade` and `status`, BTC/USD and ETH/USD), since 2026-10-28: DEC-057, DEC-062, DEC-064; reruns DEC-070, DEC-073. *Updated 2026-11-14 (TASK-P02-014)* | Explicit invocation; each run is a recorded decision |
| **D. Context pull** | FOMC, COT, GDELT, FRED/ALFRED, Coin Metrics | As mode A or B. A source that returns HTTP 403 is not read (DEC-050, DEC-051) | Explicit invocation |

**All modes:** DEC-044's conditions apply: reasonable load, respect for robot-exclusion headers (`robots.txt` is checked before the first pull from a host and recorded), and verification of every published checksum.

## 2. Persistence and auditability

- **Raw first:** every retrieval writes its `RawObject` (event contract §2) before any parsing, and the write is complete only after the SHA-256 is recorded.
- **Journal:** an append-only retrieval journal records each attempt with its time, `request`, `http_status`, `byte_length`, `raw_id` and outcome. A failed attempt is journalled too, as the basis for `GapInterval`s (R-1).
- **Idempotent re-runs:** a re-run of the same retrieval adds a journal line. It adds no new records unless the bytes differ (S-02a, S-09).
- **Audit:**
  - every normalized record traces through `raw_id` and `raw_locator` to its bytes, and through the journal to its retrieval (VAL-002);
  - every quarantine has a reason code;
  - the coverage report (Q-3) is produced per snapshot.

## 3. Failure and recovery scenarios

| ID | Scenario | Mode | Detection | Recovery | Recorded as | Objective |
| --- | --- | --- | --- | --- | --- | --- |
| RC-01 | HTTP 5xx, timeout or connection reset | A, B, D | Journal outcome | Retry with exponential backoff, up to *N_retry* attempts (**Proposed**: 3; delays 30 s, 2 min, 10 min) | A `GapInterval` with `SOURCE_UNAVAILABLE` if all retries fail (R-1) | Reported |
| RC-02 | HTTP 403, 401 or 429 | A, B, D | Status code | **No retry by another route.** 403 and 401: stop and record. No automated tool reads that site again; the user supplies the content (DEC-050, DEC-051). 429 (**Proposed**, TH-3b): wait for `Retry-After` if it is present and ≤ 10 min, then retry once; otherwise stop and record | `SOURCE_UNAVAILABLE` with the reason | — |
| RC-03 | Truncated or partial download | A | `byte_length` ≠ `Content-Length`, or ZIP CRC failure | Delete the partial file and resume or retry (as RC-01) | Journal entry; no `RawObject` until complete | — |
| RC-04 | Published checksum mismatch | A | `checksum_status` | Quarantine the object, then retry as RC-01. After *N_retry* (TH-3) consecutive mismatches, stop (S-01) | Quarantine and journal; then a `GapInterval` with `SOURCE_UNAVAILABLE`, reason `checksum_mismatch` | Zero mismatched objects parsed |
| RC-05 | Process crash or restart during ingest | All | A journal entry with no completion marker | Re-run from the raw object. Ingest is idempotent (S-02a) | Journal | Re-run output byte-identical (Q-6) |
| RC-06 | Disk full, or write failure | All | I/O error | Stop retrieval, and journal the error if possible. No partial `RawObject` is kept | `SOURCE_UNAVAILABLE` for the window | — |
| RC-07 | Host clock offset > 100 ms | All | NTP log, at least hourly (T-5) | Continue; each record gets `timestamp_uncertainty_ms` | Field on records | T-5 |
| RC-08 | Host clock offset > 1 s (intraday-dependent) or > 60 s (daily) | All | NTP log; logging interval ≤ 1 min whenever intraday-dependent decisions exist (T-6) | Dependent decisions `ABSTAIN` (T-6). Capture continues, with the uncertainty recorded | Field on records | T-6 |
| RC-09 | WebSocket disconnect (mode C, Conditional) | C | Socket close or heartbeat loss | Reconnect, resubscribe with a snapshot, and resume only once the book checksum holds (R-2, Q-5) | `GapInterval` from disconnect to valid book (R-1). For heartbeat loss, from the last frame received when the next one is more than 15 s later (DEC-071, 2026-11-04) | R-3: p95 ≤ 60 s |
| RC-10 | Book checksum mismatch (mode C) | C | CRC32 | Invalidate the book and resubscribe with a snapshot. No feature is published during the uncertain interval (S-15, Q-5) | `GapInterval` `data_gap` | Zero books accepted after an unresolved mismatch (Q-5) |
| RC-11 | Venue maintenance (mode C) | C | `status` channel or `SystemStatus` | Pause; the time is excluded from R-4 | `VenueStatus` and `GapInterval` | R-4 |
| RC-12 | Revised archive file found on re-pull | A | New `raw_id` at the same `request` | New version (S-09, DEC-053) | Version chain | — |

## 4. Retention

- **Raw objects:** every retrieved version is kept (DEC-048), whether or not a record still refers to it. Retention runs under SA-01 to SA-09's accepted limitations (F-4a for Kraken).
- **Budget:**
  - Live capture: **R-5, ≤ 2 GB compressed per pair per day.** If it is exceeded, reduce depth or pairs, never the integrity checks.
  - Archive sources: no budget is set. For scale, the P01 sample used 10.1 GB for the full Kraken history plus the Q3 file.
  - A disk-use report runs with each retrieval.
- **Redistribution:** none (DEC-030). Raw objects and fixtures stay outside the repository.

## 5. What this design does not cover

- The book-state builder and replay checkpoints. These are P03 (CMP-03).
- Live capture code and its scheduling. Both need an authorised implementation task (TASK-P02-002).

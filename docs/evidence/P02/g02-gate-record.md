# G02 gate record

[Milestones](../../milestones.md) · [Gate-record template](../gate-record-template.md) · [P02 phase](../../phases/02-event-capture/README.md) · [G01 record](../P01/g01-gate-record.md) · [Event contract](event-contract.md) · [Capture validation plan](capture-validation-plan.md)

**G02 decision: Pending.** This is a draft for the reviewer.
- **Who prepared what:** the coordinator prepared the evidence fields, the readiness note and the decision requests on 2026-12-04, under [TASK-P02-017](../../tasks/TASK-P02-017.md).
- **Decision fields:** they stay Pending until the reviewer answers. No reviewer is designated yet (GR2-01).
- **The PR:** opening or merging this record's PR passes nothing.

| Field | Value |
| --- | --- |
| Gate and phase | G02 — P02 Event capture |
| Baseline / original source manifest hash | The accepted G00 baseline ([baseline record](../P00/baseline-decision.md); DEC-027). v10 archive SHA-256: `502c61404aac90979a73d712e7ff1e7601ba58ea1927351dbfe1d9ead5b3d810` |
| Date / owner / reviewer | **Date:** evidence prepared 2026-12-04.<br>**Owner:** the user (DEC-008).<br>**Reviewer:** Pending (GR2-01) |
| Requirements and components | As in the [P02 traceability](../../phases/02-event-capture/README.md#traceability):<br>**Requirements:** REQ-001, REQ-003, REQ-004, REQ-005, REQ-011.<br>**Components:** CMP-01, CMP-02, CMP-03, CMP-11 |
| Upstream passed gate records and versions | [G01](../P01/g01-gate-record.md), passed 2026-10-27 (DEC-047), with its recorded conditions. [G00](../P00/g00-gate-record.md), passed 2026-10-24 |
| Exact acceptance criteria and pre-agreed thresholds | **Criteria:** the [G02 exit gate](../../phases/02-event-capture/README.md#g02--exit-gate) and the milestone-register G02 row; CV-01 to CV-12 in the [capture validation plan §1](capture-validation-plan.md#1-criteria).<br>**Thresholds**, all approved before measurement:<br>- P01 values T-3, T-5, T-6, Q-4, R-3, R-4, R-5 (DEC-042);<br>- TH-1 to TH-6 and TH-3b (DEC-056, 2026-10-28);<br>- the R-4 gap rule (DEC-071, 2026-11-04) and maintenance rule (DEC-074, 2026-11-05), each chosen before any run was measured with it;<br>- the archive/REST comparison rule (DEC-059) |
| Evidence files / source versions / dataset hashes | All on `master`, or in the PR that carries this record:<br>- [event contract](event-contract.md) (TASK-P02-001; DEC-052 to DEC-055, DEC-059, DEC-060, DEC-075, DEC-083, DEC-084);<br>- [capture and recovery design](capture-and-recovery.md) and [validation plan](capture-validation-plan.md) (TASK-P02-004);<br>- [held-file results](capture-validation-results.md) (TASK-P02-002, code `db23a3c`, report `c920d603…316f`);<br>- [network capture](network-capture.md) (TASK-P02-005);<br>- [recovery results](recovery-results.md) (TASK-P02-006);<br>- [review fixes](review-fixes.md) (TASK-P02-008);<br>- [live run interruption](live-run-interruption.md) (TASK-P02-009 to -011);<br>- [live analysis](live-analysis.md) (TASK-P02-003, -012, -015): run 1 `2343a772…109b9e`, run 3 `c713a85d…74ff`, the 30-day pull `af831881…c225`; tool code `cf03f00`.<br>Captured data stays outside the repository (DEC-030): `~/gladiator-data/live-7d`, `live-7d-run2`, `live-7d-run3`, `rest-daily`, and the reports under `~/gladiator-data/analysis/` |
| Method and environment / configuration versions | Python standard library only; tests on Python 3.9.6 and 3.12.1. One macOS host, clock synchronised by SNTP queries to time.apple.com (DEC-063, DEC-066). Held files read-only; network capture keyless and public (DEC-057, DEC-062); live capture over Kraken WebSocket v2 for BTC/USD and ETH/USD, `book` depth 10 and `trade`. Each analysis was read-only, with the run directory's file list, sizes and mtimes compared before and after. Every task had an independent `gladiator-reviewer` pass |
| Observed outcomes | See the [readiness note](#coordinators-readiness-note). In short:<br>- **Held files:** CV-01 to CV-11 pass (19 of 19 runnable fixtures; RC-01 to RC-12 exercised).<br>- **CV-12, live:** the 1-hour capture passes Q-5 and R-1 to R-5. **Run 3** (168 h) passes R-4 at 99.960 % per pair, R-3 (p95 4.86 s), Q-5 and R-5 (151 MB per pair per day). **Run 1** fails R-4 at 92.43 % because the Mac slept for 13.46 h; **run 2** was stopped by a kernel panic after 8.16 h. T-5 flagged most of the time; T-6 daily abstention 0 s.<br>- **30-day REST pull:** 30 days, 81 of 90 calls stored, no API error; 3 days skipped (name lookup failed); no daily bar lost.<br>- **Archive/REST:** 1 real mismatch in the held sample (XBTUSD 2026-09-10) under DEC-059 |
| Failed cases, uncertainty and limitations | - **Run 1 R-4 fail and run 2 stop:** both host events (a user-initiated sleep; a kernel panic), not capture faults; recorded, not re-run with changed thresholds (DEC-070, DEC-073).<br>- **Run 3's R-4 excludes 27 h (16.1 %) of announced maintenance** (DEC-074). Counting those windows in, the estimate is 99.961 %.<br>- **Clock:** the host clock was 34 ms to 1.9 s off. `timestamp_uncertainty_ms` was set for 82 h of run 3; T-6 intraday abstention 4,384 s. Daily abstention 0 s.<br>- **F-4h is Unresolved:** the 2026Q4 archive (expected about 2027-01-01) has not been compared with the 30-day pull. Until then, Kraken archive bars are available only from the archive's publication (T-2a default; event contract §8).<br>- **30-day pull:** 3 of 30 daily snapshots missing (2026-11-23, -25, -26), so fewer revision checks. The 2026-11-27 bar is incomplete.<br>- **Fixtures:** F-06b and F-17 are predicate-level (context parsing is P04). F-15's unit test does not check the "valid again" half; the live runs had 0 checksum failures.<br>- **Recovery:** real-disk ENOSPC and two-process contention are simulated, not reproduced.<br>- **One host, one venue, two pairs:** nothing here tests scale beyond W-J |
| Open issues and disposition | Decision requests GR2-01 to GR2-08 [below](#decision-requests), unanswered |
| Decision: pending / passed / reopened | **Pending** |
| Decision rationale and reviewer identity | Pending |
| Affected downstream gates if changed | G03 depends on G02. P03 documentation has been drafted under Ready cards (allowed before the gate), and its replay order (DEC-083) and instrument join (DEC-084) build on this contract. A change to the event contract or the derived records (DEC-075) reopens those P03 drafts |

## Coordinator's readiness note

Written before any decision. It checks each clause of the G02 exit gate against the evidence.

| G02 clause | Evidence | Coordinator's reading |
| --- | --- | --- |
| All selected event types have versioned contracts and provenance mappings | [Event contract](event-contract.md) §2 to §4: `BarEvent`, `TradeEvent`, `ObservationEnvelope`, the live types (Conditional) and the derived records (DEC-075); CV-01, CV-02, CV-08 pass on 2,703,561 held records | **Met in substance; not all confirmed.** Twelve conflict resolutions and the coordinator rules in §2, §3.1 and §3.2 are still marked Proposed (§0, §8), and C11 is Open (GR2-02, GR2-03) |
| Each identified integrity and recovery scenario has a specified expected result | Event contract §5 (F-01 to F-18); [capture and recovery](capture-and-recovery.md) §3 (RC-01 to RC-12) | **Met.** Every scenario has an expected result; CV-03 and CV-11 pass |
| The agreed capture/replay criteria have approved, revision-specific evidence | CV-01 to CV-11 at `db23a3c` (CV-11 completed at TASK-P02-006); CV-12 in the live analysis at `cf03f00`; thresholds approved before measurement | **Met, with recorded failures.** Run 3 passes every CV-12 pass/fail threshold (Q-5, R-3, R-4, R-5); T-3 is reported and T-5/T-6 behave as specified. Run 1 fails R-4 and run 2 is partial, both from host events (GR2-04). T-5 is flagged (GR2-05). The F-4h comparison is not yet possible (GR2-06) |
| If capture is not implemented and verified, G02 remains pending | Capture code in `src/gladiator_capture/` (DEC-058, DEC-062), 168 tests; three live runs and the 30-day pull | **Met.** Capture is implemented and verified on held files, live and over REST |
| Evidence needed: event contract, recovery scenario matrix, approved criteria, representative fixture provenance, capture-quality and replay results, dated reviewer approval | The files listed above; CV-09 replay determinism (byte-identical reports); fixture inputs identified by hash (sample manifest `2492dc56…261aa9`) | **All present except the dated reviewer approval** |

**Coordinator's overall reading.** The evidence is complete enough for a decision. The coordinator recommends a pass with recorded conditions:
- confirm the Proposed contract items;
- take run 3 as the representative live window, with runs 1 and 2 kept as recorded host failures;
- keep F-4h open as a condition, closed by a later P02 card when the 2026Q4 archive is published.

Waiting for the archive would hold G02 for about a month for one item whose default (T-2a) is already conservative.

## Decision requests

Each request names the affected IDs and lists options, with the coordinator's recommendation first. The reviewer may choose another option or write their own.

| ID | Question | Options (recommended first) | Affected IDs |
| --- | --- | --- | --- |
| GR2-01 | Who reviews G02? | (a) **The user**, as for G00 and G01 (DEC-026, DEC-034).<br>(b) Another named person | Milestone register G02 row |
| GR2-02 | The event contract's Proposed items: the C1 alias, C3, C4, C7, C8, C9, C10 (with TH-1/TH-2 as *G* and *K*), C12, C13, C15, C16, C17, and the coordinator rules in §2 (rules 3 to 5), §3.1 (COT schedule matching) and §3.2 (the alias table) | (a) **Confirm them as written.** None changes an approved P01 value (§8). They are already implemented and tested.<br>(b) Review them one by one | Event contract §0, §2, §3, §8; CV-01 to CV-10 |
| GR2-03 | C11, the delisting date Kraken does not give (Open) | (a) **Accept as a recorded limitation:** the last bar is a lower bound on the delisting date; after it the pair is `status_unknown` until a date is known. Future delistings are dated to within a day by the daily `AssetPairs` snapshot (F-4j).<br>(b) Hold until a source of past delisting dates is found | C11; W-1; F-4j; S-11 |
| GR2-04 | Which live run is the CV-12 evidence? | (a) **Run 3** (168 h; passes Q-5, R-3, R-4 and R-5; T-5 flagged as designed), with run 1 (R-4 fail, sleep) and run 2 (kernel panic) kept as recorded host failures, not capture faults.<br>(b) Require another passing 7-day run | CV-12; R-4; DEC-070, DEC-073 |
| GR2-05 | Clock offset (T-5 flagged most of the time; T-6 intraday abstention up to 4,384 s in run 3) | (a) **Accept as a limitation for the daily horizon** (DEC-017, DEC-045 GR-11: daily first). T-6 daily abstention was 0 s. Intraday work reopens it.<br>(b) Fix the host clock and re-run before G02 | T-5, T-6; DEC-063, DEC-066 |
| GR2-06 | F-4h: the archive/REST comparison needs the 2026Q4 archive (about 2027-01-01) | (a) **Pass with F-4h as a condition.** Kraken archive bars stay available only from publication (T-2a default) until a later P02 card compares the archive with the 30-day pull. A mismatch is a correction (T-2a), not a G02 reopening.<br>(b) Hold G02 until the comparison is done | F-4h; T-2a; DEC-057 (b); validation plan §4 |
| GR2-07 | The 30-day pull's three skipped days | (a) **Accept as recorded** ("Record and analyse", chosen 2026-11-26): no bar lost; 27 of 30 snapshots for the revision check.<br>(b) Run more days | DEC-068; TH-4; validation plan §4 |
| GR2-08 | G02 decision | (a) **Pass G02, with the conditions above recorded.**<br>(b) Hold G02 pending listed items.<br>(c) Reopen P02 scope | Milestone register; G03 |

# Claude task board

[Claude entry point](../../CLAUDE.md) · [Execution workflow](../working-with-claude.md) · [Task template](task-template.md) · [Phase specifications](../phases/README.md)

## Start here

Two bootstrap documentation tasks came first: **TASK-DOC-001**, the readiness inspection, and **TASK-DOC-002**, the post-baseline refresh. Original v1.0 releases were recovered on 2026-10-23 (TASK-P00-001) and reconciled (TASK-P00-002); the user decided DR-01–DR-12 on 2026-10-23 (TASK-P00-003). G00 passed on 2026-10-24 (TASK-P00-004, DEC-027). Implementation still needs the user's explicit acceptance of a Ready implementation task and its phase's predecessor gate. Candidate rows below are a decomposition guide, not dispatchable task packets.

| Task packet | Work state | Prerequisite | PR state |
| --- | --- | --- | --- |
| [TASK-DOC-001 — Check handoff and repository readiness](TASK-DOC-001.md) | Verified | None; no accepted architecture required | Merged — [#1](https://github.com/akibrahimug/gladiators/pull/1) |
| [TASK-DOC-002 — Refresh handoff after the published baseline](TASK-DOC-002.md) | Verified | TASK-DOC-001 Verified | [#2](https://github.com/akibrahimug/gladiators/pull/2) merged into #1's branch after #1 had merged; carried to `master` by [#8](https://github.com/akibrahimug/gladiators/pull/8), merged |
| [TASK-P00-001 — Preserve originals](TASK-P00-001.md) | Verified | Originals recovered; preservation review complete | Import [#3](https://github.com/akibrahimug/gladiators/pull/3) and review [#4](https://github.com/akibrahimug/gladiators/pull/4) merged |
| [TASK-P00-002 — Reconcile plan](TASK-P00-002.md) | Verified (umbrella; G00 passed 2026-10-24) | TASK-P00-001 Verified | Not requested (one draft per packet) |
| [TASK-P00-002a — Map README and docs 01–14](TASK-P00-002a.md) | Verified | TASK-P00-001 Verified | Merged — [#5](https://github.com/akibrahimug/gladiators/pull/5) |
| [TASK-P00-002b — Map core-engine and components 00–13](TASK-P00-002b.md) | Verified | TASK-P00-002a (integrated as base) | [#6](https://github.com/akibrahimug/gladiators/pull/6) merged into packet a's branch after #5 had merged; carried to `master` by [#9](https://github.com/akibrahimug/gladiators/pull/9), merged |
| [TASK-P00-002c — Map components 14–27, lineage annex, integrate](TASK-P00-002c.md) | Verified | TASK-P00-002b (integrated as base) | [#7](https://github.com/akibrahimug/gladiators/pull/7) merged into packet b's branch after #6 had merged; carried to `master` by [#9](https://github.com/akibrahimug/gladiators/pull/9), merged |
| [TASK-P00-003 — Apply DR-01–DR-12 decisions and prepare G00](TASK-P00-003.md) | Verified | TASK-P00-002 Verified; user decisions recorded | Merged — [#11](https://github.com/akibrahimug/gladiators/pull/11) |
| [TASK-P00-004 — Record the G00 decision](TASK-P00-004.md) | Verified | TASK-P00-003 Verified; reviewer decision of 2026-10-24 | Merged — [#12](https://github.com/akibrahimug/gladiators/pull/12) |

A card is the task's authoritative record. The coordinator updates this index when its state changes. Owner, branch, commit, evidence and actual PR URL are kept on the card.

**Bootstrap refresh — TASK-DOC-002:** the board first planned TASK-DOC-002 as the first publication of the inspected handoff. Two things changed that plan:

- the user had already pushed the initial Git documentation baseline to `master` at `cc357bc`;
- [DEC-009](../decisions/README.md) gives every task its own branch and PR, so TASK-DOC-001 opened its own draft PR.

[TASK-DOC-002](TASK-DOC-002.md) was materialised instead as a refresh of the handoff documents that predated that baseline. Neither task authorises application code.

## Readiness and state rules

- **Draft:** a proposed slice still lacks a complete packet or accepted decisions. Expand a candidate into the [template](task-template.md) before scheduling it.
- **Ready:** prerequisites are satisfied and scope, allowed files, source/contract references, acceptance criteria and verification method are concrete. Implementation additionally requires an accepted relevant baseline, the predecessor phase gate, a usable repository/base revision and an assigned implementation scope. The current planning handoff supplies no such implementation assignment.
- **In progress:** one coordinator has claimed the task and recorded worker/path ownership.
- **Verified:** all scoped acceptance results and independent review are complete, with evidence and revision identity. For local documentation inspection without Git, record file hashes and inspection date.
- **Blocked:** record the exact missing input/decision, affected work and unblock condition. Continue independent Ready work.

PR state is separate: **Not requested**, **Blocked**, **Draft**, **Open**, **Merged** or **Closed**. An opened PR needs a real URL; a Verified local task can still have a Blocked PR. Claude can complete a delivery handoff at draft-PR creation while human review/merge remains pending.

Phase gates retain their own [milestone states](../milestones.md). Task verification, PR opening and PR merge each contribute evidence; none automatically passes a gate.

## P00

Use the full [source-intake](TASK-P00-001.md) and [reconciliation](TASK-P00-002.md) packets. Source reading can be divided into independent sections; the coordinator owns original import, shared mappings and source-preservation records. G00 acceptance remains a separate reviewer decision after these outputs exist.

## P01

G00 passed on 2026-10-24. Candidates become packets once they are expanded against the accepted [P01 scope](../phases/01-research-and-data-access/README.md) and the [baseline record](../evidence/P00/baseline-decision.md).

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| [TASK-P01-001](TASK-P01-001.md) | Source registry and observability map for the research-assumption scope | Research/documentation; G00 passed. **Verified**; Merged [#13](https://github.com/akibrahimug/gladiators/pull/13) |
| [TASK-P01-002](TASK-P01-002.md) | Cited algorithm-research agenda, reference baselines and required observations | Research/documentation; scope from TASK-P01-001. **Verified**; Merged [#15](https://github.com/akibrahimug/gladiators/pull/15) |
| [TASK-P01-003](TASK-P01-003.md) | Workload, quality/latency/recovery objectives and source evaluation criteria | Documentation/validation; TASK-P01-001/002 outputs. **Verified**; Merged [#16](https://github.com/akibrahimug/gladiators/pull/16) |
| [TASK-P01-004](TASK-P01-004.md) | Follow up source items F-1 to F-5 from TASK-P01-001 | Research/documentation; TASK-P01-001. **Verified**; Merged [#14](https://github.com/akibrahimug/gladiators/pull/14) |
| [TASK-P01-005](TASK-P01-005.md) | Data-access decision draft and sample plan (P01 tasks 4 and 7) | Documentation; TASK-P01-003. **Verified**; Merged [#17](https://github.com/akibrahimug/gladiators/pull/17) |
| [TASK-P01-006](TASK-P01-006.md) | Source follow-ups, round 2: close F-1, Kraken venue status, F-4d/f/h/i, context S-7 | Research/documentation; TASK-P01-005. **Verified**; Merged [#18](https://github.com/akibrahimug/gladiators/pull/18) |
| [TASK-P01-007](TASK-P01-007.md) | Reassess Kraken from published terms; evaluate Binance Vision (DEC-033) | Research/documentation; TASK-P01-006. **Verified**; Merged [#19](https://github.com/akibrahimug/gladiators/pull/19) |
| [TASK-P01-008](TASK-P01-008.md) | Binance general terms and venue status (F-5b, F-7b) | Research/documentation; TASK-P01-007. **Verified**; Merged [#20](https://github.com/akibrahimug/gladiators/pull/20) |
| [TASK-P01-009](TASK-P01-009.md) | G01 gate record draft and decision requests GR-01 to GR-12 | Documentation; TASK-P01-001 to -008. **Verified**; Merged [#21](https://github.com/akibrahimug/gladiators/pull/21) |
| [TASK-P01-010](TASK-P01-010.md) | Record G01 reviewer answers (DEC-034 to DEC-046); draft `source_approval` records | Documentation; TASK-P01-009. **Verified**; Merged [#22](https://github.com/akibrahimug/gladiators/pull/22) |
| [TASK-P01-011](TASK-P01-011.md) | Address the independent Codex PR reviews (PRs #12 to #22) | Documentation; TASK-P01-010. **Verified**; Merged [#23](https://github.com/akibrahimug/gladiators/pull/23) |
| [TASK-P01-012](TASK-P01-012.md) | Record the G01 pass (DEC-047) | Documentation; TASK-P01-011. **Verified**; Merged [#24](https://github.com/akibrahimug/gladiators/pull/24) |
| [TASK-P01-013](TASK-P01-013.md) | Run the sample plan, steps 0, 1 and 3 | Research/validation; TASK-P01-012. **Verified**; Merged [#25](https://github.com/akibrahimug/gladiators/pull/25) |
| [TASK-P01-014](TASK-P01-014.md) | Apply the reviewer's answers on the sample results (DEC-048 to DEC-050) | Documentation; TASK-P01-013. **Verified**; Merged [#26](https://github.com/akibrahimug/gladiators/pull/26) |

## P02

G01 passed on 2026-10-27 (DEC-047). Candidates become packets once they are expanded against the [P02 scope](../phases/02-event-capture/README.md) and the G01 conditions in the [gate record](../evidence/P01/g01-gate-record.md).

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| [TASK-P02-001](TASK-P02-001.md) | Source-specific raw/normalized event contract and integrity fixtures | Documentation; G01. **Verified**; Merged [#27](https://github.com/akibrahimug/gladiators/pull/27) |
| [TASK-P02-004](TASK-P02-004.md) | Capture validation plan, and capture and recovery design (P02 task 5) | Documentation; TASK-P02-001. **Verified**; Merged [#28](https://github.com/akibrahimug/gladiators/pull/28) |
| [TASK-P02-002](TASK-P02-002.md) | Capture/raw-journal implementation, run on held files (DEC-058) | Implementation; TASK-P02-004; assigned by DEC-058. **Verified**; Merged [#29](https://github.com/akibrahimug/gladiators/pull/29) |
| [TASK-P02-005](TASK-P02-005.md) | Network side: HTTPS transport, Kraken live capture, DEC-057 retrievals | Implementation/validation; TASK-P02-002; DEC-062. **Verified**; Merged [#30](https://github.com/akibrahimug/gladiators/pull/30) |
| [TASK-P02-006](TASK-P02-006.md) | Recovery scenarios RC-05 to RC-08 | Implementation/validation; TASK-P02-005; DEC-065. **Verified**; Merged [#31](https://github.com/akibrahimug/gladiators/pull/31) |
| [TASK-P02-007](TASK-P02-007.md) | Record the 30-day job install, the clock rule and the PR merges | Documentation; TASK-P02-006; DEC-067, DEC-068. **Verified**; Merged [#32](https://github.com/akibrahimug/gladiators/pull/32) |
| [TASK-P02-008](TASK-P02-008.md) | Fix the Codex review findings on PRs #25 and #29 to #31 (DEC-069) | Implementation/documentation; TASK-P02-007. **Verified**; Merged [#33](https://github.com/akibrahimug/gladiators/pull/33) |
| [TASK-P02-009](TASK-P02-009.md) | Record the sleep gap in the 7-day capture and the rerun decision (DEC-070) | Documentation; TASK-P02-008; DEC-070. **Verified**; Merged [#34](https://github.com/akibrahimug/gladiators/pull/34) |
| [TASK-P02-010](TASK-P02-010.md) | Arm and record the start of the DEC-070 rerun | Operations/documentation; TASK-P02-009; DEC-070. **Verified** (run 3 day-1 check clean, 2026-11-06); Merged [#35](https://github.com/akibrahimug/gladiators/pull/35) |
| [TASK-P02-003](TASK-P02-003.md) | Capture integrity and recovery evidence (CV-12): read-only analysis of the live runs and the 30-day pull | Implementation/validation; TASK-P02-002; DEC-071, DEC-072, DEC-074; VAL-004 capture stage (VAL-002 only for segment provenance). **Verified** (run 1 final; run 3 and the 30-day pull moved to TASK-P02-012); Merged [#36](https://github.com/akibrahimug/gladiators/pull/36) |
| [TASK-P02-011](TASK-P02-011.md) | Record run 3's day-1 check and the merges of #35 and #36 | Operations/documentation; TASK-P02-010, TASK-P02-003. **Verified**; Merged [#37](https://github.com/akibrahimug/gladiators/pull/37) |
| [TASK-P02-012](TASK-P02-012.md) | Analyse run 3 and the 30-day pull with the TASK-P02-003 tool; record the report hashes (TASK-P02-003's two moved criteria) and run 3's later checks | Validation; TASK-P02-003; DEC-071, DEC-072 (assignment), DEC-074. **Verified** (run 3: R-4 99.960 %, passes; the 30-day pull moved to TASK-P02-015); Merged [#38](https://github.com/akibrahimug/gladiators/pull/38) |
| [TASK-P02-013](TASK-P02-013.md) | Correct the stale DEC-067 wording in `live_records.py` (docstring only) | Implementation; DEC-067. **Verified**; Merged [#39](https://github.com/akibrahimug/gladiators/pull/39) |
| [TASK-P02-014](TASK-P02-014.md) | Book validity, venue status and maintenance as P02 records derived from raw frames (DEC-075) | Implementation/validation; TASK-P02-003; DEC-071, DEC-074, DEC-075. **Verified**; Merged [#44](https://github.com/akibrahimug/gladiators/pull/44) |
| [TASK-P02-015](TASK-P02-015.md) | Analyse the 30-day pull after its last day and record the report hash (moved from TASK-P02-012); record the merges of #38 and #43 to #48 | Validation; TASK-P02-012; DEC-068, DEC-071, DEC-072 (assignment). **Verified** (30 days, 81 of 90 calls stored, 3 days skipped, no bar lost); bookkeeping Merged [#46](https://github.com/akibrahimug/gladiators/pull/46); report in Draft [#49](https://github.com/akibrahimug/gladiators/pull/49) |
| [TASK-P02-016](TASK-P02-016.md) | DEC-083 replay key for live market and derived records (`live_validity.replay_key`) | Implementation/validation; TASK-P02-014, TASK-P03-010; DEC-083. **Verified**; Merged [#48](https://github.com/akibrahimug/gladiators/pull/48) |
| [TASK-P02-017](TASK-P02-017.md) | G02 gate record draft and decision requests GR2-01 to GR2-13 | Documentation; TASK-P02-001 to -016. **Verified**; Draft [#50](https://github.com/akibrahimug/gladiators/pull/50) |
| [TASK-P02-018](TASK-P02-018.md) | Record the G02 reviewer answers and the pass (DEC-085 to DEC-097) | Documentation (decision record); TASK-P02-017. **In progress**; Draft [#51](https://github.com/akibrahimug/gladiators/pull/51) |

## P03

G02 passed on 2026-12-04 (DEC-097). Candidates become packets once they are expanded against the [P03 boundaries](../phases/03-market-state-and-ledger/README.md) and the G02 conditions in the [gate record](../evidence/P02/g02-gate-record.md). Preparation cards (TASK-P03-005 onward) draft documents early and accept nothing.

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| [TASK-P03-005](TASK-P03-005.md) | P03 source map: baseline constraints, P02 gaps and open choices for CMP-03 and CMP-04 | Documentation (preparation); G00. **Verified**; Merged [#40](https://github.com/akibrahimug/gladiators/pull/40) |
| [TASK-P03-006](TASK-P03-006.md) | Record Kraken's published fee schedule for the P03 ledger fixtures (DEC-082) | Research (published terms); DEC-082. **Verified**; Merged [#41](https://github.com/akibrahimug/gladiators/pull/41) |
| [TASK-P03-007](TASK-P03-007.md) | Draft the market-state contract (preparation) | Documentation (preparation); TASK-P03-005. **Verified**; Merged [#42](https://github.com/akibrahimug/gladiators/pull/42) |
| [TASK-P03-008](TASK-P03-008.md) | Draft the own-account ledger contract (preparation) | Documentation (preparation); TASK-P03-005. **Verified**; Merged [#43](https://github.com/akibrahimug/gladiators/pull/43) |
| [TASK-P03-009](TASK-P03-009.md) | Correct stale phase and architecture status text (source map §6) | Documentation (hygiene); merge after #40. **Verified**; Merged [#45](https://github.com/akibrahimug/gladiators/pull/45) |
| [TASK-P03-010](TASK-P03-010.md) | Record the live replay order and the instrument join (DEC-083, DEC-084) | Documentation (decision record); DEC-054, DEC-083, DEC-084. **Verified**; Merged [#47](https://github.com/akibrahimug/gladiators/pull/47) |
| TASK-P03-001 | Book-state/replay contract, fixtures and invariants for selected feed semantics | Documentation; G02 |
| TASK-P03-002 | Separate simulated-account ledger contract, accounting convention and fixtures | Documentation; G02; independent of book editing after shared event IDs settle |
| TASK-P03-003 | One book/replay implementation slice with deterministic fixture results | Implementation/validation; accepted TASK-P03-001 contract; VAL-003/005 |
| TASK-P03-004 | One account-ledger implementation slice with fixture reconciliation | Implementation/validation; accepted TASK-P03-002 contract; VAL-006 ledger stage |

TASK-P03-003 and TASK-P03-004 may run concurrently only with disjoint files and accepted shared event contracts. Split either further when it would exceed a reviewable PR.

## P04

Candidates are Draft pending G03 and accepted [P04 definitions](../phases/04-features-and-context/README.md).

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| TASK-P04-001 | Versioned feature/context availability, revision and expiry contracts | Documentation; G03 |
| TASK-P04-002 | One selected causal feature or context adapter with fixtures | Implementation; accepted TASK-P04-001 slice |
| TASK-P04-003 | Knowledge-time, uncertainty and regime-shift evidence | Validation; TASK-P04-002; VAL-002 feature stage, VAL-007/008 |

## P05

Candidates are Draft pending G04 and accepted [P05 roles](../phases/05-core-judges-and-managers/README.md).

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| TASK-P05-001 | Cited algorithm alternatives, bounded baseline comparisons and role/decision contracts | Research/documentation; G04; VAL-009 bounded stage |
| TASK-P05-002 | One accepted Core/Judge research-decision slice and provenance | Implementation; accepted TASK-P05-001 contract |
| TASK-P05-003 | Deterministic Gatekeeper (CMP-12) policy slice with controlled ledger/simulator stubs | Implementation/validation; accepted policy; VAL-010/011 bounded stage |

Policy authority and values must be decided before TASK-P05-003 is Ready. Contract changes remain coordinator-owned.

## P06

Candidates are Draft pending G05 and accepted [P06 assumptions](../phases/06-simulation-and-validation/README.md).

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| TASK-P06-001 | Pre-registered evaluation, held-out dataset and execution/cost assumptions | Documentation; G05; criteria set before results |
| TASK-P06-002 | One simulator/execution-model integration slice | Implementation; accepted TASK-P06-001 assumptions |
| TASK-P06-003 | Reproducible held-out, sensitivity, risk and ledger evaluation evidence | Validation; TASK-P06-002; VAL-006/009/011 integrated stages, VAL-012/013 |

## P07

Candidates are Draft pending G06 and accepted [P07 paper-only scope](../phases/07-paper-readiness/README.md).

| Candidate ID | Bounded outcome | Type / dependency |
| --- | --- | --- |
| TASK-P07-001 | Paper-readiness plan and operations runbook with responsibilities | Documentation; G06 |
| TASK-P07-002 | One explicitly assigned paper-only monitoring or recovery slice | Implementation; accepted TASK-P07-001 scope |
| TASK-P07-003 | Paper-boundary, recovery/stop/incident rehearsal and handover evidence | Validation; required prior outputs; VAL-014 |

G07 concerns readiness. Starting a paper exercise retains the separate decision in P07. Live trading is outside this task board.

## Create a runnable packet

For each selected candidate, copy the template to its TASK-ID file, fill exact source sections/accepted decisions and permitted file paths, split scope until one coordinator can deliver a reviewable PR, add the card here, then set Ready only when the readiness rule holds. Discover verification commands from the actual codebase; the current documentation workspace contains no application test commands.

A worker result must identify its task, exact inputs/base, paths changed, acceptance evidence, checks and unresolved decisions. For implementation use the workflow's verified worktree and integration rules.

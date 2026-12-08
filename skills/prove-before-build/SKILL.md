---
name: prove-before-build
description: Evidence-driven methodology for improving software throughput, performance, latency, reliability, cost, or scale without shipping false promises. Requires a closed capacity budget, a recurring shipped-fix scorecard, a read-only shadow candidate leaderboard, a digital-twin solution replay with false-block checks, and a code-to-log mechanism and adoption audit BEFORE editing product code. Use whenever asked to speed up or scale a system ("make this 5x/10x faster", "fix bottlenecks", "why is productivity/output still low"), prioritize optimization candidates, audit why previous fixes did not move the needle, design caching/gating/parallelism/offload improvements, or validate whether a proposed fix will actually hold in production before building it.
---

# Prove before build

Passing unit tests and deploying code does not prove an improvement moved the real-world outcome. Most optimization
waves under-deliver (in the worked case behind this skill, roughly 70% of expected gains failed to materialize on first
pass) because teams ship from static theories, proxy metrics, or soft prompt rules instead of live counterfactual
verification against the real code path.

**Core rule:** Do not write product code for a performance, throughput, cost, or reliability improvement until (1) its
live counterfactual replay holds across multiple rolling windows, (2) its safety/false-block rate is measured against
real succeeded traffic, and (3) the underlying source code and lowest-level execution logs confirm the mechanism is real.

Terms used throughout:
- **Capacity budget** — a closed 100% accounting of where the system's time, compute, or money actually goes.
- **Shadow candidate** — a proposed lever scored counterfactually on live traffic with zero product code changed.
- **Digital-twin replay** — replaying live events/logs through the exact proposed rule, cache key, or guard to measure
  both safe net savings and real edge cases / false-blocks.
- **Adoption certainty** — the probability the change actually executes in production (`MECHANICAL` vs `ADVISORY`).
- **Delivery certainty** — the probability the mechanism delivers the claimed gain once executing (code-to-log grounded).

## Workflow

Run stages 1–5 **read-only** before touching product code. Stage 6 lands one verified change at a time and keeps scoring
it after deploy.

```
Prove-before-build checklist:
- [ ] 1. North Star & closed capacity budget (100% of time/compute/cost accounted for, plus host headroom)
- [ ] 2. Shipped-fix scorecard running on a schedule (HELD / PARTIAL / NOT HELD vs pre-fix baseline + live build check)
- [ ] 3. Shadow candidate leaderboard (top ~10 levers scored counterfactually on live rolling traffic; low-yield falsified)
- [ ] 4. Digital-twin solution replay on Top 5 (safe net savings + false-block rate on succeeded runs; v1 → v2 hardened)
- [ ] 5. Mechanism & adoption audit (source-code emitter read + lowest-level runner/phase logs opened + adoption vs delivery scored)
- [ ] 6. Promote one-by-one, instrument firing/hit rate, land cleanly at the owning module, verify HELD across rolling windows
```

### 1. Anchor on the real outcome and close the capacity budget

Name the real-world North Star metric at constant quality (e.g., completed production units/day, p95 user latency, cost
per completed job) — never an activity proxy (commits, tests run, tasks started).

Then account for **100% of available capacity** in one rolling window (typically 24h):
- Bucket every hour/dollar/core: productive work, retries/failures, remote waits, queuing, local overhead, idle/blocked.
- Capture **host headroom** beside it (CPU idle, memory/swap pressure, disk I/O, load, sockets/locks). A fix that shifts
  work onto an already-saturated host trades one bottleneck for a worse one.
- Compare the remaining gap to the target (e.g. 2.1× today vs 10× target) directly against the budget buckets. If a
  proposed fix attacks a bucket worth 2% of capacity, it cannot move the needle no matter how clever it is.

### 2. Score shipped fixes first (recurring, never one-shot)

Before proposing a new wave, put every recently shipped fix on a recurring read-only scorecard (cron / systemd timer,
e.g. every 2h, writing latest markdown + append-only JSONL history):
- **Confirm the running build first** — verify the deployed artifact/process actually contains the shipped symbols; never
  grade stale code.
- **Grade each fix** against its exact pre-fix baseline:
  - `HELD` — target metric clearly improved and stays improved across windows.
  - `PARTIAL` — moved in the right direction, materially short of expected impact.
  - `NOT HELD` — flat or worse than baseline.
- A `NOT HELD` fix is a free lesson: diagnose *why* it failed (ignored prompt rule? wrong cache key? overridden
  downstream? wrong layer?) before designing the next fix so you do not repeat the same failure mode.

### 3. Build a read-only shadow candidate leaderboard

Maintain a ranked list (~10 candidates) of potential levers covering enough of the capacity budget to reach the goal.
For every candidate, write a read-only counterfactual query against live rolling traffic (**zero product code edited**)
and classify each as `CONFIRMED`, `MODERATE`, or `FALSIFIED`:
- **Never judge from gut feeling** — test even "obvious" ideas (like offloading remote work locally, or indexing a slow
  query that fires often) and let the 24h hours-saved number kill low-yield work immediately.
- Keep tracking the top ~10 every cycle so you see whether a candidate is steady across days or a one-hour fluke.

### 4. Run a digital-twin replay on the Top 5 concrete solutions

A candidate ("cut retry waste") is not a solution. For the Top 5 candidates, specify the **exact proposed mechanism**
(the cache key, the overlap guard, the retry gate condition, the timeout cap) and replay the last 24h of live traffic
through it:
- **Deduct safety guards** — subtract every run that *must* still execute (shared-config edits, file overlaps,
  uncommitted changes, legitimate retries after code changed). Report **safe net savings**, never raw bucket size.
- **Replay against succeeded runs to measure false-blocks** — any gate or short-circuit must be tested against live
  runs that *succeeded*. A gate that blocks 14 of 28 eventual successes is broken, even if it saves 40h of failures.
- **Iterate in the twin (`v1 → v2 → v3`)** — tighten keys, split bundled ideas (keep the clean cap, drop the noisy gate),
  and log exact failing/edge-case run IDs until false-blocks are near zero across multiple windows.

### 5. Mechanism & adoption audit (MANDATORY before marking `READY`)

This is the gate that catches the blind spots a twin alone misses. Before any shortlisted winner moves to code, separate
and audit **two independent probabilities**:

1. **Adoption certainty** — Once shipped, will it actually run on the target traffic?
   - `MECHANICAL` (~95–100%): enforced in core runtime, compiler, launcher, cache layer, or hard gate. Cannot be skipped.
   - `ADVISORY` (~5–20%): prompt text, doc rule, convention, or optional flag. Agents and humans default around it under
     load. Never budget >15% of a bucket from an advisory change.
2. **Delivery certainty (code-to-log grounding)** — Once running, will it actually produce the simulated savings?
   - **Read the exact source lines** that emit every event/metric the twin queried. Verify what each row actually means
     (does one execution emit multiple rows? does a nested step close and re-open its parent?).
   - **Open the lowest-level execution logs** (runner phase logs, kernel/OS counters, build logs, DB query plans) — never
     trust a summary table alone. Inspect at least one complete single-run start/end timeline to separate **blocking**
     wall-clock phases from **background-overlapped** work, measure existing cache hit rates, and count duplicate
     concurrent misses on the exact same key.

**Readiness gate:** A solution may be labelled `READY` only when all five hold:
1. Confirmed across ≥2–3 rolling windows (not a single spike).
2. Exact code emitter AND lowest-level execution logs inspected (no proxy-only math or unverified step sums).
3. False-block / regression check replayed against live succeeded runs (~0% false-blocks).
4. Enforcement path is `MECHANICAL` (or advisory impact is honestly discounted to ≤15%).
5. Safe net savings after guards and host limits remain large enough to matter.

### 6. Promote one-by-one, instrument, and re-score

- Land the verified mechanism cleanly at the module that owns the behaviour, deleting what it replaces.
- Emit explicit telemetry for the mechanism itself (cache hit vs miss reason, coalesced waiter count, guard skip count,
  phase duration) so the next scorecard cycle proves *why* it moved — or immediately exposes why it did not.
- Move the shipped fix onto the Stage 2 scorecard and keep scoring until it holds across rolling 24h windows.

## The six blind spots that make bad ideas look great

Check every shortlisted candidate against this exact list before writing code. Each one was caught live with real data
(full numbers in [references/worked-case-throughput.md](references/worked-case-throughput.md)).

| # | Blind spot | How it fools you | Mandatory check to catch it |
|---|---|---|---|
| **1** | **Instrumentation split / double-counting** | Querying summary events (`HAVING count(*) > 1`, `sum - min`) treats split rows as repeated work. A nested step switching out and back splits one legitimate 25m run into a `0.00m` stub + one `25m` row, turning real first-run work into fake "repeat waste". | Group by `(step, pass, order_rank)` and check `1st`-rank duration **AND** read the source lines that emit the event. A `1st` rank averaging ~0s is a split-event artifact, not a retry. |
| **2** | **Proxy-variance & background-overlap illusion** | Seeing p90=21m vs p25=5m on summary logs and claiming "clamp to p25 saves 46h" without opening lower-layer phase logs — OR summing raw phase durations (`38.2h`) without checking whether a phase runs in the background overlapped with other steps (`0.1h` actual blocking). | Open raw lowest-level runner/phase logs for 100–1,000+ recent runs **and** print one full run's start/end timestamps. Compute strictly non-overlapping blocking wall-time, existing cache hit rate, and concurrent duplicate-key miss races. |
| **3** | **Advisory / prompt compliance illusion** | Writing a rule into prompts, docs, or guidelines and budgeting 50–80% adoption. Under load, actors follow the default mechanical path (e.g. local share moved `0.4% → 6.6%`). | Tag every fix `MECHANICAL` or `ADVISORY`. If it relies on compliance rather than code/routing enforcement, cap expected capture at ≤15% or redesign it as mechanical. |
| **4** | **Over-broad key / unscoped history** | Keying a cache on global repo `HEAD` in a multi-actor repo (busted every few minutes → 5.9% hit rate), or scoping a conflict guard across all historical runs (98–100% false positives from weeks-old closed work). | Replay the **exact** proposed cache key or predicate over 24h of live commits/events in the twin. Print hit rate, top invalidation causes, and false-positive rate before coding. |
| **5** | **Blind-retry vs legitimate-failure confusion** | Seeing 55h of repeat failures and assuming a retry blocker recovers it. In reality most retries *did* change code/inputs and still failed legitimately; a naive blocker false-blocks eventual successes. | Always replay blocking gates against **succeeded** outcomes too. Split raw retry waste into: (a) truly blind unchanged retries, (b) hang/timeout caps, and (c) legitimate failures after edits. |
| **6** | **Host-constraint & eligibility blindness** | Proposing to move slow remote work locally without checking how many workloads actually qualify or whether the local host is already saturated (memory/swap/load). | Measure both workload eligibility % **and** live local host metrics (swap, load, CPU idle, disk I/O) in the same scorecard. Never offload onto a thrashing host. |

## Stop signs

If any of these appears in your analysis or proposal, stop and return to Stage 4 or 5 before writing code:

- **A big savings number derived from a single summary table without opening the emitting code or lower-layer logs.**
- **Summing step durations across a run without verifying they are sequential rather than background-overlapped.**
- **A candidate marked `READY` after one snapshot instead of multiple rolling windows.**
- **A proposed gate or short-circuit never replayed against live succeeded runs for false-blocks.**
- **An improvement whose adoption depends on prompt text, docs, or "actors should remember to…".**
- **A cache key that hashes global mutable state (`HEAD`, whole repo tree, unpinned env) in a concurrent system.**
- **Optimizing a bucket without showing its share of the closed 100% capacity budget.**
- **Calling a shipped fix "working" because unit tests pass or the commit landed, without a rolling `HELD` scorecard reading.**
- **Bundling 5–10 unvalidated fixes into one wave so nobody can tell which helped, which did nothing, and which regressed.**

## Reference

- [references/worked-case-throughput.md](references/worked-case-throughput.md) — the worked empirical case:
  16 shipped fixes across 3 waves, the 264 worker-hour budget, the shadow leaderboard, digital-twin v1 → v3, and the
  code-to-log audit that exposed a 10× overstatement (`49.6h → 6.2h`), caught a background-overlap phantom
  (`38.2h → 0.1h`), and uncovered the real `~118h/24h` mechanical bottlenecks.

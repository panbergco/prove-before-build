# Worked case: scaling an autonomous engineering fleet (Dec 2026)

## Contents
- What happened
- The closed 24h capacity budget
- Shipped-fix scorecard: why ~70% of expected gains missed
- Shadow candidate leaderboard (what died before a line of code was written)
- Digital-twin v1 → v2 replay (what edge cases surfaced)
- The mechanism & adoption audit (three final blind spots caught live)
- Summary takeaway table

## What happened

A 12-worker autonomous software delivery fleet running on a single host with an event-sourced task orchestrator and
ephemeral remote cloud test sandboxes averaged **18 completed tasks/day** (+1,070 net production lines/day, 3.1×
close attempts per completion, 22.6 policy blocks per task). The goal was **5×–10×** sustained production output at
constant quality (**90–180 completions/day**).

Sixteen fixes were built and deployed across three waves (parallelized checks, cached test listings, socket leak fixes,
database partial indexes, flow tuning, and harness caching). Every fix passed its unit tests, every symbol was verified
live in the running builds, and host health improved sharply (CPU idle 1% → 43–71%, runtime sockets 1,189 → 32,
parallelized checks avg 11.0m → 4.2m).

Yet rolling 24h throughput only reached **38–39 completions/day (2.1×–2.2×)** — and **43–47/day (2.4×–2.6×)** after the
final wave — short of 10× by **137 completions/day**. Rather than blindly shipping a fourth wave, we switched to a
read-only **outcome scorecard + shadow candidate leaderboard + digital-twin replay** running every 2 hours, and audited
the exact emitting code and raw runner phase logs before touching any product code.

## The closed 24h capacity budget (11 active worker lanes = 264 worker-hours)

| Bucket | 24h live spend | Share of 264h |
|---|---:|---:|
| Remote cloud dev test suites (`481–518` runs; `34` local = `0.1h`) | **94.6–105.8h** | **36–40%** |
| Refused / failed close runs (`90–94` runs) | **94.6–98.0h** | **36–37%** |
| Succeeded close runs (`38–39` runs) | **14.6–16.5h** | **6%** |
| Coding, planning, idle/starved, waiting (`12.6k–13.4k` turns) | **46–58h** | **17–22%** |

**Key insight:** **72–77%** of the fleet's entire 24h capacity went to remote test runs and failed close attempts.
Adding more model quota alone could not unlock 10× throughput while those two buckets stayed unchanged.

## Shipped-fix scorecard: why ~70% of expected gains missed

At 21 hours post-deploy, the 14 tracked fix groups graded **7 HELD · 4 PARTIAL · 3 NOT HELD**:

| Failure class | Live example | Baseline → Live | Root cause |
|---|---|---|---|
| **Advisory prompt rule ignored** | Local `$0` unit-test pyramid rule in instructions | `0.4% → 6.6%` local | Soft prompt guidance did not change default routing; 93.4% of suites still ran remotely. |
| **Unscoped history / wrong guard** | Line-level stale-file conflict guard + slow-write check | `71 → 94` blocks/24h | **94/94 (100%)** conflict blocks fired against edits from *prior archived tasks* (up to 22 days old); slow-write came from an unindexed `LIKE '%sha%'` scan (`1.8s`). |
| **Downstream override** | Soft same-area task affinity in scheduler | `32.6% → 29.4%` same-area | Soft preference was overridden downstream; workers kept hopping across 4–6 unrelated areas. |
| **Over-broad cache key** | Shared-tree verification cache | `3 / 51` hits (`5.9%`) | Keyed on full repo root `tree(HEAD)`. With 12 workers committing docs/proofs continuously, `HEAD` moved every few minutes and busted the cache for everyone. |

## Shadow candidate leaderboard (what died before writing code)

Counterfactual 24h queries ran every 2 hours with zero product edits and killed two tempting ideas immediately:

- **Local offload of pure in-process tests (`C4`):** Only **16 of 481** remote runs were pure in-process
  (`3.9h/24h`); **97%** genuinely booted heavy infra (browser/DB/cloud) — AND the host was already at **28–32 / 41 GiB
  swap** and **load 5.4–11.1**. Offloading locally would have saved almost nothing while thrashing the host.
- **Indexing slow write checks (`C6`):** Fired **408–567 times/24h** — looked noisy in logs, but summed across all 12
  workers it totaled only **13.4–18.4 minutes/24h (0.2–0.3h)**. Not a throughput lever.

## Digital-twin v1 → v2 replay (what edge cases surfaced)

Promoting the Top 5 candidates to concrete solution specs and replaying 24h of live traffic exposed fatal flaws in naive
`v1` designs before any code existed:

- **Retry blocker gate (`S-C8`):**
  - Raw repeat refusals looked huge (`55.1h/24h`).
  - Replaying `v1` against **succeeded** closes caught **14 of 28 false-blocks (50%)**.
  - Hardening to `v2` (block only if no new commit, no spec edit, and no passing suite + 10m cloud-unreachable cap) cut
    false-blocks to `1/28`, and exposed the real split: **57 of 62 repeat refusals (39h) DID change code or criteria
    and still failed legitimately**. Only **1.2h** (`5` runs) were blind retries; the clean win was splitting out the
    **6.8h** `cloud-unreachable` fail-fast cap (`S-C2`).
- **Consecutive partial-run test cache (`S-C10`):**
  - `v1` keyed on global `HEAD` → only **1.5h** (`8` hits).
  - `v2` keyed on task own-files + disjoint-main check → **6.8–8.0h** (`44–51` safe hits, 5–6× jump), while flagging
    `23` real overlaps, `43–50` uncommitted edits, and `2` flake flips (`3.8–4.3%`).
- **Context reset at task boundary (`S-C14`):**
  - Proved **75% (24/32)** of tasks started at ≥200k tokens (avg `244k` — a major **token-cost win**), but
    **falsified the speed claim**: lean turns averaged `20.6–21.0s` vs fat turns `18.6–19.5s` (**0h speed gain**).

## The mechanism & adoption audit (three final blind spots caught live)

Before promoting the two `v2` frontrunners (`S-C3` at **49.6h/24h** and `S-C9 v2` at **45.8h/24h**), auditing the exact
emitting source code and opening all **1,346** raw 24h runner phase logs caught three huge blind spots:

### Blind spot A: Split-event double-counting (`S-C3`: `49.6h` claimed → `6.2h` real)
- **What fooled the twin:** Querying step-completion events for `(task, attempt, step)` with `count(*) > 1` and
  summing `sum(minutes) - min(minutes)`.
- **What the source code actually did:** The copy helper switched the active step tracker to `"copy"` *inside*
  `tip-run` and `declared-checks`, closing the parent step after ~50ms (`0.00m`), running `copy`, and re-opening the
  parent step for the real `25m` execution — splitting **one** legitimate run into **two** rows.
- **Live proof by `(step, pass, order_rank)`:** 1st-rank `tip-run` = **58 rows totaling 0.03h** (2s stubs); 2nd-rank =
  **65 rows totaling 32.1h** (the single real execution). True recoverable dedupe ceiling was **6.2h/24h** — **8–10×
  smaller** than claimed.

### Blind spot B: Proxy-variance vs real phase logs (`S-C9`: guessed `45.8h` from p25 → real non-overlapping budget exposed)
- Opening all **1,346** raw 24h cloud-sandbox `.jsonl` phase logs (actual wall-time = **219.8h**) showed the runner
  **already** cached **77%** of runs (`55%` warm tree copies with `0.1h` build, `21%` build-cache hits in `39s`).
- Real non-overlapping 24h phase breakdown:
  - `command` (actual tests): **59.3h** (27.0%)
  - **`tree_build` on cache misses (`315` runs):** **55.1h** (25.1%) — and **`123` of `315` misses (`39%`) on `60` keys
    were duplicate rebuilds of the exact same cache key (`122` overlapping in-flight!) = `22.6h/24h` wasted directly**
  - **`tree_copy_wait` (idle queue before sandbox start):** **46.2h** (21.0%) across `417` runs (`36.3h` waiting on miss
    builders, **`8.3h` waiting even when the builder HIT build cache**, max `23.9m`)
  - **`services` (DB/broker startup):** **27.0h** (12.3%) — **`12.4h` ran sequentially after `tree_build`** (`9.6h`
    exact `min(build, services)` recoverable via an existing parallel-overlap config flag!)
  - `create` (VM boot): **17.3h** (7.9%)

### Blind spot C: Background-overlap phantom (`tree_copy`: `38.2h` raw → `0.1h` blocking)
- Summing `end.ms` for the `tree_copy` snapshot step gave **38.2h/24h** — looking like a top-3 bottleneck.
- Printing a single run's start/end timestamps proved `tree_copy` launched asynchronously with `background: true` **1
  second** before `services` and finished in parallel with `services + command`. True non-overlapping blocking wall-time
  across all 1,346 runs was **0.1h/24h**.

## Summary takeaway table

| What looked great on paper | What verification revealed | How to spot it next time |
|---|---|---|
| Local test-pyramid prompt rule | Only `0.4% → 6.6%` adoption | Classify `MECHANICAL` vs `ADVISORY`; cap advisory capture at ≤15% |
| Global-`HEAD` verification cache | `5.9%` hit rate (`3/51`) — `HEAD` moved every few minutes | Replay exact cache key against 24h live commits before coding |
| Local offload + slow-write index | `3.9h` on a swap-saturated host; `0.2h/24h` slow writes | Close the 100% capacity budget + check live host headroom first |
| Naive retry blocker (`55h` raw) | False-blocked `14/28` succeeded runs; only `1.2h` blind retries | Always replay gates against succeeded runs; split hang caps from edited retries |
| Context reset for speed | Major token-cost win (75% start ≥200k), `0h` speed win (`20.6s` vs `18.6s`/turn) | Measure actual per-turn speed split before claiming throughput |
| Repeat-step savings (`49.6h` claimed) | Nested step switch split 1 run into `0.00m` + `25m` → real `6.2h` | Inspect `(step, pass, order_rank)` durations AND read the emitting code |
| Background snapshot step (`38.2h` raw) | Ran asynchronously over `services + command` → **`0.1h` blocking** | Print one full run's start/end timeline before summing step durations |
| Proxy p25 variance (`45.8h` guessed) | `77%` already cached; real `~118h` is queue wait + `122` concurrent same-key miss races + sequential services | Always open raw lower-layer phase logs before designing the fix |

# prove-before-build

**Prove that an optimization will actually hold and deliver in production — before writing a line of product code.**

An agent skill for throughput, performance, latency, reliability, and cost engineering. It replaces "ship a wave of
plausible fixes and hope" with a six-stage, read-only verification loop:

1. **Close a 100% capacity budget** — account for every hour, core, or dollar against the real North Star outcome
   (plus live host headroom) before optimizing any bucket.
2. **Score shipped fixes on a recurring schedule** — grade prior changes `HELD`, `PARTIAL`, or `NOT HELD` against
   their pre-fix baselines after confirming the new build is actually running.
3. **Run a read-only shadow candidate leaderboard** — score ~10 candidate levers counterfactually on live rolling
   traffic and kill low-yield or host-blocked ideas immediately.
4. **Replay the Top 5 concrete mechanisms in a digital twin** — simulate the exact proposed cache key, lock, or gate
   over live traffic to measure **safe net savings** and **false-blocks on succeeded runs** (`v1 → v2` hardening).
5. **Run a mandatory mechanism & adoption audit** — separate *adoption certainty* (`MECHANICAL` vs `ADVISORY`) from
   *delivery certainty* by reading the exact source lines emitting the metric **and** opening the lowest-level
   runner/phase logs.
6. **Promote one verified lever at a time** — instrument hit/skip/wait telemetry, land cleanly, and keep scoring until
   the change reads `HELD` across rolling windows.

## Why it exists (measured)

Written from a live 12-worker autonomous engineering fleet optimization (Dec 2026):

- **Before the methodology:** 16 tested fixes across three waves were deployed promising 5×–10× throughput. Rolling
  output only moved 2.1×–2.6× (**6 of 14 fix groups `HELD`**) because prompt rules were ignored (6.6% adoption), a
  global-HEAD cache hit only 5.9% of the time, and guards scanned weeks-old history (98% false positives).
- **With read-only shadow replay + code-to-log auditing (zero product code changed):**
  - Immediately falsified two tempting ideas worth `<4h/24h` (one on an already swap-saturated host, one totaling
    `0.3h/24h`).
  - Caught a naive retry-blocker that false-blocked **14 of 28 (50%)** live succeeded runs before any code existed.
  - Caught a **10× measurement bug** in our own #1 shortlisted winner (`49.6h → 6.2h/24h`), caused by nested step
    transitions splitting a single legitimate run into a `0.00m` stub + real row.
  - Caught a **background-overlap phantom** (`38.2h` raw snapshot time → `0.1h` actual blocking wall-time).
  - Uncovered the real non-overlapping bottlenecks in raw runner phase logs: **46.2h/24h** serialization queue wait,
    **22.6h/24h** concurrent duplicate rebuilds of identical cache keys (`122 of 123` overlapping in-flight), and
    **9.6h/24h** sequential service startup already solvable by an existing overlap flag.

Full empirical case: [skills/prove-before-build/references/worked-case-throughput.md](skills/prove-before-build/references/worked-case-throughput.md).

## The six blind spots it catches

| # | Blind spot | How to catch it before coding |
|---|---|---|
| **1** | **Instrumentation split / double-counting** | Group summary rows by `(step, pass, order_rank)` AND read the emitting source lines; a `1st` rank near `0s` is a split event, not a retry. |
| **2** | **Proxy-variance & background-overlap illusion** | Open raw lowest-level runner phase logs and inspect a single run's start/end timestamps to separate blocking time from parallel background work. |
| **3** | **Advisory / prompt compliance illusion** | Classify every fix `MECHANICAL` vs `ADVISORY`; cap budgeted capture of advisory rules at ≤15%. |
| **4** | **Over-broad cache key / unscoped history** | Replay the exact proposed key or guard predicate over 24h of live commits/events to measure hit rate and false positives first. |
| **5** | **Blind-retry vs legitimate-failure confusion** | Replay blocking gates against live **succeeded** runs to measure false-block rate; split hang caps from code-changed retries. |
| **6** | **Host-constraint & eligibility blindness** | Measure workload eligibility % alongside live local CPU, memory/swap, and I/O headroom in the same scorecard. |

## Install

The skill is one folder in the open [Agent Skills](https://agentskills.io) format:
`skills/prove-before-build/` (`SKILL.md`, `references/`).

**Claude Code**

```
/plugin marketplace add panbergco/prove-before-build
/plugin install prove-before-build@prove-before-build
```

**Codex**

```
codex plugin marketplace add panbergco/prove-before-build
```

Then install it from the plugin browser. Or as a plain skill:

```
git clone https://github.com/panbergco/prove-before-build ~/.local/share/prove-before-build
ln -s ~/.local/share/prove-before-build/skills/prove-before-build ~/.agents/skills/prove-before-build
```

Invoke with `$prove-before-build`, or ask to optimize, scale, or audit why previous fixes under-delivered.

**pi**

```
pi install git:github.com/panbergco/prove-before-build
```

**oh-my-pi (omp)**

omp reads `~/.agents/skills/`, so the Codex symlink above covers it. Or link it into
`~/.omp/agent/skills/prove-before-build`. Invoke with `/skill:prove-before-build`.

**Google Antigravity**

```
agy plugin install https://github.com/panbergco/prove-before-build
```

Or link the skill folder into `~/.gemini/config/skills/prove-before-build` (read by the App, CLI and IDE).

**Any other agent** — copy or link `skills/prove-before-build/` wherever your agent reads skills, or point its
`AGENTS.md` at `skills/prove-before-build/SKILL.md`.

## Pairs well with

- [find-before-build](https://github.com/panbergco/find-before-build) — before building something new, find whether an
  existing project already solves it.
- **prove-before-build** (this repo) — before building an optimization, prove the mechanism and real-world gain on live
  traffic and raw logs.

## License

MIT — see [LICENSE](LICENSE).

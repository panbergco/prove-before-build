# prove-before-build

Skill: `skills/prove-before-build/SKILL.md`. Worked empirical case: `skills/prove-before-build/references/worked-case-throughput.md`.

Reach for it before building any throughput, performance, latency, reliability, or cost optimization — or when
diagnosing why previous waves of fixes did not move the real-world outcome.

**The rule it enforces:** do not write product code for an optimization until a closed capacity budget, a live
counterfactual digital-twin replay (including false-blocks on succeeded runs), and a code-to-log mechanism and adoption
audit confirm the gain is real across multiple rolling windows.

# ThinkingEVO

**ThinkingEVO — Evolutionary Thinking & Improvement** is an Agent Skill for bounded, evidence-driven, **comparative iterative improvement**. Default: establish an R0 baseline, then run **three refinement cycles** (R1–R3); a user-specified number overrides the default.

At the end of **every cycle** compare the new result against the selected prior result, immutable R0, and the best verified candidate from *all previous rounds*. Keep the best or preserve qualified alternatives, not automatically the newest version. Compare user-relevant requirements and regressions using real evidence, with `unknown` or `not comparable` when needed.

## Cycle

**R0 baseline → Observe → Critique → Hypothesize → Modify → Verify → Cross-round comparison → Select → Carry forward → repeat**

A revision that improves speed but breaks a required feature is rejected. An iteration may instead strengthen test coverage if the artifact needs no change.

## Complementary Thinking skills

| Skill | Main responsibility |
| --- | --- |
| [ThinkingCNX](https://github.com/funggier/ThinkingCNX) | Maintain the goal, act and verify completion |
| [ThinkingAR](https://github.com/funggier/ThinkingAR) | Adjust investigation depth and verification rigor |
| **ThinkingEVO** | Iterate N times, compare every candidate, select best verified result |

Each skill is independent. Installing all three does not automatically activate the others; explicitly activate them in supported ChatGPT/Codex environments.

## Installation

- ChatGPT Skills (supported accounts): use the standalone **ThinkingEVO-Skill-v1.0.0.zip** from [Releases](https://github.com/funggier/ThinkingEVO/releases).
- ChatGPT Skills-only Plugin: use **ThinkingEVO-ChatGPT-Plugin-v1.0.0.zip**, or the private account plugin link when installed.
- Agent Skills clients: copy the folder `skills/thinkingevo/` into the appropriate skills location.

## Example prompt

> Use ThinkingCNX + ThinkingAR + ThinkingEVO. Preserve my original requirements. Produce R0, then perform three refinement cycles, compare each result with R0, the selected previous result and the best version so far. Show evidence, regressions and the selected final candidate.

## Source

- [Main skill](skills/thinkingevo/SKILL.md)
- [Cross-round comparison](skills/thinkingevo/references/cross-round-comparison.md)
- [Iteration protocol](skills/thinkingevo/references/iteration-protocol.md)
- [Composition contract](skills/thinkingevo/references/interop.md)
- [Round ledger template](skills/thinkingevo/assets/round-record.md)
- [Test matrix](tests/acceptance-matrix.md)
- [Thai design notes](docs/DESIGN_TH.md)

License: MIT.

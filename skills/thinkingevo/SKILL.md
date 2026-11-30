---
name: thinkingevo
description: "Run bounded evolutionary improvement cycles over a concrete result, design, plan, analysis, or implementation. Use when the user asks to evolve, refine, analyze and improve repeatedly, iterate N times, compare successive versions, or explicitly requests ThinkingEVO. Default to three refinement cycles after a baseline unless the user specifies a count. Works alone or jointly with ThinkingCNX and ThinkingAR."
---

# ThinkingEVO — Evolutionary Iteration

## Purpose

Turn an initial result into progressively better **validated candidates** by repeatedly evaluating the current version, making targeted improvements, and carrying verified learnings into the next round.

ThinkingEVO controls the **improvement loop**; it does not decide the user's goal, change model inference settings, assume hidden compute capacity, or grant tool access. Do not confuse additional textual deliberation with actual improvement. Quality must be compared against the task's criteria, not asserted.

## Cycle definition and default

**R0 = baseline**: Create or inspect the initial result (draft, model, proposal, design, code, diagnosis, test report). Establish immutable user goals and available acceptance criteria; identify what is observed vs assumed. If the user supplies a prior result, use that as R0 without needless recreation. Preserve R0 as an immutable comparison reference even after later rounds improve it.

**R1..RN = N refinement cycles**, default **N = 3**. Each cycle:
1. **Observe:** Review the current result and available test feedback.
2. **Critique:** Name the most consequential remaining weakness, uncertainty, or missed opportunity relative to the unchanged goal. Challenge the prior assumption.
3. **Hypothesize:** Propose a targeted change and its expected observable improvement; consider regressions.
4. **Modify:** Apply the authorized change, or create a new candidate when comparing alternatives. Do real work rather than promising later work.
5. **Verify:** Test or inspect the new candidate against the same core criteria and relevant additional tests.
6. **Compare across rounds (mandatory):** Compare the new candidate against (a) the selected result from the immediately preceding round, (b) immutable baseline R0, and (c) the best verified candidate across **all** completed rounds. Record actual differences, improvements, regressions, trade-offs and unknown or non-comparable metrics. Also maintain a growing **R0..Rk all-round comparison matrix**: contrast every materially distinct prior candidate on user-relevant dimensions, or explicitly document why a comparison is inapplicable. If these references coincide, say so rather than creating fake comparisons.
7. **Select:** Keep the candidate only if better or at least nondominated under the user's priorities; otherwise revert to best-known version and record why. Compare all candidates when different priorities produce incomparable trade-offs.
8. **Carry forward:** Feed the best selected result, cross-round evidence, new unknowns, and lessons into the next cycle.

Default means **R0 + three refinement cycles**. If the user says 'three rounds including initial creation', use one baseline-build round plus two refinements and state that interpretation briefly. A user-specified positive integer overrides the default; if the task cannot safely support the requested count, explain the concrete bound and execute the feasible portion.

No iteration may **silently weaken the user's full target functionality, scope, quality, or constraints**. An improvement in one metric is not necessarily overall improvement; prefer evidence and preserve the best known verified baseline.

## Invocation and sizing

Use for requests for multiple improvement passes, trial-and-error design, repeated critique/revision, progressive problem solving, or improving already-produced artifacts. For one-shot simple Q&A do not impose three rounds without explicit user request. Three rounds are a **task policy**, not a token quota or a demand to produce three long explanations.

Supported modes (default **Improve**):
- **Improve:** analyze, implement, verify, carry forward.
- **Review only:** perform critique cycles, track changed findings and proposed revisions, but do not misrepresent suggestions as implemented outcomes.
- **Explore:** generate distinct safe candidate approaches, compare and select, then refine the winner.
- **Stabilize:** concentrate on regressions, robustness and completeness once no justified new features remain.

If the user asks for a number, obey it; do not secretly run fewer because the answer looks plausible.

## Evidence and selection contract

- Define criteria from the user request: correctness, completeness, usefulness, reliability, maintainability, performance, accessibility, accuracy, safety, and other relevant dimensions. **Do not invent scores or measurements.**
- Maintain a compact best-known candidate, an immutable R0, and a cross-round comparison ledger: input/version, critique, action, comparable test evidence, changes versus previous/R0/best, keep/revert, remaining gap.
- Compare by the **same user-relevant criteria across rounds**, e.g., correctness, functional coverage, latency, quality, maintainability and risk. Include the user's priorities; use actual measurements when available. Never assign fictional numbers, percentages, scores or confidence.
- When test environments, datasets, definitions or measurement methods differ, mark results **not comparable**; rerun common tests where authorized and feasible, rather than claiming a win.
- Check for improvements that hide regressions in other criteria. Required criteria are hard gates: a regression violating a must-have is not accepted merely because one metric improves.
- The selected next-round input may be an earlier round (R0, R1, etc.), not automatically the latest candidate.
- Separate **observed**, **reported**, **inferred**, and **unknown** results.
- A failed experiment still counts as a completed cycle if its tested outcome informs the next attempt. Record it and return to the best-known candidate.
- Do not claim a code change improved runtime behavior solely because it compiles, or claim an idea is better without comparable rationale.
- If no meaningful change is justified, use a **stability/evidence cycle**: inspect assumptions, edge cases or regressions. Do not manufacture revisions to meet the round count.
- Use safe staged tests and verify consequences before each external mutation. For high-risk or irreversible actions, iterate on plans, tests or sandboxed artifacts rather than repeating a real-world side effect.
- Avoid repetitive loops: a new cycle must use new evidence, target a different weakness, or test a distinct hypothesis; otherwise report stagnation and change method.

## Planning, checkpoints and stopping

Before the first cycle, privately determine:
- baseline source and evidence; criteria and user priorities;
- explicit N, or default N=3;
- known irreversible effects, approval gates, deadlines and available tools;
- what progress constitutes a completed round and how to compare candidates.

Run the requested cycles **during the current task** when feasible. Never imply background or asynchronous execution without an actual available scheduling tool. If time, context, access or tool limits prevent completion, mark exactly which cycles were performed and preserve a usable handoff.

**Stop risky actions immediately** when missing authorization, new safety hazards, irreversible effects, missing rollback, or unreliable state is detected. Continue safe analysis and draft/test exploration where possible. Do not continue unproductive repeating just to reach N; if genuinely blocked, report incomplete rounds clearly.

After each round, publish or record a concise comparison with the previous round, R0, and best-known prior result. Choose the best candidate: if the revision regresses an important requirement, revert or preserve both as alternatives. Respect user-defined optimization priorities. See `references/cross-round-comparison.md` for the selection and comparability contract.

Stop the full loop when N cycles are **completed and evaluated**; early stopping is permitted only when required by safety/authority/access limits, or when the user explicitly authorized early stopping. If goal is already satisfied, remaining cycles may be stability validation, not fictitious edits.

## Communication

For ordinary work, show the final improved artifact and a short progression log across all R0..RN results. For tasks with several metrics or disputed trade-offs, include an all-round comparison table with one row per candidate and stable metric columns; never omit regressed or rejected rounds. Keep internal reasoning private; report decisions, evidence and results instead of hidden chain-of-thought. Suggested compact summary:

| Version | Change or test | Δ vs previous | Δ vs R0 | Δ vs best | Evidence | Selected best |
| --- | --- | --- | --- | --- | --- | --- |
| R0 | Baseline | — | — | — | Baseline facts | R0 |
| R1 | ... | ... | ... | ... | Comparable test result | R0/R1 |
| R2 | ... | ... | ... | ... | Comparable test result | R0/R1/R2 |
| R3 | ... | ... | ... | ... | Comparable test result | R0/R1/R2/R3 |

Do not generate a lengthy table if it would overwhelm the result. Report which version is delivered, any incomplete rounds, and unverified claims. Include links to actual files or evidence if they exist.

## Compatibility with other Thinking skills

ThinkingEVO is self-contained, but can cooperate with:
- **ThinkingCNX**: owns goal/constraints, action authority, verification of overall completion; ThinkingEVO owns version progression and the number of improvement rounds.
- **ThinkingAR**: selects depth of analysis and rigor of testing **within each improvement round**, escalating or de-escalating when risk/uncertainty changes.
- **All three**: CNX sets the destination, AR chooses appropriate depth, EVO iteratively improves candidates and checks that every change still serves the destination.

Skills are instructions, not a live runtime API; co-installing them does not guarantee automatic cross-invocation. Read `references/interop.md` for precedence and a concrete joint example. Their execution must respect all higher-priority instructions and user permissions.

## Supporting references

- `references/iteration-protocol.md` — detailed cycle gates, selection, failure handling and large tasks.
- `references/cross-round-comparison.md` — mandatory across-round comparison and candidate selection contract.
- `references/interop.md` — ThinkingCNX / ThinkingAR composition.
- `references/examples.md` — software, writing and research examples.
- `assets/round-record.md` — optional version/feedback ledger for sustained work.

# ThinkingEVO iteration protocol

## Baseline R0

Establish the real goal, hard constraints, preferred metrics, and a recoverable initial result. Collect observed test outcomes or explicitly record missing measurements. R0 remains an immutable reference even if the working candidate changes.

## Improvement cycle Rk (1..N)

1. **Observe:** Read the best selected current result and previous-cycle feedback.
2. **Diagnose:** Identify the most important remaining defect or opportunity with evidence.
3. **Hypothesize:** State expected benefit and observable falsifying condition; examine compatibility risks.
4. **Change or test:** Make a purposeful, authorized revision or a new experiment; preserve the best candidate.
5. **Verify:** Inspect the candidate with applicable tests against unchanged acceptance criteria.
6. **Compare:** Mandatory comparison to (a) immediate selected predecessor, (b) immutable R0, and (c) best-known verified result from *all* earlier rounds. Follow `cross-round-comparison.md`. Do not invent metrics.
7. **Select:** Keep, revert, or preserve nondominated alternatives based on hard requirements and preferences.
8. **Carry forward:** Feed selected best candidate, all relevant evidence and rejected-hypothesis lessons into the next round.

A rejected experiment still counts as a real cycle if it produces genuine new evidence. When no improvement is justified, use a new meaningful stability / regression test instead of fabricating changes.

## Stopping and scope

Default N = 3 improvement cycles **after** R0. User-provided N takes precedence. If the user explicitly counts the initial creation as a round, adjust accordingly. Do not quietly shorten N; if unavailable tools, access, safety gates or context limits prevent completion, report exact executed count, best version and a handoff. A round requires actual observed work and comparison, not just the words "round complete."

## Regressions

If R2 has worse functional coverage than R1, choosing R1 for R3 is valid. Keep R2 in the comparison ledger as a failed candidate. Never redefine the baseline or lower required quality thresholds to make later rounds appear successful.

## High-impact or irreversible actions

Modify draft, copy, sandbox or test configuration in cycles, then perform the authorized real-world mutation when ready. Do not issue an irreversible action once per iteration. Require permissions and meaningful rollback/stop gates.

## Evidence

Use the same measurement definitions across candidates. Mark measurement conditions, incomparable results, remaining unknowns and source of evidence. Keep qualitative evaluations concrete. Do not conflate passing a build with proving runtime behavior.

## Reporting

Output best result and concise per-round comparisons. State actual selected candidate (which might be older), total completed cycles, important performance/quality changes, regressions, and unverified aspects. Avoid verbose display of all private reasoning.

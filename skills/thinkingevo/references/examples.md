# Illustrative examples (not observed benchmark results)

## A. Code and regressions

R0: Current implementation builds but capture remains silent. Preserve that observed baseline.

R1: Inspect endpoint mapping; fix a verified defect and test recording. Compare output with R0 and selected prior result.

R2: Improve format negotiation; measured throughput may increase but a required format fails. Compare to R1 and R0, reject the candidate, and keep R1 as best.

R3: Use the selected R1 baseline to target another bug or run independent regression tests. Final version may still be R1. Report three actual cycles and what they established.

## B. Evolving a written proposal

R0: Draft plan with objective and success criteria.
R1: Address missing scope, then compare completeness with R0.
R2: Improve feasibility and evidence, compare R2 vs R1 and R0.
R3: Improve clarity and preserve previously gained coverage; compare all drafts.
Use the same qualitative criteria and show concrete differences rather than invented point scores.

## C. Stable already-good artifact

R0 meets all requirements.
R1: test edge cases, no revision warranted.
R2: check compatibility, no revision warranted.
R3: independent validation, no revision warranted.
Report that R0 remains best while verification confidence increased. This is legitimate only if each round produces meaningful new evidence.

## D. User requests five cycles

Run R0 then R1–R5, using each selected best as next input. If only R1–R3 actually execute before a blocker, label R4–R5 unperformed and provide a factual handoff; never claim unattended work.

## E. Irreversible effects

For a user-requested public release, evolve the draft, changelog and test plan over three cycles, compare versions, and perform publication once after the required verification. Do not create three releases unless the user explicitly authorizes three real releases.

# ThinkingEVO cross-round comparison (mandatory)

## References for each completed cycle Rk

Every cycle with a new candidate Ck must explicitly compare:

1. **Prior selected result P(k-1)**: what the agent actually carried into this round.
2. **Immutable R0 baseline**: original quality and original requirements.
3. **Best verified candidate B(k-1)**: strongest prior candidate across *all* completed rounds, not just the latest one.

If the reference candidates are identical, reuse the same measurements and explain the overlap. Keep all distinct candidate outcomes in the ledger, including rejected experiments. On every new Rk, append a complete row to an **all-round scorecard** with consistent metric columns R0..Rk and examine meaningful comparisons against every materially different earlier candidate, not only the three minimum references.

## Comparable evidence

Use stable success criteria defined before the first modification. Record for each meaningful dimension:
- metric or qualitative rubric, direction (higher/lower/better), must-have vs optional;
- evidence source (test, measurement, artifact comparison, documented review);
- tested environment / input or dataset / tool version and methodology where relevant;
- observed value or explicitly `unknown` / `not comparable`.

Prefer real units: e.g., ms latency, failed tests / total, supported sample formats, exact missing requirements, defects found, measured throughput. **Never invent numerical improvements or subjective scores.**

Where changed hardware, software, datasets, tooling, setup or test coverage invalidate comparison, mark as **not comparable**, explain why, and rerun equivalent tests when possible. When change is subjective, use the same explicit criteria across rounds and give concrete comparative examples, not fake precision.

## Example ledger layout

| Candidate | Parent | Criteria / evidence | vs parent | vs R0 | vs previous best | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| R0 | — | Observed baseline | — | — | — | B0=R0 |
| R1 | R0 | Measured improvement, risks | Better/same/worse/unknown | Better/same/worse/unknown | Better/same/worse/unknown | Keep/revert |
| R2 | best selected after R1 | Observed comparison | ... | ... | ... | Keep/revert |
| R3 | best selected after R2 | Observed comparison | ... | ... | ... | Keep/revert |

Record important numbers or the direct evidence separately; plain labels do **not** substitute for supporting observations.

## All-round scorecard

Use columns that match the user's outcome, for example:

| Result | Correctness tests | Required features | Latency (ms) | Quality findings | Evidence comparable? | Selected? |
| --- | --- | --- | --- | --- | --- | --- |
| R0 | observed / unknown | observed / unknown | observed / unknown | concrete notes | yes/no | yes/no |
| R1 | ... | ... | ... | ... | ... | ... |
| R2 | ... | ... | ... | ... | ... | ... |
| R3 | ... | ... | ... | ... | ... | ... |

Do not fill example values as though they were observations. A full pairwise numerical matrix is optional when redundant; the all-round scorecard and explicit cross-round conclusions are mandatory.

## Candidate selection

1. Reject candidates that violate a required feature, safety condition, accuracy constraint, or regression gate.
2. Compare candidates on each relevant dimension; preserve trade-offs.
3. A **dominant candidate** is no worse in relevant requirements and better in at least one dimension, with comparable supporting evidence.
4. If candidates trade off noncritical criteria (e.g., speed vs quality) and priorities are unspecified, retain nondominated alternatives and make the trade-off explicit; do not declare a universal winner.
5. The default next input is the **best verified selected candidate**, not automatically Rk. Reverted experiments remain in the history as evidence.
6. The final deliverable may be R0 or an older revision if newer experiments regress. State exact selected version and why.

When the outcome cannot be verified in the current environment, distinguish provisional preference from verified winner.

## Progress across all rounds

In the final answer, show an **across-round** view: R0 -> R1 -> ... -> RN, including failed/regressed rounds and reversions. Summarize improvements and trade-offs relative to R0 and the best achieved candidate, identify any plateau, and state how many cycles were actually completed. If requested, include all original candidate artifacts.

## Safety and repeated effects

A round count never authorizes repeating irreversible actions. Iterate over draft, plan, tests or simulation and perform a consequential external action at most once when actually authorized. Do not repeat installation, deletion, payments, publishing or messaging as a supposed "evaluation" round.

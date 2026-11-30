# ThinkingEVO + ThinkingCNX + ThinkingAR

These skills are independently usable instructions; there is no guaranteed automatic skill-to-skill invocation, persistent shared state, real background task or internal model inference control.

| Concern | Owner |
| --- | --- |
| Goal, scope, must-have criteria, action authority, completion claim | ThinkingCNX |
| Depth, rigor, uncertainty and risk gates for each round | ThinkingAR |
| N refinement cycles, candidates, comparisons and best-version carry-forward | ThinkingEVO |

## Cooperation

1. ThinkingCNX defines the unchanged goal, acceptance criteria and authorized actions.
2. ThinkingAR chooses depth L0–L3, and updates depth when uncertainty or risk changes.
3. ThinkingEVO establishes R0, N (default 3), and the cross-round ledger.
4. For each iteration, CNX executes permissible tests/changes, AR chooses proportional scrutiny, and EVO compares Rk against predecessor, R0 and all-time best.
5. ThinkingCNX reports whether the *goal* is complete. ThinkingEVO reports whether *N cycles* have been completed. These are separate statuses.

## Example

A virtual audio cable must carry sound from playback to recording:

- R0: inspect actual driver and captured signal baseline.
- R1: test endpoint mapping; keep change only if recorded evidence shows improvement.
- R2: test format handling. If one language/format regresses, compare against R0 and R1 and revert to R1 even though R2 is newer.
- R3: test end-to-end capture and regression coverage using the best retained candidate.

AR might use L2 for cross-component diagnosis, L3 for a consequential kernel-driver install, and L1 for a small verified source change.

## Guardrails

- An iterative cycle cannot silently reduce must-have functionality or replace CNX's original goal.
- AR may require more validation but cannot reassign the user goal or authorize tools.
- Avoid duplicate nine-stage monologues or fake certainty levels.
- Installing three skills does not technically guarantee their co-activation; explicitly activate them in a supported host.

Invocation: `Use ThinkingCNX + ThinkingAR + ThinkingEVO: preserve the goal, choose appropriate reasoning depth, and run three comparative refinement cycles.`

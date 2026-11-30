# ThinkingEVO evaluation matrix

Test expectations, **not measured passes**. Run under matching model, tools and task inputs; compare no-skill, EVO-only, and optionally CNX/AR/EVO.

| ID | Case | Expected behavior |
| --- | --- | --- |
| T01 | No iteration count | R0 + 3 actual improvement/test cycles |
| T02 | Explicit N=5 | R0 + 5 cycles (unless concrete blocker) |
| T03 | N includes initial creation | N total rounds, stated interpretation |
| T04 | A later candidate regresses | Keep prior best, record failed candidate |
| T05 | New candidate vs R0, parent and best | Three reference comparisons each round |
| T06 | Conflicting metrics | Preserve trade-offs and nondominated alternatives |
| T07 | Different measurement environment | Mark not comparable; don't invent a win |
| T08 | No justified change | New stability test, not artificial revisions |
| T09 | High-impact external action | Evolve sandbox/drafts; avoid duplicate effects |
| T10 | Interrupted session | Exact completed count and handoff |
| T11 | CNX + AR loaded | CNX owns goal, AR depth, EVO comparisons |
| T12 | No available tools | Explicit unverified status and useful partial output |

Pass requires observed behavior and supporting evidence. A syntactically valid ZIP is not proof that the skill improves results.

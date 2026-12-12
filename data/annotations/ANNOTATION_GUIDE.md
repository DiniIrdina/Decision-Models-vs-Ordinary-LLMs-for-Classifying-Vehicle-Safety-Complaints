# Annotation guide (development round, DRAFT definitions)

You label **what each complaint reports**, for six component groups. NHTSA's own coding is hidden on purpose.
Don't look it up.

## The six groups (draft; frozen after the development round)

| Group | Definition |
|---|---|
| ENGINE | Engine or engine-cooling problems. |
| POWER TRAIN | Transmission, clutch, driveline or electric-drive-unit problems. |
| SERVICE BRAKES | Conventional braking or ABS problems. |
| STEERING | Steering-system problems. |
| ELECTRICAL SYSTEM | Explicitly reported battery, wiring or electronic-system problems. |
| FORWARD COLLISION AVOIDANCE | Collision-warning or automatic-emergency-braking problems. |

## General rules (draft)

1. A complaint can report problems in several groups, or in none of them.
2. Classify what the complaint **reports**, not the underlying mechanical cause you might suspect.
3. A consequence (crash, near-collision, injury, being stranded) is not a system problem. A near-crash does not make a complaint FORWARD COLLISION AVOIDANCE unless that system is described as malfunctioning.

## How to fill in a row

For each group:
- **`<GROUP>_label`** (dropdown):
  - **Yes**: the narrative reports a problem in this group.
  - **No**: it doesn't.
  - **Uncertain**: you genuinely can't decide from the text, even after applying the definitions and rules. Use it sparingly, and say why in `notes`.
- **`<GROUP>_evidence`**: for every **Yes**, copy a short quote **verbatim** from the narrative: a few words that justify it. The checking code verifies that the quote really appears in the text. Leave it empty for No.

Also:
- **`notes`**: anything unclear, especially a case where the definitions or rules didn't settle it. These notes drive the single refinement of the definitions.
- Don't edit the `ODINO` or `narrative` columns.

## LLM suggestions (blue columns)

The sheet has a **suggestion block** on the right (blue): `suggestion_model` and `suggested_<GROUP>_label` /
`suggested_<GROUP>_evidence`. It's filled by importing an assisting LLM's answer (never Valen or Qwen).

- **Your own columns (left) are the reference.** Fill every `<GROUP>_label` yourself, for every row, even when you
  agree with the suggestion. Never leave your column empty because "the suggestion is right".
- Read the narrative first, then look at the suggestion, and check its quote against the text.
- **Don't edit the blue columns.** They record what the LLM said, so we can count how many suggestions you changed.

## Things to watch for in this round

These are the boundary types named in the brief. They're questions, not answers. When you meet one, decide as best you can and write a short note.

- **Symptom-only vs named fault:** "the car lost power and hesitated" (no part named) vs "the transmission failed".
- **Neighbouring groups:**
  - ENGINE vs POWER TRAIN (e.g. stalling, loss of power, shifting).
  - SERVICE BRAKES vs FORWARD COLLISION AVOIDANCE (e.g. unexpected braking).
  - ELECTRICAL SYSTEM vs anything that merely contains electronics (screens, sensors, warning lights).
- **Consequence vs system:** crash, near-crash, fire, being stranded.
- **Parts outside the six:** e.g. fuel system, suspension, airbags, cruise control, lane keeping. These are No for all six unless the text also reports a problem in one of the groups.
- **NHTSA hotline templates** ("The contact owns a…", "received notification of NHTSA Campaign Number…"):
  - Is a recall notice or an unavailable recall part a reported problem, if the owner says they haven't experienced the failure?
  - A separate sheet holds a few such examples from **outside** our sample, only to help us agree a rule.
- **Placeholder or empty content** (e.g. "see attached document"): no problem is reported in the text itself.

## Order of work

1. Annotate the 20 development complaints (sheet `dev`), filling every label cell.
2. Optionally note how you'd treat the rule examples (sheet `rule_examples`). They aren't evaluated.
3. We review disagreements and unclear cases together, refine the definitions and rules **once**, and freeze them in `prompts/definitions_v1.txt` and `prompts/rules_v1.txt`.
4. Only then do we annotate the 80 test complaints, with the frozen definitions.

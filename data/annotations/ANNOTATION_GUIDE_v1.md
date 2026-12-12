# Annotation guide v1 (test round, FROZEN definitions and rules)

You label **what each complaint reports**, for six component groups. NHTSA's own coding is hidden on purpose.
Don't look it up. The definitions and rules below are copied from the frozen files `prompts/definitions_v1.txt`
and `prompts/rules_v1.txt` (frozen after the dev round). They are exactly the text both models receive.

## The six groups (frozen)

| Group | Definition |
|---|---|
| ENGINE | Engine or engine-cooling problems. |
| POWER TRAIN | Transmission, clutch, driveline or electric-drive-unit problems. |
| SERVICE BRAKES | Conventional braking or ABS problems. |
| STEERING | Steering-system problems. |
| ELECTRICAL SYSTEM | Explicitly reported battery, wiring or electronic-system problems. |
| FORWARD COLLISION AVOIDANCE | Collision-warning or automatic-emergency-braking problems. |

## General rules (frozen)

1. A complaint can report problems in several groups, or in none of them.
2. Classify what the complaint reports, not the underlying mechanical cause. A failure that the complaint states counts, including one diagnosed by a mechanic or dealer. A part replaced while troubleshooting a different problem does not count by itself.
3. A consequence such as a crash, near-collision, fire, injury or being stranded is not a system problem. For example, a near-crash does not count as FORWARD COLLISION AVOIDANCE unless that system is described as malfunctioning.
4. A warning light or warning message on its own is not a problem in any group. Label a group only if the complaint describes the problem itself.
5. An engine that stalls or shuts off while driving counts as ENGINE, even if no cause is named.
6. ENGINE covers the engine itself and its cooling. Covers, seals or panels around the engine compartment are not ENGINE. Fuel-system parts (fuel pump, injectors, fuel lines, fuel tank, contaminated fuel) are not ENGINE on their own. But if the complaint also reports an engine symptom such as stalling, misfiring or rough running, label ENGINE for that symptom, even when the cause is a fuel-system part. Hesitation, loss of power, rough idle or misfiring counts as ENGINE, unless the complaint ties it to shifting or the transmission (then POWER TRAIN).
7. ELECTRICAL SYSTEM covers battery and wiring faults, malfunctioning electronic displays, screens, cameras or control modules, and problems the owner explicitly calls electrical. Lighting problems do not count, even if a relay or bulb circuit is mentioned.
8. FORWARD COLLISION AVOIDANCE covers forward collision warning and automatic emergency braking for objects ahead. Rear or reversing automatic braking and parking sensors are not FORWARD COLLISION AVOIDANCE and are not labelled. If a described electronic fault (screen, control module or software) disables collision warning or automatic emergency braking, label both FORWARD COLLISION AVOIDANCE and ELECTRICAL SYSTEM.
9. A recall notice for a component counts as a reported problem in the matching group, even if no failure was experienced.
10. Problems in components outside the six groups (for example fuel system, suspension, lighting, airbags, seats, glass, body, cruise control) are not labelled.

## How to fill in a row

- **`<GROUP>_label`** (dropdown): **Yes** (the narrative reports a problem in this group), **No**, or **Uncertain**
  (you genuinely can't decide from the text even after applying the rules; use it sparingly and say why in `notes`).
- **`<GROUP>_evidence`**: for every Yes, a short quote copied **verbatim** from the narrative. Empty for No.
- **`notes`**: anything unclear. Don't edit `ODINO` or `narrative`.
- If the sheet has suggestions (blue columns): read the narrative **first**, then the suggestion, and fill your own
  columns for every row. Never edit the blue columns.

## Reminders from the dev round

- Rule 6 (ENGINE vs fuel system, hesitation/loss of power) is the rule most likely to drift. Re-read it when a
  complaint mentions fuel parts, hesitation or loss of power.
- A warning light on its own is not a problem; a part replaced while chasing another problem doesn't count by itself.
- Recall notices count for the matching group (rule 9), even without a failure.
- Words like "emergency brake" may mean the parking brake: label what the text describes, not the keyword.

## Order of work

1. Annotate all 80 test complaints (sheet `test`).
2. One review pass over the whole sheet (run the checker in the notebook, section 8).
3. Freeze: the notebook writes `data/annotations/test_reference_frozen.csv` (read-only).
4. Only then: test inference, and after that the NHTSA labels are revealed for the disagreement analysis.

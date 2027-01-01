# Prompt log

Each version of the assistant's instructions, what I changed, and what I measured.
All numbers are from my own tests on a fictional FAQ. This is a prototype.
Model: gemini-3.1-flash-lite, temperature 0, top 5 chunks plus linked conflict pairs.

| Version | What changed | Dev set result | Notes |
|---|---|---|---|
| v1 | First prompt: answer only from the FAQ, exact refusal sentence, exact numbers, flag conflicts, end with section name | 13 of 16 | Failed: T02 (ambiguous test), T04 (left out the customer requirements), T11 (said Yes when the FAQ does not name Hindi) |
| v2 | Added: include every part of the answer; do not confirm things the FAQ does not name | 17 of 17 (tuned on these questions, not a claim of accuracy) | Hold-out (5 new questions, run once): 3 of 5. Failures: H1 (treated agreeing answers as two answers), H3 (refusal with extra wording) |
| v3 | Added: refusal sentence only; no false conflict flags; start with Yes or No when supported | 19 of 22 | Regression: fixed H1 and H3 but broke T02, T06 and T11. Rules interacted |
| v3.1 | Narrowed the conflict rule and the Yes/No rule | 20 of 22 | Still failing: T11 (started with Yes), H3 (shared limits of other payment modes) |
| v3.2 | Defined "related" as the same product or payment mode; first word must not be Yes or No for unnamed items | 21 of 22 | T03 failed - The FAQ has nothing on BBPS limits, so the expected answer is the exact sentence. The model followed rule 4: BBPS is the same product, so it shared BBPS timings and then said no limit is mentioned. The timings are not related to a limit. Rule 4 now allows too much in one direction, just as it allowed too much in the other direction before. This is the same tension between "partial answers" and "refuse cleanly", which is hard for a small model to hold precisely.
A better rule 4 would say "same product and same kind of detail". We could add that, but remember our stopping rule.Last planned change. | Then freeze and run a new hold-out (H6 to H10) once | 21 of 22 (T03 failing). Frozen. Hold-out H6-H10 run once: 4 of 5; H9 failed (High): did not show the Rs 750 conflict.
20 of 22. Failing: T03, T09. T09 was first graded as a pass by hand; an automatic check caught that the conflict was not flagged.
Version	Change	Dev	Hold-out	Notes
| v4 | Rule 6 changed, plus a hand-written conflict registry (3 pairs) |	21/22 (T03 fails), H6–H10 5/5, Hold-out - H11–H15: 5/5, run once |	Code check now accepts synonyms for "conflict". The registry is hand-made, so unknown conflicts are still missed. Low wording flaws: H14 starts with "Yes", H15 omits "per transfer". |

## Test set changes
- T06: wrong label fixed.
- T02: ambiguous question, reworded after review.
- T10: relabelled from conflict to look-alike (the two chunks are about different things).
- H1 to H5 moved from hold-out to dev after v2 results were seen.

## Lessons
- A new rule can break old behaviour, so every change is re-tested on all questions.
- A hold-out set is used once. After I tune on it, it becomes dev.
- Wording checks and made-up-fact checks need separate severity levels.

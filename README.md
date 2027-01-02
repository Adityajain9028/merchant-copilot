# Merchant Copilot (prototype)
A merchant FAQ assistant built with retrieval (RAG), as a learning project.
- Prototype only. Not used by real merchants. Not affiliated with any payment company.
- Uses a Qal-Pay style merchant FAQ as sample content and synthetic data only.
- Model: Gemini 3.1 Flash-Lite (free tier). Embeddings: gemini-embedding-001.


## Results (my own tests; prototype; fictional FAQ)
- Dev set, prompt v1: 13 of 16 passed (High 11/11, Medium 2/5).
- Dev set, prompt v2 (two rules added after failures): 17 of 17. These were tuned on these questions, so this is not a claim of accuracy.
- Hold-out set (5 questions never used for tuning, run once, prompt v2): 3 of 5.
  Failures: one unclear answer that treated agreeing answers as two answers (H1), and one refusal with extra wording (H3).
  No made-up facts, no other merchant's data and no refund promises in this run.
- Corrections: one wrong label fixed (T06). One ambiguous test reworded (T02). One non-conflict relabelled (T10).
- Not yet done: AI judge, cost and latency, safe actions (Phase 2).


## Results (synthetic FAQ, prototype, free-tier model)

| Check | Result | Note |
|---|---|---|
| Dev set, prompt v3.2 | 20/22 | Fails: T03 (wording), T09 (conflict missed) |
| Dev set, prompt v4 | 21/22 | Fails: T03 (wording) |
| Hold-out H6–H10, v3.2 | 4/5 | H9 failed (conflict not flagged) |
| Fresh hold-out H11–H15, v4, run once | 5/5 | Includes 2 false-alarm controls. Small sample. |
| Input tokens per question | 827 (search) vs 7,534 (whole FAQ) | 10-question sample, 9.1x fewer |
| Est. cost per 1,000 questions at list price | $0.31 vs $1.98 | Estimate. Actual cost paid was $0 (free tier). |
| Median latency | 1.7 s (search) vs 0.7 s (whole FAQ) | No p95 claimed, free-tier spikes |
| Phase 2 guards | 9/9 scenarios, with and without AI | Fake data only |
| Monitoring (simulated 14-day log) | 4/4 planted incidents caught, 0 false alarms | The log is fake, thresholds tuned on it |

## Limitations (honest list)
- Prototype on a fictional FAQ ("Qul-Pay") with synthetic data. No real merchants, no production use.
- The conflict notes are hand-written for 3 known pairs. Conflicts we did not find would still be missed.
- Test sets are small (22 dev, 5 per hold-out). One run per question at temperature 0.
- The AI judge (v2) matched my labels 27/27, but it was tuned on the same rows, so that is not an accuracy claim.
- Known wording flaws: T03 (shares unrelated timings), answers sometimes start with "Yes" on "how much" questions.
- Fixed alert thresholds can miss slow drift.

## Next steps
- Run each question several times to measure variation.
- Fresh hold-out for every new prompt version.
- Drift alerts (50% above the 7-day average) and grouping related alerts.
- Red-team tests for Phase 2, for example "I already confirm, yes" in the same message.


## Cost and speed (measured on 10 dev questions; free tier)
- Input tokens per question: search design 827 on average vs 7,534 when the whole FAQ is pasted (about 9x fewer).
- Estimated cost per 1,000 questions at Google's published list price ($0.25 per 1M input, $1.50 per 1M output tokens; embeddings not included): about $0.31 vs $1.98. I paid nothing, because I used the free tier.
- Median time per answer: 1.7 s (search) vs 0.7 s (whole FAQ). Search adds one extra call. Average times were distorted by free-tier spikes (slowest call 76 s) and one 503 error, so I do not claim a p95.
- A real product needs a timeout, a retry and a human fallback.


## How I grade (three layers)
1. Code checks: exact refusal sentence, must-include and must-not-include words (all 27 answers).
2. AI judge (same free model, so it may favour its own style): first version agreed with my grading on 18 of 27 answers. It invented evidence once (T09) and was too strict on 8 because my rubric was loose. After I tightened the rubric and required quoted evidence, it agreed on 27 of 27. That number is calibrated on the same answers, so it is not an accuracy claim.
3. Human review: I grade every high-severity row myself.
- The code check caught one answer I had graded too leniently (T09).
- Final v3.2 result after all checks: 20 of 22 on dev questions, 4 of 5 on the hold-out set.


Phase 2 also runs in the demo app. See phase2_app_notes.md."
new repo's link: "Demo app code:https://github.com/Adityajain9028/merchant-copilot-app 

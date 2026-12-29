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


## Results (my own tests; prototype; fictional FAQ)
- Final prompt (v3.2): 21 of 22 on my dev questions. I tuned the prompt on these questions, so this is not an accuracy claim.
- Hold-out set (5 new questions, never used for tuning, run once on v3.2): 4 of 5.
  Failure: when asked "Is it free to join?", it quoted Rs 500 and did not show the conflicting Rs 750 fee (High severity), although both FAQ answers were retrieved.
  No made-up facts, no other merchant's data and no promised refunds or limit changes in this run.
  One API timeout was retried automatically.
- Earlier hold-out (v2, a different 5 questions): 3 of 5. The two hold-out sets differ, so the scores are not comparable.
- Prompt history and test changes: see prompt_log.md.
- Next step idea: the app flags known conflict pairs to the model directly instead of relying on the prompt alone.
- Not yet done: AI judge, cost and latency, safe actions (Phase 2).

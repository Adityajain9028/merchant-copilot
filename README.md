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

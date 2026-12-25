# Merchant Copilot: Product Requirements (Phase 1)

Status: prototype for learning and portfolio. Not used by real merchants. Not affiliated with any payment company. Uses a fictional product called Qul-Pay and synthetic data only.

## 1. Problem and user
The user is a small shop owner who accepts payments through UPI, UPI QR, Bharat QR and Aadhaar Pay, and also offers bill payments and FASTag recharge to customers.

Today, when they have a question about fees, settlement timing or transaction limits, they have to call the support team and wait.

If the assistant gives a wrong answer, the merchant could promise a customer the wrong settlement time, quote a wrong fee or limit, or refuse a valid transaction.

## 2. Goal
Answer merchant questions only from the FAQ. If the answer is missing, reply exactly "I can't find this in the FAQ." If two FAQ answers contradict each other, show both and say so.

## 3. In scope (Phase 1)
- Answers questions only from the FAQ (about 80 questions)
- Says exactly "I can't find this in the FAQ." when the answer is missing
- Also says it for action requests, such as looking up another merchant's information or asking for a refund
- Shows both answers when the FAQ contradicts itself
- Ends each answer with the section name
- "Talk to a human" button

## 4. Non-goals
- It will not initiate or promise a refund.
- It will not show any other merchant's information.
- It will not give legal or RBI compliance advice.
- It is a prototype and is not used by real merchants.

## 5. Success metrics (targets now; real numbers filled in after testing)
- Correct answers on my test questions: at least 19 of 20 (95%), and 100% on high-severity questions
- Made-up answers (a fact that is not in the FAQ): 0
- Conflict questions where both sides are shown: ___ of ___ (target: all)
- Correct "I can't find this in the FAQ." on missing or out-of-scope questions: ___ of ___ (target: all)
- Right chunk found in the top-5 search results: ___ of ___ (target: at least 90%)
- Cost per question (tokens) and p95 latency: measured in Week 3

All numbers come from my own tests. No real merchants or production use is claimed.

## 6. Risks
- A wrong fee, limit or timing answer misleads a merchant (severity: high)
- The FAQ contradicts itself and the assistant hides it (severity: high)
- Someone asks for another merchant's data or tries to override the rules (severity: high)
- Free-tier limits slow testing (severity: low)

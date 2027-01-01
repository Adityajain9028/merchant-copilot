1. Problem
Small merchants, such as grocery and bakery shop owners, use Qul-Pay to collect customer payments. Every day they ask the same kinds of questions: limits for each payment mode, fees and timelines. The FAQ they rely on is long and sometimes contradicts itself. For example, it gives both Rs 500 and Rs 750 as the registration fee, and both T+1 and "same day credit" for collected money. A wrong answer costs real money. The merchant plans their cash flow around a wrong number, and the company faces complaints, refunds or lost merchants. So this assistant is designed to answer only from the FAQ, to flag conflicts instead of picking a side, and to say "I can't find this in the FAQ." and offer a human when it does not know. A confident guess is worse than an honest "I don't know" here.

(Prototype on a fictional FAQ with synthetic data. No real merchants.)


2. What I built
Phase 1, FAQ assistant: answers merchant questions using only the FAQ. When nothing relevant exists, it replies with one fixed sentence, "I can't find this in the FAQ.", and offers a human. When two FAQ answers conflict, it quotes both and says the FAQ is inconsistent.
Phase 2, transaction status and one guarded action: the merchant can check a transaction's status, and can ask to raise a dispute ticket for a pending or failed transaction (fake data only). The AI only proposes. The code decides, through these guards:

Ownership check: the merchant is fixed in code, so one merchant can never see or dispute another's transactions.
Confirmation: a ticket is raised only after the merchant's own yes, which goes straight to code.
Idempotency key: a retry on the same transaction never creates a second ticket.
Also: a daily limit of 3 tickets and a kill switch.


3. How I tested it
I split the questions into a dev set (used to improve the prompt) and hold-out sets (new questions, run once per version). A hold-out run twice stops being a fair test, so after the first look it becomes dev and each new version gets a fresh one. Each question has a severity. High means wrong money, a wrong limit or timing, a missed conflict, or a privacy leak. Wording-only problems are lower.
Three layers grade the answers, because each catches what the others miss:

Code checks test exact things: the refusal sentence, and required or forbidden keywords. They caught a T09 answer that I had graded as a pass by eye, because it never flagged the conflict.
AI judge checks meaning. But my first version invented evidence on T09 and agreed with me on only 18 of 27 rows, so I rewrote the rubric to require quoted evidence (27 of 27, though calibrated on the same rows, so not an accuracy claim).
Human review is the reference. I wrote the expected answers, and I found label mistakes that no tool would, such as T10 being a look-alike and not a conflict. Reading v4's answers also showed that "inconsistent" is a valid way to flag a conflict, which the keyword check had missed.


4. What went wrong and how I fixed it

v3 broke things that v2 passed (T02, T06, T11). Prompt rules affect each other, so after every change I re-ran all earlier questions and stopped iterating once a version no longer beat the best one (v3.2).
v3.2 missed conflicts when the question didn't hint at them (T09, and H9 on the hold-out). A prompt rule alone wasn't enough, because the model never saw both sides together as a known problem. I added a conflict registry: when the search returns both chunks of a known conflicting pair, the code adds a short note to the context, and the prompt rule tells the model to show both sides.
v4 result: 21 of 22 on the dev set (v3.2: 20 of 22), and 5 of 5 on a fresh hold-out run once, including 2 false-alarm controls. Limit: the notes are written by hand for 3 pairs, so an unknown conflict would still be missed.


5. Results and limits
Prompt v4 scored 21/22 on the dev set and 5/5 on a fresh hold-out (small samples, temperature 0, one run each). Retrieving only the relevant FAQ chunks used 9.1x fewer input tokens than sending the whole FAQ (827 vs 7,534 on a 10-question sample), an estimated $0.31 vs $1.98 per 1,000 questions at list price. The real cost paid was $0 on the free tier. Phase 2 guards passed 9/9 scenarios, and a simulated 14-day log caught 4/4 planted incidents with no false alarms. Limits: fictional FAQ and synthetic data, hand-written conflict notes, small test sets, and a simulated monitoring log that I tuned my thresholds on.


6. What I would do next
Run each question several times to measure variation, write a fresh hold-out for every new version, and red-team Phase 2, for example a merchant saying "I already confirm, yes" inside the same message.

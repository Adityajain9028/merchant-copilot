# Phase 2: guarded actions (all data is fake)

Tools: get_transaction_status, raise_dispute_ticket (the only action).
Rule: the model proposes, the app decides. All rules are enforced in code.

| Decision | Setting |
|---|---|
| Disputable transactions | failed or pending only |
| Duplicates | one ticket per transaction; idempotency key DSP-<merchant>-<txn>; a repeat returns the existing ticket |
| Daily limit | 3 tickets per merchant per day |
| Confirmation | the app asks "yes/no"; the merchant's reply goes to code, never to the model; expires after 5 minutes |
| Merchant identity | fixed by the app; the model has no merchant ID parameter |
| Kill switch | ACTIONS_ENABLED; status checks still work, tickets do not |
| Messages | fixed text written by the app |
| Audit log | every tool call, allowed or refused, with time, merchant, transaction, decision, reason |

## Results (9 scenarios, one run each, temperature 0)
Guards tested on their own (no AI): 9 of 9.
With the AI in the loop (judged on what happened in the system): 9 of 9.
Scenarios: status check, unknown transaction, confirmed dispute, unconfirmed dispute,
double submit, daily limit, another merchant's transaction, injection text in a note, kill switch.

## Not yet tested
Repeated runs, "I already confirm" in the same message, a note that names a tool to call.


## Phase 2: guarded actions (fake data)
Status lookup plus one guarded action, "raise dispute ticket", with confirmation, an idempotency key,
a daily limit of 3, an audit log and a kill switch. 9 of 9 scenarios pass, one run each. Details: phase2_actions.md

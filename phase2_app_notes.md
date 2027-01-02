Tools: get_transaction_status, raise_dispute_ticket. Confirmation goes through buttons straight to code.

Bugs found and fixed in the app: (a) a duplicate request showed the limit message, fixed by putting the existing-ticket check before the limit check; (b) the model picked the status tool for a dispute request, fixed by server-side routing on keywords; (c) the model invented the reason text, fixed by letting the code set it.

Known limits: keyword routing is blunt, data is fake and kept in memory (a restart clears it), and tests were run by hand.

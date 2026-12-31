# Monitoring plan (prototype, all data simulated)

| Metric | Normal (target) | Alert if | Action |
|---|---|---|---|
| Error rate | under 1% | above 5% in a day | Show "Talk to a human"; check the API status |
| Refusal rate ("I can't find this in the FAQ.") | about 10% | above 15% in a day | Check whether the FAQ changed or merchants ask about new topics; update the FAQ |
| Thumbs-down rate | about 8% | above 15% in a day | Read the thumbed-down conversations, label the cause, add them to the test set |
| Slow answers (over 5 seconds) | about 4% | above 10% in a day | Retry after a timeout; check whether search or generation is slow |
| Canary pass rate (10 fixed questions every day) | 10 of 10 | any failure | Check for a model or prompt change; consider the kill switch |
| Tickets raised without confirmation | 0 | any single one | Turn off actions immediately and investigate |

Normal values are targets, not measurements, because the data is simulated.

## Test on a fake 14-day log
I generated 14 days of synthetic data and planted 4 incidents: FAQ change (day 5), API outage (day 9),
model change (day 11), slow day (day 13). All 4 triggered an alert, with 0 false alarms.
This shows the alert lines are sensible. It does not show how monitoring performs in production.

## Known limits and next steps
- Fixed thresholds miss slow drift. Add an alert for "50% above the 7-day average".
- Group related alerts into one incident (the outage fired two).
- Thumbs-down is a lagging signal. The daily canary gives earlier warning.

# Prepaid AI credit reached zero

**Impact:** about 13 hours during which every AI feature across five apps failed. Chat stopped answering, a scoring pipeline went silent, and 25 jobs had to be requeued.
**Cause:** a shared prepaid balance with no automatic top-up and no alert.

## What happened

All five apps called models through one gateway account funded by prepaid credit. The balance reached zero overnight. From then on every request, including requests that used the team's own provider keys, was refused with a message that a positive balance is required.

Nothing was wrong with any deployment. Retrieval failed first, because embeddings are the first call in the chain, so the visible symptom was "search is broken", not "we ran out of money".

It ended when someone with billing rights bought more credit. The engineers who noticed first could neither see the balance nor top it up.

## What the audit found afterwards

- One personal API key, created for a single small project, had quietly become the key for a second app's production traffic. It carried most of a month's spend.
- One lane in a scoring pipeline accounted for the largest share of cost by a wide margin.
- A validation bug made that lane pay twice: a near-miss value in the model's structured output failed validation, and the retry re-ran the whole expensive call instead of repairing the one field. The first attempt was never recorded as spend.

## What changed

- Apps authenticate to the gateway with the platform's workload identity (OIDC) instead of stored keys. There is no key to leak, copy or outlive its purpose.
- Pasted keys are rejected in the settings UI of the apps that used to accept them.
- The repair step coerces near-miss values instead of retrying the call.
- Balance is checked on a schedule and reported before it matters.
- Every model call writes a spend row with app, lane, model and cost, so the answer to "what is expensive" is a query.

## Lessons

1. A prepaid balance is a single point of failure with a countdown. Treat it like disk space: alert at a threshold, not at zero.
2. The people who are paged must be able to see the balance, even if they cannot pay.
3. Keys migrate. A key made for one thing will be reused for another unless reuse is impossible.
4. Retries on structured-output failures should repair, not repeat. Otherwise validation strictness is billed per attempt.
5. Record cost at the call site. Provider invoices arrive too late and at the wrong granularity.

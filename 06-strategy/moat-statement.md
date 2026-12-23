# Moat statement

A moat is an advantage that is hard to copy. Four kinds: network effect, switching cost, scale, or trust.

**The rule:** A claim needs three pieces of evidence from our own repo. Fewer than three: "Hypothesis:" in front.

## Claim 1

**Dorm residents trust our status board because it enforces peer courtesy rather than punishment.** Kind: trust.

| # | Path or dashboard insight | What it shows, with the count |
|---|---|---|
| 1 | `03-build/analytics/break-readout.md` | 9 real wash cycles completed during field week with zero reported hallway disputes or line-jumping arguments |
| 2 | `02-design/user-testing/usability-findings.md` | Usability sessions 1 and 2 completed core action in 26s and 34s without login friction |
| 3 | `03-build/analytics/event-schema.md` (Gate reconcile) | Reconcile check proved 3 of 3 production test events matched physical database records exactly |

Label: claim.

## Claim 2

**Our laundry courtesy advisor enforces dorm-tested hygiene rules that generic models fail.** Kind: trust. The LLM is not our moat; the 20-case eval set and verified 15-minute courtesy threshold are.

| # | Path or dashboard insight | What it shows, with the count |
|---|---|---|
| 1 | `03-build/evals/eval-set.md` | 20 test cases, 10 grounded in real field-week friction and discovery logs |
| 2 | `03-build/evals/results/run-1.md` | 20 of 20 passed courtesy compliance; caught and eliminated hallucinated detergent supplies (Case 12) |
| 3 | `DECISIONS.md` (Wk8 AI feature line) | Authority restricted to position 1 (advises user, never alters database state alone) |

Label: claim.

## Claim 3

**Hypothesis: Once a dorm block adopts the tracker, habit density creates a switching barrier against uncoordinated laundry runs.** Kind: switching cost.

| # | Path or dashboard insight | What it shows, with the count |
|---|---|---|
| 1 | `03-build/analytics/break-readout.md` | 31 unique status page visits across 4 days in a single block |
| 2 | `04-gtm/pricing-test.md` | 1 student already transferred a 5 GEL deposit and 1 gave a dated commitment |
| 3 | none | Need multi-week retention data across an entire academic semester |

Label: hypothesis.

## Every hypothesis, and how it becomes a claim

| Hypothesis | What we would need to see | Who looks | By when |
|---|---|---|---|
| Habit density creates a switching barrier | Over 60% of active residents in Block F continue tracking cycles without team reminders for 3 consecutive weeks | BT | End of Spring semester |

## The question a judge will ask

"Why won't campus facilities or a bigger commercial laundry app copy this?"  
They can copy the code in a weekend. What they cannot copy is the ground-level resident trust: commercial apps force Bluetooth hardware tokens and credit card payments that students resent, while our zero-install web app aligns directly with unprompted student courtesy norms.
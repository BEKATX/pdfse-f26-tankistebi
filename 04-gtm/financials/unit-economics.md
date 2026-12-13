# Unit economics

Labels used in this file: **observed** (it happened and you counted it), **decided** (you chose it), **guessed** (nobody has seen it yet).

## 1. What we believed (pause 1, pasted unchanged)

| | Our gut number |
|---|---|
| Cost to get one person using it | 5 GEL: print a few QR stickers and post once in the dorm Messenger chat |
| What they would pay per month | 5 GEL per month (about the price of one coffee or a wash token) |
| How many months they would stay | 8 months (one full academic year) |
| The one we were least sure of | What they would pay. University dorm amenities are usually expected to be free. |

## 2. What one active user cost us

| | Amount |
|---|---|
| Hours spent getting people to use it: mounting door signs, sending direct Messenger links, onboarding students during field week (BT 5h, AK 5h, GU 4h) | 14 hours x 10 GEL/h = 140 GEL |
| Cash spent: printed and laminated QR code door signs for Blocks F and G | 10 GEL |
| **Total** | 150 GEL |
| People reached (given a working link or scanned QR code): counted from unique visits in PostHog | 31 students |
| Active users (started at least one wash cycle in PostHog; event `resident_starts_wash_timer`) | 9 students |
| **Cost per active user** | 150 GEL divided by 9 = 16.67 GEL |

Counting only cash, the cost per active user looks like 1.11 GEL. Counting our real hours at a modest student wage (10 GEL/h), each active student actually cost us 16.67 GEL.

## 3. Our inputs, labelled

| Input | Value | Label | If observed: how many, and when. If guessed: why this number |
|---|---|---|---|
| Reach: new people per month | 35 students | decided | The capacity of the two dorm blocks (Blocks F and G have ~150 residents total; 35 new residents per month reaches full coverage in 4 months). |
| Cost to reach one person, GEL | 1.80 | observed | 6 hours of team outreach (60 GEL) + 3 GEL stickers divided by 35 reached = 1.80 GEL per student. |
| Activate: share who become active | 35 percent | observed | 11 active washers out of 31 unique link opens during field week (35.5%). |
| Pay: share of active users who pay | 25 percent | guessed | 1 in 4 active students willing to pay for automated Messenger alerts and priority queueing. Nobody has paid yet. |
| Price per month, GEL | 6 | decided | 6 GEL/month (or 20 GEL for a 4-month semester pass). No student has paid it yet. |
| Cost to serve one customer per month, GEL | 0.50 | guessed | Vercel and Neon free tiers, PostHog free tier, plus ~0.05 GEL per Meta/Twilio Messenger notification API call x 8 washes/month = 0.40 GEL + 0.10 GEL buffer. |
| Leave: share of paying customers who leave each month | 10 percent | guessed | Corresponds to an average lifetime of 10 months (~1 academic year). |

Guesses counted: 3 of 7. Two more are decisions we chose.

## 4. One customer

| Result | How | Value | Label |
|---|---|---|---|
| Margin per month | 6.00 minus 0.50 | 5.50 GEL | guessed |
| Months a customer stays | 1 divided by 0.10 | 10 months | guessed |
| Lifetime value (LTV) | 5.50 x 10 | 55.00 GEL | guessed |
| Cost per paying customer (CAC) | 1.80 divided by (0.35 x 0.25) | 20.57 GEL | guessed (the 0.25) |
| LTV to CAC | 55.00 divided by 20.57 | 2.67 to 1 | guessed |
| Payback, in months | 20.57 divided by 5.50 | 3.74 months | guessed |

What changed from section 1, in one sentence: we believed acquiring a user cost 5 GEL, but acquiring a *paying* customer costs 20.57 GEL—four times our gut estimate—because only a fraction of active students will pay.

## 5. The kill assumption

| The guess | Worst value we could plausibly see | LTV to CAC then |
|---|---|---|
| Pay: share of active users who pay | 10 percent (only 1 in 10 active residents pays) | 1.07 to 1 |
| Cost to reach one person | 3.20 GEL (flyers get torn down, requiring door-to-door visits) | 1.50 to 1 |
| Leave: monthly churn | 30 percent a month (students cancel immediately after midterms) | 0.89 to 1 |

**The business fails if:** dorm residents treat laundry coordination as a free university entitlement and churn immediately after midterms (the Leave row spikes to 30% a month, dropping LTV under CAC).  
**We will know by:** the semester-pass deposit test in `04-gtm/pricing-test.md` before Lab 11.  
**Who finds out:** BT  
**Our counter-move, if we have one:** shift from monthly billing to an upfront 20 GEL semester pass paid at dorm check-in, or pivot to selling a B2B site license directly to KIU Student Housing Administration.

## 6. The investor's three questions

| The cell they will push on | Our answer: "It is a guess. We find out by ___, by ___." |
|---|---|
| Pay, 25 percent | It is a guess. Nobody has been asked to pay. We find out by asking five active residents for a 5 GEL deposit toward a 20 GEL semester pass by Friday. |
| Reach, 35 students a month | It is a decision based on dorm capacity. We find out if physical door QR signs sustain traffic without manual messaging by checking PostHog QR source opens by Lab 12. |
| Leave, 10 percent | It is a guess. Students leave campus during summer and semester breaks. We find out whether students retain across semesters at the spring check-in. |

**Default alive or default dead, on today's costs and today's revenue:** Default dead as a commercial business today, because revenue is zero and founder time is unpaid. Default alive in cash terms, because hosting, database, and analytics run entirely within free tiers.  
**The question we could not answer in the lab:** "Why would a student pay 6 GEL/month when they could just set an alarm clock on their phone?" AK is asking Resident-F304 why his phone alarm failed him last week.

## 7. One salary

One modest entry-level software/operations salary for a year: 24,000 GEL (2,000 GEL/month).  
What one customer brings in a year after cost to serve: 55 GEL (on a 10-month academic cycle).  
Customers needed to pay one person: 436 paying students.  
Customers like this that exist and that we can reach: KIU has roughly 1,200 students living across all dorm blocks. One salary requires nearly 36% of the entire university dorm population to be paying subscribers. Therefore, KIU alone cannot sustain a full-time company; expanding to dorms in Tbilisi (TSU, Iliauni) is not optional.
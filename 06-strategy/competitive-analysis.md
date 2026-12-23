# Competitive analysis

Your competitor is whatever your users do today about this problem: another product, a general tool bent to the job, a workaround, or living with it. The rows are their jobs, not your features.

## 1. What they use today

| What they use | Kind | Who told us (log numbers) |
|---|---|---|
| Walking down to -1 empty-handed to check ("scouting trips") | workaround | Logs 01, 02, 05, 07, 10 |
| Dorm Messenger group chat ("is washer 3 free?") | indirect | Logs 01, 03, 04, 06 |
| Leaving laundry baskets on the floor to hold a spot | workaround | Logs 06, 07 |
| Smart commercial laundry apps (Washlava / Circuit Laundry) | direct | nobody mentioned |

## 2. The table

| Job (log numbers) | Walking down blind / scouting | Dorm Messenger chat | Leaving baskets on floor | KIU Laundry Tracker |
|---|---|---|---|---|
| Know if a washer is free before leaving room (01, 02, 06, 10) | No: requires walking down 3–4 flights of stairs | Rarely: 90% of messages ignored or spammed | No: must go down to see line | **Yes: live countdown view in under 3 seconds** |
| Know when cycle finishes without timer drift (02, 05, 06) | No: must walk down repeatedly to check machine timer | No: nobody updates the chat when done | No: doesn't show machine minutes | **Yes: server-calculated countdown with preset cycle durations** |
| Safely unload finished clothes without conflict (01, 03, 05) | No: leads to clothes dumped on dusty chairs or floor | No: owners rarely reply to "whose clothes are these?" | No: creates queue jumping disputes | **Yes: 15-minute courtesy rule and status reset via Courtesy Advisor** |
| Reserve a washer 2 hours in advance | No | Yes: friends make informal agreements in private DMs | Yes: physical baskets hold spots | **No / Lost: We strictly refuse advance booking** |

Rows we lose: 1 of 4. The informal Messenger DM / physical basket queue wins advance reservations, and we deliberately lose it.

## 3. What each lost row means

| Row we lose | Next piece of work, or a refusal? | Why, and where it is written |
|---|---|---|
| Reserve a washer 2 hours in advance | A deliberate refusal | Reserving machines remotely when not physically present creates ghost bookings, keeps machines idle, and causes hallway yelling matches. Documented in `06-strategy/positioning.md` and Week 6 cut list. |

## 4. The one to beat

The blind scouting trip. Walking down four flights of stairs empty-handed costs zero software and requires zero coordination, but wastes 20–40 minutes and heavy physical effort. A resident switches only if our status board is 100% trustworthy and opens in under 3 seconds with zero login friction. Log 10: *"I walk down without my basket first just to check timers, because hauling laundry back upstairs is worse than walking down twice."*
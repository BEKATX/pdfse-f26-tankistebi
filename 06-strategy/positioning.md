# Positioning

## 1. What we are not

| Refusal | What it costs us | Who asked for it, or where it was cut |
|---|---|---|
| Not a dorm social chat or message board | Loses casual student traffic and social engagement. We force users to stay on a single-purpose status utility | Log 03: students complained Messenger dorm chats are spammed and ignored. Cut in Week 6 (`03-build/mvp-boundary.md`) |
| Not an advance reservation platform | Loses potential booking deposit fees from organized students who want to lock slots hours ahead | Session 3 and Log 07: advance ghost bookings cause hallway disputes when machines sit empty. Refusal locked in `DECISIONS.md` |
| Not an IoT hardware smart-plug product | Loses automated sensor telemetry and facility automation contracts with campus maintenance | Campus facilities suggested power meters; refused due to hardware costs, installation delays, and failure points. Handled via software QR timers |

BT and AK debated "not an advance reservation platform" for twenty minutes. We confirmed the refusal: in a shared dorm with only 4 washers per block, advance reservations create artificial scarcity and invite students to tear each other's reservations down.

## 2. The sentence

> For undergraduate students living on upper floors of KIU dorm blocks F and G who dread blind trips down four flights of stairs to full washers, KIU Dorm Laundry Tracker is a zero-install live status board and courtesy advisor that verifies washer availability and cycle countdowns in under three seconds. Unlike walking down blindly to -1 or asking in ignored Messenger chats, students verify open washers from their room before carrying heavy baskets. We are not a dorm social chat, an advance reservation platform, or an IoT hardware product.

## 3. Where each part comes from

| Part | The words we used | The file it comes from |
|---|---|---|
| For | undergraduate students living on upper floors of KIU dorm blocks F and G | `00-foundation/icp.md` |
| Who | dread blind trips down four flights of stairs to full washers | `01-discovery/problem-statement.md`, logs 01, 06 |
| Category | a zero-install live status board and courtesy advisor | `03-build/mvp-boundary.md`, `03-build/evals/eval-set.md` |
| That | verifies washer availability and cycle countdowns in under three seconds | `03-build/reliability/slo-sheet.md` and North Star |
| Unlike | walking down blindly to -1 or asking in ignored Messenger chats | `06-strategy/competitive-analysis.md`, column 1 |
| We are not | a dorm social chat, an advance reservation platform, or an IoT hardware product | Section 1 of this file |

## 4. Who agreed

Sent to the team chat on Monday. GU questioned whether calling it an "advisor" over-promises before the AI feature is fully integrated into the UI. We agreed to keep it because the 15-minute courtesy eval set and rules are already implemented in `03-build/evals/`. BT, AK, and GU agreed unanimously.
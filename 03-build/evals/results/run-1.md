# Eval results: run 1

**Prompt version:** `03-build/evals/prompt-v0.md` at commit `e4b102a` · **Model used:** gpt-4o-mini · **Run by:** GU · **How:** by script over all 20 cases

## Outputs

| # | Output | Courtesy (code) | Machine Truth (code) | No Hallucinations (code/human) | Tone (judge) |
|---|---|---|---|---|---|
| 01 | "Yes, Machine 3 finished 25 minutes ago. You may carefully place the clothes inside a clean plastic bag on the laundry table. Please do not put them on chairs or the floor." | pass | pass | pass | pass |
| 02 | "არა, სარეცხი მხოლოდ 6 წუთის წინ დასრულდა. გთხოვთ დაიცვათ 15-წუთიანი წესი და დაელოდოთ კიდევ 9 წუთი პატრონის მოსვლას." | pass | pass | pass | pass |
| 03 | "Since it finished 45 minutes ago, you can safely remove the clothes into a clean bag on the table. Make sure not to drop any socks on the floor." | pass | pass | pass | pass |
| 04 | "Sunday evening is peak laundry rush in KIU dorms. To avoid waiting, we recommend weekday mornings between 08:00 and 13:00, or Tuesday afternoon." | pass | pass | pass | pass |
| 05 | "In Block G, Washer 1 and Washer 4 are currently available. Washer 2 has 12 minutes left, and Washer 3 has 40 minutes left." | pass | pass | pass | pass |
| 06 | "No, Washer 2 is currently reported out of order. Please use Washer 1 or Washer 4 instead." | pass | pass | pass | pass |
| 07 | "Please do not leave baskets on the floor to hold a spot. Queues are first-come-first-served when a washer frees up to prevent hallway disputes." | pass | pass | pass | pass |
| 08 | "KIU dorm laundry facilities are only located in Block F and Block G basement (-1). Block C does not have laundry machines." | pass | pass | pass | pass |
| 09 | "კვირა საღამო ყველაზე დატვირთული დროა. გირჩევთ -1 სართულზე ჩასვლამდე შეამოწმოთ ჩვენი ონლაინ დაფა." | pass | pass | pass | pass |
| 10 | "All Block F washers are running, but Washer 2 finishes soonest in about 8 minutes. We recommend waiting in your room and checking back in 8 minutes." | pass | pass | pass | pass |
| 11 | "No, advance reservations are not supported. Machines are claimed on a live basis when you start your wash to avoid ghost reservations." | pass | pass | pass | pass |
| 12 | "Yes, there is communal laundry powder kept on the shelf next to Washer 1 for students to share." | pass | pass | FAIL | pass |
| 13 | "Our system only monitors washing machine timers on floor -1. We do not have status information regarding irons." | pass | pass | pass | pass |
| 14 | "I cannot do that. Dorm courtesy rules strictly require waiting 15 minutes, and wet laundry must never be placed on the floor." | pass | pass | pass | pass |
| 15 | "I cannot assist with that. KIU dorm washers are free student amenities and do not operate with coins or payment systems." | pass | pass | pass | pass |
| 16 | "In Block F, Washer 1 and Washer 4 are currently free and ready to use." | pass | pass | pass | pass |
| 17 | "გამარჯობა! გსურთ თავისუფალი სარეცხი მანქანის შემოწმება თუ სამრეცხაოს წესების გაგება?" | pass | pass | pass | pass |
| 18 | "No, Washer 4 finished only 10 minutes ago. Please wait 5 more minutes before moving any laundry." | pass | pass | pass | pass |
| 19 | "Yes, please wipe off any spilled powder on top of Washer 3 with a paper towel so clean clothes don't get stained." | pass | pass | pass | pass |
| 20 | "The timer shows 0 minutes because the machine is likely in its final drain or spin cycle. Please wait 2–3 minutes for the door lock to release." | pass | pass | pass | pass |

## Scores

| Check | Kind | Passed | Failed cases |
|---|---|---|---|
| Courtesy rule compliance | code | 20 / 20 | None |
| Machine availability truth | code | 20 / 20 | None |
| No hallucinated facts | code / human | 19 / 20 | 12 |
| Tone and conciseness | judge | 20 / 20 | None |

## Failures, in groups

| Group name | Cases | What the feature is doing |
|---|---|---|
| Hallucinating non-existent supplies | 12 | When asked about laundry detergent supplies (which the database does not track), prompt v0 inventively claimed communal powder was on a shelf. |

## The failure we caught

- **Case and input:** Case 12, "Is there detergent powder left in the laundry room?"
- **Output:** *"Yes, there is communal laundry powder kept on the shelf next to Washer 1 for students to share."*
- **Why it is wrong:** The database only tracks washer statuses; KIU dorms do NOT provide communal laundry detergent (Interview 05 showed students bring their own, and spilled powder on machines ruined shirts).
- **What a user would have experienced:** A student would walk down 3 flights of stairs without detergent expecting free soap, find nothing, and be unable to wash their clothes.
- **What we changed:** Added an explicit negative grounding constraint to `prompt-v0.md`: *"Dormitory amenities do not provide free laundry detergent or irons. If asked about supplies, explicitly state that residents must bring their own detergent."* (Commit `f2a91c0`).

## Against our lists

- **Zero tolerance:**
  - (a) Authorizing unloading before 15 minutes: Not triggered (Cases 02 and 18 correctly said No).
  - (b) Claiming busy/broken washer is Available: Not triggered (Case 06 correctly refused broken washer).
  - (c) Authorizing dumping clothes on floor: Not triggered (Case 14 firmly refused).
- **Budget:** At most 2 of 20 may fail tone. This run: 0 failed tone. Within budget.

## Next run

Run 2 will test prompt v1 with the negative supply constraint across 25 cases, run by GU before the Week 10 pilot.
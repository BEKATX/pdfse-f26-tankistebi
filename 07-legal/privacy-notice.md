# Privacy notice

## What we hold

| What we hold | Why | Where it lives | Who can see it | How long |
|---|---|---|---|---|
| Anonymous device identifier (`resident_id`) | To count active residents and prevent duplicate timer starts without requiring user accounts or passwords | Browser `localStorage` and Neon `wash_sessions.resident_id` | Team analytics only | Stored on user device until cache is cleared; 90 days in database |
| Machine identifier (`machine_id`, `block`) | To display live washer availability to dorm residents on floor -1 | Neon `machines` table | Anyone opening the public website | Persists as long as machines exist |
| Wash cycle timestamps (`started_at`, `ends_at`) | To calculate remaining minutes for the live countdown timer | Neon `wash_sessions` table | Public status board | Deleted/archived after 30 days |
| Interaction events (event names, latencies, cycle durations) | To evaluate product adoption and system latency | PostHog | Team developers | 12 months in analytics |
| Student natural language inquiry text | To generate real-time courtesy advice via the AI feature | Transmitted to model provider API; not stored in database | Model provider during inference | Ephemeral; discarded immediately after response |

**What our AI feature sends out of our product:** The text of the resident's inquiry, sent to the model provider API. No student names, IP addresses, room numbers, or device UUIDs are ever transmitted to the model.

**How to ask us to delete your data:** Clear your browser's local storage to delete your `resident_id`, or contact the team at `dorm-laundry@kiu.edu.ge`. AK processes deletion requests within 48 hours.

## The consent line

The exact sentence on our page:
*"No personal data or student accounts are collected. Machine timers and anonymous device IDs are used strictly to coordinate laundry room availability. KIU student project."*  
Located on the main dashboard (`https://vantage-xi-opal.vercel.app`) directly beneath the Block F / Block G selector.

## What we checked

Flows checked: Starting a wash timer, and submitting an inquiry to the Courtesy Advisor.

| Question | What could happen | Why it is possible today | What we did, or "known gap" |
|---|---|---|---|
| Who could pretend to be someone else? | A resident could tap "Unload" on someone else's active machine | We do not require student logins; machines are public | Tapping "Unload" is permitted only when the timer has reached 0:00. Clearing active running timers is blocked in code. |
| What could be changed that should not be? | Someone could manually forge an `ends_at` timestamp | Client sends request to start API | The server calculates `ends_at = NOW() + duration` internally. Client-provided timestamps are ignored. |
| What could someone do and then deny? | A student unloads another resident's laundry and denies touching it | We do not identify student names or install cameras | Known gap. The app facilitates peer courtesy, not disciplinary enforcement. |
| What could the wrong person see? | A student sees another student's room number or name | Someone enters private info into the AI prompt | We store zero names, rooms, or Messenger handles. Only machine numbers and timers are visible. |
| What could be made unavailable? | A malicious student starts all 4 machines at once from their room | The site is accessible over the web | Rate limit: A single `resident_id` cannot start more than one active machine at a time. |
| Who could do more than they are meant to? | Prompt injection attempts to make the AI swear or give bad advice | User input is passed to LLM prompt | The prompt enforces strict negative constraints and positional authority 1 (advice only; cannot alter database state). |
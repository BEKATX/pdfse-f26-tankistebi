# SLO sheet

One promise. Not a list.

| | |
|---|---|
| **The promise, in our user's words** | "When I tap 'Start Wash', the machine shows busy immediately so nobody else walks down from upper floors to take it." (Pain identified in Interview 01 and Interview 06; prevents duplicate trips and hallway conflicts). |
| **Indicator (how we measure it)** | `ms_latency` on the event `system_registers_machine_busy`, recorded by the server API route when writing to Neon and ingested into PostHog. |
| **Target and window** | 98 percent of machine status updates committed within 2,000 ms, measured over any rolling 28-day window. |
| **Error budget** | 2 in 100 wash starts (2 percent) may exceed 2,000 ms in a 28-day window. |
| **What we do when the budget is spent** | All UI additions halt. AK investigates API route database connection pooling and query efficiency before any new feature merges. |
| **Today, with honest numbers** | 9 real field-week wash starts. Slowest recorded latency: 640 ms. Fastest: 180 ms. 9 measurements is too small to formally claim a 98% target, but the instrumentation is verified live in production. |
| **Known risk** | Neon serverless compute instances suspend after 5 minutes of idle time on the free tier. The first wash started after an inactive morning experiences a 1.5–2.0 second cold start delay. |
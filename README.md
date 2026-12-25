# GTM Signal Platform

**Which accounts need attention today, and what should the rep do next?**

[Open the interactive demo](https://rubywwww.github.io/GTM-signal-platform/) · [See the proposed architecture](#proposed-architecture)

I built the original workflow at UnlikelyAI for a small team selling AI into regulated industries. A hiring announcement, a risk team’s webinar attendance and a buyer’s last reply lived in different places. Reps had to piece them together before deciding whether to call.

This prototype brings that decision into the rep’s morning HubSpot task list. Each task gives them a reason to act, the evidence behind it and a conversation starter.

[![Morning tasks with the evidence behind Northwind Pay’s governance opportunity](morning.png)](https://rubywwww.github.io/GTM-signal-platform/)

## Try it in a minute

1. **Open Northwind Pay.** A new AI leader, two risk vacancies and compliance engagement suggest a timely question about independent testing.
2. **Expand “Why no task for Harbourline?”** A buyer asked to reconnect next quarter. A new report download doesn’t override that request.
3. **Complete, defer or dismiss a task.** Open Results to see your decision and explore how a team could compare meetings per action by signal type.
4. **Explore Rankings and Insights.** Replay 60 days of account scores and see which recurring problems Marketing could address.

## Proposed architecture

```mermaid
flowchart LR
  C[Clay signals] -->|HTTP POST| A[Private ingestion API]
  R[Claude research] --> A
  H[HubSpot CRM] -->|Replies, owners, outcomes| A
  A --> D[(PostgreSQL)]
  D --> P[Signal platform]
  P -->|Create or update tasks| H
  P --> M[Marketing insights]
  P --> S[Optional Slack nudge]
```

- **Collect.** [Clay](https://university.clay.com/docs/signals) monitors hiring, champion moves, news and intent. Claude researches regulation, incidents and competitors. The API matches evidence to accounts and removes duplicates.
- **Prioritise.** The platform groups growth, change, distress and intent signals. Scores decay over time, count the top two events per type and cap market context at three points. Fit, urgency and engagement guide the next action.
- **Route.** Each morning, check recent outreach and open deals, enrich missing contacts only for qualified accounts, then update or create [one HubSpot task](https://developers.hubspot.com/docs/api-reference/legacy/crm/activities/tasks/guide) per account and play.
- **Learn.** Compare cost, response time, meetings and opportunities by signal. Use those results to revise the rules.

**Demo scope** — Open `index.html` locally with no setup. Scores and task controls run in the browser. Tasks are curated examples, integrations are simulated and refreshing clears decisions. All data and performance figures are fictional. No customer data or production code is included.

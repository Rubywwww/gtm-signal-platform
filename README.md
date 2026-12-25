# GTM Signal Platform

**What changed at the accounts we know, and where should we look next?**

[Explore the interactive dashboard](https://rubywwww.github.io/gtm-signal-platform/)

I built the original workflow at UnlikelyAI for a small team selling AI into regulated industries. Sales knew the relationships. Marketing tracked the market. A new hire, a buyer’s reply and a regulatory development often lived in three different places.

This prototype brings Clay signals, HubSpot history and market research into one shared view. **HubSpot handles routing, ownership and follow-up.**

[![Dashboard comparing target account movements with new market opportunities](dashboard.png)](https://rubywwww.github.io/gtm-signal-platform/)

## Two ways to read the market

- **Target accounts** — See the biggest score changes since yesterday. Open Northwind Pay to see why a leadership hire matters alongside risk vacancies and webinar attendance.
- **Market opportunities** — Discover companies, people and needs outside the target list. Expand Maya Ellis to see how a job change could open a conversation at a new insurer.

Filter both sections using four categories from Clay’s framework.

| Signal | What changed? |
| --- | --- |
| Intent | A risk team requested a technical demo. |
| Growth | An audit firm is hiring an AI lead. |
| Change | A former contact moved to a new employer. |
| Distress | A trade report flagged a claims error. |

**HubSpot is a source.** A demo request shows intent. A reply asking to wait adds context and earns zero points.

## Proposed architecture

```mermaid
flowchart LR
  C[Clay monitoring] -->|HTTP POST| A[Private ingestion API]
  R[Claude market research] --> A
  H[HubSpot CRM] -->|Relationships and engagement| A
  A --> D[(PostgreSQL)]
  D --> P[Shared signal dashboard]
  D -->|Qualified account updates| H
  H --> T[HubSpot workflows and tasks]
```

The API would match and deduplicate events while preserving their sources. Each score is **Intent + Growth + Change + Distress**. Every scored event belongs to one category. Market reports contribute within those categories, newest first, up to three points combined. Scores decay over time and industry thresholds determine priority. Rankings show weekly movement. Account pages explain each score.

**Prototype only.** Open `index.html` locally with no setup. All examples are fictional. Scoring runs in the browser. No live integrations, customer data or production code are included.

# 05 · Metrics and roadmap

## KPIs

Each KPI has a target, a clear way to measure it, an alert threshold and a review cadence. All of them show on the Ops Center dashboard.

| KPI | Today | Target | How it is measured | Alert when | Review |
|---|---|---|---|---|---|
| Authorization wait time | 10 to 15 days | Under 2 days | Average days from submission to payer decision | Over 5 days | Weekly |
| First-time approval | 60 to 70% | Over 85% | Approved on first submission ÷ first submissions | Under 75% | Weekly |
| Denial rate | 20 to 30% | Under 12% | Denied ÷ total claims in period | Over 18% | Monthly |
| Days to payment | 45 to 60 days | Under 21 days | Average days from submission to payment | Over 35 days | Monthly |
| Staff rework | 40% | Under 15% | Hours on resubmissions ÷ total billing hours | Over 25% | Every 2 weeks |
| Patient satisfaction | Low | Over 80% | Survey in the patient tracker after the decision | Under 65% | Quarterly |
| Confidence score accuracy | n/a | Over 85% | Scores that correctly predicted approval or denial | Under 75% | Weekly |

**Monitoring:** if any metric crosses its threshold, the operations manager is notified. We planned weekly KPI reviews against targets and monthly trend reports.

The targets are design goals from the PRD. They were not measured in production.

## Prototype

We built a working prototype that covers all three portals and the AI assistant. It covers claim creation, live validation, status changes with event logs, simulated payer review, denial handling and resubmission, the patient tracker, the Ops dashboard, denial analytics and claim-level messaging. It proved the workflows end to end. The production gaps are listed below.

## Production gap analysis

What stands between the prototype and a production-ready MVP:

| Gap | What is needed | Effort |
|---|---|---|
| Payer integration | Connect to a real clearinghouse or payer APIs | 4 to 6 weeks |
| FHIR API readiness | Integration layer for the CMS-0057-F Prior Auth, Patient Access and Provider Access APIs | 4 to 6 weeks |
| Real validation rules | Build and maintain a payer rules database from CMS data | 3 to 4 weeks |
| HIPAA compliance | Encryption audit, access logging, BAA with the cloud provider | 2 to 3 weeks |
| Patient education content | Plain-language summaries and rights information for each state | 2 to 3 weeks |
| State regulation database | State laws on AI denials, appeal rights and response deadlines | 2 to 3 weeks |
| Authentication | SSO for staff; hardened token system for patients | 1 to 2 weeks |
| Document storage | Secure upload and download with signed URLs | 1 to 2 weeks |
| Production deployment | CI/CD, monitoring and alerting | 1 to 2 weeks |
| SMS and email notifications | Provider integration for real notifications | 1 week |

**Estimate: 16 to 22 weeks to a production-ready MVP with two engineers.**

## Roadmap

```mermaid
flowchart LR
    P1["Phase 1<br/>Core platform<br/>validation, tracking,<br/>messaging, access control"] --> P2["Phase 2<br/>Automation<br/>AI denial prediction,<br/>FHIR auto-fill,<br/>SLA escalation, trend alerts"]
    P2 --> P3["Phase 3<br/>Intelligence<br/>AI coding from notes,<br/>cross-hospital analytics,<br/>state compliance engine"]
```

## Business model

| Stream | Pricing |
|---|---|
| Platform subscription | $500 to $2K a month, depending on hospital size |
| Usage | $0.50 to $1.50 per claim processed |
| Analytics add-on | $1K to $3K a month |

A typical mid-size hospital handles 5,000 to 20,000 claims a month. Even a 20 to 30% cut in denials could mean $50K to $300K+ in yearly ROI.

The estimated running cost per hospital is $75 to $150 a month, before clearinghouse fees.

---

← [04 Technical architecture](04-technical-architecture.md) · [Back to overview](../README.md)

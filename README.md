# ClaimFlow

**Preventing insurance claim denials before they happen.**

ClaimFlow is an insurance authorization and claim validation platform for mid-size hospitals. This repository is a product case study. It shows how we went from a broken real-world system to a product and a technical design, using systems thinking and structured product methods at every step.

> *Every denied claim starts as a small, preventable mistake.*

---

## The problem

Between a doctor recommending treatment and a hospital getting paid, a claim passes through prior authorization, care delivery, claim submission, payer review, payment and follow-ups. Most of it is manual.

- Billing staff juggle 5 to 10 payer portals, plus fax and phone
- 20 to 30% of requests are denied, and each reworked claim costs $25 to $181
- Staff spend about 40% of their time on rework instead of new claims
- Patients have no way to see where their request is
- Enterprise tools (Waystar, CoverMyMeds, Availity) cost $100K+ a year, so mid-size hospitals are left out

## How we approached it

We did not start with features. We started by understanding why the system stays broken, and only then decided what to build.

```mermaid
flowchart LR
    A[Discover<br/>system mapping] --> B[Analyze<br/>systems thinking]
    B --> C[Strategize<br/>vision and goals]
    C --> D[Specify<br/>backlog and flows]
    D --> E[Architect<br/>technical design]
    E --> F[Measure<br/>KPIs and gaps]
```

| Step | Methods used | Read more |
|---|---|---|
| 1. Discovery and analysis | System overview, IPO model, Iceberg model, causal loop diagrams, 5 system archetypes, social network analysis, functional decomposition, journey mapping, competitive research | [01 Discovery and analysis](docs/01-discovery-and-analysis.md) |
| 2. Product strategy | Vision and positioning, improvement goals tied to analysis, portal architecture, AI assistant spec | [02 Product strategy](docs/02-product-strategy.md) |
| 3. Requirements and design | 14 backlog items with MoSCoW and story points, acceptance criteria, process flows, process maps, innovation list | [03 Requirements and design](docs/03-requirements-and-design.md) |
| 4. Technical architecture | Multi-tenant SaaS, row-level security, edge functions, healthcare integrations, AI layer, security and observability | [04 Technical architecture](docs/04-technical-architecture.md) |
| 5. Metrics and roadmap | KPIs with targets and alert thresholds, production gap analysis, phased roadmap | [05 Metrics and roadmap](docs/05-metrics-and-roadmap.md) |

## The key insight

The causal loop diagram showed one reinforcing loop driving almost every problem:

```mermaid
flowchart LR
    V[More requests] -->|+| W[Review workload]
    W -->|+| E[Errors from rushing]
    E -->|+| D[Denials]
    D -->|+| R[Resubmissions]
    R -->|+| V
```

**More work, more mistakes.** Denials create rework, rework eats capacity, less capacity causes rushing, and rushing causes more denials. Breaking this loop at one point, *catching errors before submission*, has knock-on effects on every other problem. We are not adding new loops. We are flipping the existing one from vicious to virtuous.

<p align="center">
  <img src="diagrams/analysis/04-cld-current-state.png" width="48%" alt="Causal loop diagram, current state" />
  <img src="diagrams/analysis/05-cld-improved-state.png" width="48%" alt="Causal loop diagram, improved state" />
</p>

## What we designed

Three portals, one for each persona found in the analysis:

| Portal | For | What it does |
|---|---|---|
| **Staff Workspace** | Billing staff and coders | Build claims, validate them live against payer rules, see a confidence score, handle denials with AI help |
| **Patient Tracker** | Patients | Live claim status from a secure link, plain-language explanations, cost estimate, know-your-rights information |
| **Ops Center** | Billing managers and leadership | Real-time KPIs, claim pipeline, denial analytics by payer, reason, procedure and staff |

Every feature traces back to a finding:

| Feature | Problem it solves | Found by |
|---|---|---|
| Pre-submission validation | Errors only caught after payer denial | Iceberg (structures), CLD R1, Shifting the Burden |
| Submission confidence score | Weak claims flood the review queue | Fixes That Fail, Tragedy of the Commons |
| Real-time status tracker | Patients make 4 to 5 calls per claim | SNA (weakest link: patient to insurer) |
| Denial analytics | Same denials recur month after month | Iceberg (patterns) |
| AI billing assistant | 45 minutes per denial to research and fix | Journey map (billing lead) |
| Patient education engine | Only 20% of adults have high insurance literacy | Industry research |

## Demo

A 19-minute walkthrough of ClaimFlow: [demo/ClaimFlow-Demo.mp4](demo/ClaimFlow-Demo.mp4) (open the file and choose **View raw** to download it).

## Tech at a glance

React front end · Supabase (PostgreSQL, Auth, Realtime, Edge Functions) · row-level security for tenant isolation · Anthropic Claude for the AI assistants · FHIR, NPPES, ICD-10, RxNorm and Optum / Change Healthcare eligibility (sandbox) integrations

See [04 Technical architecture](docs/04-technical-architecture.md) for the full design.

## Repository contents

```
claimflow/
├── README.md                       this overview
├── demo/
│   └── ClaimFlow-Demo.mp4          19-minute product walkthrough
├── docs/
│   ├── 01-discovery-and-analysis.md
│   ├── 02-product-strategy.md
│   ├── 03-requirements-and-design.md
│   ├── 04-technical-architecture.md
│   ├── 05-metrics-and-roadmap.md
│   ├── ClaimFlow-PRD.pdf           full product requirements document (51 pages)
│   ├── ClaimFlow-PRD.docx          the same PRD in Word
│   └── drafts/
│       └── ClaimFlow-PRD-first-draft-2026-03-31.pdf
├── diagrams/
│   ├── analysis/                   systems thinking diagrams
│   └── process/                    current-state process flows
└── presentations/
    ├── ClaimFlow-Early-Pitch.pdf   first pitch deck (10 slides)
    ├── ClaimFlow-Sales-Pitch.pptx
    └── ClaimFlow-Technical-Pitch.pptx
```

## An honest framing

No tool built only on the hospital side can fix this system on its own. Payers using AI to deny claims at scale, and the lack of transparency in how claims are judged, need regulation and legal pressure too. ClaimFlow is a **defensive tool**: it helps hospitals protect their revenue and their patients while the system is being reformed by regulation (CMS-0057-F) and challenged in court.

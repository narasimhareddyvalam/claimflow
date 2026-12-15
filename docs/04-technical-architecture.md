# 04 · Technical architecture

ClaimFlow is a cloud-native, multi-tenant SaaS platform. Each architecture choice comes from a product requirement: hospitals must never see each other's data, validation must happen in real time, external healthcare systems must be reached safely, and AI must work with the real claim context.

## Overview

```mermaid
flowchart TB
    subgraph Clients
        SW[Staff Workspace]
        PT[Patient Tracker]
        OC[Ops Center]
    end

    subgraph Supabase [Supabase backend]
        AUTH[Auth<br/>roles and patient tokens]
        DB[(PostgreSQL<br/>row-level security<br/>triggers and audit logs)]
        RT[Realtime<br/>live status updates]
        EF[Edge Functions<br/>secure integration layer]
    end

    subgraph External [External services]
        FHIR[FHIR]
        NPPES[NPPES<br/>provider registry]
        ICD[ICD-10]
        RX[RxNorm]
        ELIG[Optum / Change Healthcare<br/>eligibility sandbox]
        AI[Anthropic Claude]
        MAIL[Email notifications]
    end

    SW & PT & OC --> AUTH
    SW & PT & OC <--> DB
    DB --> RT --> SW & PT & OC
    SW & OC --> EF
    EF --> FHIR & NPPES & ICD & RX & ELIG & AI & MAIL
```

| Layer | What it does |
|---|---|
| **React front end** | Three portals with fast, responsive screens for high-volume billing work |
| **Cloud backend** | Supabase: PostgreSQL, Auth, Realtime and storage |
| **Secure edge layer** | Supabase Edge Functions are the only place that talks to payers, eligibility networks and healthcare APIs. Secrets never reach the browser. |
| **AI decision layer** | Claude-powered assistants that use live claim state to explain, suggest fixes and draft appeals |

## Claim pipeline

```mermaid
flowchart LR
    A[Enter claim<br/>structured input] --> B[Real-time validation<br/>rules + API checks]
    B --> C[AI suggests fixes]
    C --> D[Send to payer<br/>clearinghouse]
    D --> E[Track and analyze]
```

Claims move through clear states, and every transition is logged:

`draft → submitted → in_review → approved / denied → paid`

## Multi-tenancy and security

| Concern | How it is handled |
|---|---|
| **Tenant isolation** | Every row belongs to an organization. PostgreSQL row-level security (RLS) policies make sure a hospital can only read and write its own data, enforced in the database itself and not only in app code. |
| **Role-based access** | Staff, admin and patient roles enforced through RLS policies |
| **Claim assignment** | Staff only see claims assigned to them. Reassignment takes effect on the next action and is checked on the server. |
| **Patient access** | Token-based secure links; patients see only their own claim, with no account needed |
| **Audit trail** | Append-only audit logs for every action: who, what claim, before and after, and when |
| **Automation** | Postgres triggers keep related data and logs in sync without depending on the client |
| **Onboarding** | Admin onboarding flow with invite emails sent through Edge Functions |
| **Compliance** | HIPAA-aligned design: access control, audit logging, encrypted transmission and storage |

## Healthcare integrations

All external calls go through Edge Functions.

| Integration | Used for |
|---|---|
| **FHIR** | Patient and clinical data in the standard format CMS-0057-F requires by 2027 |
| **NPPES** | Verifying a provider's NPI and getting their specialty from the national registry |
| **ICD-10** | Diagnosis code lookup and validation |
| **RxNorm** | Standard medication names and codes |
| **Optum / Change Healthcare** (sandbox) | Real-time insurance eligibility checks |

## Validation engine

Two layers work together:

1. **Rules engine:** CPT and ICD compatibility, required documents per payer and procedure, referral requirements and timely filing limits. Hard errors block submission; warnings can be overridden with a written reason.
2. **API checks:** live provider verification (NPPES) and eligibility checks against the payer.

The output feeds a **confidence score** (0 to 100%) built from the checks that passed, for example all validation checks passed, required documents attached, codes compatible and within the timely filing window. Low-confidence claims are flagged with specific steps to strengthen them.

## AI layer

| Assistant | Context it gets | What it produces |
|---|---|---|
| **Staff assistant** | The current claim, payer rules, CPT and ICD data, denial history | Denial explanations, fix suggestions, code advice, appeal drafts with regulatory citations |
| **Patient assistant** | The patient's own claim and state | Plain-language explanations and state-specific rights, for example California SB 1120 |

Guardrails: answers are grounded in the current claim only, and the assistant proposes while staff decide.

## Observability

- **Real-time claim tracking** through Realtime subscriptions, so every portal updates live
- **Audit logs** for every action, append-only
- **Analytics** dashboards for denials and performance. Metrics are pre-computed from events (a CQRS-style read model), so dashboards don't load the main database.

## How the design evolved

The first PRD planned **Firebase** (Firestore, Auth, Storage) with a **Google Cloud Run** API layer. The build moved to **Supabase**. A relational PostgreSQL model with row-level security suits multi-tenant healthcare data well: tenant isolation, role checks and audit triggers all live in the database, next to the data they protect.

---

← [03 Requirements and design](03-requirements-and-design.md) · Next: [05 Metrics and roadmap](05-metrics-and-roadmap.md) →

# 02 · Product strategy

## Vision and positioning

ClaimFlow is an **Insurance Authorization Intelligence Platform**. It sits between the hospital's EHR and the payer's review system, in exactly the gap where the analysis showed the problems live.

**What it is not:** an EHR, a clearinghouse or a payer review system. It is the operating layer that connects them and makes the human work between them faster, less error-prone and visible.

**Who it is for:** mid-size hospitals and clinics that are too small for $100K+ enterprise revenue cycle suites, but still lose real money to denials.

## Three intervention points

The strategy targets three points in the R1 reinforcing loop:

1. **Prevent** errors from entering the system, through pre-submission validation
2. **Reduce risk** by scoring how confident we are in each submission before it is sent
3. **Make everything visible** to every stakeholder, through real-time tracking and patient education

```mermaid
flowchart LR
    subgraph R1 ["R1 · More Work, More Mistakes"]
        V[Requests] --> W[Workload] --> E[Errors] --> D[Denials] --> R[Resubmissions] --> V
    end
    P1[Prevent: pre-submission validation] -. cuts .-> E
    P2[Reduce risk: confidence score] -. cuts .-> D
    P3[Make visible: tracking and education] -. cuts .-> W
```

## Improvement goals

Every goal links back to the analysis that motivated it.

| Objective | Today | Target | Linked analysis |
|---|---|---|---|
| Authorization wait time | 10 to 15 days | Under 2 days | CLD R1, Limits to Growth |
| First-time approval rate | 60 to 70% | Over 85% | Iceberg (structures), Shifting the Burden |
| Denial rate | 20 to 30% | Under 12% | CLD R1, Fixes That Fail |
| Days to payment | 45 to 60 days | Under 21 days | CLD bottleneck |
| Staff rework time | 40% | Under 15% | CLD R1, Tragedy of the Commons |
| Patient satisfaction | Low | Over 80% | SNA weak link |

## Portal architecture

One portal for each persona, each with its own UX pattern and sign-in method.

| Portal | Users | UX pattern | Sign-in |
|---|---|---|---|
| **Staff Workspace** | Billing staff, coders, admins | Desktop-first, dense operational screens | Email and password, or hospital SSO (SAML/OIDC) |
| **Patient Tracker** | Patients | Mobile-first, minimal, plain language | Secure token link by SMS; no account needed |
| **Ops Center** | Billing managers, leadership | Big screen, data-heavy, focused on KPIs | Email and password with admin role |

### Key user flows

**Staff Workspace**
- *Build and submit a clean claim:* enter patient and insurance details → CPT and ICD-10 codes with live lookup → real-time validation against payer rules → confidence score → fix flagged issues → attach documents → submit
- *Handle a denial:* denial code translated into plain English, with fix steps and state law citations → correct → revalidate → resubmit
- *Manage the queue:* assigned claims sorted by urgency and filtered by status

**Patient Tracker**
- *Track a request:* SMS link → current stage → what is happening and what comes next, with tappable definitions for insurance terms
- *Understand the decision:* approval with next steps, or denial with what the hospital is doing about it plus know-your-rights information
- *See costs:* procedure cost, insurance share and patient share, with deductible, coinsurance and out-of-pocket explained

**Ops Center**
- *Monitor the pipeline:* claims by stage with counts and age, and where they pile up
- *Track KPIs:* current value, trend and target, with alerts at more than 10% drift
- *Analyze denials:* by payer, reason, procedure and staff member

## AI assistant specification

The AI assistant is a core part of the system, not an add-on.

**For billing staff**
- Explains denial codes in plain English
- Suggests specific fixes and correct CPT and ICD-10 code combinations
- Drafts appeal letters that cite clinical evidence, regulations and state laws
- Finds denial patterns across the claim portfolio

**For patients**
- Explains denials in plain language: what happened, what it means and what they can do
- Gives state-specific rights information. For example, it tells a California patient that SB 1120 requires a licensed physician to review their denial.

**How it works:** each conversation gets a system prompt with the current state of the relevant claims, the payer-specific rules and the CPT and ICD code data. So it can answer *"Why was this claim denied?"* with the exact claim, denial code (for example CO-4) and missing document, instead of generic advice.

**Why it matters economically:** an AI-assisted appeal costs a few dollars, but it can recover hundreds or thousands. That changes the math that makes most denials go unappealed today. The estimated cost is about $0.012 per interaction, or roughly $55 to $70 a month for a 10-person billing team.

**At scale:** across many hospitals, the assistant could spot when a payer suddenly starts denying a category of claims, a sign that a new algorithmic rule has been switched on. No single hospital can see that alone.

---

← [01 Discovery and analysis](01-discovery-and-analysis.md) · Next: [03 Requirements and design](03-requirements-and-design.md) →

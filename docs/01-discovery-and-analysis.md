# 01 · Discovery and analysis

We analyzed the **Insurance Authorization and Claim Processing System**, from the moment a doctor recommends a treatment that needs insurance approval to the moment the hospital is paid or the claim is closed. We used several systems thinking tools so we could find not only *what* is broken, but *why it stays broken* and *where an intervention has the most effect*.

**In scope:** prior authorization, care documentation, claim submission, payer review, payment, denials and resubmissions.
**Out of scope:** emergency care, out-of-pocket payments, clinical decisions, pharmacy benefit management.

---

## 1. System overview

We first mapped the stakeholders, components, actions and processes.

| Stakeholder | Key frustration |
|---|---|
| Patients | No visibility into status; 4 to 5 calls per claim |
| Doctors | About 30% of their time goes to paperwork |
| Billing staff | 5 to 10 payer portals a day; 40% of time on rework |
| Insurance payers | High volume of inconsistent, low-quality submissions |
| Review teams | Too many cases, rushed reviews, more errors |
| Operations managers | No real-time view of the pipeline |

The system has five core processes: **Treatment Approval Request → Care Delivery → Claim Submission → Claim Review and Payment → Follow-ups and Resubmissions**. The last one is the feedback loop that drives the whole problem.

<img src="../diagrams/analysis/01-system-overview.png" width="700" alt="System overview" />

## 2. IPO model (Input, Process, Output)

The IPO model showed which inputs carry the most risk and exposed the loop where denied claims come back in as new inputs.

| Input | Error risk |
|---|---|
| Patient demographics | Low, filled in from the EHR |
| Insurance details | Medium, cards can be outdated |
| Procedure codes (CPT) | **High**, wrong code means denial |
| Diagnosis codes (ICD-10) | **High**, must support medical necessity |
| Supporting documents | **High**, the most common denial reason |
| Payer-specific rules | **High**, differ by payer and change often |

**The feedback loop:** a denial notice becomes a new input. Staff interpret the code, find the error, collect the missing piece and resubmit into the same queue as new requests. This loop is the single biggest source of waste in the system.

<img src="../diagrams/analysis/02-ipo-model.png" width="700" alt="IPO model" />

## 3. Iceberg model

| Level | What we found |
|---|---|
| **Events** (visible) | Approvals take 10 to 15 days; the same claims are denied again and again; payment arrives 45 to 60 days after care |
| **Patterns** (over time) | The same denial reasons every month; resubmissions growing faster than new submissions |
| **Structures** (system design) | Payer rules unclear and different for each payer; no pre-submission checks; hospital and payer systems not connected; no single place to see status |
| **Mental models** (beliefs) | "Manual review is safer." "Speed matters less than compliance." "Denial and resubmission is just how it works." |

The deepest limiting belief is that this is only a technology problem. It is a system design problem with technology, regulatory, organizational and market sides.

<img src="../diagrams/analysis/03-iceberg-model.png" width="500" alt="Iceberg model" />

## 4. Causal loop diagram (CLD)

**R1 · More Work, More Mistakes (reinforcing).** More requests → more review workload → more rushing and errors → more denials → more resubmissions → more requests. The loop speeds itself up with no outside push.

**B1 · Quality Tradeoff (balancing).** When workload is extreme, staff spend less time per case. This seems to balance the system but feeds more errors into R1. It hides the overload instead of fixing it.

> *Example:* a clerk sends a knee arthroscopy request to Aetna without the operative report. Aetna denies it after 5 days (code CO-4). The clerk researches the code, gets the report from the surgeon and resubmits. Now there are two queue items for one request. At 200 claims a month and a 25% denial rate, that is 50 extra review cycles.

**Improved state.** With validation and automation, the same loop runs in reverse: less workload → fewer errors → fewer denials → fewer resubmissions. We are flipping the direction of existing loops at the right leverage point, not adding new ones.

<p>
  <img src="../diagrams/analysis/04-cld-current-state.png" width="48%" alt="CLD current state" />
  <img src="../diagrams/analysis/05-cld-improved-state.png" width="48%" alt="CLD improved state" />
</p>

## 5. System archetypes

We found five archetypes running at the same time. Each one maps to a specific product intervention.

| Archetype | What happens | Our intervention |
|---|---|---|
| **Shifting the Burden** | Resubmitting is the quick fix, so nobody invests in prevention. Staff become experts in rework. | Pre-submission validation makes prevention easier than the quick fix |
| **Fixes That Fail** | Each resubmission adds reviewer load, which causes more wrong denials | Confidence score keeps weak claims out of the bottleneck |
| **Limits to Growth** | Hospitals speed up, but payer review capacity is a fixed ceiling | Remove the constraint itself; FHIR APIs enable partly automated review |
| **Tragedy of the Commons** | Every hospital floods the same shared payer review team | If every hospital validates first, reviewers only see clean, decision-ready claims |
| **Success to the Successful** | Well-staffed hospitals get faster and the gap widens | The rules engine gives every hospital the knowledge experienced billers carry in their heads |

| | |
|---|---|
| <img src="../diagrams/analysis/06-archetype-shifting-the-burden.png" alt="Shifting the Burden" /> | <img src="../diagrams/analysis/07-archetype-fixes-that-fail.png" alt="Fixes That Fail" /> |
| <img src="../diagrams/analysis/08-archetype-limits-to-growth.png" alt="Limits to Growth" /> | <img src="../diagrams/analysis/09-archetype-tragedy-of-the-commons.png" alt="Tragedy of the Commons" /> |
| <img src="../diagrams/analysis/10-archetype-success-to-the-successful.png" alt="Success to the Successful" /> | |

## 6. Social network analysis (SNA)

We mapped the actors in the system and the information that flows between them.

- **Highest degree centrality:** Patient and Doctor, who connect to the most actors
- **Highest betweenness centrality:** the **Billing Team**, the bridge between the hospital side and the insurance side. When billing is overloaded, everything slows.
- **Structural bottlenecks:** Medical Review Officer and Claims Processor, with no parallel paths. A reviewer who handles 50 cases a day but receives 70 builds a backlog that grows daily.
- **Weakest link:** Patient to Insurance. Patients depend on the hospital to pass on information, so they call repeatedly and get inconsistent answers.

<img src="../diagrams/analysis/11-social-network-analysis.png" width="600" alt="Social network analysis" />

## 7. Functional decomposition

We broke the five core processes into their sub-functions to find where errors start.

| Module | Role in the problem |
|---|---|
| Insurance Approval Management | Validation and confidence scoring step in here first |
| Care Delivery Management | Gaps in documentation here become missing documents later |
| Claim Submission | **Most error-prone manual steps:** codes, documents, completeness |
| Claim Review and Payment | Payer bottlenecks; where B1 operates |
| Follow-up and Resubmissions | Pure rework, which uses 40% of billing capacity |

**The cascade:** one missing document in Claim Submission causes a denial in Claim Review, which triggers the whole Follow-up module, which goes back into the Claim Submission queue. ClaimFlow's strategy is to *starve the follow-up module of inputs* by catching errors where they start.

<img src="../diagrams/analysis/12-functional-decomposition.png" width="700" alt="Functional decomposition" />

## 8. Journey mapping

We built three personas from the stakeholder and SNA findings, and mapped their current and improved journeys.

**Maria Garcia, Billing Lead.** Runs four clerks at a 200-bed community hospital and handles about 180 claims a month across five payers.

| Stage | Today | With ClaimFlow |
|---|---|---|
| Build claim | Switches between EHR, coding reference and payer portal | One workspace with live payer-rule validation |
| Validate | No checks; errors found weeks later | Errors flagged before submitting, plus a confidence score |
| Track | 30 to 60 minutes a day checking portals | Real-time status dashboard |
| Handle denial | About 45 minutes per denial | AI explains the denial, suggests the fix and drafts the appeal |

**Diana Foster, Patient.** Needs a shoulder MRI. Five days in, she has heard nothing and has called twice.

| Stage | Today | With ClaimFlow |
|---|---|---|
| Need care | No cost estimate; doesn't understand coverage | Eligibility check, cost estimate, plain-language plan summary |
| Wait | No information; calls repeatedly | Tracking link with live status and a "what this means" note |
| Decision | Coded letter 10 to 15 days later | Clear explanation, appeal steps, know-your-rights information |
| Billing | Confusing EOB | Breakdown of insurance paid versus what she owes, with every term defined |

**Thomas Reeves, Operations Manager.** Spends 3 to 4 hours a week building reports by hand from portals and spreadsheets.

| Stage | Today | With ClaimFlow |
|---|---|---|
| Compile reports | Manual; numbers stale | Live KPI dashboard |
| Identify problems | Weeks late, from anecdotes | Alerts when a KPI drifts more than 10% from target |
| Analyze denials | Can't see patterns | Denial analytics by payer, reason, procedure, department and staff |
| Staffing decisions | Gut feel | Rework percentage and claims per stage |

We framed each patient pain point as a **"How might we"** problem statement: status updates, long waiting time, confusing denials and cost uncertainty.

<img src="../diagrams/analysis/13-patient-journey-map.png" width="700" alt="Patient journey map" />

<p>
  <img src="../diagrams/analysis/14-problem-statements.png" width="48%" alt="Problem statements" />
  <img src="../diagrams/analysis/15-problem-statement-cost-uncertainty.png" width="48%" alt="Cost uncertainty problem statement" />
</p>

## 9. Bottlenecks, combined

| Problem | Root cause | Found by |
|---|---|---|
| 20 to 30% denial rate | No pre-submission error checks | Iceberg (structures), CLD R1 |
| 10 to 15 day wait for approval | Every request reviewed by hand | CLD B1, Limits to Growth |
| No patient visibility | No system built for patients | SNA, Iceberg |
| Scattered communication | Portals, fax, email, phone | Iceberg, SNA |
| 40% of staff time on rework | Denials create resubmissions, which create denials | CLD R1, Fixes That Fail |
| No operational visibility | No real-time pipeline data | SNA, Iceberg |
| Payer AI auto-denials | Mass denials with little human review | Industry research |
| Low insurance literacy | Jargon-heavy communication | Industry research |

These are not separate problems. They are all connected through R1.

## 10. Industry and competitive research

- **Market gap:** Waystar, CoverMyMeds, Cohere Health and Availity serve large systems at $100K+ a year. Mid-size hospitals and clinics fall back on spreadsheets and payer portals.
- **Payer AI denials:** 71% of insurers surveyed by the NAIC use AI for utilization management. One insurer's algorithm reportedly denied 300,000 claims in two months at about 1.2 seconds per review, with roughly a 90% reversal rate on appeal. Yet fewer than 1% of patients appeal.
- **Legal response:** California SB 1120 (effective January 2025) requires a licensed physician to make medical necessity denials. Texas, Arizona and Maryland passed similar laws.
- **Insurance literacy:** only 20% of U.S. adults say they have high health insurance literacy. About 1 in 4 believe this led to higher bills.
- **Regulatory tailwind, CMS-0057-F:** payers must offer FHIR R4 APIs (Prior Auth, Patient Access, Provider Access, Payer-to-Payer) by January 2027, and must answer within 72 hours for urgent requests and 7 days for standard ones.

**Gap ClaimFlow fills:** pre-submission validation, real-time tracking, denial analytics and patient education, at a mid-size price, FHIR-native from day one.

---

← [Back to overview](../README.md) · Next: [02 Product strategy](02-product-strategy.md) →

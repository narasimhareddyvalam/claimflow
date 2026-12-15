# 03 · Requirements and design

## Product backlog

Every backlog item traces back to a problem from the analysis and a goal from the strategy. Items are prioritized with **MoSCoW** and estimated in **story points**.

| ID | Backlog item | Priority | Points | Solves |
|---|---|---|---|---|
| PBI-001 | Real-time status tracker | Must | 8 | SNA weak link (patient to insurer) |
| PBI-002 | Pre-submission validation engine | Must | 13 | CLD R1, Shifting the Burden |
| PBI-003 | Submission confidence score | Should | 13 | Fixes That Fail, review bottleneck |
| PBI-004 | Unified communication hub | Should | 8 | Scattered fax, email and phone |
| PBI-005 | Denial analytics dashboard | Could | 5 | Recurring denial patterns |
| PBI-006 | Patient education engine | Should | 8 | Low insurance literacy |
| PBI-007 | Payer denial pattern detection | Could | 8 | Payer AI auto-denials |
| PBI-008 | Claim-centered messaging system | Must | 13 | Lost conversations, no audit trail |
| PBI-009 | Staff messaging inbox | Must | 8 | Staff missing patient messages |
| PBI-010 | Patient messaging experience | Must | 8 | Patient phone calls |
| PBI-011 | Document request and exchange | Must | 8 | Missing documents, the top denial cause |
| PBI-012 | Messaging security, audit logs and HIPAA | Must | 13 | Compliance |
| PBI-013 | Claim assignment and access control | Must | 8 | Unclear claim ownership, data access |
| PBI-014 | Messaging notifications and unread state | Must | 5 | Missed replies |

**Total: 14 items, 126 story points.**

### How each item is specified

Every item has a description, user story, priority, story points, the problem it solves, dependencies, risk, expected impact, and acceptance criteria split into **functional, performance, usability, security and data** requirements.

**Example: PBI-002, Pre-submission validation engine**

> **User story:** As a billing staff member, I want the system to tell me if something is wrong with my submission before I send it, so that I don't get denied and have to redo everything.

| | |
|---|---|
| **Description** | A rules engine that checks requests against payer requirements before submission: CPT and ICD compatibility, required documents per payer and procedure, eligibility, referrals and timely filing limits |
| **Risk** | Medium. Payer rules differ and change often, so the rules need to be a living knowledge base, not a static lookup table. |
| **Expected impact** | First-time denials from 20 to 30% down to under 12%; 80% of documentation denials removed |
| **Functional** | Specific error message with fix steps for each issue; blocks submission on critical errors; manual override with a written reason |
| **Performance** | Validation in under 10 seconds; rule updates within 24 hours of a confirmed payer change |
| **Usability** | Red means must fix, yellow is a warning. Each message says exactly what to do, for example *"Aetna requires operative report for CPT 29881. Attach before submitting."* |
| **Data** | Covers the top 10 payers (Aetna, BCBS, Cigna, UHC, Medicare, Medicaid, Humana, Kaiser, Tricare, Anthem); rules are version-controlled for audit |

## Process flows

Step-by-step flows show how the backlog items fit into the real workflow. Steps marked **NEW** are introduced by ClaimFlow.

### Flow 1 · Improved authorization request

| # | Type | Action | Actor |
|---|---|---|---|
| 1 | Start | Doctor recommends treatment that needs authorization | Doctor |
| 2 | Process | Staff enters patient and procedure details in ClaimFlow | Billing staff |
| 3 | **NEW** | System checks codes, documents, payer rules and eligibility | PBI-002 |
| 4 | Decision | Errors found? Yes: step 5. No: step 6 | System |
| 5 | Process | Staff fixes flagged errors; system revalidates | Billing staff |
| 6 | **NEW** | Patient gets a tracking link with a plain-language plan summary | PBI-001, PBI-006 |
| 7 | **NEW** | System generates a submission confidence score | PBI-003 |
| 8 | Decision | High confidence? Submit. Low: staff strengthens it (step 5) | System and staff |
| 9 | Process | Clean request submitted to payer | System |
| 10 | Process | Reviewer checks the case; patient sees live status | Reviewer, PBI-001 |
| 11 | Decision | Approved or denied, with clear reasons | Reviewer |
| 12 | End | Treatment scheduled, or appeal with know-your-rights information | Hospital and patient |

### Flow 2 · Improved claim submission and payment

| # | Type | Action | Actor |
|---|---|---|---|
| 1 | Start | Treatment done; billing collects records | Billing team |
| 2 | Process | Add billing codes and prepare the claim | Billing team |
| 3 | **NEW** | System checks codes, documents and amounts against payer rules | PBI-002 |
| 4 | Decision | Passed? Submit. Failed: fix first | System |
| 5 | Process | Submit through a clearinghouse or FHIR API | System |
| 6 | **NEW** | Patient sees "Claim submitted" with a cost estimate | PBI-001, PBI-006 |
| 7 | Process | Payer reviews the claim | Payer |
| 8 | **NEW** | Payer requests info through the communication hub, not fax | PBI-004 |
| 9 | Decision | Approved: calculate payment. Denied: clear reasons | Payer |
| 10a | Approved | Hospital paid; patient sees a breakdown of the bill | Payer and system |
| 10b | Denied | Plain-language denial; analytics logs the pattern; AI drafts the appeal; staff fixes it at step 3 | PBI-005, PBI-006 |

### Flow 3 · Patient status tracking

A completely new process that doesn't exist today (PBI-001, PBI-006).

## Process maps (current state)

BPMN-style maps of today's five core processes, used to find where the new steps fit.

<img src="../diagrams/process/01-main-claim-process.png" width="600" alt="Main claim process" />

| | |
|---|---|
| <img src="../diagrams/process/02-treatment-approval-request.png" alt="Treatment approval request" /> | <img src="../diagrams/process/03-care-delivery.png" alt="Care delivery" /> |
| <img src="../diagrams/process/04-claim-submission.png" alt="Claim submission" /> | <img src="../diagrams/process/05-claim-review-and-payment.png" alt="Claim review and payment" /> |
| <img src="../diagrams/process/06-follow-ups-and-resubmissions.png" alt="Follow-ups and resubmissions" /> | |

The improved-state maps (authorization, claim submission and patient tracking) are in the [full PRD](ClaimFlow-PRD.pdf).

## Ideas and innovation list

Ideas we scored on feasibility and impact, then placed in phases.

| Idea | Category | Feasibility | Impact | Phase |
|---|---|---|---|---|
| Separate queues for simple and complex requests, with auto-routing | Workflow | High | Medium | 1 |
| AI denial prediction for high-risk claims | AI/ML | Medium | High | 2 |
| Auto-fill claims from EHR data through FHIR | Automation | High (post-2027) | High | 2 |
| Auto-escalation when payer deadlines (72 hours / 7 days) pass | Automation | High | High | 2 |
| Payer denial trend alerts with training suggestions | Analytics | High | High | 2 |
| Patient self-service scheduling after approval | Digital | High | Medium | 2 |
| AI reads clinical notes and suggests CPT and ICD codes | AI/ML | Medium | High | 3 |
| Cross-hospital denial pattern analytics | Analytics | Medium | High | 3 |
| State-specific compliance engine for appeals | Legal/AI | Medium | High | 3 |
| Payer behavior monitoring using CMS public reporting | Analytics | High | High | 3 |
| Pharmacy integration for medication prior auth | Integration | Medium | Medium | 3 |
| Plan comparison tool based on claims history | Education | Medium | High | 3 |
| System dynamics simulator for staffing and automation changes | Innovation | Medium | High | 3 |

---

← [02 Product strategy](02-product-strategy.md) · Next: [04 Technical architecture](04-technical-architecture.md) →

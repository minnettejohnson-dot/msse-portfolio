---
layout: decision-record
title: "Defining Bicycle Rentability Through Eligibility Rules"
subtitle: "Golden Bike Shop System"
course_short: "MSSE-610 · Software Requirements and Processes"
author: "Minnette Johnson"
course_term: "MSSE 610 – Software Requirements and Processes | Fall 2026"
week_owned: "Week 2 – Elicitation Plan and Findings"
team: "NCM Innovators"
course_view: msse610
permalink: /msse610/bicycle-rentability/
---

## MSSE 610 — December 4, 2026 {#msse610}

**Decision: Defining Bicycle Rentability Through Eligibility Rules**  
**Decision origin:** Week 2 — Elicitation Plan and Findings  
**Driver:** D1 — Extend an Existing Feature  
**Team:** NCM Innovators

### 1. Context {#msse610-context}

During Week 2, I served as the primary deliverable owner and documentation coordinator. Our driver was to improve staff search, filtering, bicycle availability and location tracking across the four Golden Bike Shop stores. Building on my MSSE 601 decision to use a table-based inventory interface, I needed to consider whether the information displayed in that table accurately represented bikes that staff could rent.

In response A1 (October 28), the owner described losing a rental because the screen showed two bikes at a location, although one was on an overdue rental and the other was in the workshop with a dead battery. In A3, he emphasized physical presence and immediate rentability. Responses A9 and A10 (October 31) also established mechanic release authority and the need to check returned bikes before renting them again. The existing package needed to accommodate these conditions without unnecessarily replacing the underlying architecture.

### 2. Options {#msse610-options}

- **Option 1 — Expand the single stored status list.** Add statuses for rental, repair, inspection and transfer conditions. This would be relatively simple to display but would make simultaneous restrictions difficult to represent.
- **Option 2 — Derive rentability from independent eligibility rules.** Distinguish physical location, lifecycle status and temporary blockers, then evaluate the applicable conditions together. This would require clearer rules and additional verification, but would better represent actual availability.

### 3. Decision {#msse610-decision}

I recommended Option 2: determine whether a bicycle is rentable from all applicable eligibility conditions rather than relying on a single stored availability status. Our Week 2 Decision Record identified this as the preferred proposal for team review, not a final architecture approval. The approach was subsequently reflected in the Week 5 revised specification, particularly FR-03, FR-06, FR-07 and FR-16–FR-18.

### 4. Reasoning {#msse610-reasoning}

The owner's example in A1 showed that physical location alone could not establish availability. His responses A3, A9 and A10 clarified that staff needed immediate rentability information, that mechanics controlled workshop release, and that returned bicycles required a check before being rented again. These conditions can overlap: a bike in the workshop may also have a battery fault, and resolving one restriction does not necessarily resolve the other.

The independent-rule approach supports accurate staff decisions without requiring a separate stored status for every possible combination. It also preserves the intent of the baseline FR-06 safety checks and the consistency and reservation-integrity constraints. I considered the additional verification effort justified by the risk of misleading staff and losing rentals.

### 5. Consequences {#msse610-consequences}

The decision increases the effort required to specify interactions between rental, workshop, return, transfer and telemetry rules. It also requires negative tests for overlapping blockers, authorized release and consistent updates across stores. The Week 2 audit finding A-01 was therefore only partly addressed at that stage; subsequent specification and verification work remained necessary.

The Week 7 request for half the budget and delivery four weeks earlier makes these trade-offs more important. I would retain essential rentability safeguards even if optional reporting or customer-facing features are deferred. I would revisit the supporting workflow complexity, staff responsibilities and synchronization behavior to identify savings without weakening eligibility checks. The earlier delivery date should not be treated as verified until the remaining work has been assessed.

### Evidence and Traceability {#msse610-evidence}

- **Named ownership:** MSSE 610, Week 2 Team Records, Named Ownership — primary deliverable owner and documentation coordinator.
- **Decision location:** Week 2 Team Records, Decision Record — stored availability status versus independent eligibility rules.
- **Deliverable:** Week 2, Elicitation Plan and Findings, Section 4, What We Learned.
- **Reflection:** Week 2 Individual Reflection, Section 2, What I Contributed, and the Decisions I Drove.
- **Subsequent development:** Week 5, Revised Specification, Sections 2–4.
- **Owner evidence:** A1, A3 and A4 (October 28, 2026); A9 and A10 (October 31, 2026); Week 7 change request.
- **AI-use disclosure:** ChatGPT helped extract and classify candidate requirements during Week 2; source checking retained supported needs and rejected unsupported battery-display prioritization. ChatGPT also assisted with drafting this portfolio extension for my review.

## Supporting Documents and Evidence {#msse610-documents}

The following public project documents support this decision and show how the Golden Bike Shop requirements package developed throughout MSSE 610. The Week 2 documents are the primary evidence for this individual decision. Team deliverables remain credited to NCM Innovators; the portfolio decision itself is individual work.

### Primary evidence — Week 2

- [Week 2 Elicitation Plan and Findings – Full Deliverable (PDF)]({{ '/msse610/week-02/Week2_Elicitation.pdf' | relative_url }})
- [Week 2 Team Records – Decision Record, AI Use and Named Ownership (PDF)]({{ '/msse610/week-02/Week2_Team_Records.pdf' | relative_url }})

### Supporting project development

- [Week 1 Audit and Baseline – Public Deliverable (PDF)]({{ '/msse610/week-01/Week1_Audit_Baseline_PUBLIC.pdf' | relative_url }})
- [Week 1 Team Records (PDF)]({{ '/msse610/week-01/Week1_Team_Records.pdf' | relative_url }})
- [Week 3 Use-Case Model and Conflicts (PDF)]({{ '/msse610/week-03/Week3_Use_Cases.pdf' | relative_url }})
- [Week 3 Team Records (PDF)]({{ '/msse610/week-03/Week3_Team_Records.pdf' | relative_url }})
- [Week 4 Stories, Comparison and Process Choice (PDF)]({{ '/msse610/week-04/NCM_Innovators%20_MSSE610_Week4_Stories.docx%20%281%29.pdf' | relative_url }})
- [Week 4 Team Records (PDF)]({{ '/msse610/week-04/NCM_Innovators_MSSE610_Week4_UseRecords.docx%20%281%29.pdf' | relative_url }})
- [Week 5 Revised Specification (PDF)]({{ '/msse610/week-05/MSSE610_Week5_Revised_Specification%20%281%29.pdf' | relative_url }})
- [Week 5 Team Records (PDF)]({{ '/msse610/week-05/MSSE610_Week5_Team_Records.pdf' | relative_url }})

*The individual reflection is cited above, but is not published because it was intended for the instructor only. The portfolio links to the project documents currently published in this repository.*


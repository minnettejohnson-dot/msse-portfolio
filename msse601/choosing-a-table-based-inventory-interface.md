---
layout: decision-record
title: "Choosing a Table-Based Inventory Interface"
subtitle: "Golden Bike Shop System"
record_id: "MSSE601-ADR-table-based-inventory-interface"
course_short: "MSSE-601 · Software Engineering Fundamentals"
author: "Minnette Johnson"
course_term: "MSSE 601 – Software Engineering Fundamentals | Fall 2026"
week_owned: "Week 4 – Project Component and UI Design"
team: "SEF 1 – NCM Innovators"
decision_summary: "A table-based inventory interface with search and filters to help staff compare e-bikes across four store locations."
permalink: /msse601/choosing-a-table-based-inventory-interface/
---

## 1. Context

The Golden Bike Shop system requires staff to manage e-bike inventory across four store locations. Store clerks need to locate available bikes, compare their status and location, review bike details, and initiate rentals without navigating unnecessarily between screens.

As the Interface Design and Design Reasoning Lead, I evaluated how the inventory information should be presented to support these tasks. The central design question was whether staff should view bikes individually through a card-based interface or compare multiple bikes in a table.

This decision mattered because inventory management is a frequent operational task. The interface needed to make relevant information easy to find while reducing unnecessary navigation and the risk of selecting a bike with the wrong status or location.

## 2. Options

### Option 1: Card-Based Inventory Interface

Each bike would appear in its own card, allowing its information to be presented individually with greater visual emphasis. However, comparing several bikes could require staff to scan multiple cards and potentially scroll through the inventory.

### Option 2: Table-Based Inventory Interface

Multiple bikes would appear in rows, with consistent columns for bike, type, status, rental status, location, and available actions. Search and filter controls would help staff narrow the inventory to relevant bikes.

The main disadvantage would be greater information density, which could make the screen feel crowded.

## 3. Decision

I selected the table-based inventory layout for the Golden Bike Shop inventory screen, supported by search and filter controls.

The table presents key bike information together so staff can compare multiple bikes without opening each one individually. The design also provides a consistent place to identify a bike's status and location and access its available actions.

This choice was based on the primary staff workflow rather than visual preference alone. The inventory screen needed to support quick comparison and selection, so I prioritized information visibility and efficient navigation over the more individualized presentation offered by cards.

## 4. Reasoning

I evaluated the alternatives against the system's inventory requirements and the way staff would use the interface during daily operations.

The table-based design supports recognition rather than recall because staff can see several bikes and their relevant attributes together. This reduces the need to remember information from one screen while inspecting another. It also supports faster comparison of status and location, helping staff identify suitable bikes before initiating a rental.

The card-based alternative offered a legitimate benefit: each bike could receive more visual space, making individual details easier to emphasize. However, the principal inventory task involved comparing multiple bikes, not simply inspecting one bike at a time. I therefore judged the table to be the better fit for the primary workflow.

I also recognized that a table could become visually dense. I addressed this trade-off by incorporating search and filtering controls, allowing staff to narrow the displayed results rather than relying entirely on scanning every row.

The decision was therefore a balance between comparison efficiency and information density. I accepted the denser presentation because it better supported the inventory task, while using search and filters to make the information easier to navigate.

## 5. Consequences

The decision provides staff with a consolidated inventory view that supports searching, filtering, comparing bike information, and accessing relevant actions. It also establishes a consistent starting point for the related Bike Details/Edit and New Rental workflows.

The main cost is that a table presents more information simultaneously than an individual card. If the inventory grows substantially or staff begin using smaller screens, readability and navigation may become more challenging.

The design should therefore be revisited if usability testing shows that staff struggle to locate information, compare bikes, or use the interface on different screen sizes.

Possible improvements could include responsive table behavior, adjustable columns, or a card-based alternative for narrow displays without abandoning the table's advantages for desktop inventory management.

## Evidence and Traceability

- **Week:** Week 4 – Project Component and UI Design.
- **Individual Ownership:** Interface Design and Design Reasoning Lead, as identified in the Week 4 AI Use Record, Entry 4.
- **Deliverable:** Golden Bike Shop Project – Week 4 Project Component and UI Design, submitted September 20, 2026.
- **Decision Location:** Section 5, Team Decision Record, Decision 1: Inventory Layout.
- **Supporting Evidence:** Section 2, Screen 1 – Inventory Management; Section 3, Design Reasoning; and the AI Use Record, Entry 4.
- **AI-Use Disclosure:** ChatGPT was used to compare table-based and card-based inventory designs against the project requirements and identify their respective strengths, weaknesses, and trade-offs. I used that analysis to evaluate the alternatives and strengthen the written rationale. The selected table-based design was retained because it best supported the staff workflow of comparing multiple bikes. The AI assisted with analysis; it did not replace my responsibility for evaluating the alternatives and documenting the design decision.


## Supporting Documents and Evidence

The following documents provide supporting evidence for this individual design decision and the Week 4 project deliverable.

- [Week 4 Project Component and UI Design – Full Deliverable (PDF)]({{ '/msse601/week4-project-component-ui-design.pdf' | relative_url }})

- [Portfolio Decision Record – Choosing a Table-Based Inventory Interface (PDF)]({{ '/msse601/choosing-a-table-based-inventory-interface.pdf' | relative_url }})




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


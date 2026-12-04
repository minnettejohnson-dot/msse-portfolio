---
layout: coursework-note
title: "Inspection and Trace"
subtitle: "Week 6 · Golden Bike Shop · Minnette Johnson"
permalink: /msse610/week-06/
---
## Requirements traceability

My Week 6 technical contribution examined the relationship between the Week 5 revised requirements and the original MSSE 601 design and verification artifacts. I organized forward links from requirements to design elements and tests, and reverse links from design elements to the requirements they support. An inherited test was identified as partial when it did not verify the entire revised requirement.

## Selected findings

| Requirement | Existing evidence | Gap identified |
| --- | --- | --- |
| FR-16 — Staff inventory search | Fleet screens; GB-INT-01 | Search by size, blocker reasons and local rentable counts require further coverage. |
| FR-17 — Transfers; Q01 — Consistency | BikeLocationHistory; GB-INT-01 | The transit workflow and branch-count updates need dedicated verification. |
| FR-18 — Return checks; Q05 — Release | Bike-return journey; GB-INT-06 | The revised requirement needs a recorded passing inspection and applicable mechanic release. |
| FR-13 — Payments | Rental workflow and Payment entity | Dedicated payment gateway verification is missing. |
| FR-22 / Q06 — Workshop capacity | ServiceBay and WorkshopSchedule | Configuration and capacity-boundary verification need explicit coverage. |

## Verification review

I developed proposed verification scenarios for Q01–Q06, NFR-04 and T01–T03. Five had clear pass criteria; five needed further clarification: Q03, Q04, Q05, Q06 and NFR-04. The review identified gaps in fault classification, workload definition, return-check authority, configurable capacity limits and the role-operation matrix.

These are design and verification findings, not executed test results. The proposed refinements were intended for team review and owner validation where applicable.

## Evidence and traceability

- **Individual contribution:** Week 6, Sections 4–5, Requirements Trace and What the Trace Showed.
- **Verification contribution:** Week 6, Section 3, Tests That Expose Untestable Requirements.
- **Source specification:** [Week 5 Revised Specification (PDF)]({{ '/msse610/week-05/MSSE610_Week5_Revised_Specification%20%281%29.pdf' | relative_url }}).
- **AI-use disclosure:** ChatGPT assisted with generating proposed tests and exposing ambiguous acceptance conditions; the resulting criteria and proposed rewrites were assessed against the existing requirements and owner-dependent constraints.

[Return to MSSE 610 coursework]({{ '/msse610/' | relative_url }}) · [View portfolio decision record]({{ '/msse610/bicycle-rentability/' | relative_url }})

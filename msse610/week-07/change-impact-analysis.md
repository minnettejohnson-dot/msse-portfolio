---
layout: coursework-note
title: "Change Impact Analysis"
subtitle: "Week 7 · Golden Bike Shop · NCM Innovators"
permalink: /msse610/week-07/change-impact-analysis/
---

**Week 7: Change Impact Analysis**

**MSSE 610 Software Requirements and Processes**

| **Team** | NCM Innovators |
| --- | --- |
| **Driver** | D1 – Improve staff search, filtering, bike availability, rental status and location across four Golden Bike Shop stores. |
| **Package version** | v1.6 – proposed revision of v1.5; baseline confirmation pending |
| **Submitted** | December 6, 2026 |
| **AI use** | ChatGPT assisted with consistency review, editing and formatting. See the accompanying Team Records for individual AI-use disclosures. |

# 1. Purpose

The owner’s request to halve the version 2.0 budget and launch four weeks earlier requires a narrower release. We recommend keeping essential inventory search, cross-store availability, reservation integrity, safe bicycle release, staff workshop scheduling, authorization and secure payment processing. The owner would lose the customer-facing repair-status screen at launch and would continue to wait for dedicated idle-bicycle reporting; the overdue-rental lists remain in scope. We would hold the external payment-provider integration and essential integration tests because building payment processing in-house would increase complexity, cost and risk. This recommendation follows the December 3 discussion and the available Week 6 trace. The revised scope remains subject to owner approval and feasibility validation.

# 2. The Change and Your Scope Decision

*The owner's message: "I've had to cut the version 2 budget in half, and I need it live four weeks earlier to catch the season. Tell me what I still get."*

## What you assumed

| **Half the money means** | We assume the remaining version 2.0 budget is reduced to 50% of its previously planned amount. No figures or staffing changes were supplied. Development, integration and testing capacity must be reassessed; a 50% budget cut does not establish a 50% reduction in effort. We assume no new staff or funding and reuse the existing architecture. |
| --- | --- |
| **Four weeks sooner means** | The production launch moves four weeks earlier than the original plan. We assume less time for development, integration and verification, not permission to weaken safety or integrity. We recommend scope reduction, with cost and schedule feasibility still to be validated against the remaining work. |

## Keep, defer or drop

The classification covers the 26 D1 requirements traced in Week 6, using Week 4 §4, Week 5 §§2–4 and Peter’s December 3 post. “Proposed” identifies decisions not explicit in that post. Related inherited requirements FR-05 and FR-11 are addressed in Section 3. See SWEBOK ch. 1 §§6.1–6.3.

| **Req ID** | **Requirement, in short** | **Keep, defer or drop** | **Why (Week 4 priority, the owner's answer)** |
| --- | --- | --- | --- |
| FR-03 | Requested-period availability | Keep | S-02: confirmed versus projected availability must remain distinct. S-03 waitlist and upgrade kept as owner-approved (A21-A24). |
| FR-04 | Eligibility, overlap and deposit checks | Keep | S-02: protect customer commitments; recheck before confirmation. |
| FR-06 | E-bike battery, faults and telemetry | Keep (proposed) | S-08: prevent unsafe or unverified bicycles from rental. |
| FR-07 | Workshop overlap and mechanic release | Keep | S-05/S-11; A16: prior double-booking problems. |
| FR-08 | Repair status for staff and customers | Keep / drop part | Keep internal tracking; drop customer-facing screen only, subject to owner confirmation. |
| FR-12 | Role-based authorization | Keep | Protect staff actions and mechanic-only release; Week 5 §§2–3. |
| FR-13 | External payment provider | Keep | Retain deposit, charge and refund processing and essential tests; December 3 post. |
| FR-15 | Confirmations and repair-ready notices | Keep (proposed) | Keep the Ready for Pickup notice unchanged; it replaces the dropped FR-08 customer view. Retain other confirmations unless a coordinated change is approved. |
| FR-16 | Search/filter, blockers and rentable counts | Keep | S-01/S-09; A1: inaccurate inventory costs customers. |
| FR-17 | Transfer status and location | Keep (proposed) | S-06: correct counts while on van and after receipt. |
| FR-18 | Recorded passing return inspection | Keep | S-04; A10: returned bikes must not appear rentable prematurely. |
| FR-19 | Due-back and overdue rentals | Keep | D1 covers rental status; A12: show due-back times, the exact one-hour boundary remains open. Keep overdue and bikes-out lists (W6-P04). |
| FR-20 | Idle-bike report | Defer | S-10 already below v2.0 line; idle threshold and business value unresolved. |
| FR-21 | Staff tune-up booking | Keep | S-11; A16–A23: preserve staff booking. S-12 online booking remains post-v2.0. |
| FR-22 | Adjustable holdback; opened months | Keep | S-13; A18/A23: about 25% reserve and owner-opened months. |
| FR-23 | Affected bookings when bay/mechanic unavailable | Keep | S-14: enable staff to contact affected customers. |
| NFR-04 | Role-based access security | Keep | Retain access controls for all remaining functions. |
| Q01 | Cross-store committed consistency | Keep (proposed) | Core D1 accuracy; Week 5 §§2–4. |
| Q02 | Rental/bay transaction integrity | Keep (proposed) | Prevent simultaneous conflicting bookings; S-02/S-11. |
| Q03 | Safe and fresh e-bike telemetry | Keep (proposed) | Preserve safety checks; S-08. |
| Q04 | Search/submission response time | Keep (proposed) | Retain existing objectives; validate workload and feasibility before any relaxation. |
| Q05 | Return and workshop release gates | Keep | S-04/S-05: no premature release. |
| Q06 | Daily workshop capacity reserve | Keep | S-13; A18/A23: preserve configurable capacity. |
| T01 | Central PostgreSQL source of truth | Keep (proposed) | Avoid redesign; preserve consistency and overlap protection. |
| T02 | Modular core/BFF and telemetry service | Keep (proposed) | Reuse MSSE 601 architecture; Week 5 §4. |
| T03 | Redis cache with authoritative recheck | Keep (proposed) | Preserve performance and commit validation; Week 5 §4. |

| **What section 6.1 would remove or simplify** | FR-08: remove only the customer-facing screen. FR-20: reaffirm existing deferral. FR-15: retain confirmations and Ready for Pickup notices unless a separate change is approved. FR-21/S-12 remains outside initial release. S-03 (projected returns/waitlist/upgrade) kept as owner-approved: no added scope. Protect mandatory safety, integrity, and authorization rules. |
| --- | --- |

# 3. What the Change Breaks

We reduce customer self-service scope while preserving the controls behind D1. The table follows requirement → design → test, using Week 6 §4 and gaps G-01–G-12, as SWEBOK chapter 1 §7.3 requires. Section 2 now keeps FR-19; its lists are therefore retained. FR-20 was already deferred in Week 4 §4. All test links below are planned or partial coverage: Week 6 reports no executed tests, and no later execution evidence is established here.

| **Req ID** | **Design elements it links to** | **Tests it links to** | **What else stops working** |
| --- | --- | --- | --- |
| FR-08 | MSSE601 §§4.3, 5.2 RepairJob, 5.4 repair states; customer UI absent in §3.2. Week 6 G-06; FR-12/NFR-04 access rules; FR-15 dispatcher/outbox. | GB-SEC-04 is partial authorization coverage. Week 6 §3/Records: FR-08 status/customer-visibility scenario and FR-15 notice scenario have no dedicated test IDs. Retain staff/notice checks; revise removed-view cases. | Propose dropping the customer status display only, subject to owner agreement. Retain internal repair updates, workshop holds and release evidence used by FR-16/Q05. Reconcile inherited FR-11, which separately promises own-repair status access; do not silently leave it in the reduced release. |
| FR-20 | MSSE601 §4.3 Reporting/export; §5.2 Bike, rental and status/location histories. UC-09; Week 4 S-10 below the release line; Week 6 G-04/W6-P05. | No dedicated baseline idle-report test. Retain the planned owner-set N-day boundary cases in the deferred backlog; W6-P05 leaves N unresolved. | Managers lose the dedicated idle-stock list at launch. Keep operational histories and the existing reporting service. Telemetry activity is not proof that this report exists. This is an earlier deferral reaffirmed, not a new Week 7 saving. |
| FR-19 | UNCHANGED: MSSE601 §5.2 RentalItem; §5.5(2) returns; UC-03/UC-06; Week 4 S-07; Week 6 G-04/W6-P04. | No dedicated baseline overdue test. Retain the Week 6 59/60/61-minute and cross-store-return scenarios; owner confirmation of the exact boundary remains open. | Section 2 keeps due-back visibility, overdue status and both staff lists. Do not remove their views or tests. They support follow-up calls and projected-return information; they never make a late or unchecked bike rentable. |
| FR-11 / FR-12 / NFR-04 / FR-15 | MSSE601 §§2.1, 4.3 BFF/Identity, 5.2 Role/Permission/NotificationOutbox; Week 6 G-06/G-07 and W6-C06/W6-M05. | Scope GB-SEC-04 to retained operations. Keep allowed/denied role checks and repair-ready/booking-notice tests. No dedicated baseline notification test; add commit/rollback and duplicate-delivery cases under G-07. | Withdraw only the customer repair-view promise after approval. FR-05 separately retains a customer rental-portal requirement in v1.0; removing repair tracking alone does not remove the customer role. Keep authorization for every retained operation and the Ready for Pickup notice. |

| **What the change leaves alone** | T01–T03 stay: central PostgreSQL, exclusion constraints/bike locks, modular Spring Boot core/BFF, separate Kafka-fed telemetry and Redis with authoritative commit recheck (MSSE601 §§4–5; Week 5 §4; Week 6 §4). Retain FR-03/04/16 availability and approved waitlist handling, FR-06/Q03 e-bike checks, FR-18/Q05 return gates, mechanic release and FR-21/22/23/Q06 staff scheduling. Keep GB-INT-01, GB-CON-02, GB-FUNC-03 and GB-INT-06 with their documented extensions; their links are not proof of passed tests. Retain core records and history when a display is removed. |
| --- | --- |
| **Gaps in the trace** | G-06 lacks complete repair views/role matrix; G-07 lacks dedicated gateway/notice tests. Manually trace FR-08 → FR-11 and access controls → FR-15 so the customer-screen cut does not remove staff release gates or notices. G-01/G-02/G-03/G-05/G-09–G-12 remain work for retained scope, not savings: period search, transfers, sign-offs, capacity, telemetry boundaries, concurrency, load and cache/topology checks. G-08 leaves Add Bike/condition-note ownership open; do not silently drop inherited functions. A19/A22 distinguish customer appointments from the shop’s own fleet, but do not expressly state bicycle ownership or require a tracking portal; owner confirmation of the reduced customer view remains needed. Cost/effort and execution evidence are absent, so this trace does not prove the earlier date is feasible. |

# 4. The Decisions You Would Reverse

*The available decision records and change-log references from Weeks 2 to 6 were reviewed against the owner's Week 7 message. Most of the package survives. The proposed change reverses one earlier decision: providing customers a repair-status view. Staff follow-up and availability accuracy remain in scope. Decisions that change tests but do not break are listed after the table, so the reversals are not confused with earlier deferrals or with decisions we keep. *

| **Decision (record, week)** | **What you decided, and why then** | **Why the change alters it** |
| --- | --- | --- |
| **FR-08 customer view of repair status**<br>v1.0 baseline (601 §5.4); Week 5 §3 rewrite; Week 6 test (Carolann) | We carried FR-08 forward from v1.0 with two views: the staff job record and the customer's own job status. In Week 5 §3 we rewrote it to have one reading, and in Week 6 the draft identifies a testable scenario: each mechanic status commit shows on the staff record and the customer's own job, and Ready for Pickup sends one FR-15 notice (Week 6 Records). Internal tracking keeps workshop-held bikes out of the rentable count (A4, October 28). | The customer view adds a protected repair-status read operation and its specific cross-account tests (W6-M05); the underlying customer authentication and own-record controls remain for other customer operations. None of that improves D1 availability accuracy. Week 4 kept online booking (S-12) below the v2.0 line because a new customer role reopened our Week 3 login and role gap; at half the budget, the same reasoning applies to this screen. We drop the customer view, keep staff tracking and the Ready for Pickup notice, and ask the owner to confirm. |

**Tested but not reversed.**

**Week 2, rentability derived from rules.** We chose to compute rentable-now from several facts rather than one stored status (Week 2 Decision Record, Alternative B). This is the core of D1 accuracy, and the change does not touch it.

**Week 3, Conflict 1 (waitlist and free upgrade).** The owner approved it on November 13 (A21, A24), and W6-C03 and W6-C04 made it testable. We keep it as approved.

**Week 4, release line for workshop booking.** The change tests this decision hardest. Peter's "hold back" position, that workshop booking sits outside D1, is stronger at half the budget. We keep staff booking, the held-back share and broken-slot handling (S-11, S-13, S-14) because the owner's reason for launching earlier, catching the season, is the same reason he wanted March bookable in January (A23). Cutting staff booking would cut the part of the release that serves his stated goal. None of the Week 4 revisit triggers is a budget change.

**Week 5, Q01 and T03.** Checking consistency only at booking commit (Option A) would cost less. We keep the resolution because Q01 is what makes the next staff search accurate, and its revisit trigger, load results showing both commitments cannot be met, has not occurred.

**Week 6, Q02 zero double-bookings (W6-C02).** An in-season launch makes this more important, not less: the owner's double-booked bays were in April and May (A16).

**Earlier deferral, not a reversal.** FR-20 (idle-bike report, S-10) was already below the v2.0 line in Week 4, and its threshold N is still open (W6-P05). The change reaffirms that deferral.

**FR-15.** Not reversed, but its weight changes. With the customer view dropped, the Ready for Pickup notice is the primary automated way customers learn their bike is ready, so we recommend against simplifying it (Section 8, W7-04).

# 5. What Reversing Them Costs

| **Work thrown away** | **Finished work discarded (FR-08):** the customer-view half of the Week 5 §3 rewrite and of the Week 6 FR-08 test, the repair-view-specific authorization cases under NFR-04 (W6-M05), and the customer-view rows in the Week 6 trace. Retain cross-account protection for any remaining customer operations.<br>**Planned work discarded (FR-08):** building and running those customer-view and cross-account tests. The Week 6 tests were drafted, and marked, not executed (Week 6 Records)<br>**FR-19:** the overdue and bikes-out lists and their planned tests remain in scope.<br>**Rework, not loss:** the Week 4 §4 story map is re-sliced so the FR-08 customer-facing repair-status capability sits below the v2.0 line, citing the Week 7 message.<br>**Not touched:** the Week 2 rentability rules, UC-03, Conflict 1 (W6-C03, W6-C04), the Week 4 workshop stories and their Week 6 rewrites (W6-C05, W6-C07, W6-P06), the Week 5 Q01/T03 resolution, Q02 (W6-C02) and the architecture (T01–T03). |
| --- | --- |
| **Knock-on changes** | **FR-08 → design → test:** dropping the customer view removes its read path in the BFF (T02) and the customer half of the FR-08 test. The staff job record, the mechanic status commits and their tests stay, because FR-16 blocker reasons and the Q05 release gates depend on them.<br>**FR-08 → NFR-04/FR-12 → test:** remove only the repair-view operation from the role-operation matrix (W6-C06, W6-M05), retaining the customer role and cross-account denial tests for remaining customer operations, including inherited FR-05. Team Undefined flagged the matrix's approval process in Week 6, and W6-M05 makes matrix approval a prerequisite, so the edit goes through that approval.<br>**FR-08 → FR-15 → test:** the Ready for Pickup notice becomes the customer's only status channel, so its test (one notice on the chosen channel per commit, none on rollback) moves up in priority.<br>**FR-19 → view → test:** retain the two staff lists, UC-03 lateness and FR-03 due-back projections, along with the planned boundary and cross-store return tests in Section 3. |
| **What gets worse** | **Customers:** no self-service repair status at launch. They wait for the Ready for Pickup notice or call the store.<br>**Staff:** more status calls at the counter in peak season, when the earlier launch puts the most bikes through the workshop. The retained FR-19 lists continue to support overdue-rental follow-up (A12).<br>**Owner:** a weaker customer experience in the first season, and idle-fleet decisions still made without a report. In return, he keeps the accuracy, safety, workshop booking and payment protections the release exists for. |

# 6. The Decision You Would Hold

We would hold FR-13 and the essential tests for its booking integration. This continues MSSE601 Week 8 Part 5 decision D5 (external gateway, rather than leaving payment scope undefined), integrated-plan Part 2 row 4, §§1.3/2.1/5.2, and our December 3 Week 7 position. It preserves an existing dependency; it is not a newly quantified cost saving. Carolann’s December 6 reply to Team Undefined explains the same dependency in W6-C04 (NCM Week 7 discussion, thread 2377516).

| **Decision** | **The argument for holding it** |
| --- | --- |
| FR-13 external payment provider | Keep deposits, final charges and refunds through the external provider; store only reference, type and amount (FR-13). W6-C04 rechecks eligibility, takes the deposit, commits the booking and only then confirms; a failed commit after payment requires a refund and no confirmation. Deferring FR-13 alone breaks that flow. Reusing the gateway avoids adding in-house card processing and limits sensitive data handled, while provider fees, outages and integration maintenance remain. We will ask whether the owner’s existing payment process can support launch, as Carolann committed in the Week 7 reply. If confirmed, assess and approve a coordinated FR-04/FR-13/FR-15 change before deferring integration; no safe substitute or effort saving is established yet. |
| Essential payment tests | Keep the Week 6 FR-13 sandbox deposit/charge/refund scenario and stored-data inspection, plus W6-C04 success, decline and paid-but-failed-commit cases. Add retries/duplicate-charge prevention and verify booking/payment records agree; use G-07’s notification checks to prevent confirmation of rolled-back bookings. Week 6 §4 links FR-13 to MSSE601 §§3.1 J2/J3, 4.3 Rental, 5.2 Payment and 5.5, but has no dedicated baseline gateway test. These are required verification tasks, not passed tests. Outsourcing processing does not verify our booking/refund behavior; the sandbox scenario alone also does not establish the total testing cost. |

# 7. Your Reply to the Owner

Dear Golden Bike Shop Owner,

We understand the importance of launching version 2.0 earlier to take advantage of the upcoming season while operating within your revised budget. We recommend a more focused initial release that prioritizes the functionality your staff and customers need most.

You will still receive an improved staff inventory system that allows employees to search for bicycles, filter results, verify availability and locate bicycles across all four stores. We recommend retaining protections against conflicting reservations, ensuring bicycles are properly inspected before rental, and keeping unsafe or unavailable bicycles from being released.

We also recommend retaining essential staff-managed workshop booking, including adjustable capacity and scheduling protections. These features support your seasonal booking needs and help prevent the problems previously discussed.

To accommodate the reduced budget and earlier launch, we propose postponing dedicated idle-bicycle reporting and removing the customer-facing repair-status screen from the initial release. Staff will retain internal repair information, but customers may need to contact the store for certain updates. Your staff will retain overdue-rental and bikes-out lists, and customers will still receive the Ready for Pickup notice. Online tune-up booking remains outside the initial release.

One decision we strongly recommend retaining is the external payment provider. Developing our own payment-processing solution would introduce additional complexity, expense and risk. Essential payment tests must also remain to ensure successful, declined or repeated payment attempts are handled correctly.

Our approach is to reduce the number of features delivered rather than reduce system reliability. Before confirming the revised release date, we will validate the remaining work against the available budget and schedule and present outstanding scope decisions for your approval.

Sincerely,\
NCM Innovators\
Golden Bike Shop Project Team

# 8. Changes to the Package

## Change log entries this week

The entries record the v1.6 recommendations against the inherited baseline and later revisions. They do not represent owner approval.

| **Change** | **Version** | **Req IDs** | **What changed** | **Why (source)** | **Owner** |
| --- | --- | --- | --- | --- | --- |
| W7-01 | v1.6 | FR-08 | Propose dropping customer screen; retain internal tracking and release gates. | Owner Week 7 message | Minnette |
| W7-02 | v1.6 | FR-20 | Reaffirm existing reporting deferral (not a new cut). | Owner Week 7 message; W4 §4 | Minnette |
| W7-03 | v1.6 | FR-11 / FR-12 / NFR-04 | Propose removing only the own-repair read operation; retain FR-05 and remaining customer access controls and tests. | FR-08 impact trace; owner approval pending | Minnette |
| W7-04 | v1.6 | FR-15 | Retain Ready for Pickup notice and other confirmations; no reduction without approval. | Owner Week 7 message | Carolann |
| W7-05 | v1.6 | FR-19 | Confirm retention of due-back, overdue and bikes-out lists; exact lateness boundary remains open. | A12; W6-P04 | Peter |

## Requirements most likely to change again

SWEBOK chapter 1 §7.4 advises identifying the requirements most likely to change, so that design and tests can absorb the change. We used three signals: the owner has said the value may change; the requirement still waits on an owner questioning the Week 6 change log left open; or the earlier launch moves the timing it depends on. Most items share one cause, values the owner has not yet confirmed, which our Week 5 and 6 reviews and Team Undefined's Week 6 inspection all flagged.

| **Req ID** | **Why it is likely to change before launch** |
| --- | --- |
| FR-22 / Q06 | The owner set the share at about a quarter and said he would change it if that proves wrong (A18, November 13). Each store's daily bay hours are unconfirmed; the 8 hours in our test is an assumption (W6-P06), and the adjustment range is open (W6-M04, Q28). Test the calculation, not the figure. |
| FR-18 / FR-12 | Who may sign the return check is still the owner's decision, so the matrix denies it until he answers (W6-C06, W6-M03). The checklist items are not yet defined (W6-P03; Team Undefined, Week 6). |
| FR-16 / FR-17 | Whether On Van bikes appear in search (W6-P01), the arrival tolerance (W6-P02) and the unreceived-van policy (audit A-04, moved to Week 7) all wait on the owner. |
| FR-06 / Q03 | Any narrower list of blocking faults needs an owner-approved classification (W6-C01, W6-M01).* * |
| Q04 | The 12-session load is provisional and awaits the owner's answer to Q26 (W6-M02). A wrong figure costs more in a peak-season launch. |
| Q02 | Its pre-launch meter is timed to March bookings opening in January (A23) and its in-service meter to April and May (A16) (W6-C02). An earlier launch moves both windows. |
| FR-19 | Keep in full, but the owner must still confirm that “after one hour” means more than 60 minutes (W6-P04) |
| FR-08/FR-15 | The customer-view drop is our recommendation, not yet the owner's decision. The five-minute notice limit is a team assumption (Week 6 Records; Team Undefined), and the notice becomes the primary automated repair-ready communication. |
| FR-13 | In our Week 7 challenge response we told Team Undefined we would ask the owner whether his current payment process could support launch. A yes would make FR-13’s scope a change request to re-trace; until then deposit, charge and refund stay together, because the refund on a failed commit needs the same integration that took the deposit (W6-C04) |
| FR-21 (S-12) | Week 4 named online demand outgrowing counter and phone booking as a reason to revisit. Q02 and Q06 already cover online bookings (W6-C02, W6-M04, A22), so online booking could be reconsidered, subject to impact and effort assessment. |

## Week 7 audit findings

The Week 1 §6 revision proposal is reconciled below with Week 5 §8 and Week 6 §7/Records. None of A-01–A-04 has the design, owner-decision and verification evidence needed for closure in this analysis. Move their remaining work to Week 8, preserve the finding IDs, and require evidence before closure; the narrower release does not waive safety, consistency or usability obligations.

| **Finding** | **Status** | **How it was dealt with, or why it moved** |
| --- | --- | --- |
| A-01 | Partly addressed; remaining work → Week 8 | Week 6 §7: FR-07’s In Service and FR-03/16’s workshop hold still lack a verified mapping. Align UC-01–UC-04 and FR-18/Q05 release gates; extend GB-INT-06 for booking/release races and missing/failed checks (G-01/G-03). No executed regression evidence supports closure. |
| A-02 | Partly addressed; remaining work → Week 8 | Week 6 §7 leaves owner acceptance of UC-03 extension 1b (lost/stolen bikes) unrecorded. Confirm Missing handling, map FR-16/18/19 and availability dependencies, and test exclusion/recovery. Preserve approved waitlist/upgrade and fail-safe rules (W6-C03/C04, M01/C01/M03); telemetry location alone does not close the exception policy. |
| A-03 | Open; remaining work → Week 8 | Week 5 §8/Week 6 §7: narrow-screen/WCAG requirements and device tests remain missing. MSSE601 §3.4 provides guidance, not completed verification. Define the requirement ID/criteria, confirm staff devices, and extend GB-USA-05 to D1 lookup/booking/returns, keyboard/focus, contrast, errors and narrow layouts. No closure evidence. |
| A-04 | Open; remaining work → Week 8 | FR-16/17, Q01; Week 6 G-02, W6-P01/P02, §7: transit workflow/test still missing. Confirm On Van visibility, arrival tolerance and unreceived-transfer handling. Design dispatch/receipt with destination/ETA; extend GB-INT-01 to both stores’ counts and next searches after commits, excluding transit stock and applying receipt blockers. Verification absent. |
**Repository:** [Week 7 revised package](https://github.com/minnettejohnson-dot/msse-portfolio/blob/main/msse610/week-07/change-impact-analysis.md). [Commit containing the revised package](https://github.com/minnettejohnson-dot/msse-portfolio/commit/1c7e94f773c76191abe197187ab4054e02f589af).

# References

NCM Innovators. (2026a). Golden Bike Shop integrated design package (Version 1.0) [Unpublished course document]. Regis University.

NCM Innovators. (2026b). Week 1: Audit, baseline and revision proposal [Unpublished course document]. Regis University.

NCM Innovators. (2026c). Week 2: Elicitation plan and findings [Unpublished course document]. Regis University.

NCM Innovators. (2026d). Week 3: Use-case model and conflicts [Unpublished course document]. Regis University.

NCM Innovators. (2026e). Week 4: Stories, comparison and process choice (Version 1.3) [Unpublished course document]. Regis University.

NCM Innovators. (2026f). Week 5: Revised specification (Version 1.4) [Unpublished course document]. Regis University.

NCM Innovators. (2026g). Week 6: Inspection and trace [Unpublished course document]. Regis University. (v1.5 working trace; final team baseline not independently verified).

Olayiwola, P. (2026, December 3). NCM Innovators — D1: Extend an existing feature [Discussion post]. Regis University. https://worldclass.regis.edu/d2l/le/391702/discussions/threads/2377404/View

Washizaki, H. (Ed.). (2024). Guide to the software engineering body of knowledge (SWEBOK Guide) (Version 4.0, ch. 1, §§6.1–6.3, 7.3–7.4). IEEE Computer Society.

Worrell, M. (2026, October 28–November 13). [Owner replies A1–A24]. MSSE 610 course discussion forum. Regis University.

Worrell, M. (2026). [Week 7 owner change request]. MSSE 610 Software Requirements and Processes. Regis University.



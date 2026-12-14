# 116918-AC1 — Verify: the process bar lists the agreed stage order

Test Case ID: TC-116918-001
User Story: 116918

## Description
User Story: 116918 — Opportunities follow one global sales-stage process. | Test Case ID: TC-116918-001 | Requirement: AC1 | Priority: High | Overall Expected Result: The agreed global stages appear in the correct order. | Execution Status: Not Executed | Comments: The story names Identify and Qualify as lead-level stages, then Develop, Propose, Decision, Commit, Negotiate & Close. The Sales Hub tour on 2026-11-19 showed Project Service - Opportunity Sales Process stages Develop, Propose, Order Promised, Order Booked, and Sales Recognized. Learn names Qualify, Develop, Propose, and Close. The expected result uses the story.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists.
2) Test Data: Topic = HS-OPP-116918 (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for stage order.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for stage order.
3. At the top of the Opportunity form, read the process bar.
   Expected: The process bar should display Identify and Qualify as lead-level stages, then Develop, Propose, Decision, Commit, and Negotiate & Close, in that order for stage order.

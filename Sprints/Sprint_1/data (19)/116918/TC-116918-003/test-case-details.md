# 116918-AC3 — Verify: a stage move keeps a date stamp

Test Case ID: TC-116918-003
User Story: 116918

## Description
User Story: 116918 — Opportunities follow one global sales-stage process. | Test Case ID: TC-116918-003 | Requirement: AC3 | Priority: High | Overall Expected Result: Every stage change is date-stamped. | Execution Status: Not Executed | Comments: The story says every stage change is date-stamped. It does not name the field that shows the date. Q-116918-02.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists on a stage that can move forward.
2) Test Data: Topic = HS-OPP-STAGE (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for stage date.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for stage date.
3. In the process bar at the top of the Opportunity form, select Next Stage.
   Expected: The stage change should be date-stamped for stage date.

# 116937-AC1 — Verify: timeline activities are listed in time order

Test Case ID: TC-116937-001
User Story: 116937

## Description
User Story: 116937 — Opportunity communication is visible in timeline. | Test Case ID: TC-116937-001 | Requirement: AC1 | Priority: High | Overall Expected Result: Relevant activities appear chronologically on the opportunity. | Execution Status: Not Executed | Comments: The story says relevant activities appear chronologically. It does not define which activities are relevant beyond the activities named in the next criterion.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists with more than one timeline activity.
2) Test Data: Topic = HS-OPP-116937 (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for timeline order.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for timeline order.
3. Scroll to the Timeline section on the opportunity form.
   Expected: The Timeline section should be displayed with its activity list for timeline order.
4. Locate the Create a timeline record icon at the top of the Timeline.
   Expected: The icon should be visible beside the other Timeline icons for timeline order.
5. Read the activities listed on the Timeline.
   Expected: Relevant activities should appear in chronological order for timeline order.

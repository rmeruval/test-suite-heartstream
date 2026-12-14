# 116937-AC4 — Verify: the opportunity summary can be opened

Test Case ID: TC-116937-008
User Story: 116937

## Description
User Story: 116937 — Opportunity communication is visible in timeline. | Test Case ID: TC-116937-008 | Requirement: AC4 | Priority: High | Overall Expected Result: Users can view the standard Copilot-generated Opportunity summary. | Execution Status: Not Executed | Comments: The story says the standard Copilot-generated Opportunity summary. Learn calls the control the summary insight banner. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists.
2) Test Data: Topic = HS-OPP-116937 (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for copilot summary.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for copilot summary.
3. Read the summary insight banner at the top of the opportunity record.
   Expected: A high-level overview of the opportunity should be displayed for copilot summary.
4. Expand the summary insight banner.
   Expected: The insights for the opportunity should be displayed for copilot summary.
5. Select See full summary.
   Expected: The complete opportunity summary should open in a pop-up window for copilot summary.
6. Read the sections in the summary pop-up window.
   Expected: The summary should show Basic information, Key information, Product insights, Quote insights, and Competitor insights, for the information available on the record for copilot summary.

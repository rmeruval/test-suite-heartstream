# 110466-AC3 — Verify: a district manager qualification links the opportunity and contact

Test Case ID: TC-110466-004
User Story: 110466

## Description
User Story: 110466 — Qualify Leads Using Mandatory Budget, Timeline, Buyer, Quantity, and Purchase-Intent Criteria | Test Case ID: TC-110466-004 | Requirement: AC3 | Priority: High | Overall Expected Result: A district manager qualifies a lead and the qualification creates or links the opportunity and the contact. | Execution Status: Not Executed | Comments: Q-110466-04. The want sentence names Inside Sales or a district manager. This case is the district manager. Learn places Qualify on the command bar. The 2026-11-17 capture shows Qualify under Process. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a district manager. A lead exists that is ready to qualify.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for district-manager qualification.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for district-manager qualification.
3. Select More commands for Lead.
   Expected: The lead commands should be displayed for district-manager qualification.
4. Select Process.
   Expected: Qualify should be displayed for district-manager qualification.
5. Select Qualify.
   Expected: The Qualify lead dialog should be displayed for district-manager qualification.
6. Select Qualify in the Qualify lead dialog.
   Expected: The lead should be qualified and the opportunity and contact should be created or linked for district-manager qualification.
7. Select Finish.
   Expected: The linked contact and opportunity should be displayed for district-manager qualification.

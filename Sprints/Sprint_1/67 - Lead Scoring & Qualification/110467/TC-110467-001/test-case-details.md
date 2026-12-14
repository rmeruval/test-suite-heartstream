# 110467-AC1 — Verify: a lead is assigned to a district manager

Test Case ID: TC-110467-001
User Story: 110467

## Description
User Story: 110467 — Assign Leads to the Correct District Manager by Geography and Coverage | Test Case ID: TC-110467-001 | Requirement: AC1 | Priority: High | Overall Expected Result: Inside sales assigns a lead manually to a district manager. | Execution Status: Not Executed | Comments: Q-110467-01. Assignment is manual. The acceptance criteria do not state a system rule that chooses the district manager from geography and coverage. Learn places Assign on the command bar. The 2026-11-17 capture shows Assign under More commands for Lead, with Assign to Me and User or team. The case follows the capture.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as an Inside Sales user. A lead exists. A district manager user exists.
2) Test Data: Lead
District manager
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for district-manager assignment.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for district-manager assignment.
3. Select More commands for Lead.
   Expected: The lead commands should be displayed for district-manager assignment.
4. Select Assign.
   Expected: The Assign Lead dialog should be displayed for district-manager assignment.
5. Select User or team.
   Expected: A box for the user or team should be displayed for district-manager assignment.
6. Enter District manager using Test Data.
   Expected: The name should be accepted for district-manager assignment.
7. Select Assign in the Assign Lead dialog.
   Expected: The dialog should close and the lead should be assigned for district-manager assignment.

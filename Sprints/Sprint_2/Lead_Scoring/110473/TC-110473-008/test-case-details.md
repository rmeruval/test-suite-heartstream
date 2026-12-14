# 110473-AC2 — Verify: a district manager assigns an owned lead

Test Case ID: TC-110473-008
User Story: 110473

## Description
User Story: 110473 — Restrict Lead Access and Editing by Region, Role, and Authorization | Test Case ID: TC-110473-008 | Requirement: AC2 | Priority: High | Overall Expected Result: A district manager can assign a lead they own. | Execution Status: Not Executed | Comments: Q-110473-08. District managers can reassign and share leads they own. This case is the assignment. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a district manager. A lead exists. Another user exists.
2) Test Data: Lead
Assignee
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
6. Enter Assignee using Test Data.
   Expected: The name should be accepted for district-manager assignment.
7. Select Assign in the Assign Lead dialog.
   Expected: The dialog should close and the lead should be assigned for district-manager assignment.

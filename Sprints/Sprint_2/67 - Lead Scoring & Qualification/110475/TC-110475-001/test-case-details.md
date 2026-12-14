# 110475-AC1/AC2 — Verify: inside sales assigns a lead to a strategic account manager

Test Case ID: TC-110475-001
User Story: 110475

## Description
User Story: 110475 — Manage, Assign, and Collaborate on Enterprise Leads | Test Case ID: TC-110475-001 | Requirement: AC1, AC2 | Priority: High | Overall Expected Result: Inside sales assigns a lead manually to a strategic account manager, and that manager can own the lead. | Execution Status: Not Executed | Comments: Q-110475-01. Assignment is manual and is based on deal size. The deal-size threshold is not stated. After assignment the strategic account manager can own the lead.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as an inside sales user. A lead exists. A strategic account manager user exists.
2) Test Data: Lead
Strategic Account Manager
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for enterprise assignment to a strategic account manager.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for enterprise assignment to a strategic account manager.
3. Select More commands for Lead.
   Expected: The lead commands should be displayed for enterprise assignment to a strategic account manager.
4. Select Assign.
   Expected: The Assign Lead dialog should be displayed for enterprise assignment to a strategic account manager.
5. Select User or team.
   Expected: A box for the user or team should be displayed for enterprise assignment to a strategic account manager.
6. Enter Strategic Account Manager using Test Data.
   Expected: The name should be accepted for enterprise assignment to a strategic account manager.
7. Select Assign in the Assign Lead dialog.
   Expected: The dialog should close and the lead should be assigned for enterprise assignment to a strategic account manager.

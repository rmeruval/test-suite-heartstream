# 110467-AC1 — Verify: a lead is assigned to a strategic account manager

Test Case ID: TC-110467-002
User Story: 110467

## Description
User Story: 110467 — Assign Leads to the Correct District Manager by Geography and Coverage | Test Case ID: TC-110467-002 | Requirement: AC1 | Priority: High | Overall Expected Result: Inside sales assigns a lead manually to a strategic account manager. | Execution Status: Not Executed | Comments: Q-110467-01. The acceptance criteria name District manager (DM) or Strategic Account Manager (SAM). This case is the SAM assignment. The geography and coverage choice is not stated as a system rule. The case follows the 2026-11-17 Assign Lead dialog.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as an Inside Sales user. A lead exists. A strategic account manager user exists.
2) Test Data: Lead
Strategic Account Manager
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for strategic-account-manager assignment.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for strategic-account-manager assignment.
3. Select More commands for Lead.
   Expected: The lead commands should be displayed for strategic-account-manager assignment.
4. Select Assign.
   Expected: The Assign Lead dialog should be displayed for strategic-account-manager assignment.
5. Select User or team.
   Expected: A box for the user or team should be displayed for strategic-account-manager assignment.
6. Enter Strategic Account Manager using Test Data.
   Expected: The name should be accepted for strategic-account-manager assignment.
7. Select Assign in the Assign Lead dialog.
   Expected: The dialog should close and the lead should be assigned for strategic-account-manager assignment.

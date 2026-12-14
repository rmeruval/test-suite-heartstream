# 110466-AC2 — Verify: qualification stops when a required field is empty

Test Case ID: TC-110466-002
User Story: 110466

## Description
User Story: 110466 — Qualify Leads Using Mandatory Budget, Timeline, Buyer, Quantity, and Purchase-Intent Criteria | Test Case ID: TC-110466-002 | Requirement: AC2 | Priority: Medium | Overall Expected Result: Qualification is blocked when required fields are missing, and the message the tester sees is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110466-02. Qualification is blocked when required fields are missing. The acceptance criteria do not say what the tester sees.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead exists with a required qualification field empty.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed when a required qualification field is empty.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for the blocked qualification.

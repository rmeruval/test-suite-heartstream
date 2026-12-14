# 110477-AC1 — Verify: unauthorized reactivation stays unstated

Test Case ID: TC-110477-002
User Story: 110477

## Description
User Story: 110477 — Reactivate Disqualified Leads and Return Them to Nurture | Test Case ID: TC-110477-002 | Requirement: AC1 | Priority: Medium | Overall Expected Result: What an unauthorized user sees when trying to reactivate a disqualified lead is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110477-02. The acceptance criteria say an authorized user can reactivate a disqualified lead. They do not say what an unauthorized user sees, and they do not name a Dynamics 365 security role.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A disqualified lead exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for an unauthorized reactivation attempt.

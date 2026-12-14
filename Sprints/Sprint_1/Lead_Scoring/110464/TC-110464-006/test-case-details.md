# 110464-AC3 — Verify: unauthorized inquiry access stays unstated

Test Case ID: TC-110464-006
User Story: 110464

## Description
User Story: 110464 — Capture Complete Lead Inquiry Details for Consistent Qualification | Test Case ID: TC-110464-006 | Requirement: AC3 | Priority: Medium | Overall Expected Result: What an unauthorized user sees on a saved lead is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110464-06. The acceptance criteria say an authorized user can view the saved information. They do not say what an unauthorized user sees, and they do not name a Dynamics 365 security role.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A saved lead exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for an unauthorized user opening a saved inquiry.

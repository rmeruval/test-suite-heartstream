# 110464-AC2 — Verify: qualification waits on the mandatory inquiry check

Test Case ID: TC-110464-002
User Story: 110464

## Description
User Story: 110464 — Capture Complete Lead Inquiry Details for Consistent Qualification | Test Case ID: TC-110464-002 | Requirement: AC2 | Priority: Medium | Overall Expected Result: Mandatory fields are checked before qualification, and the message the tester sees is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110464-02. Mandatory fields are checked before qualification. The acceptance criteria do not say what the tester sees when a field is empty.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead exists with one inquiry field left empty.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the mandatory inquiry check.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for the empty-field qualification check.

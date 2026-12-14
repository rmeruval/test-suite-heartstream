# 110476-AC2 — Verify: disqualification requires a reason

Test Case ID: TC-110476-002
User Story: 110476

## Description
User Story: 110476 — Configure Standardized Lead Disqualification Reasons for Consistent Reporting | Test Case ID: TC-110476-002 | Requirement: AC2 | Priority: Medium | Overall Expected Result: A reason is required when a lead is disqualified, and the message the tester sees is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110476-01. A reason is required when a lead is disqualified. The acceptance criteria do not say what the tester sees when no reason is selected.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead exists and no opportunity is associated with it.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed when disqualification has no reason.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for a disqualification without a reason.

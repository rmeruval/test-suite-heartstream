# 110469-AC1 — Verify: only an approved partner assignment is sent to ZINFI

Test Case ID: TC-110469-001
User Story: 110469

## Description
User Story: 110469 — [Zinfi] - Send Assigned Partner Leads and Handoff Details from Dynamics 365 to ZINFI | Test Case ID: TC-110469-001 | Requirement: AC1 | Priority: Medium | Overall Expected Result: Only approved partner assignments are sent from Dynamics 365 to ZINFI. What makes an assignment approved is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110469-01. Only approved partner assignments are sent to ZINFI. The story does not state the approval mark, the trigger, or the payload.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Dynamics 365. ZINFI is the integration named on the story. A lead with a partner assignment exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for an approved partner assignment sent to ZINFI.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for which assignment ZINFI receives.

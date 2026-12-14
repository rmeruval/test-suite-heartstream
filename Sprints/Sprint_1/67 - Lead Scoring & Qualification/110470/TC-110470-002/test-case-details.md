# 110470-AC2 — Verify: a ZINFI update shows source and last-sync time

Test Case ID: TC-110470-002
User Story: 110470

## Description
User Story: 110470 — [Zinfi] - Sync Partner Lead Status, Conversion, Loss, and Win/Loss Updates from ZINFI to Dynamics 365 | Test Case ID: TC-110470-002 | Requirement: AC2 | Priority: Medium | Overall Expected Result: Updates from ZINFI show the source and the last-sync time. Those fields were not on the captured lead form. | Execution Status: Blocked - Pending Clarification | Comments: Q-110470-02. Updates show the source and last-sync time. The 2026-11-17 lead form capture does not show those fields.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Dynamics 365. ZINFI is the integration named on the story. A lead that received a ZINFI update exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the ZINFI source and last-sync time.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for where source and last-sync time are shown.

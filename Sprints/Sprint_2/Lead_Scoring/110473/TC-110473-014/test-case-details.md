# 110473-AC3 — Verify: a sales user cannot delete a lead

Test Case ID: TC-110473-014
User Story: 110473

## Description
User Story: 110473 — Restrict Lead Access and Editing by Region, Role, and Authorization | Test Case ID: TC-110473-014 | Requirement: AC3 | Priority: Medium | Overall Expected Result: Sales users cannot delete lead records. The message the tester sees is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110473-14. Sales users cannot delete lead records. The acceptance criteria do not say what the tester sees. The 2026-11-17 overflow includes Delete. The case does not decide whether that command is hidden.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a sales user. A lead exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the delete restriction.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed when a sales user tries to delete the lead.

# 83027-DD — Verify: Owner assignment behaviour when a Contact is created (Clarification Required)

Test Case ID: TC-83027-021
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-021 | Requirement: HS D365CE Business Data Dictionary (Owner) — not addressed in User Story 83027's acceptance criteria | Priority: Low | Overall Expected Result: Clarification Required. The user story does not state the expected Owner-assignment rule for newly created Contacts. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-11.

## PreTest Setup
1) Pretest Setup: Confirm with the business/SME whether Owner should default to the creating user, default to a queue/team, or require manual selection (Q-83027-11).
2) Test Data: Owner is shown as Mandatory = Yes, targeting systemuser or team, in the supplied Data Dictionary excerpt.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Create a new Contact as any authorised test user (per TC-83027-001).
   Expected: The Contact should be created.
2. Check the Owner field on the saved record.
   Expected: To be confirmed: the actual default (creating user / queue / blank requiring manual entry) should be recorded and compared once the expected rule is confirmed.

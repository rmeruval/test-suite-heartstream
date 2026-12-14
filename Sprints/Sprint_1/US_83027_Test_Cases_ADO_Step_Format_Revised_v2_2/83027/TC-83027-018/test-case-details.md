# 83027-AC2 — Verify: Expected behaviour when linking a Contact to an Inactive Account (Clarification Required)

Test Case ID: TC-83027-018
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-018 | Requirement: AC2 | Priority: Medium | Overall Expected Result: Clarification Required. AC2 refers only to an "active account"; whether the system should block, warn, or silently allow linking to an Inactive Account is not stated. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-08.

## PreTest Setup
1) Pretest Setup: A test Account in Inactive status must be available; confirm with the business/SME whether inactive Accounts should even appear in the lookup (Q-83027-08).
2) Test Data: A test Account with Status = Inactive.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form and click the Account lookup.
   Expected: The lookup should open.
2. Search for the Inactive test Account.
   Expected: To be confirmed: whether the Inactive Account should appear in the results at all.
3. If it appears, attempt to select it and Save.
   Expected: To be confirmed: the actual behaviour (blocked / warning / allowed) should be recorded and compared once the expected behaviour is confirmed.

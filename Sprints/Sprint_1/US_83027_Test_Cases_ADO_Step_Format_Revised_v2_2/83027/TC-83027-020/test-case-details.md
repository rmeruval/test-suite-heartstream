# 83027-DD — Verify: Contact Type choice values and mandatory enforcement (Clarification Required)

Test Case ID: TC-83027-020
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-020 | Requirement: HS D365CE Business Data Dictionary (Contact Type) — not referenced in any of User Story 83027's five acceptance criteria | Priority: Medium | Overall Expected Result: Clarification Required. If Contact Type is genuinely mandatory, every Contact created under AC1's scenarios should need a value, but AC1's minimum-details list does not mention Contact Type — this gap should be confirmed with the business/SME. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-10.

## PreTest Setup
1) Pretest Setup: Obtain the complete, confirmed Contact Type choice list from the full Business Data Dictionary (not fully supplied in this session) before writing detailed positive/negative assertions (Q-83027-10).
2) Test Data: Contact Type is shown as Mandatory = Yes, Data Type = Choice in the supplied Data Dictionary excerpt, but the permitted choice values are cut off in the supplied image and are Not Confirmed.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form and locate Contact Type.
   Expected: The field should be present.
2. Open the choice list.
   Expected: To be confirmed: the full list of values once the dictionary is supplied in full.
3. Attempt to Save a new Contact without selecting Contact Type.
   Expected: To be confirmed: whether Save should be blocked (consistent with Mandatory = Yes) or allowed.

# 83027-AC4 — Verify: "Functional Role" field can be maintained on an existing Contact (Clarification / Field Not Yet Confirmed in Dataverse)

Test Case ID: TC-83027-013
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-013 | Requirement: AC4; HS D365CE Business Data Dictionary (Functional Role) | Priority: Medium | Overall Expected Result: Clarification Required. It cannot be confirmed that this is a distinct, built field, or that AC4's "business roles" wording should refer to it rather than (or in addition to) the existing Role field. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-06.

## PreTest Setup
1) Pretest Setup: Confirm the field has been created in the target environment (Logical Name assigned) before scheduling this test; also confirm whether "Functional Role" is a separate field from the existing "Role" field (TC-83027-012), since AC4 only says "business roles" without naming either field specifically (Q-83027-06).
2) Test Data: Functional Role choice values per the supplied Data Dictionary excerpt: Decision Maker, Technical Contact, Sponsor. The excerpt shows no Logical Name for this field, indicating it is Not Confirmed as built in Dataverse.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open an existing Contact record.
   Expected: The Contact should open.
2. Locate a Functional Role field, if present in the environment.
   Expected: To be confirmed: the field may not yet exist (no Logical Name in the supplied dictionary excerpt).
3. If present, select Technical Contact and Save.
   Expected: To be confirmed once field existence and ownership (vs. the existing Role field) are clarified.

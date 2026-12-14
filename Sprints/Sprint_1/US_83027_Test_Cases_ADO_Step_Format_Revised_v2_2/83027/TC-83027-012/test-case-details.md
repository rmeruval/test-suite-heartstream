# 83027-AC4 — Verify: "Role" field can be maintained on an existing Contact

Test Case ID: TC-83027-012
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-012 | Requirement: AC4; HS D365CE Business Data Dictionary (accountrolecode / Role) | Priority: High | Overall Expected Result: The Role value should be changeable and the new value should persist after Save. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: An existing, editable Contact record is available.
2) Test Data: Role choice values confirmed in the supplied Data Dictionary excerpt: Decision Maker, Employee, Influencer (the excerpt image was truncated, so the full choice list beyond these three values is Not Confirmed — Q-83027-05).
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open an existing Contact record.
   Expected: The Contact should open.
2. Locate the Role field and open its choices.
   Expected: The choice list should open, showing at minimum Decision Maker, Employee and Influencer.
3. Select Decision Maker and click Save.
   Expected: The value should save.
4. Reopen the Contact, change Role to Employee, and Save again.
   Expected: The updated value should persist after reopening.

# 83027-AC4 — Verify: Communication Preferences can be maintained on an existing Contact

Test Case ID: TC-83027-015
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-015 | Requirement: AC4 | Priority: High | Overall Expected Result: A changed Communication Preference value should be saved and should persist after refresh. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: An existing, editable Contact record is available with Communication Preference fields visible on the form.
2) Test Data: An existing, editable Contact.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open an existing Contact record.
   Expected: The Contact should open.
2. Locate the Communication Preferences section (e.g., preferred method of contact, Do Not Email / Do Not Phone, or equivalent fields configured in the environment).
   Expected: Fields should be visible and editable.
3. Change one preference value.
   Expected: The new value should be selected on the form.
4. Click Save.
   Expected: The record should save without error.
5. Refresh and reopen the Contact.
   Expected: The changed preference value should persist.

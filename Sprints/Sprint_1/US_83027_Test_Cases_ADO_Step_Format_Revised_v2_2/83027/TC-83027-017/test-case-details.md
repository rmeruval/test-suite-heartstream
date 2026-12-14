# 83027-AC2 — Verify: Contact-to-Account association persists after linking via the Account lookup

Test Case ID: TC-83027-017
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-017 | Requirement: AC2 | Priority: Medium | Overall Expected Result: The selected Account should remain linked to the Contact after save and after reopening the record. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Active test Account is available.
2) Test Data: Active test Account.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form.
   Expected: The form should open.
2. Click the Account lookup field and search for the Active test Account.
   Expected: The Account should be returned in the search results.
3. Select the Account.
   Expected: The Account field should populate.
4. Complete the remaining required details and click Save.
   Expected: The Contact should save.
5. Reopen the Contact.
   Expected: The Account association should persist.

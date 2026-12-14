# 83027-AC3 — Verify: Contact can be created using Quick Create from an Account record

Test Case ID: TC-83027-007
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-007 | Requirement: AC3 | Priority: High | Overall Expected Result: The Contact should be created via the Account's Quick Create action and should be automatically linked to the originating Account. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Active test Account is available; Quick Create for Contact is enabled from the Account form (environment configuration).
2) Test Data: Active test Account.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open Sales > Accounts and open the Active test Account.
   Expected: The correct Account record should open.
2. From the related Contacts grid (or command bar), select + New Contact / Quick Create Contact.
   Expected: The Quick Create Contact panel should open.
3. Enter First Name, Last Name and either Email or Phone.
   Expected: Values should be accepted.
4. Click Save.
   Expected: The Contact should be created.
5. Open the new Contact record.
   Expected: The Account field should show the originating Account, confirming the association should persist.

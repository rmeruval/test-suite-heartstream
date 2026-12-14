# Conditional — Create a contact with Quick Create from the account

Process Case ID: PTC-direct-customer-contacts-005
Feature: Create and Maintain Direct Customer Contacts
Kind: Conditional
Flow: PF-SA-014 artifacts/canonical/process-flows/oob-bpm-5-contact-account-management.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 5_Contact & Account Management.pdf
Combined from: TC-83027-007

## Description
Feature: Create and Maintain Direct Customer Contacts | Process Case ID: PTC-direct-customer-contacts-005 | Kind: Conditional | TC-83027-007 states this create path. The contact is created from the account and the account link persists. | Overall Expected Result: The Contact should be created via the Account's Quick Create action and should be automatically linked to the originating Account. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Active test Account is available; Quick Create for Contact is enabled from the Account form.
2) Test Data: Active test Account.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open Sales, then Accounts, and open the Active test Account.
   Expected: The correct Account record should open.
2. From the related Contacts grid, select + New Contact.
   Expected: The Quick Create Contact panel should open.
3. Enter First Name, Last Name and Email.
   Expected: Values should be accepted.
4. Click Save.
   Expected: The Contact should be created.
5. Open the new Contact record.
   Expected: The Account field should show the originating Account, confirming the association should persist.

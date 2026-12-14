# 83027-AC2 — Verify: Contact can be created without an Account, for a B2C customer

Test Case ID: TC-83027-002
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-002 | Requirement: AC2 | Priority: High | Overall Expected Result: The Contact should be created and saved successfully with the Account field left blank, and no error should be forced for a missing Account. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Sales test user account is available and can sign in.
2) Test Data: Unique B2C contact details (First Name, Last Name, Email or Phone, Country/Region); Account field left blank.
3) Security Role: Sales / Inside Sales (exact role name Not Confirmed — Q-83027-01).

## Steps
1. Log in to Dynamics 365 Sales, open Contacts, and select + New.
   Expected: A blank new Contact form should open.
2. Enter First Name and Last Name.
   Expected: Values should be accepted.
3. Leave the Company Name (Account) field blank.
   Expected: The form should allow the user to continue without an Account.
4. Enter a value in either Email or Business Phone, then select Country/Region.
   Expected: Values should be accepted.
5. Click Save.
   Expected: The Contact should save successfully with no Account linked.
6. Reopen the Contact.
   Expected: The Account field should remain blank; all other entered values should persist.

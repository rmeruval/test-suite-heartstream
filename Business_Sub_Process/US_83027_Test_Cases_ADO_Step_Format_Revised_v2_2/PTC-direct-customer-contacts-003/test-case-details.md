# Conditional — Create a contact with email and leave phone blank

Process Case ID: PTC-direct-customer-contacts-003
Feature: Create and Maintain Direct Customer Contacts
Kind: Conditional
Flow: PF-SA-014 artifacts/canonical/process-flows/oob-bpm-5-contact-account-management.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 5_Contact & Account Management.pdf
Combined from: TC-83027-003

## Description
Feature: Create and Maintain Direct Customer Contacts | Process Case ID: PTC-direct-customer-contacts-003 | Kind: Conditional | Flow activity: Create and Maintain Contacts states name, email or phone. This case is the email branch from TC-83027-003. | Overall Expected Result: The Contact should be created using Email, with the Phone field left blank and no validation error raised. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Active test Account is available in the environment.
2) Test Data: Active test Account; valid unique Email address.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form and enter First Name, Last Name and link the Active test Account.
   Expected: Values should be accepted.
2. Enter a valid Email address and leave Business Phone and Mobile Phone blank.
   Expected: Email should be accepted; no error should appear for the blank phone fields.
3. Select Country/Region and click Save.
   Expected: The Contact should save successfully.
4. Reopen the Contact.
   Expected: Email should persist as entered; Phone fields should remain blank.

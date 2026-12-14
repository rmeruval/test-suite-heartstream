# Edge — Contact field values at the documented maximum length are kept

Process Case ID: PTC-direct-customer-contacts-006
Feature: Create and Maintain Direct Customer Contacts
Kind: Edge
Flow: PF-SA-014 artifacts/canonical/process-flows/oob-bpm-5-contact-account-management.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 5_Contact & Account Management.pdf
Combined from: TC-83027-006

## Description
Feature: Create and Maintain Direct Customer Contacts | Process Case ID: PTC-direct-customer-contacts-006 | Kind: Edge | TC-83027-006 states the documented maximum lengths on the contact create activity. | Overall Expected Result: The documented maximum-length values should be accepted and retained without truncation or error. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Standard access to the Contact form is available.
2) Test Data: First Name and Last Name at 50 characters. Email at 100 characters. Mobile Phone and Business Phone at 50 characters.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form.
   Expected: The form should open.
2. Enter a 50-character value in First Name.
   Expected: The value should be accepted.
3. Enter a 50-character value in Last Name.
   Expected: The value should be accepted.
4. Enter a valid-format Email value of 100 characters.
   Expected: The value should be accepted.
5. Enter Mobile Phone and Business Phone values of 50 characters each.
   Expected: The values should be accepted.
6. Click Save, then reopen the Contact.
   Expected: All boundary values should persist exactly as entered, with no truncation.

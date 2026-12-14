# Core — Create a contact, link it to an active account, then maintain role, communication preference, and active status

Process Case ID: PTC-direct-customer-contacts-001
Feature: Create and Maintain Direct Customer Contacts
Kind: Core
Flow: PF-SA-014 artifacts/canonical/process-flows/oob-bpm-5-contact-account-management.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 5_Contact & Account Management.pdf
Combined from: TC-83027-001, TC-83027-012, TC-83027-015, TC-83027-014

## Description
Feature: Create and Maintain Direct Customer Contacts | Process Case ID: PTC-direct-customer-contacts-001 | Kind: Core | Flow activity: Create and Maintain Contacts; Maintain Functional Roles | Combined from TC-83027-001, TC-83027-012, TC-83027-015, and TC-83027-014 | Overall Expected Result: The contact is created and linked to the active account, then Role, one communication preference, and Active status are changed on that same contact and each change persists. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Sales test user account is available and can sign in to Dynamics 365 Sales. The active test account already exists.
2) Test Data: Test Account: "QA Test Account – Active" (synthetic, Status = Active). Unique First Name and Last Name; Email; Country/Region. Role values used after create: Decision Maker, then Employee. One communication preference is changed after the role is saved.
3) Security Role: Sales (exact Dynamics 365 security role name Not Confirmed — see Query Log Q-83027-01).

## Steps
1. Log in to Dynamics 365 Sales using the Sales test user account.
   Expected: Login should be successful and the Sales app home page should open.
2. In the left-hand site map, select Contacts.
   Expected: The Contacts list view should open.
3. On the command bar, select + New.
   Expected: A blank new Contact form should open.
4. Enter a value in First Name and in Last Name.
   Expected: Both values should be accepted without error.
5. Click in the Company Name (Account) field, type "QA Test Account" and select "QA Test Account – Active" from the results.
   Expected: The Account should be linked in the Contact form.
6. Enter a value in Email, then select a value in Country/Region.
   Expected: The values should be accepted without error.
7. Click Save on the command bar.
   Expected: The Contact should save successfully and a record should be created (no error banner should be shown).
8. Close the Contact and reopen it from the Contacts list (search by name).
   Expected: First Name, Last Name, Account, Email and Country/Region should all display exactly as entered.
9. Locate the Role field and open its choices.
   Expected: The choice list should open, showing at minimum Decision Maker, Employee and Influencer.
10. Select Decision Maker and click Save.
   Expected: The value should save.
11. Reopen the Contact, change Role to Employee, and Save again.
   Expected: The updated value should persist after reopening.
12. Locate the Communication Preferences section.
   Expected: Fields should be visible and editable.
13. Change one preference value and click Save.
   Expected: The record should save without error.
14. Refresh and reopen the Contact.
   Expected: The changed preference value should persist.
15. Select the Deactivate command.
   Expected: A confirmation prompt should appear.
16. Confirm the action.
   Expected: Contact status should change to Inactive.
17. Select Activate.
   Expected: A confirmation prompt should appear.
18. Confirm and refresh the record.
   Expected: Contact status should return to Active.

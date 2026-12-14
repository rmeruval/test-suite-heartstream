# 83027-AC1/AC2 — Verify: Authorised Sales user can create a Contact with the agreed minimum details and link it to an Active Account

Test Case ID: TC-83027-001
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-001 | Requirement: AC1, AC2 | Priority: High | Overall Expected Result: The Contact should be created, saved and linked to the selected Active Account, and all entered values should persist on reopen. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Sales test user account is available and can sign in to Dynamics 365 Sales.
2) Test Data: Test Account: "QA Test Account – Active" (synthetic, Status = Active). Unique First Name/Last Name; Email or Phone; Country/Region.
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
6. Enter a value in either Email or Business Phone, then select a value in Country/Region.
   Expected: The values should be accepted without error.
7. Click Save on the command bar.
   Expected: The Contact should save successfully and a record should be created (no error banner should be shown).
8. Close the Contact and reopen it from the Contacts list (search by name).
   Expected: First Name, Last Name, Account, Email/Phone and Country/Region should all display exactly as entered.

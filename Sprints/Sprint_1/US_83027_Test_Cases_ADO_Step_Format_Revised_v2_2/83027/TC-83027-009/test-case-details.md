# 83027-AC1 — Verify: Inside Sales user can create a Contact (Clarification on role mapping)

Test Case ID: TC-83027-009
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-009 | Requirement: AC1 | Priority: High | Overall Expected Result: An Inside Sales user should be able to create a Contact with the agreed minimum details, consistent with AC1. | Execution Status: Not Executed | Comments: Pending role confirmation (Q-83027-01); re-run once the role is provisioned under its confirmed name.

## PreTest Setup
1) Pretest Setup: Inside Sales test user and role should be provisioned once the role name is confirmed (Q-83027-01).
2) Test Data: Agreed minimum details (First Name, Last Name, Account or none per AC2, Email or Phone, Country/Region).
3) Security Role: Inside Sales (exact D365 role name Not Confirmed — Q-83027-01).

## Steps
1. Log in as the Inside Sales test user.
   Expected: Login should be successful.
2. Open Sales > Contacts and select + New.
   Expected: The new Contact form should open.
3. Enter the agreed minimum details.
   Expected: Values should be accepted.
4. Click Save.
   Expected: The Contact should be created.
5. Reopen the Contact.
   Expected: All entered values should persist.

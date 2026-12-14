# 83027-AC1 — Verify: Customer-Master user can create a Contact (Clarification on role mapping)

Test Case ID: TC-83027-010
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-010 | Requirement: AC1 | Priority: High | Overall Expected Result: A Customer-Master user should be able to create a Contact with the agreed minimum details, consistent with AC1, once the role is defined and provisioned. | Execution Status: Blocked - Pending Clarification | Comments: Cannot provision a test user or execute this case until the role is defined (Q-83027-01).

## PreTest Setup
1) Pretest Setup: Customer-Master test user and role should be provisioned once the role is defined. "Customer-Master" is not a recognised out-of-the-box Dynamics 365 security role name; a custom/named role mapping is Clarification Required (Q-83027-01) and this case cannot be scheduled until it is.
2) Test Data: Agreed minimum details (First Name, Last Name, Account or none per AC2, Email or Phone, Country/Region).
3) Security Role: Customer-Master (not an OOB D365 role — Not Confirmed, Q-83027-01).

## Steps
1. Log in as the Customer-Master test user (once role is provisioned).
   Expected: Login should be successful.
2. Open Sales > Contacts and select + New.
   Expected: The new Contact form should open.
3. Enter the agreed minimum details.
   Expected: Values should be accepted.
4. Click Save.
   Expected: The Contact should be created.
5. Reopen the Contact.
   Expected: All entered values should persist.

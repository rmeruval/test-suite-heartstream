# 83027-AC1 — Verify: Contact field maximum lengths are enforced

Test Case ID: TC-83027-006
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-006 | Requirement: AC1; HS D365CE Business Data Dictionary (First Name, Last Name, Email, Mobile Phone, Business Phone) | Priority: Medium | Overall Expected Result: The documented maximum-length values should be accepted and retained without truncation or error; values one character beyond the documented maximum should be rejected or truncated per Dataverse field-length enforcement. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Standard access to the Contact form is available; no additional configuration required.
2) Test Data: First Name / Last Name: 50-character values (confirmed max length). Email: valid-format value at 100 characters (confirmed max length). Mobile Phone / Business Phone: values at 50 characters (confirmed max length).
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

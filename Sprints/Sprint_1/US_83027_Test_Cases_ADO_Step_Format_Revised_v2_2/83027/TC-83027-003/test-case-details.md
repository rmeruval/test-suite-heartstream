# 83027-AC1 — Verify: Contact can be created using Email only, with Phone left blank

Test Case ID: TC-83027-003
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-003 | Requirement: AC1 | Priority: Medium | Overall Expected Result: The Contact should be created using Email, with the Phone field left blank and no validation error raised. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: Active test Account is available in the environment.
2) Test Data: Active test Account; valid unique Email address.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form and enter First Name, Last Name and link the Active test Account.
   Expected: Values should be accepted.
2. Enter a valid Email address and leave Business Phone / Mobile Phone blank.
   Expected: Email should be accepted; no error should appear for the blank phone fields.
3. Select Country/Region and click Save.
   Expected: The Contact should save successfully.
4. Reopen the Contact.
   Expected: Email should persist as entered; Phone fields should remain blank.

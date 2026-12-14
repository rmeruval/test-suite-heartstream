# 83027-AC1 — Verify: A user without an authorised role cannot create a Contact (Negative, Clarification Required)

Test Case ID: TC-83027-011
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-011 | Requirement: AC1 (implied security boundary) | Priority: High | Overall Expected Result: Clarification Required. AC1 names three authorised user types but does not confirm that any other role should be blocked from creating a Contact, nor what behaviour such a user should see. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-01 and Q-83027-04.

## PreTest Setup
1) Pretest Setup: Requires a confirmed list of which security roles are NOT authorised to create Contacts; this is not stated anywhere in the supplied story (Q-83027-01, Q-83027-04).
2) Test Data: None confirmed — depends on the unauthorised role being defined first.
3) Security Role: A role explicitly excluded from Contact creation (role list Not Confirmed — Q-83027-04).

## Steps
1. Log in as a test user holding a role not listed in AC1 (role to be confirmed).
   Expected: To be confirmed.
2. Attempt to open Sales > Contacts > + New.
   Expected: To be confirmed: whether the option should be hidden, disabled, or an error should be shown on Save, compared against the confirmed expected behaviour once available.

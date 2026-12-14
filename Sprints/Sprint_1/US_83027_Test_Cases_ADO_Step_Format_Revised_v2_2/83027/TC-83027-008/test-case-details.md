# 83027-AC3 — Verify: Contact can be created through Lead Qualification (Partially Testable)

Test Case ID: TC-83027-008
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-008 | Requirement: AC3 | Priority: High | Overall Expected Result: Qualifying the Lead should create a Contact record. The specific fields carried over from the Lead to the Contact cannot be asserted in detail until the qualification field mapping is confirmed (Q-83027-03). | Execution Status: Not Executed | Comments: High-level outcome (a Contact should be created) is testable; field-level mapping assertions are Clarification Required.

## PreTest Setup
1) Pretest Setup: An eligible Lead record exists. The Lead-to-Contact field mapping used during qualification is not documented in the supplied story and should be confirmed before building detailed expected-value assertions (Q-83027-03).
2) Test Data: A Lead record that meets the qualification prerequisites configured in the environment (prerequisites Not Confirmed — Q-83027-03).
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open Sales > Leads and open the eligible Lead.
   Expected: The correct Lead should open.
2. Select Qualify on the command bar.
   Expected: The qualification process should start.
3. Complete the qualification dialog as configured in the environment.
   Expected: Inputs should be accepted.
4. Confirm the qualification.
   Expected: The Lead status should change to Qualified.
5. Open the resulting Contact record.
   Expected: The Contact should be accessible and should show the Lead's name/contact details carried across; full field-mapping verification is pending Q-83027-03.

# 83027-AC4 — Verify: Changes to governed fields should be recorded in Audit History (Clarification Required)

Test Case ID: TC-83027-016
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-016 | Requirement: AC4 | Priority: High | Overall Expected Result: Clarification Required. AC4 states changes to governed fields should be recorded in the audit history, but does not name which fields are governed; detailed step-by-step assertions cannot be written until the list is confirmed. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-07. Once confirmed, repeat this test once per governed field.

## PreTest Setup
1) Pretest Setup: Confirm the final governed-field list (Q-83027-07) and that Dataverse auditing is enabled on the Contact table and on each governed field in the target environment, before scheduling this test.
2) Test Data: An existing Contact; the complete list of "governed fields" subject to audit is not defined in the supplied user story or the supplied Data Dictionary excerpt.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Confirm the final governed-field list and that auditing is enabled (pretest setup).
   Expected: Scope should be confirmed before execution.
2. Open an existing Contact and record the current value of a confirmed governed field.
   Expected: The baseline value should be captured.
3. Change the field value and Save.
   Expected: The change should save.
4. Open Audit History for the record.
   Expected: Audit History should open.
5. Locate the change event.
   Expected: To be confirmed: the event should show the field name, old value, new value, the user who made the change, and the date/time.

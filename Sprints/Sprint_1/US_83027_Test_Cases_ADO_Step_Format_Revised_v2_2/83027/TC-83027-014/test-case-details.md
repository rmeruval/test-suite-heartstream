# 83027-AC4 — Verify: Contact Active Status can be maintained (deactivate and reactivate)

Test Case ID: TC-83027-014
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-014 | Requirement: AC4 | Priority: High | Overall Expected Result: The Contact should be able to be deactivated and subsequently reactivated, with the status reflected correctly each time. | Execution Status: Not Executed

## PreTest Setup
1) Pretest Setup: An existing, editable, Active Contact record is available.
2) Test Data: An existing Active Contact.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open an Active Contact record.
   Expected: The Contact should open; status should show Active.
2. Select the Deactivate command (or equivalent status action).
   Expected: A confirmation prompt should appear.
3. Confirm the action.
   Expected: Contact status should change to Inactive.
4. Select Activate / Re-activate.
   Expected: A confirmation prompt should appear.
5. Confirm and refresh the record.
   Expected: Contact status should return to Active.

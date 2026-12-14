# 116937-AC2 — Verify: a note is created on the timeline

Test Case ID: TC-116937-005
User Story: 116937

## Description
User Story: 116937 — Opportunity communication is visible in timeline. | Test Case ID: TC-116937-005 | Requirement: AC2 | Priority: High | Overall Expected Result: Users can create emails, calls, meetings, notes, and tasks. | Execution Status: Not Executed | Comments: The story does not name the fields on this activity form. Learn does not state required fields, so the entry step says to enter the required fields using Test Data. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists. The Timeline is available on the form.
2) Test Data: Topic = HS-OPP-116937 (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for timeline note.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for timeline note.
3. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline note.
4. Select Note from the list of timeline record types.
   Expected: A note box with a title field and a message body should be displayed for timeline note.
5. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline note.
6. Select Add note below the note box.
   Expected: The note should be saved and shown on the Timeline for timeline note.

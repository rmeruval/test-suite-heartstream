# 116937-AC2 — Verify: an appointment is created on the timeline

Test Case ID: TC-116937-004
User Story: 116937

## Description
User Story: 116937 — Opportunity communication is visible in timeline. | Test Case ID: TC-116937-004 | Requirement: AC2 | Priority: High | Overall Expected Result: Users can create emails, calls, meetings, notes, and tasks. | Execution Status: Not Executed | Comments: The story does not name the fields on this activity form. Learn does not state required fields, so the entry step says to enter the required fields using Test Data. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists. The Timeline is available on the form.
2) Test Data: Topic = HS-OPP-116937 (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for timeline meeting.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for timeline meeting.
3. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline meeting.
4. Select Appointment from the list of timeline record types.
   Expected: The Quick Create Appointment form should be displayed for timeline meeting.
5. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline meeting.
6. Select Save and Close on the Quick Create Appointment form.
   Expected: The form should close and the new appointment should appear on the Timeline for timeline meeting.
7. Reopen the saved record.
   Expected: The appointment should still be listed on the Timeline for timeline meeting.

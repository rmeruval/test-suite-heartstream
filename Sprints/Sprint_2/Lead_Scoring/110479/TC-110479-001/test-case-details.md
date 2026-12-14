# 110479-AC1 — Verify: an opportunity team member adds a shared note

Test Case ID: TC-110479-001
User Story: 110479

## Description
User Story: 110479 — Enable Team Collaboration on Opportunities While Retaining One Owner | Test Case ID: TC-110479-001 | Requirement: AC1 | Priority: High | Overall Expected Result: An authorized opportunity team member adds a shared note, and one person remains the owner. | Execution Status: Not Executed | Comments: Q-110479-03. The story says team members add and update shared notes. This case is the add. Learn does not state the required note fields, so the entry step names them only as the required fields. The 2026-11-17 opportunity form also shows Enter a note on the timeline. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as an authorized opportunity team member. An opportunity exists and one person is the owner. The Timeline is on the opportunity form.
2) Test Data: Opportunity
Note title
Note text
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for the shared note.
2. Select and open the opportunity named in Test Data.
   Expected: The selected opportunity should open for the shared note.
3. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for the shared note.
4. Select Note from the list of timeline record types.
   Expected: A note box with a title field and a message body should be displayed for the shared note.
5. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for the shared note.
6. Select Add note below the note box.
   Expected: The note should be saved and shown on the Timeline, and the owner should remain the owner for the shared note.

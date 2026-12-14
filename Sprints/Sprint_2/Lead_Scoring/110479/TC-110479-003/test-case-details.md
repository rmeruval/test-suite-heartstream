# 110479-AC2 — Verify: the owner creates a collaboration task

Test Case ID: TC-110479-003
User Story: 110479

## Description
User Story: 110479 — Enable Team Collaboration on Opportunities While Retaining One Owner | Test Case ID: TC-110479-003 | Requirement: AC2 | Priority: High | Overall Expected Result: The opportunity owner creates a task for the respective owner so the team can collaborate. | Execution Status: Not Executed | Comments: Q-110479-04. The owner creates a task for the respective owner. The story does not name the task fields. Learn does not state required task fields, so the entry step says to enter the required fields. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as the opportunity owner. An opportunity exists. The Timeline is on the opportunity form.
2) Test Data: Opportunity
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for the collaboration task.
2. Select and open the opportunity named in Test Data.
   Expected: The selected opportunity should open for the collaboration task.
3. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for the collaboration task.
4. Select Task from the list of timeline record types.
   Expected: A form for the new task should be displayed for the collaboration task.
5. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for the collaboration task.
6. Select Save and Close on the task form.
   Expected: The form should close and the new task should appear on the Timeline for the collaboration task.
7. Reopen the saved record.
   Expected: The task should still be displayed on the Timeline for the collaboration task.

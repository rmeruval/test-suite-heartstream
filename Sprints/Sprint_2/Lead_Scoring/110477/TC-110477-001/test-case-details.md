# 110477-AC1/AC2 — Verify: a disqualified lead is reactivated and keeps its history

Test Case ID: TC-110477-001
User Story: 110477

## Description
User Story: 110477 — Reactivate Disqualified Leads and Return Them to Nurture | Test Case ID: TC-110477-001 | Requirement: AC1, AC2 | Priority: High | Overall Expected Result: An authorized user reactivates a disqualified lead, and the previous status, reason, notes, and activities remain. | Execution Status: Not Executed | Comments: Q-110477-01. The want sentence says return the lead to nurture. The acceptance criteria say reactivate it and keep the previous status, reason, notes, and activities. They do not name a nurture status. The 2026-11-17 capture set Status back to New after Reactivate Lead. Learn also shows Reactivate Lead from the Closed Leads view. The case follows that Learn path.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A disqualified lead exists and was not deleted. That lead has a previous status, a reason, notes, and activities.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for reactivation.
2. Select the down arrow beside the view name on the list of leads.
   Expected: A list of views should be displayed for reactivation.
3. Select the Closed Leads view.
   Expected: The list should show the closed leads for reactivation.
4. Select the lead to reopen.
   Expected: The lead should be marked as selected for reactivation.
5. Select Reactivate Lead.
   Expected: The lead should be reactivated for reactivation.
6. Select and open the lead named in Test Data.
   Expected: The previous status, reason, notes, and activities should still be displayed for reactivation.

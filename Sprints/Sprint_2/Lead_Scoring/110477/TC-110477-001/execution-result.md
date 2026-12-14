# TC-110477-001

Title: 110477-AC1/AC2 — Verify: a disqualified lead is reactivated and keeps its history

Pass/Fail: Fail

## Steps
1. From the left navigation menu, select Leads.
2. Select the down arrow beside the view name on the list of leads.
3. Select the Closed Leads view.
4. Select the lead to reopen.
5. Select Reactivate Lead.
6. Select and open the lead named in Test Data.

## Expected result
1. The Leads page should be displayed for reactivation.
2. A list of views should be displayed for reactivation.
3. The list should show the closed leads for reactivation.
4. The lead should be marked as selected for reactivation.
5. The lead should be reactivated for reactivation.
6. The previous status, reason, notes, and activities should still be displayed for reactivation.

## Actual result
- 1. Leads page is displayed.
- 2. The view menu is open.
- 3. Closed Leads shows 20 records. HS-LEAD-110477-001 is not in the view.
- 4. No row was selected. The named lead is not in Closed Leads.
- 5. Reactivate Lead was not selected.
- 6. HS-LEAD-110477-001 is open. Status is New.

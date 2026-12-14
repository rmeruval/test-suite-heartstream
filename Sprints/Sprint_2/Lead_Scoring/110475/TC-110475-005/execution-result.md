# TC-110475-005

Title: 110475-AC6 — Verify: a district manager updates a shared lead

Pass/Fail: Pass

## Steps
1. From the left navigation menu, select Leads.
2. Select and open the lead named in Test Data.
3. Select the Details tab.
4. Enter Description using Test Data.
5. Select Save (CTRL+S).
6. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for the shared district-manager edit.
2. The selected lead should open for the shared district-manager edit.
3. The Lead information section should be displayed for the shared district-manager edit.
4. The Description field should show the Test Data value for the shared district-manager edit.
5. A success notification should be displayed for the shared district-manager edit.
6. The saved Description should still be displayed for the shared district-manager edit.

## Actual result
- 1. Leads page is displayed.
- 2. HS-LEAD-SHARED-DM is open. Owner is Santhosh.
- 3. The Details tab shows Lead information.
- 4. Description shows Updated qualification notes.
- 5. Save completed. The header shows Saved.
- 6. The reopened record still shows Updated qualification notes.

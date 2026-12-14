# TC-110473-004

Title: 110473-AC2 — Verify: a partner account manager updates an owned lead

Pass/Fail: Pass

## Steps
1. From the left navigation menu, select Leads.
2. Select and open the lead named in Test Data.
3. Select the Details tab.
4. Enter Description using Test Data.
5. Select Save (CTRL+S).
6. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for partner-account-manager update.
2. The selected lead should open for partner-account-manager update.
3. The Lead information section should be displayed for partner-account-manager update.
4. The Description field should show the Test Data value for partner-account-manager update.
5. A success notification should be displayed for partner-account-manager update.
6. The saved Description should still be displayed for partner-account-manager update.

## Actual result
- 1. Leads page is displayed.
- 2. HS-LEAD-OWN-PAM is open. Owner is # Sahana Thyagaraj.
- 3. The Details tab shows the Lead information section.
- 4. Description shows Updated qualification notes.
- 5. Save completed and the lead shows Saved.
- 6. Reopened lead still shows Description Updated qualification notes.

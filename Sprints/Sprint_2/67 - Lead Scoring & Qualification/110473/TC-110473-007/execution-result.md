# TC-110473-007

Title: 110473-AC2 — Verify: a corporate account manager assigns an owned lead

Pass/Fail: Fail

## Steps
1. From the left navigation menu, select Leads.
2. Select and open the lead named in Test Data.
3. Select More commands for Lead.
4. Select Assign.
5. Select User or team.
6. Enter Assignee using Test Data.
7. Select Assign in the Assign Lead dialog.

## Expected result
1. The Leads page should be displayed for corporate-account-manager assignment.
2. The selected lead should open for corporate-account-manager assignment.
3. The lead commands should be displayed for corporate-account-manager assignment.
4. The Assign Lead dialog should be displayed for corporate-account-manager assignment.
5. A box for the user or team should be displayed for corporate-account-manager assignment.
6. The name should be accepted for corporate-account-manager assignment.
7. The dialog should close and the lead should be assigned for corporate-account-manager assignment.

## Actual result
- 1. Leads page is displayed.
- 2. HS-LEAD-S2-OPEN is open. Owner is # Santhosh Madhavan Andarpillai Krishnakumari.
- 3. Lead commands are displayed, including Assign.
- 4. Assign Lead dialog is displayed.
- 5. User or team is selected and the lookup is displayed.
- 6. Casey Nguyen returns no records.
- 7. The dialog was closed. Owner remains # Santhosh Madhavan Andarpillai Krishnakumari.

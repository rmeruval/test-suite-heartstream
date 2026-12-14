# TC-110475-001

Title: 110475-AC1/AC2 — Verify: inside sales assigns a lead to a strategic account manager

Pass/Fail: Fail

## Steps
1. From the left navigation menu, select Leads.
2. Select and open the lead named in Test Data.
3. Select More commands for Lead.
4. Select Assign.
5. Select User or team.
6. Enter Strategic Account Manager using Test Data.
7. Select Assign in the Assign Lead dialog.

## Expected result
1. The Leads page should be displayed for enterprise assignment to a strategic account manager.
2. The selected lead should open for enterprise assignment to a strategic account manager.
3. The lead commands should be displayed for enterprise assignment to a strategic account manager.
4. The Assign Lead dialog should be displayed for enterprise assignment to a strategic account manager.
5. A box for the user or team should be displayed for enterprise assignment to a strategic account manager.
6. The name should be accepted for enterprise assignment to a strategic account manager.
7. The dialog should close and the lead should be assigned for enterprise assignment to a strategic account manager.

## Actual result
- 1. Leads page is displayed.
- 2. HS-LEAD-S2-OPEN is open. Owner is Santhosh.
- 3. More commands includes Assign.
- 4. Assign Lead is displayed.
- 5. User or team is selected and the lookup is displayed.
- 6. Riley Chen returns no records.
- 7. Assign stays unavailable. The dialog was closed. The owner remains Santhosh.

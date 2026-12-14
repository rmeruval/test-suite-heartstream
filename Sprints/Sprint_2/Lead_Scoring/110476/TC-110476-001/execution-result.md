# TC-110476-001

Title: 110476-AC1 — Verify: a lead is disqualified with a reason from the list

Pass/Fail: Fail

## Steps
1. From the left navigation menu, select Leads.
2. Select and open the lead named in Test Data.
3. Select More commands for Lead.
4. Select Disqualify.
5. Select the status reason named in Test Data.
6. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for disqualification.
2. The selected lead should open for disqualification.
3. The lead commands should be displayed for disqualification.
4. The disqualify reasons should be displayed for disqualification.
5. The lead should be disqualified with the status reason from Test Data.
6. The disqualified lead should still show the status reason from Test Data.

## Actual result
- 1. Leads page is displayed.
- 2. HS-LEAD-110476-001 is open. Status is New.
- 3. More commands includes Disqualify.
- 4. The Disqualify submenu stays on Loading.
- 5. Lost is not listed. The submenu has no status reason.
- 6. The lead remains Status New.

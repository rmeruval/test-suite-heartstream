# TC-110478-001

Title: 110478-AC1/AC2/AC3 — Verify: a matching lead shows a warning and can still be saved

Pass/Fail: Pass

## Steps
1. From the left navigation menu, select Leads.
2. Select New on the Leads list command bar.
3. Enter Topic using Test Data.
4. Enter Last Name using Test Data.
5. Enter Email using Test Data.
6. Select Save (CTRL+S).
7. Read the matched lead in the Duplicate records found dialog.
8. Select Ignore and save.
9. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for the duplicate warning.
2. A new lead form should be displayed for the duplicate warning.
3. The Topic field should show the Test Data value for the duplicate warning.
4. The Last Name field should show the Test Data value for the duplicate warning.
5. The Email field should show the Test Data value for the duplicate warning.
6. The Duplicate records found dialog should be displayed for the duplicate warning.
7. The possible match should be displayed before the save is finished for the duplicate warning.
8. The lead should be saved when it is genuinely unique for the duplicate warning.
9. The saved lead should still be displayed after Ignore and save for the duplicate warning.

## Actual result
- 1. Leads page is displayed.
- 2. New Lead is displayed.
- 3. Topic is HS-LEAD-110478-NEW.
- 4. Last Name is Hale.
- 5. Email is hs.lead.110478@example.com.
- 6. Save opens Duplicate records found.
- 7. The matched lead is Hale with the same email, modified 12/12/2026 1:55 PM.
- 8. Ignore and save completed. The header shows Saved.
- 9. The reopened record still shows HS-LEAD-110478-NEW.

# TC-121020-001

Title: 121020-AC1/AC2/AC3/AC4/AC5/AC7 — Verify: a B2C lead qualifies without an account

Pass/Fail: Fail

## Steps
1. From the left navigation menu, select Leads.
2. Select New on the Leads list command bar.
3. Enter Topic using Test Data.
4. Enter Last Name using Test Data.
5. Leave Company empty.
6. Select Save (CTRL+S).
7. Select More commands for Lead.
8. Select Process.
9. Select Qualify.
10. Select Qualify in the Qualify lead dialog.
11. Select Finish.
12. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for B2C qualification.
2. A new lead form should be displayed for B2C qualification.
3. The Topic field should show the Test Data value for B2C qualification.
4. The Last Name field should show the Test Data value for B2C qualification.
5. The lead should remain available to qualify without Company for B2C qualification.
6. A success notification should be displayed for B2C qualification.
7. The lead commands should be displayed for B2C qualification.
8. Qualify should be displayed for B2C qualification.
9. The Qualify lead dialog should be displayed for B2C qualification.
10. A contact should be created or associated, an opportunity should be linked to that contact, and no account should be created for B2C qualification.
11. The linked contact and opportunity should be displayed for B2C qualification.
12. The lead should be Qualified and still linked to the contact and the opportunity for B2C qualification.

## Actual result
- 1. Leads page is displayed.
- 2. New Lead is displayed.
- 3. Topic is HS-LEAD-121020-001.
- 4. Last Name is Hale.
- 5. Company was cleared. The form shows Company: Required fields must be filled in.
- 6. Save did not complete. The notification is Company : Required fields must be filled in.
- 7. More commands was not opened. The lead is still unsaved.
- 8. Process was not selected. The lead is still unsaved.
- 9. Qualify was not selected. The lead is still unsaved.
- 10. Qualify in the dialog was not selected. The lead is still unsaved.
- 11. Finish was not selected. The lead is still unsaved.
- 12. The lead was not reopened. It was not saved.

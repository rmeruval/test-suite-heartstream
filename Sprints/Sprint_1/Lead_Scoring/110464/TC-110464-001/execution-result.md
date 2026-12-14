# TC-110464-001

Title: 110464-AC1 — Verify: inquiry details are saved on the lead

Pass/Fail: Pass

## Steps
1. From the left navigation menu, select Leads.
2. Select New on the Leads list command bar.
3. Enter Topic using Test Data.
4. Enter Last Name using Test Data.
5. Enter Lead Source using Test Data.
6. Select Save & Close on the lead form.
7. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for inquiry entry.
2. A new lead form should be displayed for inquiry entry.
3. The Topic field should show the Test Data value for inquiry entry.
4. The Last Name field should show the Test Data value for inquiry entry.
5. The Lead Source field should show the Test Data value for inquiry entry.
6. The lead form should close and the new lead should be saved for inquiry entry.
7. The saved Topic, Last Name, and Lead Source should still be displayed for inquiry entry.

## Actual result
- 1. Leads page is displayed.
- 2. New lead form is displayed.
- 3. Topic shows HS-LEAD-110464-001.
- 4. Last Name shows Hale.
- 5. Lead Source shows Web.
- 6. The form closed and the lead is on My Open Leads.
- 7. Reopened lead still shows Topic HS-LEAD-110464-001, Last Name Hale, and Lead Source Web.

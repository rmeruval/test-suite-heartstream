# TC-110473-001

Title: 110473-AC2 — Verify: a corporate account manager creates a lead

Pass/Fail: Pass

## Steps
1. From the left navigation menu, select Leads.
2. Select New on the Leads list command bar.
3. Enter Topic using Test Data.
4. Enter Last Name using Test Data.
5. Select Save & Close on the lead form.
6. Reopen the saved record.

## Expected result
1. The Leads page should be displayed for corporate-account-manager create.
2. A new lead form should be displayed for corporate-account-manager create.
3. The Topic field should show the Test Data value for corporate-account-manager create.
4. The Last Name field should show the Test Data value for corporate-account-manager create.
5. The lead form should close and the new lead should be saved for corporate-account-manager create.
6. The saved lead should still be displayed for corporate-account-manager create.

## Actual result
- 1. Leads page is displayed.
- 2. New lead form is displayed.
- 3. Topic shows HS-LEAD-110473-001.
- 4. Last Name shows Hale.
- 5. Save and Close returned to My Open Leads with HS-LEAD-110473-001.
- 6. Reopened lead shows Topic HS-LEAD-110473-001, Last Name Hale, Company HSUS, and Owner # Santhosh Madhavan Andarpillai Krishnakumari.

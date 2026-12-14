# 121020-AC1/AC2/AC3/AC4/AC5/AC7 — Verify: a B2C lead qualifies without an account

Test Case ID: TC-121020-001
User Story: 121020

## Description
User Story: 121020 — Qualify B2C Lead Without Account Creation | Test Case ID: TC-121020-001 | Requirement: AC1, AC2, AC3, AC4, AC5, AC7 | Priority: High | Overall Expected Result: A sales user qualifies a B2C lead without a company name. Qualification creates or associates a contact, creates an opportunity linked to that contact, creates no account, and marks the lead Qualified. | Execution Status: Not Executed | Comments: Q-121020-01. The story says Company Name. The captured lead form label is Company, and that capture marks Company as required. The acceptance criteria say qualification does not require company information and does not create an account. The case follows the story. Learn places Qualify on the command bar. The 2026-11-17 capture shows Qualify under Process. Standard lead qualification is the path this case uses.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a sales user.
2) Test Data: Topic
Last Name
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for B2C qualification.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for B2C qualification.
3. Enter Topic using Test Data.
   Expected: The Topic field should show the Test Data value for B2C qualification.
4. Enter Last Name using Test Data.
   Expected: The Last Name field should show the Test Data value for B2C qualification.
5. Leave Company empty.
   Expected: The lead should remain available to qualify without Company for B2C qualification.
6. Select Save (CTRL+S).
   Expected: A success notification should be displayed for B2C qualification.
7. Select More commands for Lead.
   Expected: The lead commands should be displayed for B2C qualification.
8. Select Process.
   Expected: Qualify should be displayed for B2C qualification.
9. Select Qualify.
   Expected: The Qualify lead dialog should be displayed for B2C qualification.
10. Select Qualify in the Qualify lead dialog.
   Expected: A contact should be created or associated, an opportunity should be linked to that contact, and no account should be created for B2C qualification.
11. Select Finish.
   Expected: The linked contact and opportunity should be displayed for B2C qualification.
12. Reopen the saved record.
   Expected: The lead should be Qualified and still linked to the contact and the opportunity for B2C qualification.

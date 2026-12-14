# 110478-AC1/AC2/AC3 — Verify: a matching lead shows a warning and can still be saved

Test Case ID: TC-110478-001
User Story: 110478

## Description
User Story: 110478 — Detect and Review Duplicate Leads Using email, phone number Information | Test Case ID: TC-110478-001 | Requirement: AC1, AC2, AC3 | Priority: High | Overall Expected Result: A warning appears when the new lead matches an existing record, the user can review the match before saving, and the user can continue when the lead is unique. | Execution Status: Not Executed | Comments: Q-110478-01. The acceptance criteria say a warning appears when email, phone, contact, and customer details match an existing record. The want sentence says duplicate creation is restricted using status, email, and an existing active contact. The 2026-11-17 capture opened Duplicate records found when the email matched, with Ignore and save, Merge, and Cancel. This case uses that email warning. Phone, contact, and customer match rules are not confirmed on this case.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead already exists with the same Email as the new lead.
2) Test Data: Topic
Last Name
Email
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the duplicate warning.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for the duplicate warning.
3. Enter Topic using Test Data.
   Expected: The Topic field should show the Test Data value for the duplicate warning.
4. Enter Last Name using Test Data.
   Expected: The Last Name field should show the Test Data value for the duplicate warning.
5. Enter Email using Test Data.
   Expected: The Email field should show the Test Data value for the duplicate warning.
6. Select Save (CTRL+S).
   Expected: The Duplicate records found dialog should be displayed for the duplicate warning.
7. Read the matched lead in the Duplicate records found dialog.
   Expected: The possible match should be displayed before the save is finished for the duplicate warning.
8. Select Ignore and save.
   Expected: The lead should be saved when it is genuinely unique for the duplicate warning.
9. Reopen the saved record.
   Expected: The saved lead should still be displayed after Ignore and save for the duplicate warning.

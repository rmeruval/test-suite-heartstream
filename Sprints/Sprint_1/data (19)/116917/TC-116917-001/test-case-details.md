# 116917-AC1/AC2 — Verify: the opportunity is created from an existing account and linked

Test Case ID: TC-116917-001
User Story: 116917

## Description
User Story: 116917 — Sales users can create opportunities directly for existing customers. | Test Case ID: TC-116917-001 | Requirement: AC1, AC2 | Priority: High | Overall Expected Result: A user can create an opportunity from an existing account. The opportunity is linked to the correct account and primary contact. | Execution Status: Not Executed | Comments: The story says account and primary contact. The Sales sitemap names the required account field Company and the contact field Contact. Topic, Currency, and Owner are required on that form. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An account and a primary contact already exist. The opportunity does not exist yet.
2) Test Data: Topic = HS-OPP-116917 (tester data, not a story fact)
Currency = US Dollar (tester data, not a story fact)
Company = HS Test Account (tester data, not a story fact)
Contact = Pat Contact (tester data, not a story fact)
Owner = Alex Tester (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for create from account.
2. On the command bar, select New.
   Expected: A new opportunity form should be displayed for create from account.
3. Enter Topic using the value in Test Data.
   Expected: The Topic field should show the Test Data value for create from account.
4. Enter Currency using the value in Test Data.
   Expected: The Currency field should show the Test Data value for create from account.
5. Enter Company using the value in Test Data.
   Expected: The Company field should show the Test Data value for create from account.
6. Enter Contact using the value in Test Data.
   Expected: The Contact field should show the Test Data value for create from account.
7. Enter Owner using the value in Test Data.
   Expected: The Owner field should show the Test Data value for create from account.
8. Select Save.
   Expected: The opportunity should be saved and remain open on the form for create from account.
9. Refresh the page.
   Expected: The saved opportunity should still be displayed for create from account.
10. Reopen the saved record.
   Expected: The opportunity should still show the account and the primary contact for create from account.

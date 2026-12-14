# Conditional — Create an opportunity and open the opportunity summary

Process Case ID: PTC-data-19-006
Feature: data (19)
Kind: Conditional
Flow: PF-SA-012 artifacts/canonical/process-flows/oob-bpm-14-opportunity-to-close-orchestration-v01.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 14_ Opportunity-to-Close Orchestration V01.jpg
Combined from: TC-116917-001, TC-116937-008

## Description
Feature: data (19) | Process Case ID: PTC-data-19-006 | Kind: Conditional | TC-116937-008 states the standard Copilot-generated opportunity summary. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An account and a primary contact already exist. The opportunity does not exist yet.
2) Test Data: Topic = HS-OPP-SUMMARY. Currency = US Dollar. Company = HS Test Account. Contact = Pat Contact. Owner = Alex Tester.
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

11. Read the summary insight banner at the top of the opportunity record.
   Expected: A high-level overview of the opportunity should be displayed for copilot summary.
12. Expand the summary insight banner.
   Expected: The insights for the opportunity should be displayed for copilot summary.
13. Select See full summary.
   Expected: The complete opportunity summary should open in a pop-up window for copilot summary.
14. Read the sections in the summary pop-up window.
   Expected: The summary should show Basic information, Key information, Product insights, Quote insights, and Competitor insights, for the information available on the record for copilot summary.

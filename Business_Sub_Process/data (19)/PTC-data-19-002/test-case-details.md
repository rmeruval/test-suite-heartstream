# Conditional — Create an opportunity and close as lost with status reason Cancelled

Process Case ID: PTC-data-19-002
Feature: data (19)
Kind: Conditional
Flow: PF-SA-012 artifacts/canonical/process-flows/oob-bpm-14-opportunity-to-close-orchestration-v01.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 14_ Opportunity-to-Close Orchestration V01.jpg
Combined from: TC-116917-001, TC-116920-002

## Description
Feature: data (19) | Process Case ID: PTC-data-19-002 | Kind: Conditional | Flow activity: Close as Won / Lost. This is the lost branch with status reason Cancelled from TC-116920-002. Lost revenue is entered before closure. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An account and a primary contact already exist. The opportunity does not exist yet.
2) Test Data: Topic = HS-OPP-LOST-C. Currency = US Dollar. Company = HS Test Account. Contact = Pat Contact. Owner = Alex Tester. Status Reason = Cancelled. Lost Revenue = 500. Close Date = 2026-12-08. Description = Lost closure note.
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

11. At the top of the Opportunity form, click Close as Lost.
   Expected: The Close Opportunity form should be displayed with fields such as competitor, close date, and description for close as lost Cancelled.
12. Enter Status Reason using the value in Test Data.
   Expected: The Status Reason field should show the Test Data value for close as lost Cancelled.
13. Enter Lost Revenue using the value in Test Data.
   Expected: The Lost Revenue field should show the Test Data value for close as lost Cancelled.
14. Enter Close Date using the value in Test Data.
   Expected: The Close Date field should show the Test Data value for close as lost Cancelled.
15. Enter Description using the value in Test Data.
   Expected: The Description field should show the Test Data value for close as lost Cancelled.
16. Click OK.
   Expected: The Close Opportunity form should close and the opportunity should be shown as closed for close as lost Cancelled.
17. Reopen the saved record.
   Expected: The record should still show status reason Cancelled, the lost revenue, the close date, the owner, and the closure details for close as lost Cancelled.

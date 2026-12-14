# Conditional — Create an opportunity and connect a Teams channel

Process Case ID: PTC-data-19-005
Feature: data (19)
Kind: Conditional
Flow: PF-SA-012 artifacts/canonical/process-flows/oob-bpm-14-opportunity-to-close-orchestration-v01.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 14_ Opportunity-to-Close Orchestration V01.jpg
Combined from: TC-116917-001, TC-116937-007

## Description
Feature: data (19) | Process Case ID: PTC-data-19-005 | Kind: Conditional | TC-116937-007 states the Teams channel path. The story says a Teams workspace can be linked. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An account, a primary contact, and a Teams channel already exist. The opportunity does not exist yet.
2) Test Data: Topic = HS-OPP-TEAMS. Currency = US Dollar. Company = HS Test Account. Contact = Pat Contact. Owner = Alex Tester. Channel = HS Sales Channel.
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

11. Select the Teams chats and channels integration icon at the upper right of the page.
   Expected: The Teams chats pane should open for teams channel.
12. Select the Channel tab in the Teams chats pane.
   Expected: The channels already connected to the record should be listed for teams channel.
13. Select the Connect a Teams channel to this record icon in the upper right corner of the Teams chats pane.
   Expected: The Collaborate with Microsoft Teams dialog should open for teams channel.
14. Select the channel named in Test Data from the list in the Collaborate with Microsoft Teams dialog.
   Expected: The channel should be highlighted in the list for teams channel.
15. Select Start collaboration.
   Expected: The channel should be listed on the Channel tab for teams channel.

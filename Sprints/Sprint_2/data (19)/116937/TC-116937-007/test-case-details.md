# 116937-AC3 — Verify: a Teams channel is connected

Test Case ID: TC-116937-007
User Story: 116937

## Description
User Story: 116937 — Opportunity communication is visible in timeline. | Test Case ID: TC-116937-007 | Requirement: AC3 | Priority: High | Overall Expected Result: A Teams workspace can be linked for internal collaboration. | Execution Status: Not Executed | Comments: The story says a Teams workspace can be linked. Learn names a Teams channel and does not print the word workspace. The case uses the channel path. Learn also says this link is deprecated from May 2026. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists. A Teams channel already exists.
2) Test Data: Topic = HS-OPP-116937 (tester data, not a story fact)
Channel = HS Sales Channel (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for teams channel.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for teams channel.
3. Select the Teams chats and channels integration icon at the upper right of the page.
   Expected: The Teams chats pane should open for teams channel.
4. Select the Channel tab in the Teams chats pane.
   Expected: The channels already connected to the record should be listed for teams channel.
5. Select the Connect a Teams channel to this record icon in the upper right corner of the Teams chats pane.
   Expected: The Collaborate with Microsoft Teams dialog should open for teams channel.
6. Select the channel named in Test Data from the list in the Collaborate with Microsoft Teams dialog.
   Expected: The channel should be highlighted in the list for teams channel.
7. Select Start collaboration.
   Expected: The channel should be listed on the Channel tab for teams channel.

# 110473-AC2 — Verify: a corporate account manager shares an owned lead

Test Case ID: TC-110473-011
User Story: 110473

## Description
User Story: 110473 — Restrict Lead Access and Editing by Region, Role, and Authorization | Test Case ID: TC-110473-011 | Requirement: AC2 | Priority: High | Overall Expected Result: A corporate account manager can share a lead they own. | Execution Status: Not Executed | Comments: Q-110473-11. Corporate account managers can share leads they own. These steps are the Learn share path. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a corporate account manager. A lead exists. Another user exists.
2) Test Data: Lead
Share with
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for corporate-account-manager share.
2. Select the row to share in the list of rows.
   Expected: The row should be shown as selected for corporate-account-manager share.
3. Select Share on the command bar.
   Expected: The share dialog box should be displayed for corporate-account-manager share.
4. Select the search icon in the share dialog box.
   Expected: A dialog box with a choice of User or Team should be displayed for corporate-account-manager share.
5. Choose User or Team from the drop-down menu.
   Expected: A list of names should be displayed for corporate-account-manager share.
6. Select the name of the user or team from the list.
   Expected: The name should be added to the share dialog box for corporate-account-manager share.
7. Choose the type of permissions for the user or team in the share dialog box.
   Expected: The chosen permissions should be shown for corporate-account-manager share.
8. Select Share to close the share dialog box.
   Expected: The dialog box should close and the row should be shared for corporate-account-manager share.

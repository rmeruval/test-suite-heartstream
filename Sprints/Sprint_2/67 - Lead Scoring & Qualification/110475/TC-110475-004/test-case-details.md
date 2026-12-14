# 110475-AC5 — Verify: district-manager collaboration starts from a shared lead

Test Case ID: TC-110475-004
User Story: 110475

## Description
User Story: 110475 — Manage, Assign, and Collaborate on Enterprise Leads | Test Case ID: TC-110475-004 | Requirement: AC5 | Priority: High | Overall Expected Result: A strategic account manager shares a lead with a district manager for collaboration. | Execution Status: Not Executed | Comments: Q-110475-04. The strategic account manager shares the lead with a district manager. The 2026-11-17 lead overflow did not show Share. These steps are the Learn share path. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a strategic account manager. A lead exists. A district manager user exists.
2) Test Data: Lead
District manager
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the strategic-account-manager share.
2. Select the row to share in the list of rows.
   Expected: The row should be shown as selected for the strategic-account-manager share.
3. Select Share on the command bar.
   Expected: The share dialog box should be displayed for the strategic-account-manager share.
4. Select the search icon in the share dialog box.
   Expected: A dialog box with a choice of User or Team should be displayed for the strategic-account-manager share.
5. Choose User or Team from the drop-down menu.
   Expected: A list of names should be displayed for the strategic-account-manager share.
6. Select the name of the user or team from the list.
   Expected: The name should be added to the share dialog box for the strategic-account-manager share.
7. Choose the type of permissions for the user or team in the share dialog box.
   Expected: The chosen permissions should be shown for the strategic-account-manager share.
8. Select Share to close the share dialog box.
   Expected: The dialog box should close and the row should be shared for the strategic-account-manager share.

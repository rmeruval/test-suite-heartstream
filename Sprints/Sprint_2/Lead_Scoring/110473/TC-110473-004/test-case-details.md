# 110473-AC2 — Verify: a partner account manager updates an owned lead

Test Case ID: TC-110473-004
User Story: 110473

## Description
User Story: 110473 — Restrict Lead Access and Editing by Region, Role, and Authorization | Test Case ID: TC-110473-004 | Requirement: AC2 | Priority: High | Overall Expected Result: a partner account manager can update a lead they own. | Execution Status: Not Executed | Comments: Q-110473-04. Partner account managers are the EMEA and APAC equivalent of the district manager for this permission. They can create and update leads they own. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a partner account manager. A lead owned by that user exists.
2) Test Data: Lead
Description
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for partner-account-manager update.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for partner-account-manager update.
3. Select the Details tab.
   Expected: The Lead information section should be displayed for partner-account-manager update.
4. Enter Description using Test Data.
   Expected: The Description field should show the Test Data value for partner-account-manager update.
5. Select Save (CTRL+S).
   Expected: A success notification should be displayed for partner-account-manager update.
6. Reopen the saved record.
   Expected: The saved Description should still be displayed for partner-account-manager update.

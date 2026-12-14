# 110473-AC2 — Verify: a corporate account manager reads a lead in the business unit

Test Case ID: TC-110473-005
User Story: 110473

## Description
User Story: 110473 — Restrict Lead Access and Editing by Region, Role, and Authorization | Test Case ID: TC-110473-005 | Requirement: AC2 | Priority: High | Overall Expected Result: A corporate account manager can view a lead within the business unit hierarchy. | Execution Status: Not Executed | Comments: Q-110473-05. Corporate account managers can view or update leads within their business unit hierarchy. This case is the view. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a corporate account manager. A lead exists in that business unit hierarchy.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the corporate-account-manager view.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for the corporate-account-manager view.
3. Read Topic on the open lead.
   Expected: Topic should be displayed for the corporate-account-manager view.

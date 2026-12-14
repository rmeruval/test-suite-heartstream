# 110473-AC2 — Verify: an inside sales representative creates a lead

Test Case ID: TC-110473-002
User Story: 110473

## Description
User Story: 110473 — Restrict Lead Access and Editing by Region, Role, and Authorization | Test Case ID: TC-110473-002 | Requirement: AC2 | Priority: High | Overall Expected Result: An inside sales representative can create a lead inside the business unit hierarchy. | Execution Status: Not Executed | Comments: Q-110473-02. Inside sales representatives can create leads and view or update leads within their business unit hierarchy. The acceptance criteria also say they operate in NA only. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as an inside sales representative.
2) Test Data: Topic
Last Name
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for inside-sales-representative create.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for inside-sales-representative create.
3. Enter Topic using Test Data.
   Expected: The Topic field should show the Test Data value for inside-sales-representative create.
4. Enter Last Name using Test Data.
   Expected: The Last Name field should show the Test Data value for inside-sales-representative create.
5. Select Save & Close on the lead form.
   Expected: The lead form should close and the new lead should be saved for inside-sales-representative create.
6. Reopen the saved record.
   Expected: The saved lead should still be displayed for inside-sales-representative create.

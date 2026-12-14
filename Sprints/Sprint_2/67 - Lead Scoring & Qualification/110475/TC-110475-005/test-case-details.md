# 110475-AC6 — Verify: a district manager updates a shared lead

Test Case ID: TC-110475-005
User Story: 110475

## Description
User Story: 110475 — Manage, Assign, and Collaborate on Enterprise Leads | Test Case ID: TC-110475-005 | Requirement: AC6 | Priority: High | Overall Expected Result: A district manager can work the lead with the shared edit access the strategic account manager provided. | Execution Status: Not Executed | Comments: Q-110475-05. The district manager works the lead from the shared edit access. A Dynamics 365 security role is not named.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a district manager. A lead is already shared with that district manager for edit.
2) Test Data: Lead
Description
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the shared district-manager edit.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for the shared district-manager edit.
3. Select the Details tab.
   Expected: The Lead information section should be displayed for the shared district-manager edit.
4. Enter Description using Test Data.
   Expected: The Description field should show the Test Data value for the shared district-manager edit.
5. Select Save (CTRL+S).
   Expected: A success notification should be displayed for the shared district-manager edit.
6. Reopen the saved record.
   Expected: The saved Description should still be displayed for the shared district-manager edit.

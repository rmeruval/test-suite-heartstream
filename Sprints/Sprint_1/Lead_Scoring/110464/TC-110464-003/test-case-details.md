# 110464-AC3 — Verify: an authorized user can read the saved inquiry

Test Case ID: TC-110464-003
User Story: 110464

## Description
User Story: 110464 — Capture Complete Lead Inquiry Details for Consistent Qualification | Test Case ID: TC-110464-003 | Requirement: AC3 | Priority: High | Overall Expected Result: An authorized user can open the saved lead and read the inquiry fields that were saved. | Execution Status: Not Executed | Comments: Q-110464-03. The acceptance criteria say an authorized user can view the saved information. They do not name a Dynamics 365 security role.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A saved lead already exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the authorized review.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for the authorized review.
3. Read Topic on the open lead.
   Expected: Topic should still show the saved inquiry value for the authorized review.
4. Read Last Name on the open lead.
   Expected: Last Name should still show the saved inquiry value for the authorized review.
5. Read Lead Source on the open lead.
   Expected: Lead Source should still show the saved inquiry value for the authorized review.

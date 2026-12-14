# 110465-AC2 — Verify: qualification requires a lead source

Test Case ID: TC-110465-002
User Story: 110465

## Description
User Story: 110465 — Configure Standardized Lead Sources for Tracking and Reporting | Test Case ID: TC-110465-002 | Requirement: AC2 | Priority: Medium | Overall Expected Result: A lead source is required before a lead can be qualified, and the message the tester sees is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110465-02. A lead source is required before qualification. The acceptance criteria do not say what the tester sees when Lead Source is empty.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead exists with Lead Source empty.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for qualification without a lead source.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed when Lead Source is empty at qualification.

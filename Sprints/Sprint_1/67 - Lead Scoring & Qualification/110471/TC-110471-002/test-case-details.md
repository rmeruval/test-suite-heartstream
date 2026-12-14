# 110471-AC3 — Verify: the lead score recalculates when relevant data changes

Test Case ID: TC-110471-002
User Story: 110471

## Description
User Story: 110471 — Score and Prioritize Leads Using Configurable Business Criteria | Test Case ID: TC-110471-002 | Requirement: AC3 | Priority: Medium | Overall Expected Result: The score recalculates when relevant data changes. Which change causes the recalculation is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110471-02. The score recalculates when relevant data changes. The acceptance criteria do not name the field that triggers the recalculation.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A scored lead exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the score recalculation.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed after the relevant data changes.

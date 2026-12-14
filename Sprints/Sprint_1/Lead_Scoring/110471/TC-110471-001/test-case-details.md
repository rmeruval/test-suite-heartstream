# 110471-AC1/AC2 — Verify: a lead receives a score on a 1 to 5 scale

Test Case ID: TC-110471-001
User Story: 110471

## Description
User Story: 110471 — Score and Prioritize Leads Using Configurable Business Criteria | Test Case ID: TC-110471-001 | Requirement: AC1, AC2 | Priority: Medium | Overall Expected Result: Each lead receives a score from the approved criteria and weights, and the score places the lead on a 1 to 5 scale. The weights are not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-110471-01. The want sentence names timeframe, budget, urgency, installed base, account relationship, deal volume, region, segment, and portfolio. The acceptance criteria say the score uses the approved criteria and weights and places leads into 1 to 5. The weights and the band rule are not stated. The 2026-11-17 Lead + opportunity scoring page is predictive scoring and was not published. It does not name this adjustable 1 to 5 score. The case does not use that page as the business score.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead exists.
2) Test Data: Lead
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the configurable lead score.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for the 1 to 5 score on the lead.

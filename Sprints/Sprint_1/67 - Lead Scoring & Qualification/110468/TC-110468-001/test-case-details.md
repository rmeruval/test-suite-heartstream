# 110468-AC1/AC2/AC3/AC4 — Verify: an active partner account is selected on the lead

Test Case ID: TC-110468-001
User Story: 110468

## Description
User Story: 110468 — Select and Assign the Best-Fit Distributor Partner to Each Lead | Test Case ID: TC-110468-001 | Requirement: AC1, AC2, AC3, AC4 | Priority: Medium | Overall Expected Result: A district manager looks up an active account whose Account Type is Partner, selects that partner, and the partner stays visible on the lead. | Execution Status: Blocked - Pending Clarification | Comments: Q-110468-01. The acceptance criteria say eligible partners can be looked up, only active accounts with Account Type = Partner can be selected, the district manager can select a partner, and the chosen partner remains visible. The 2026-11-17 lead form capture has no Partner field. The case does not invent that lookup.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a district manager. An active account with Account Type = Partner exists.
2) Test Data: Partner account
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the partner lookup.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for the partner field on the lead.

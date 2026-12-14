# 110475-AC3 — Verify: a strategic account manager selects an assigned partner

Test Case ID: TC-110475-002
User Story: 110475

## Description
User Story: 110475 — Manage, Assign, and Collaborate on Enterprise Leads | Test Case ID: TC-110475-002 | Requirement: AC3 | Priority: Medium | Overall Expected Result: A strategic account manager selects a partner in the Assigned Partner field from partners onboarded through ZINFI. | Execution Status: Blocked - Pending Clarification | Comments: Q-110475-02. The acceptance criteria name the Assigned Partner field and partners onboarded through ZINFI. The 2026-11-17 lead form capture has no Assigned Partner field. The case does not invent that lookup.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales as a strategic account manager. A lead exists. A partner onboarded through ZINFI exists.
2) Test Data: Lead
Assigned Partner
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for the Assigned Partner field.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed for the ZINFI partner list on the lead.

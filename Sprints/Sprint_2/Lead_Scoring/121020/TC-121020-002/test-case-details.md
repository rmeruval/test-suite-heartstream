# 121020-AC6 — Verify: an existing contact is matched during B2C qualification

Test Case ID: TC-121020-002
User Story: 121020

## Description
User Story: 121020 — Qualify B2C Lead Without Account Creation | Test Case ID: TC-121020-002 | Requirement: AC6 | Priority: Medium | Overall Expected Result: Existing contact matching should be considered during B2C qualification. The match result is not stated. | Execution Status: Blocked - Pending Clarification | Comments: Q-121020-02. Existing contact matching should be considered to avoid a duplicate contact. The acceptance criteria do not say whether the existing contact is linked, whether a warning appears, or whether a new contact is still created.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A contact already exists with the same individual details as the B2C lead.
2) Test Data: Lead
Contact
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: To be confirmed for B2C contact matching.
2. Select and open the lead named in Test Data.
   Expected: To be confirmed when an existing contact matches the B2C lead.

# 116918-AC2 — Verify: one core stage list is shared

Test Case ID: TC-116918-002
User Story: 116918

## Description
User Story: 116918 — Opportunities follow one global sales-stage process. | Test Case ID: TC-116918-002 | Requirement: AC2 | Priority: High | Overall Expected Result: Direct and partner opportunities use the same core stages. | Execution Status: Not Executed | Comments: The story says direct and partner opportunities use the same core stages. It does not name the field that marks an opportunity as direct or partner. Q-116918-01.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. One direct opportunity and one partner opportunity already exist.
2) Test Data: Direct opportunity Topic = HS-OPP-DIRECT (tester data, not a story fact)
Partner opportunity Topic = HS-OPP-PARTNER (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for direct and partner.
2. Select and open the opportunity whose Topic matches the Direct opportunity Topic value in Test Data.
   Expected: The direct opportunity record should open for direct and partner.
3. At the top of the Opportunity form, read the process bar.
   Expected: The direct opportunity process bar should show the core stages for direct and partner.
4. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed again for direct and partner.
5. Select and open the opportunity whose Topic matches the Partner opportunity Topic value in Test Data.
   Expected: The partner opportunity record should open for direct and partner.
6. At the top of the Opportunity form, read the process bar.
   Expected: The partner opportunity process bar should show the same core stages for direct and partner.

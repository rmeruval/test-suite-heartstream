# Conditional — Direct and partner opportunities show the same core stages

Process Case ID: PTC-data-19-004
Feature: data (19)
Kind: Conditional
Flow: PF-SA-012 artifacts/canonical/process-flows/oob-bpm-14-opportunity-to-close-orchestration-v01.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 14_ Opportunity-to-Close Orchestration V01.jpg
Combined from: TC-116918-002

## Description
Feature: data (19) | Process Case ID: PTC-data-19-004 | Kind: Conditional | Flow activity: Assigned to partner? TC-116918-002 compares the process bar on one direct opportunity and one partner opportunity. The story does not name the field that marks an opportunity as direct or partner. Q-116918-01. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. One direct opportunity and one partner opportunity already exist.
2) Test Data: Direct opportunity Topic = HS-OPP-DIRECT. Partner opportunity Topic = HS-OPP-PARTNER.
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

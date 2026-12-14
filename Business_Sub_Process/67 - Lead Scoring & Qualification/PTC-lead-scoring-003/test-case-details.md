# Conditional — Disqualify a lead with a reason from the list

Process Case ID: PTC-lead-scoring-003
Feature: 67 - Lead Scoring & Qualification
Kind: Conditional
Flow: PF-SA-009 artifacts/canonical/process-flows/67-lead-scoring-and-qualification.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/67_Lead_Scoring_and_Qualification.png
Combined from: TC-110476-001

## Description
Feature: 67 - Lead Scoring & Qualification | Process Case ID: PTC-lead-scoring-003 | Kind: Conditional | Flow activities: Lead still viable?, Disqualify lead, Disqualified. | Each segment uses the record named by its functional case. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to Sales. A lead exists that can be disqualified.
2) Test Data: Status reason = Lost.
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for disqualification.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for disqualification.
3. Select More commands for Lead.
   Expected: The lead commands should be displayed for disqualification.
4. Select Disqualify.
   Expected: The disqualify reasons should be displayed for disqualification.
5. Select the status reason named in Test Data.
   Expected: The lead should be disqualified with the status reason from Test Data.
6. Reopen the saved record.
   Expected: The disqualified lead should still show the status reason from Test Data.

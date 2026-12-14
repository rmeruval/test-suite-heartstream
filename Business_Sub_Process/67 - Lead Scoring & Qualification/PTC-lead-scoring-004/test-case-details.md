# Edge — Reactivate a disqualified lead and keep its history

Process Case ID: PTC-lead-scoring-004
Feature: 67 - Lead Scoring & Qualification
Kind: Edge
Flow: PF-SA-009 artifacts/canonical/process-flows/67-lead-scoring-and-qualification.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/67_Lead_Scoring_and_Qualification.png
Combined from: TC-110477-001

## Description
Feature: 67 - Lead Scoring & Qualification | Process Case ID: PTC-lead-scoring-004 | Kind: Edge | Flow activities: Authorized user reactivates lead; returns to nurture; status, reason, notes and activities retained. | Each segment uses the record named by its functional case. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to Sales. A disqualified lead exists in Closed Leads.
2) Test Data: Lead
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for reactivation.
2. Select the down arrow beside the view name on the list of leads.
   Expected: A list of views should be displayed for reactivation.
3. Select the Closed Leads view.
   Expected: The list should show the closed leads for reactivation.
4. Select the lead to reopen.
   Expected: The lead should be marked as selected for reactivation.
5. Select Reactivate Lead.
   Expected: The lead should be reactivated for reactivation.
6. Select and open the lead named in Test Data.
   Expected: The previous status, reason, notes, and activities should still be displayed for reactivation.

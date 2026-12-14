# Conditional — Qualify a B2C lead without an account

Process Case ID: PTC-lead-scoring-005
Feature: 67 - Lead Scoring & Qualification
Kind: Conditional
Flow: PF-SA-009 artifacts/canonical/process-flows/67-lead-scoring-and-qualification.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/67_Lead_Scoring_and_Qualification.png
Combined from: TC-121020-001

## Description
Feature: 67 - Lead Scoring & Qualification | Process Case ID: PTC-lead-scoring-005 | Kind: Conditional | Flow activities: Customer type? B2C / B2B, no Account created. | Each segment uses the record named by its functional case. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to Sales. The B2C lead does not exist yet. Company is left empty.
2) Test Data: Topic = HS-LEAD-121020-001. Last Name = Hale. Owner = # Santhosh Madhavan Andarpillai Krishnakumari.
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for B2C qualification.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for B2C qualification.
3. Enter Topic using Test Data.
   Expected: The Topic field should show the Test Data value for B2C qualification.
4. Enter Last Name using Test Data.
   Expected: The Last Name field should show the Test Data value for B2C qualification.
5. Leave Company empty.
   Expected: The lead should remain available to qualify without Company for B2C qualification.
6. Select Save (CTRL+S).
   Expected: A success notification should be displayed for B2C qualification.
7. Select More commands for Lead.
   Expected: The lead commands should be displayed for B2C qualification.
8. Select Process.
   Expected: Qualify should be displayed for B2C qualification.
9. Select Qualify.
   Expected: The Qualify lead dialog should be displayed for B2C qualification.
10. Select Qualify in the Qualify lead dialog.
   Expected: A contact should be created or associated, an opportunity should be linked to that contact, and no account should be created for B2C qualification.
11. Select Finish.
   Expected: The linked contact and opportunity should be displayed for B2C qualification.
12. Reopen the saved record.
   Expected: The lead should be Qualified and still linked to the contact and the opportunity for B2C qualification.

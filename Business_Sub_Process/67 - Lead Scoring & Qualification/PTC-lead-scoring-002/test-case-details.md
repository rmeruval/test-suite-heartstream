# Edge — A matching lead shows a duplicate warning and can still be saved

Process Case ID: PTC-lead-scoring-002
Feature: 67 - Lead Scoring & Qualification
Kind: Edge
Flow: PF-SA-009 artifacts/canonical/process-flows/67-lead-scoring-and-qualification.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/67_Lead_Scoring_and_Qualification.png
Combined from: TC-110478-001

## Description
Feature: 67 - Lead Scoring & Qualification | Process Case ID: PTC-lead-scoring-002 | Kind: Edge | Flow activities: Duplicate check on email, phone and contact warning shown; representative continues if unique. | Each segment uses the record named by its functional case. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to Sales. A lead with the same email already exists. The new lead does not exist yet.
2) Test Data: Topic = HS-LEAD-110478-NEW. Last Name = Hale. Company = HSUS. Owner = # Santhosh Madhavan Andarpillai Krishnakumari. Email = hs.lead.110478@example.com.
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the duplicate warning.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for the duplicate warning.
3. Enter Topic using Test Data.
   Expected: The Topic field should show the Test Data value for the duplicate warning.
4. Enter Last Name using Test Data.
   Expected: The Last Name field should show the Test Data value for the duplicate warning.
5. Enter Email using Test Data.
   Expected: The Email field should show the Test Data value for the duplicate warning.
6. Select Save (CTRL+S).
   Expected: The Duplicate records found dialog should be displayed for the duplicate warning.
7. Read the matched lead in the Duplicate records found dialog.
   Expected: The possible match should be displayed before the save is finished for the duplicate warning.
8. Select Ignore and save.
   Expected: The lead should be saved when it is genuinely unique for the duplicate warning.
9. Reopen the saved record.
   Expected: The saved lead should still be displayed after Ignore and save for the duplicate warning.

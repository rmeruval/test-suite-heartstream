# Core — Capture a lead, assign a district manager, qualify a lead, and add a follow-up task

Process Case ID: PTC-lead-scoring-001
Feature: 67 - Lead Scoring & Qualification
Kind: Core
Flow: PF-SA-009 artifacts/canonical/process-flows/67-lead-scoring-and-qualification.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/67_Lead_Scoring_and_Qualification.png
Combined from: TC-110464-001, TC-110467-001, TC-110466-003, TC-110479-003

## Description
Feature: 67 - Lead Scoring & Qualification | Process Case ID: PTC-lead-scoring-001 | Kind: Core | Flow activities: Lead created, Assign owner, Qualify lead, Opportunity created, Complete sequence of follow-up tasks. | Each segment uses the record named by its functional case. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to Sales. The assignment lead, the qualification lead, and the opportunity already exist. The inquiry lead does not exist yet.
2) Test Data: Topic = HS-LEAD-110464-001. Last Name = Hale. Company = HSUS. Owner = # Santhosh Madhavan Andarpillai Krishnakumari. Lead Source = Web. District manager = # Anil Kumar Meda. Subject = Collaboration task.
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for inquiry entry.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for inquiry entry.
3. Enter Topic using Test Data.
   Expected: The Topic field should show the Test Data value for inquiry entry.
4. Enter Last Name using Test Data.
   Expected: The Last Name field should show the Test Data value for inquiry entry.
5. Enter Lead Source using Test Data.
   Expected: The Lead Source field should show the Test Data value for inquiry entry.
6. Select Save & Close on the lead form.
   Expected: The lead form should close and the new lead should be saved for inquiry entry.
7. Reopen the saved record.
   Expected: The saved Topic, Last Name, and Lead Source should still be displayed for inquiry entry.

8. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for district-manager assignment.
9. Select and open the lead named in Test Data.
   Expected: The selected lead should open for district-manager assignment.
10. Select More commands for Lead.
   Expected: The lead commands should be displayed for district-manager assignment.
11. Select Assign.
   Expected: The Assign Lead dialog should be displayed for district-manager assignment.
12. Select User or team.
   Expected: A box for the user or team should be displayed for district-manager assignment.
13. Enter District manager using Test Data.
   Expected: The name should be accepted for district-manager assignment.
14. Select Assign in the Assign Lead dialog.
   Expected: The dialog should close and the lead should be assigned for district-manager assignment.

15. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for Inside Sales qualification.
16. Select and open the lead named in Test Data.
   Expected: The selected lead should open for Inside Sales qualification.
17. Select More commands for Lead.
   Expected: The lead commands should be displayed for Inside Sales qualification.
18. Select Process.
   Expected: Qualify should be displayed for Inside Sales qualification.
19. Select Qualify.
   Expected: The Qualify lead dialog should be displayed for Inside Sales qualification.
20. Select Qualify in the Qualify lead dialog.
   Expected: The lead should be qualified and the opportunity and contact should be created or linked for Inside Sales qualification.
21. Select Finish.
   Expected: The linked contact and opportunity should be displayed for Inside Sales qualification.

22. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for the collaboration task.
23. Select and open the opportunity named in Test Data.
   Expected: The selected opportunity should open for the collaboration task.
24. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for the collaboration task.
25. Select Task from the list of timeline record types.
   Expected: A form for the new task should be displayed for the collaboration task.
26. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for the collaboration task.
27. Select Save and Close on the task form.
   Expected: The form should close and the new task should appear on the Timeline for the collaboration task.
28. Reopen the saved record.
   Expected: The task should still be displayed on the Timeline for the collaboration task.

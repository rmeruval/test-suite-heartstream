# Core — Create an opportunity, add deal contacts, move a stage, log timeline activities, and close as won

Process Case ID: PTC-data-19-001
Feature: data (19)
Kind: Core
Flow: PF-SA-012 artifacts/canonical/process-flows/oob-bpm-14-opportunity-to-close-orchestration-v01.md
Image: UpdatedProcesFlowDiagrams/Sales/Process Flow Images_Sales/OOB BPM 14_ Opportunity-to-Close Orchestration V01.jpg
Combined from: TC-116917-001, TC-116767-001, TC-116767-002, TC-116767-003, TC-116918-001, TC-116918-003, TC-116937-002, TC-116937-003, TC-116937-004, TC-116937-005, TC-116937-006, TC-116937-001, TC-116920-001

## Description
Feature: data (19) | Process Case ID: PTC-data-19-001 | Kind: Core | Flow activities: Create Opportunity for Existing Customer, Add Contacts with Deal Roles, Progress Stages and Log Activities, Record Stage History and Timeline, Close as Won. | The same opportunity is used from create through close. | Execution Status: Not Executed

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An account, a primary contact, and two stakeholder contacts already exist. The opportunity does not exist yet.
2) Test Data: Topic = HS-OPP-116917. Currency = US Dollar. Company = HS Test Account. Contact = Pat Contact. Owner = Alex Tester. Contact 1 = Jordan Hale. Contact 2 = Riley Chen. Stakeholder contact = Jordan Hale. Role = Decision Maker. Status Reason = Won. Actual Revenue = 1000. Close Date = 2026-12-08. Competitor = Northwind Devices. Description = Won closure note.
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for create from account.
2. On the command bar, select New.
   Expected: A new opportunity form should be displayed for create from account.
3. Enter Topic using the value in Test Data.
   Expected: The Topic field should show the Test Data value for create from account.
4. Enter Currency using the value in Test Data.
   Expected: The Currency field should show the Test Data value for create from account.
5. Enter Company using the value in Test Data.
   Expected: The Company field should show the Test Data value for create from account.
6. Enter Contact using the value in Test Data.
   Expected: The Contact field should show the Test Data value for create from account.
7. Enter Owner using the value in Test Data.
   Expected: The Owner field should show the Test Data value for create from account.
8. Select Save.
   Expected: The opportunity should be saved and remain open on the form for create from account.
9. Refresh the page.
   Expected: The saved opportunity should still be displayed for create from account.
10. Reopen the saved record.
   Expected: The opportunity should still show the account and the primary contact for create from account.

11. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for the first contact add.
12. Go to the Stakeholders section.
   Expected: The Stakeholders section with its list of connections should be displayed for the first contact add.
13. Select More commands for Connection in the Stakeholders section.
   Expected: A menu of commands should be displayed for the first contact add.
14. Select New Connection.
   Expected: The Lookup Records pane should open for the first contact add.
15. Select Contact 1 named in Test Data in the Lookup Records pane.
   Expected: The chosen contact should be highlighted in the pane for the first contact add.
16. Select Add.
   Expected: The pane should close and the contact should be listed in the Stakeholders section for the first contact add.
17. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for the second contact add.
18. Go to the Stakeholders section.
   Expected: The Stakeholders section with its list of connections should be displayed for the second contact add.
19. Select More commands for Connection in the Stakeholders section.
   Expected: A menu of commands should be displayed for the second contact add.
20. Select New Connection.
   Expected: The Lookup Records pane should open for the second contact add.
21. Select Contact 2 named in Test Data in the Lookup Records pane.
   Expected: The chosen contact should be highlighted in the pane for the second contact add.
22. Select Add.
   Expected: The pane should close and the contact should be listed in the Stakeholders section for the second contact add.
23. Reopen the saved record.
   Expected: Both contacts should still be listed in the Stakeholders section for contact add.
24. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for role update.
25. Select the stakeholder record for the contact named in Test Data in the Stakeholders section.
   Expected: The stakeholder record should be selected for role update.
26. Select Edit.
   Expected: The connection record should open for editing for role update.
27. Remove Stakeholder from the As this role field.
   Expected: The As this role field should no longer show Stakeholder for role update.
28. Select the role named in Test Data in the As this role field.
   Expected: The selected role should appear in the As this role field for role update.
29. Go back to the opportunity.
   Expected: The opportunity form should be displayed for role update.
30. Read the role shown for the contact in the Stakeholders section.
   Expected: The contact should be listed with the updated role for role update.
31. Read the contacts and roles listed in the Stakeholders section.
   Expected: Each stakeholder should be listed with its role for stakeholder read.
32. At the top of the Opportunity form, read the process bar.
   Expected: The process bar should display Identify and Qualify as lead-level stages, then Develop, Propose, Decision, Commit, and Negotiate & Close, in that order for stage order.
33. In the process bar at the top of the Opportunity form, select Next Stage.
   Expected: The stage change should be date-stamped for stage date.
34. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline email.
35. Select Email from the list of timeline record types.
   Expected: A form for the new email should be displayed for timeline email.
36. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline email.
37. Select Save on the email form.
   Expected: The email should be saved and the new email should appear on the Timeline for timeline email.
38. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline call.
39. Select Phone Call from the list of timeline record types.
   Expected: A form for the new phone call should be displayed for timeline call.
40. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline call.
41. Select Save and Close on the phone call form.
   Expected: The form should close and the new phone call should appear on the Timeline for timeline call.
42. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline meeting.
43. Select Appointment from the list of timeline record types.
   Expected: The Quick Create Appointment form should be displayed for timeline meeting.
44. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline meeting.
45. Select Save and Close on the Quick Create Appointment form.
   Expected: The form should close and the new appointment should appear on the Timeline for timeline meeting.
46. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline note.
47. Select Note from the list of timeline record types.
   Expected: A note box with a title field and a message body should be displayed for timeline note.
48. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline note.
49. Select Add note below the note box.
   Expected: The note should be saved and shown on the Timeline for timeline note.
50. Select the + (Create a timeline record) icon at the top of the Timeline.
   Expected: A menu listing the types of timeline record should be displayed for timeline task.
51. Select Task from the list of timeline record types.
   Expected: A form for the new task should be displayed for timeline task.
52. Enter the required fields using Test Data.
   Expected: The entered values should be accepted for timeline task.
53. Select Save and Close on the task form.
   Expected: The form should close and the new task should appear on the Timeline for timeline task.
54. Read the activities listed on the Timeline.
   Expected: Relevant activities should appear in chronological order for timeline order.
55. At the top of the Opportunity form, click Close as Won.
   Expected: The Close Opportunity form should be displayed with fields such as actual revenue, close date, and description for close as won.
56. Enter Status Reason using the value in Test Data.
   Expected: The Status Reason field should show the Test Data value for close as won.
57. Enter Actual Revenue using the value in Test Data.
   Expected: The Actual Revenue field should show the Test Data value for close as won.
58. Enter Close Date using the value in Test Data.
   Expected: The Close Date field should show the Test Data value for close as won.
59. Enter Competitor using the value in Test Data.
   Expected: The Competitor field should show the Test Data value for close as won.
60. Enter Description using the value in Test Data.
   Expected: The Description field should show the Test Data value for close as won.
61. Click OK.
   Expected: The Close Opportunity form should close and the opportunity should be shown as closed for close as won.
62. Reopen the saved record.
   Expected: The record should still show status reason Won, the close date, the owner, and the closure details for close as won.

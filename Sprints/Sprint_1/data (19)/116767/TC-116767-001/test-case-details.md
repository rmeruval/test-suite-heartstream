# 116767-AC1 — Verify: more than one contact is added on the opportunity

Test Case ID: TC-116767-001
User Story: 116767

## Description
User Story: 116767 — Sales users can capture deal-specific contact roles for each opportunity. | Test Case ID: TC-116767-001 | Requirement: AC1 | Priority: High | Overall Expected Result: Users can add multiple contacts to an opportunity. | Execution Status: Not Executed | Comments: Learn calls the section Stakeholders. The story says contacts. The story says multiple contacts, so the case adds Contact 1 and Contact 2. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists. Two contacts already exist.
2) Test Data: Topic = HS-OPP-116767 (tester data, not a story fact)
Contact 1 = Jordan Hale (tester data, not a story fact)
Contact 2 = Riley Chen (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for contact add.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for contact add.
3. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for the first contact add.
4. Go to the Stakeholders section.
   Expected: The Stakeholders section with its list of connections should be displayed for the first contact add.
5. Select More commands for Connection in the Stakeholders section.
   Expected: A menu of commands should be displayed for the first contact add.
6. Select New Connection.
   Expected: The Lookup Records pane should open for the first contact add.
7. Select Contact 1 named in Test Data in the Lookup Records pane.
   Expected: The chosen contact should be highlighted in the pane for the first contact add.
8. Select Add.
   Expected: The pane should close and the contact should be listed in the Stakeholders section for the first contact add.
9. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for the second contact add.
10. Go to the Stakeholders section.
   Expected: The Stakeholders section with its list of connections should be displayed for the second contact add.
11. Select More commands for Connection in the Stakeholders section.
   Expected: A menu of commands should be displayed for the second contact add.
12. Select New Connection.
   Expected: The Lookup Records pane should open for the second contact add.
13. Select Contact 2 named in Test Data in the Lookup Records pane.
   Expected: The chosen contact should be highlighted in the pane for the second contact add.
14. Select Add.
   Expected: The pane should close and the contact should be listed in the Stakeholders section for the second contact add.
15. Reopen the saved record.
   Expected: Both contacts should still be listed in the Stakeholders section for contact add.

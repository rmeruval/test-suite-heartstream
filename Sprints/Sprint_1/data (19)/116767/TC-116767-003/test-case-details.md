# 116767-AC3 — Verify: stakeholders and their roles are visible

Test Case ID: TC-116767-003
User Story: 116767

## Description
User Story: 116767 — Sales users can capture deal-specific contact roles for each opportunity. | Test Case ID: TC-116767-003 | Requirement: AC3 | Priority: High | Overall Expected Result: The opportunity clearly shows current stakeholders and their roles. | Execution Status: Not Executed | Comments: Learn does not print the Stakeholders column labels. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists with stakeholders and roles listed.
2) Test Data: Topic = HS-OPP-116767 (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for stakeholder read.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for stakeholder read.
3. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for stakeholder read.
4. Read the contacts and roles listed in the Stakeholders section.
   Expected: Each stakeholder should be listed with its role for stakeholder read.

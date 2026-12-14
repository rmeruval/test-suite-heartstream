# 116767-AC2 — Verify: one stated deal-specific role is stored

Test Case ID: TC-116767-002
User Story: 116767

## Description
User Story: 116767 — Sales users can capture deal-specific contact roles for each opportunity. | Test Case ID: TC-116767-002 | Requirement: AC2 | Priority: High | Overall Expected Result: Each contact has a deal-specific role such as: Former Employee, Colleague, Employee, Referral, Referred by, Child, Spouse/Partner, Parent, Friend, Champion, Decision Maker, End User, Economic Buyer, Stakeholder, Influencer, Technical Buyer. | Execution Status: Not Executed | Comments: The story lists the deal-specific roles. This case uses Decision Maker, which the story names. Learn names the control As this role and does not print the full story list. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An opportunity already exists. The contact in Test Data is already listed in Stakeholders.
2) Test Data: Topic = HS-OPP-116767 (tester data, not a story fact)
Stakeholder contact = Jordan Hale (tester data, not a story fact)
Role = Decision Maker
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for role update.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for role update.
3. Select the Summary tab on the opportunity form.
   Expected: The Summary tab sections, including Stakeholders, should be displayed for role update.
4. Select the stakeholder record for the contact named in Test Data in the Stakeholders section.
   Expected: The stakeholder record should be selected for role update.
5. Select Edit.
   Expected: The connection record should open for editing for role update.
6. Remove Stakeholder from the As this role field.
   Expected: The As this role field should no longer show Stakeholder for role update.
7. Select the role named in Test Data in the As this role field.
   Expected: The selected role should appear in the As this role field for role update.
8. Go back to the opportunity.
   Expected: The opportunity form should be displayed for role update.
9. Read the role shown for the contact in the Stakeholders section.
   Expected: The contact should be listed with the updated role for role update.

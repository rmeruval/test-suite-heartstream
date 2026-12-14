# 110464-AC1 — Verify: inquiry details are saved on the lead

Test Case ID: TC-110464-001
User Story: 110464

## Description
User Story: 110464 — Capture Complete Lead Inquiry Details for Consistent Qualification | Test Case ID: TC-110464-001 | Requirement: AC1 | Priority: High | Overall Expected Result: Required inquiry details can be entered on a new lead and the saved lead can be opened again. | Execution Status: Not Executed | Comments: Q-110464-01. The story also names customer, location, contact, product, Est. Revenue, budget, quantity, and timeline. The 2026-11-17 lead form capture does not show those labels. Topic and Last Name are the fields Learn requires on a new lead. Lead Source is the captured label for source. The data dictionary that would mark the mandatory qualification fields was not supplied.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales.
2) Test Data: Topic
Last Name
Lead Source
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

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

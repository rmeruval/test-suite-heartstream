# 110466-AC1 — Verify: Industry and Mobile Phone show on the lead

Test Case ID: TC-110466-001
User Story: 110466

## Description
User Story: 110466 — Qualify Leads Using Mandatory Budget, Timeline, Buyer, Quantity, and Purchase-Intent Criteria | Test Case ID: TC-110466-001 | Requirement: AC1 | Priority: High | Overall Expected Result: Industry and Mobile Phone are visible on the lead. Product of Interest and Market Segment / Vertical are named and were not on the captured lead form. | Execution Status: Not Executed | Comments: Q-110466-01. The acceptance criteria name Industry, Mobile Phone, Product of Interest, and Market Segment / Vertical as visible and mandatory. The 2026-11-17 lead form shows Industry on Details and Mobile Phone on Summary. It does not show Product of Interest or Market Segment / Vertical. The want sentence names budget, timeframe, buyer, and purchase intent. Those labels were not on the captured lead form. The required marker itself was not captured, so this case checks visibility of the two labels the capture shows.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales.
2) Test Data: Not stated in the source.
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for the qualification fields.
2. Select New on the Leads list command bar.
   Expected: A new lead form should be displayed for the qualification fields.
3. Select the Details tab.
   Expected: The Lead information section should be displayed for Industry.
4. Read Industry.
   Expected: Industry should be displayed on the lead for the qualification fields.
5. Select the Summary tab on the lead form.
   Expected: The Summary tab should be displayed for Mobile Phone.
6. Read Mobile Phone.
   Expected: Mobile Phone should be displayed on the lead for the qualification fields.

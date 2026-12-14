# 116920-AC3/AC5/AC6/AC8/AC9 — Verify: close as lost with status reason Outsold

Test Case ID: TC-116920-003
User Story: 116920

## Description
User Story: 116920 — Closed opportunities capture complete win-loss details. | Test Case ID: TC-116920-003 | Requirement: AC3, AC5, AC6, AC8, AC9 | Priority: High | Overall Expected Result: Status Reason: Won, Cancelled, or Outsold. Lost Revenue: Mandatory for Lost opportunities. Close Date: Mandatory. Description: Captures additional closure details. For Lost opportunities, users must provide a Status Reason and Lost Revenue before closure. | Execution Status: Not Executed | Comments: The story lists Outsold as a status reason. The Sales Hub close-as-lost dialog showed Out-Sold. This case uses the story word Outsold.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An open opportunity already exists.
2) Test Data: Topic = HS-OPP-LOST-O (tester data, not a story fact)
Status Reason = Outsold
Lost Revenue = 750 (tester data, not a story fact)
Close Date = 2026-12-08 (tester data, not a story fact)
Description = Outsold closure note (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for close as lost Outsold.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for close as lost Outsold.
3. At the top of the Opportunity form, click Close as Lost.
   Expected: The Close Opportunity form should be displayed with fields such as competitor, close date, and description for close as lost Outsold.
4. Enter Status Reason using the value in Test Data.
   Expected: The Status Reason field should show the Test Data value for close as lost Outsold.
5. Enter Lost Revenue using the value in Test Data.
   Expected: The Lost Revenue field should show the Test Data value for close as lost Outsold.
6. Enter Close Date using the value in Test Data.
   Expected: The Close Date field should show the Test Data value for close as lost Outsold.
7. Enter Description using the value in Test Data.
   Expected: The Description field should show the Test Data value for close as lost Outsold.
8. Click OK.
   Expected: The Close Opportunity form should close and the opportunity should be shown as closed for close as lost Outsold.
9. Reopen the saved record.
   Expected: The record should still show status reason Outsold, the lost revenue, the close date, the owner, and the closure details for close as lost Outsold.

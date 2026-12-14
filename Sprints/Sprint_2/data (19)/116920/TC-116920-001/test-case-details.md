# 116920-AC1/AC2/AC3/AC4/AC6/AC7/AC8/AC10 — Verify: close as won stores the stated closure details

Test Case ID: TC-116920-001
User Story: 116920

## Description
User Story: 116920 — Closed opportunities capture complete win-loss details. | Test Case ID: TC-116920-001 | Requirement: AC1, AC2, AC3, AC4, AC6, AC7, AC8, AC10 | Priority: High | Overall Expected Result: Users can close an Opportunity as Won or Lost. The system captures the following details during Opportunity closure: Status Reason: Won, Cancelled, or Outsold. Actual Revenue: Mandatory for Won opportunities. Close Date: Mandatory. Competitor: Captured where applicable. Description: Captures additional closure details. Closed opportunities retain their final sales stage, closure date, owner, and closure details for reporting and audit purposes. | Execution Status: Not Executed | Comments: Status Reason Won, Actual Revenue, and Close Date are stated for a won close. Competitor is stated as captured where applicable. The story does not say when competitor applies. Q-116920-01. The Sales Hub close dialog on 2026-11-19 showed Status reason, Actual revenue, Close date, Competitor, and Description. Security role is Not Confirmed.

## PreTest Setup
Application: Sales Hub
1) Pretest Setup: The tester is signed in to CRM / Sales. An open opportunity already exists.
2) Test Data: Topic = HS-OPP-WON (tester data, not a story fact)
Status Reason = Won
Actual Revenue = 1000 (tester data, not a story fact)
Close Date = 2026-12-08 (tester data, not a story fact)
Competitor = Northwind Devices (tester data, not a story fact)
Description = Won closure note (tester data, not a story fact)
3) Security Role: Not Confirmed

## Steps
1. From the left navigation menu, select Opportunities.
   Expected: The Opportunities page should be displayed for close as won.
2. Select and open the opportunity whose Topic matches the Topic value in Test Data.
   Expected: The selected record should open for close as won.
3. At the top of the Opportunity form, click Close as Won.
   Expected: The Close Opportunity form should be displayed with fields such as actual revenue, close date, and description for close as won.
4. Enter Status Reason using the value in Test Data.
   Expected: The Status Reason field should show the Test Data value for close as won.
5. Enter Actual Revenue using the value in Test Data.
   Expected: The Actual Revenue field should show the Test Data value for close as won.
6. Enter Close Date using the value in Test Data.
   Expected: The Close Date field should show the Test Data value for close as won.
7. Enter Competitor using the value in Test Data.
   Expected: The Competitor field should show the Test Data value for close as won.
8. Enter Description using the value in Test Data.
   Expected: The Description field should show the Test Data value for close as won.
9. Click OK.
   Expected: The Close Opportunity form should close and the opportunity should be shown as closed for close as won.
10. Reopen the saved record.
   Expected: The record should still show status reason Won, the close date, the owner, and the closure details for close as won.

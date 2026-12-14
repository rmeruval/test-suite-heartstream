# 110476-AC1 — Verify: a lead is disqualified with a reason from the list

Test Case ID: TC-110476-001
User Story: 110476

## Description
User Story: 110476 — Configure Standardized Lead Disqualification Reasons for Consistent Reporting | Test Case ID: TC-110476-001 | Requirement: AC1 | Priority: High | Overall Expected Result: A sales user disqualifies a lead by selecting a reason from the stated list. | Execution Status: Not Executed | Comments: Q-110476-06. The story list is Lost, Cannot Contact, No Longer Interested, and Cancelled. The 2026-11-17 Disqualify submenu is Lost, Cannot Contact, No Longer Interested, and Canceled. This case uses Lost, which both texts name. Learn's disqualify step is Select Disqualify on the command bar and does not show the reason submenu. The case follows the capture.

## PreTest Setup
1) Pretest Setup: The tester is signed in to Sales. A lead exists and no opportunity is associated with it.
2) Test Data: Lead
Status reason = Lost
3) Security Role: Not Confirmed. The story names a business role and does not name a Dynamics 365 security role.

## Steps
1. From the left navigation menu, select Leads.
   Expected: The Leads page should be displayed for disqualification.
2. Select and open the lead named in Test Data.
   Expected: The selected lead should open for disqualification.
3. Select More commands for Lead.
   Expected: The lead commands should be displayed for disqualification.
4. Select Disqualify.
   Expected: The disqualify reasons should be displayed for disqualification.
5. Select the status reason named in Test Data.
   Expected: The lead should be disqualified with the status reason from Test Data.
6. Reopen the saved record.
   Expected: The disqualified lead should still show the status reason from Test Data.

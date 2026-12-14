# TC-110464-003

Title: 110464-AC3 — Verify: an authorized user can read the saved inquiry

Pass/Fail: Pass

## Steps
1. From the left navigation menu, select Leads.
2. Select and open the lead named in Test Data.
3. Read Topic on the open lead.
4. Read Last Name on the open lead.
5. Read Lead Source on the open lead.

## Expected result
1. The Leads page should be displayed for the authorized review.
2. The selected lead should open for the authorized review.
3. Topic should still show the saved inquiry value for the authorized review.
4. Last Name should still show the saved inquiry value for the authorized review.
5. Lead Source should still show the saved inquiry value for the authorized review.

## Actual result
- 1. Leads page is displayed.
- 2. HS-LEAD-S1-OPEN is open.
- 3. Topic shows HS-LEAD-S1-OPEN.
- 4. Last Name shows Hale.
- 5. Lead Source is blank.

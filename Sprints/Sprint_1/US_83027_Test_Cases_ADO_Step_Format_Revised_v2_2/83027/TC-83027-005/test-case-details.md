# 83027-AC1 — Verify: Expected system behaviour when both Email and Phone are left blank (Clarification Required)

Test Case ID: TC-83027-005
User Story: 83027

## Description
User Story: 83027 — Create and Maintain Direct Customer Contacts | Test Case ID: TC-83027-005 | Requirement: AC1 | Priority: High | Overall Expected Result: Clarification Required. AC1 states the minimum details should include "email or phone" but does not confirm whether the system should block Save when both are blank, or whether this is business guidance only. No pass/fail outcome should be asserted until this is confirmed. | Execution Status: Blocked - Pending Clarification | Comments: See Query Log Q-83027-02.

## PreTest Setup
1) Pretest Setup: Active test Account is available. Confirm with the business/SME, before execution, whether Email-or-Phone is a hard (blocking) validation or guidance only — see Query Log Q-83027-02.
2) Test Data: Active test Account; new Contact with no Email and no Phone entered.
3) Security Role: Sales (Not Confirmed — Q-83027-01).

## Steps
1. Open a new Contact form and enter First Name, Last Name and link the Active test Account.
   Expected: Values should be accepted.
2. Leave both Email and Business Phone / Mobile Phone blank.
   Expected: To be confirmed once Q-83027-02 is answered.
3. Select Country/Region and click Save.
   Expected: To be confirmed: the actual system behaviour (saves with no error / saves with a warning / blocks Save) should be recorded and compared against the confirmed expected behaviour once available.

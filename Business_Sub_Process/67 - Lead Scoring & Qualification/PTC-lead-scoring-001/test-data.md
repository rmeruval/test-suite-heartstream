# Core — Capture a lead, assign a district manager, qualify a lead, and add a follow-up task

Process Case ID: PTC-lead-scoring-001
Application: Sales
Use: existing

## Record opened
Lead Topic = HS-LEAD-S1-OPEN
Defined in ../prerequisite-test-data.md. This file does not create that record.
Lead Topic = HS-LEAD-110466-003
Defined in ../prerequisite-test-data.md. This file does not create that record.
Opportunity Topic = HS-OPP-110479
Defined in ../prerequisite-test-data.md. This file does not create that record.

## Used during execution
- Topic = HS-LEAD-110464-001 (required, tester data, not a story fact)
- Last Name = Hale (required, tester data, not a story fact)
- Company = HSUS (required, tester data, not a story fact)
- Owner = # Santhosh Madhavan Andarpillai Krishnakumari (required, tester data, not a story fact; existing Sales user used in place of Avery Cole)
- Lead Source = Web (asked by this case, tester data, not a story fact)
- District manager = # Anil Kumar Meda (asked by this case, tester data, not a story fact; existing Sales user used in place of Jordan Hale)
- Subject = Collaboration task (required, tester data, not a story fact)

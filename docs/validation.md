# Proposed acceptance tests and implementation gaps

These are portfolio test designs, not completed test evidence.

| Test | Expected result | Review status |
|---|---|---|
| Two users attempt the last seat | Only one succeeds | Not executed; source lacks clearly atomic reservation |
| Gateway payment fails | Reservation is released and user informed | Not executed |
| Duplicate success webhook | Exactly one capacity decrement and one ticket | Not executed |
| Paid booking requires admin approval | User sees pending status until decision | Pending status found in source; not tested |
| Payment refund | Policy-compliant refund and state update | Refund branch contains TODO |
| Payment OTP | Verify if required and who provides it | Report mentions OTP; not verified in payment controller |

The final report claims complete double-booking prevention; the reviewed code does not justify that claim without concurrency testing. Backend syntax checks passed on the prior review, but that does not establish functional correctness.

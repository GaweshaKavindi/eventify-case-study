# Payment and ticketing requirements

Retrospective traceability matrix based on coursework use cases UC-04 and UC-05; portfolio identifiers below are new.

| ID | Requirement | Stakeholder need | Acceptance condition |
|---|---|---|---|
| PAY-01 | Select available ticket tier and quantity | Attendee | Unavailable tier cannot proceed |
| PAY-02 | Temporarily reserve requested capacity during checkout | Attendee, organizer | Concurrent booking cannot exceed capacity |
| PAY-03 | Process paid bookings via gateway | Attendee | Only a verified success changes payment state |
| PAY-04 | Release reservation on failure/expiry | Organizer | Capacity restored once; failed payment not confirmed |
| PAY-05 | Issue digital ticket after successful eligible booking | Attendee | Ticket identifies booking and event; duplicate events do not duplicate tickets |
| PAY-06 | Provide understandable feedback | Attendee | Checkout failure and retry path are visible |
| PAY-07 | Keep transaction and booking states consistent | Administrator | Payment and booking statuses reconcile |

Non-functional considerations: integrity, privacy, reliable confirmation, accessible feedback, auditability.

## Use case summary
**UC-04 — Book ticket:** Attendee views active event, selects tier, proceeds to checkout; sold-out selection cannot proceed.
**UC-05 — Make payment:** Gateway processes transaction; intended success issues ticket, failure releases capacity.

Implementation caveat: uploaded source keeps some paid bookings pending administrator approval, which differs from immediate ticket issuance in the intended flow. Resolve this requirement with product owner before implementation.

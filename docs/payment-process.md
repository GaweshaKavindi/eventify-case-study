# Payment workflow and decision model

Recreated business-process illustration from documented use cases, not the original assessed diagram.

```mermaid
flowchart TD
 A[Attendee chooses tier and quantity] --> B{Available capacity?}
 B -- No --> C[Show unavailable message]
 B -- Yes --> D[Reserve capacity]
 D --> E[Payment gateway checkout]
 E --> F{Verified payment result}
 F -- Failure or expiry --> G[Release capacity and notify]
 F -- Success --> H[Record successful transaction]
 H --> I{Approval required by agreed policy?}
 I -- Yes --> J[Await administrator decision]
 I -- No --> K[Issue digital ticket]
 J -- Approved --> K
 J -- Rejected --> L[Apply agreed cancellation and refund policy]
```

| Available? | Verified payment? | Approval if required? | Intended outcome |
|---|---|---|---|
| No | — | — | Stop checkout |
| Yes | No | — | Release reservation; report failure |
| Yes | Yes | Pending | Record payment; do not issue final ticket yet |
| Yes | Yes | Approved or not required | Issue ticket once |
| Yes | Yes | Rejected | Apply approved refund/cancellation policy |

The approval branch is explicitly a portfolio clarification to reconcile the source with coursework; it is not a claim of an implemented feature.

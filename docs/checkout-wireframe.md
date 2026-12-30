# Proposed checkout wireframe

Retrospective text wireframe — reconstructed from the checkout use case; not the original coursework image.

```text
EVENTIFY                     CHECKOUT
Event title / date / venue
------------------------------------
Ticket tier       Normal / VIP
Quantity          [ - ]  1  [ + ]
Price per ticket  LKR ...
Order total       LKR ...
Availability     Confirmed at checkout
------------------------------------
[Proceed to secure payment]
[Back to event]
------------------------------------
Status area: processing / failed /
payment received / pending approval /
ticket available
```

Design principles: show total before payment; make payment status distinct from ticket approval; preserve error context; do not collect card details directly if using hosted checkout.

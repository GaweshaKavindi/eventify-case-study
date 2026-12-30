
# Eventify — Event Management & Ticketing System

Academic group project | SLIIT | 2026

## Overview

Eventify is an event management system designed to support event discovery, ticket booking, payment processing and digital ticket issuance.

## My Contribution

My assigned area was payment processing and digital ticket issuance, including booking and payment requirements, process modelling, decision logic and checkout design.

## Design Artefacts

- [Booking Use Case](design-artifacts/01-booking-use-case.png)
- [Payment Use Case](design-artifacts/02-payment-use-case.png)
- [Sequence Diagram](design-artifacts/03-payment-sequence.png)
- [Activity Diagram](design-artifacts/04-payment-activity.png)
- [State Diagram](design-artifacts/05-payment-state.png)
- [Payment Swimlanes](design-artifacts/06-payment-swimlanes.png)
- [Decision Table](design-artifacts/07-decision-table.png)
- [Decision Tree](design-artifacts/08-decision-tree.png)
- [Checkout Wireframe](design-artifacts/09-checkout-wireframe.png)

## Payment Module

### Backend
- [Payment Controller](backend/controllers/paymentController.js)
- [Payment Routes](backend/routes/paymentRoutes.js)

### Frontend
- [Booking Success](frontend/src/pages/payment/BookingSuccess.jsx)
- [Booking Cancellation](frontend/src/pages/payment/BookingCancelled.jsx)

## Technologies

React, Node.js, Express, MongoDB, Stripe

## Project Structure

Selected design documents and payment-related source files from the group application. The payment module depends on other system components.

# Strategy Note (English)

This test plan is designed around the complete transaction lifecycle of an e-commerce system and is structured using the `MFQ (Models - Functional - Quality)` framework. The testing priority focuses on transaction correctness, inventory consistency, and reliable order state transitions. The main order flow, including order placement, payment, shipment, signing, and return, should be verified first, followed by inventory reservation, deduction, restoration, external synchronization, idempotency, out-of-order message handling, and compensation mechanisms.

## 1. Testing Priorities

- `P0`: Critical scenarios that affect transaction closure, financial/inventory accuracy, and order state correctness, such as order placement, payment, inventory reservation, inventory deduction, cancellation restoration, and payment-success inventory exceptions.
- `P1`: Scenarios that affect external system collaboration and fulfillment experience, such as `WMS/SC2P` synchronization, duplicate messages, out-of-order messages, partial shipment, split shipment, and return-based inventory restoration.
- `P2`: Enhancement scenarios, including non-core boundaries, observability, security, recovery drills, and long-term stability.

## 2. Trade-off Principles

The primary focus is to ensure correctness of the main transaction flow and inventory data before covering complex exceptions and quality attributes. For distributed synchronization flows, eventual consistency is acceptable in some stages, but reconciliation, alerting, compensation, and manual repair capabilities must be available.

The overall strategy is:

1. Verify `P0` flows first, including order placement, payment, inventory reservation/deduction, and cancellation restoration, to prevent overselling, negative inventory, duplicate deduction, and incorrect order states.
2. Verify `P1` scenarios such as `WMS/SC2P` synchronization, duplicate messages, out-of-order messages, partial shipment, and return-based restoration to ensure cross-system eventual consistency.
3. Supplement quality validation under the `Q` layer, including performance, reliability, observability, security, and recoverability, to control release risks.

## 3. Key Focus Areas

The most critical risk in this exam is inventory synchronization consistency. Therefore, the test design should focus on:

- Inventory reservation success/failure
- Inventory deduction after successful payment
- Inventory release after order cancellation
- Inventory restoration after return inbound confirmation
- Idempotency for duplicate messages
- State-machine protection for out-of-order messages
- Reconciliation and compensation for cross-system inventory differences

## 4. Release Decision

Before release, all `P0` test cases must pass, no critical inventory consistency defects should remain, reconciliation and compensation mechanisms must be available, and performance metrics, monitoring, and alerts must satisfy release requirements.
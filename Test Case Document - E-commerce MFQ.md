# Test Case Document - E-commerce System (MFQ)

## 1. Document Scope

This document defines test cases for an e-commerce system based on the `MFQ (Models - Functional - Quality)` framework. It does not include the `Strategy Note`.

The system scope includes:

- Product: `SPU/SKU`
- Inventory: `available`, `reserved`, `sold`
- Cart
- Order lifecycle: place, pay, cancel, ship, sign, return
- External synchronization: `WMS/SC2P`

---

# M - Models

## M1. End-to-End Business Flow Model

```text
Browse Product
  -> Add to Cart
  -> Place Order
  -> Reserve Inventory
  -> Pay Order
  -> Deduct Inventory
  -> Sync Shipment to WMS/SC2P
  -> Ship Order
  -> Sign Order
  -> Return / Refund
  -> Restore Inventory if applicable
```

| ID | Model Area | Test Point | Priority | Expected Result |
|---|---|---|---|---|
| `M-001` | Business flow | Validate complete order flow from product browsing to signing | P0 | Main order flow is clear and executable |
| `M-002` | Business flow | Validate return flow after signing | P1 | Return flow can trigger refund and inventory restoration |
| `M-003` | Business flow | Validate cancellation before payment | P0 | Order is cancelled and reserved inventory is released |
| `M-004` | Business flow | Validate partial shipment flow | P1 | Order supports partial shipment and correct item-level status |

## M2. Order State Machine

### Order States

| State | Description |
|---|---|
| `INIT` | Order initialization |
| `PENDING_PAYMENT` | Waiting for payment |
| `PAID` | Payment completed |
| `CANCELLED` | Order cancelled |
| `WAIT_SHIP` | Waiting for shipment |
| `PARTIAL_SHIPPED` | Partially shipped |
| `SHIPPED` | Fully shipped |
| `SIGNED` | User signed/received goods |
| `RETURNING` | Return in progress |
| `RETURNED` | Returned completed |
| `CLOSED` | Order closed |

### Order State Machine Test Cases

| ID | Scenario | Priority | Steps | Expected Result |
|---|---|---|---|---|
| `M-OS-001` | `INIT -> PENDING_PAYMENT` | P0 | Place an order with sufficient inventory | Order is created and status becomes `PENDING_PAYMENT` |
| `M-OS-002` | `PENDING_PAYMENT -> PAID` | P0 | Complete payment successfully | Order status becomes `PAID` |
| `M-OS-003` | `PENDING_PAYMENT -> CANCELLED` | P0 | Cancel unpaid order | Order status becomes `CANCELLED`; reserved inventory is released |
| `M-OS-004` | `PAID -> WAIT_SHIP` | P0 | Generate shipment order after payment | Order status becomes `WAIT_SHIP` |
| `M-OS-005` | `WAIT_SHIP -> PARTIAL_SHIPPED` | P1 | Ship only part of order items | Order status becomes `PARTIAL_SHIPPED`; item status is correct |
| `M-OS-006` | `WAIT_SHIP/PARTIAL_SHIPPED -> SHIPPED` | P1 | Complete shipment of all items | Order status becomes `SHIPPED` |
| `M-OS-007` | `SHIPPED -> SIGNED` | P1 | Receive sign callback from WMS/logistics | Order status becomes `SIGNED` |
| `M-OS-008` | `SIGNED -> RETURNING -> RETURNED` | P1 | Submit return and confirm inbound return | Order status becomes `RETURNED`; inventory restoration is correct |
| `M-OS-009` | Illegal transition: `CANCELLED -> PAID` | P0 | Send payment callback for cancelled order | System rejects or handles through exception flow; no duplicate inventory change |
| `M-OS-010` | Illegal transition: `SIGNED -> PENDING_PAYMENT` | P0 | Send invalid status update | System rejects status rollback |

## M3. Inventory State Model

### Inventory Fields

| Field | Description |
|---|---|
| `available_qty` | Sellable inventory |
| `reserved_qty` | Reserved inventory for unpaid orders |
| `sold_qty` | Sold inventory after payment |
| `locked_qty` | Optional abnormal locked inventory |
| `version` | Version for optimistic locking |

### Inventory State Transition Test Cases

| ID | Scenario | Priority | Steps | Expected Result |
|---|---|---|---|---|
| `M-INV-001` | Reserve inventory on order creation | P0 | Place order with available stock | `available_qty` decreases; `reserved_qty` increases |
| `M-INV-002` | Deduct inventory after payment | P0 | Pay reserved order | `reserved_qty` decreases; `sold_qty` increases |
| `M-INV-003` | Release inventory after cancellation | P0 | Cancel unpaid order | `reserved_qty` decreases; `available_qty` increases |
| `M-INV-004` | Restore inventory after return | P0 | Complete return inbound | `sold_qty` decreases; `available_qty` increases |
| `M-INV-005` | Prevent negative inventory | P0 | Concurrently order limited stock | No negative `available_qty`, `reserved_qty`, or `sold_qty` |
| `M-INV-006` | Inventory conservation | P0 | Execute order, payment, cancellation, return flows | Total stock remains consistent according to business rules |

## M4. External Interaction Model

```text
Storefront
  <-> Order Service
  <-> Inventory Service
  <-> Payment Service
  <-> WMS/SC2P
  <-> Message Queue
  <-> Reconciliation Job
```

| ID | Interaction | Priority | Steps | Expected Result |
|---|---|---|---|---|
| `M-EXT-001` | Order service calls inventory service | P0 | Place order | Inventory reservation result is returned correctly |
| `M-EXT-002` | Payment callback updates order | P0 | Send valid payment callback | Order status and inventory state are updated correctly |
| `M-EXT-003` | Order syncs shipment to WMS/SC2P | P1 | Pay order and trigger shipment sync | WMS/SC2P receives correct shipment data |
| `M-EXT-004` | WMS/SC2P writes back shipment status | P1 | Send shipment callback | Order shipment status is updated correctly |
| `M-EXT-005` | WMS/SC2P writes back sign status | P1 | Send sign callback | Order status becomes `SIGNED` |
| `M-EXT-006` | Message queue retry | P1 | Simulate message consumption failure | Message is retried and eventually processed or enters DLQ |

## M5. Consistency Boundary Model

| Scenario | Consistency Requirement | Priority | Validation Point |
|---|---|---|---|
| Inventory reservation during order placement | Strong consistency | P0 | No overselling under concurrency |
| Payment amount verification | Strong consistency | P0 | Payment amount must match order amount |
| Payment callback processing | Idempotent + eventual consistency | P0 | Duplicate callback does not duplicate inventory deduction |
| Shipment sync to WMS/SC2P | Eventual consistency | P1 | Failed sync can be retried or compensated |
| Sign callback from WMS/logistics | Eventual consistency | P1 | Delayed callback eventually updates order |
| Cancellation and inventory restoration | Strong or near-strong consistency | P0 | Inventory is restored once and only once |
| Cross-system inventory reconciliation | Eventual consistency + reconciliation | P0 | Differences can be detected and repaired |

---

# F - Functional

## F1. Core Happy Path Coverage

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-HP-001` | Single SKU order flow | P0 | SKU has sufficient stock | Place order -> Pay -> Ship -> Sign | Order completes successfully; inventory is reserved and deducted correctly |
| `F-HP-002` | Multiple SKU order flow | P0 | Multiple SKUs have sufficient stock | Place order with multiple SKUs -> Pay | Each SKU inventory is updated correctly; order amount is correct |
| `F-HP-003` | Add to cart and place order | P1 | SKU is available | Add SKU to cart -> Modify quantity -> Submit order | Order uses final cart quantity and price |
| `F-HP-004` | Payment success generates shipment | P0 | Order is `PENDING_PAYMENT` | Complete payment | Order becomes paid; shipment order is generated |
| `F-HP-005` | Shipment callback updates order | P1 | Order is waiting for shipment | Send WMS shipment callback | Order becomes `SHIPPED` or `PARTIAL_SHIPPED` |
| `F-HP-006` | Sign callback completes order | P1 | Order is shipped | Send sign callback | Order becomes `SIGNED` |
| `F-HP-007` | Return after signing | P1 | Order is signed | Submit return -> WMS confirms inbound | Order becomes returned; inventory is restored by returned quantity |

## F2. Inventory Synchronization Consistency

### F2.1 Reserve Inventory

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-INV-R-001` | Reserve success | P0 | `available_qty >= order_qty` | Place order | `available_qty` decreases; `reserved_qty` increases; order is created |
| `F-INV-R-002` | Reserve failure due to insufficient stock | P0 | `available_qty < order_qty` | Place order | Order creation fails; inventory remains unchanged |
| `F-INV-R-003` | Zero stock order | P0 | `available_qty = 0` | Place order | Order fails with insufficient stock error |
| `F-INV-R-004` | Last stock reservation | P0 | `available_qty = 1` | Place order for 1 item | Only one successful reservation; no negative inventory |
| `F-INV-R-005` | Concurrent reservation | P0 | Limited stock | Multiple users place orders concurrently | Successful order count does not exceed available stock |
| `F-INV-R-006` | Order creation fails after reservation | P0 | Inventory reservation succeeds | Simulate order creation exception | Reserved inventory is released by rollback or compensation |

### F2.2 Deduct Inventory

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-INV-D-001` | Deduct success after payment | P0 | Order is reserved and unpaid | Complete payment | `reserved_qty` decreases; `sold_qty` increases |
| `F-INV-D-002` | Deduct failure after payment | P0 | Payment succeeds | Simulate inventory deduction failure | Order enters exception/compensation state; retry or refund is triggered |
| `F-INV-D-003` | Duplicate payment callback | P0 | Order already paid | Send same callback multiple times | Order and inventory are updated only once |
| `F-INV-D-004` | Payment callback delayed | P1 | Order still valid | Send delayed payment success callback | Order is updated according to state machine; no duplicate deduction |
| `F-INV-D-005` | Payment amount mismatch | P0 | Order amount is fixed | Send callback with wrong amount | Callback is rejected; order and inventory remain unchanged |

### F2.3 Cancel and Restore Inventory

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-INV-C-001` | User cancels unpaid order | P0 | Order is `PENDING_PAYMENT` | Cancel order | Order becomes `CANCELLED`; reserved inventory is released |
| `F-INV-C-002` | Payment timeout cancellation | P0 | Order unpaid and timeout reached | Trigger timeout job | Order becomes `CANCELLED`; reserved inventory is released |
| `F-INV-C-003` | Duplicate cancellation request | P1 | Order already cancelled | Send cancellation request again | Idempotent success; inventory is not released repeatedly |
| `F-INV-C-004` | Cancel paid order | P0 | Order is paid | Request cancellation | System follows refund/after-sales process; no incorrect inventory release |
| `F-INV-C-005` | Cancel and payment callback concurrent | P0 | Order is unpaid | Trigger cancel and payment callback concurrently | Only one final state is accepted; inventory remains consistent |

### F2.4 Return and Inventory Restoration

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-INV-RT-001` | Full return restores inventory | P0 | Order is signed | Submit return -> Confirm inbound | Sold inventory decreases; available inventory increases |
| `F-INV-RT-002` | Partial return restores partial inventory | P1 | Multi-SKU order is signed | Return only part of items | Only returned SKU and quantity are restored |
| `F-INV-RT-003` | Duplicate return inbound callback | P1 | Return already completed | Send same inbound callback again | Inventory is restored once only |
| `F-INV-RT-004` | Return rejected | P1 | Return request submitted | Reject return | Order after-sales status is updated; inventory remains unchanged |

### F2.5 Duplicate and Out-of-Order Message Handling

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-MSG-001` | Duplicate shipment message | P1 | Order is waiting for shipment | Send same shipment callback multiple times | Shipment status is updated once only |
| `F-MSG-002` | Duplicate sign message | P1 | Order is signed | Send same sign callback multiple times | Order remains `SIGNED`; no repeated side effect |
| `F-MSG-003` | Sign message before shipment message | P1 | Order is waiting for shipment | Send sign callback first, then shipment callback | System rejects, stores, or reprocesses by state machine; final state is correct |
| `F-MSG-004` | Cancel message after paid status | P0 | Order is paid | Send delayed cancellation message | System rejects illegal cancellation or enters defined exception flow |
| `F-MSG-005` | Message loss | P1 | WMS already shipped | Drop shipment callback | Reconciliation job detects and repairs status difference |
| `F-MSG-006` | Message retry after timeout | P1 | First consumption fails | Retry same message | Message is eventually processed or enters DLQ with alert |

### F2.6 Reconciliation and Compensation

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-REC-001` | Paid order but inventory not deducted | P0 | Construct inconsistent data | Run reconciliation job | Difference is detected; compensation task is created |
| `F-REC-002` | Inventory deducted but order unpaid | P0 | Construct inconsistent data | Run reconciliation job | Difference is detected; rollback or manual handling is triggered |
| `F-REC-003` | WMS shipped but order not updated | P1 | Construct WMS/order mismatch | Run reconciliation job | Order status is compensated to correct state |
| `F-REC-004` | Repeated compensation job | P1 | Compensation already executed | Run same job again | Result remains unchanged; no duplicate inventory change |
| `F-REC-005` | Compensation failure | P1 | Compensation task exists | Simulate repair failure | Task is retried or enters manual queue with alert |

## F3. Boundary Scenarios

| ID | Scenario | Priority | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| `F-BD-001` | Zero stock | P0 | SKU stock is 0 | Place order | Order fails with stock error |
| `F-BD-002` | High-concurrency flash sale | P0 | Limited stock | Many users place orders concurrently | No overselling; no negative stock |
| `F-BD-003` | Purchase quantity exceeds limit | P1 | Purchase limit is configured | Place order over limit | Request is rejected with clear error code |
| `F-BD-004` | SKU offline | P1 | SKU is removed from sale | Place order | Order fails with product unavailable error |
| `F-BD-005` | Price changed before checkout | P1 | Cart has old price | Submit order | System prompts price change or recalculates using valid price |
| `F-BD-006` | Partial shipment | P1 | Multi-SKU order paid | Ship only part of items | Order becomes `PARTIAL_SHIPPED`; item statuses are correct |
| `F-BD-007` | Split shipment | P1 | Order requires multiple packages | Ship in multiple packages | Package-level and order-level statuses are correct |
| `F-BD-008` | Return after partial shipment | P1 | Some items signed | Return signed items | Only eligible items can be returned |
| `F-BD-009` | Invalid address | P2 | Address is incomplete | Place order | Order fails or prompts user to complete address |
| `F-BD-010` | Duplicate submit order | P0 | Same request is submitted repeatedly | Submit same order request multiple times | Only one valid order is created |

## F4. Critical API Validations

### F4.1 Order API

| ID | Validation | Priority | Input | Expected Result |
|---|---|---|---|---|
| `F-API-O-001` | Missing `user_id` | P0 | Request without user ID | Return parameter error |
| `F-API-O-002` | Invalid `sku_id` | P0 | Non-existing SKU | Return product not found |
| `F-API-O-003` | Invalid quantity | P0 | `quantity <= 0` | Return invalid quantity error |
| `F-API-O-004` | Insufficient stock | P0 | Quantity greater than stock | Return insufficient stock |
| `F-API-O-005` | Duplicate idempotency key | P0 | Same idempotency key submitted twice | Return existing result; no duplicate order |
| `F-API-O-006` | Unauthorized user | P0 | Invalid token | Return authentication error |

### F4.2 Payment Callback API

| ID | Validation | Priority | Input | Expected Result |
|---|---|---|---|---|
| `F-API-P-001` | Invalid signature | P0 | Callback with wrong signature | Reject callback |
| `F-API-P-002` | Unknown payment order | P0 | Payment order not found | Return error and log risk event |
| `F-API-P-003` | Amount mismatch | P0 | Paid amount differs from order amount | Reject callback; no order update |
| `F-API-P-004` | Duplicate callback | P0 | Same callback multiple times | Idempotent success; no duplicate deduction |
| `F-API-P-005` | Callback for cancelled order | P0 | Cancelled order receives paid callback | Trigger exception/refund process |

### F4.3 WMS/SC2P Callback API

| ID | Validation | Priority | Input | Expected Result |
|---|---|---|---|---|
| `F-API-W-001` | Unknown shipment order | P1 | Callback with invalid shipment ID | Reject and alert |
| `F-API-W-002` | SKU mismatch | P1 | Callback SKU differs from order SKU | Reject and enter exception queue |
| `F-API-W-003` | Quantity mismatch | P1 | Callback quantity exceeds order quantity | Reject and alert |
| `F-API-W-004` | Duplicate callback | P1 | Same shipment callback repeated | Idempotent success |
| `F-API-W-005` | Out-of-order callback | P1 | Sign callback before shipment callback | Reject, cache, or handle according to state machine |
| `F-API-W-006` | Invalid callback status | P1 | Unknown status value | Return validation error |

## F5. Exception Handling and Compensation

| ID | Exception Scenario | Priority | Expected Handling | Expected Result |
|---|---|---|---|---|
| `F-EX-001` | Inventory reserved but order creation fails | P0 | Rollback or compensation releases inventory | Inventory returns to original state |
| `F-EX-002` | Order created but inventory reservation fails | P0 | Close order or reject creation | No payable order is generated |
| `F-EX-003` | Payment succeeds but order update fails | P0 | Payment callback retry and reconciliation | Order eventually becomes paid or refund is triggered |
| `F-EX-004` | Payment succeeds but inventory deduction fails | P0 | Retry deduction; if still failed, refund/manual repair | Inventory and order eventually consistent |
| `F-EX-005` | WMS/SC2P unavailable | P1 | Retry, circuit breaker, manual handling | Order remains traceable and can be recovered |
| `F-EX-006` | Message consumption fails repeatedly | P1 | Retry then move to DLQ | Alert is triggered and manual repair is possible |
| `F-EX-007` | Reconciliation job finds inventory difference | P0 | Generate compensation task | Difference is repaired or escalated |
| `F-EX-008` | Compensation job fails | P1 | Retry and create manual ticket | Failure is visible and traceable |

---

# Q - Quality

## Q1. Performance Test Cases

| ID | Scenario | Priority | Target | Expected Result |
|---|---|---|---|---|
| `Q-PERF-001` | Order API concurrency | P0 | Example: `1000 QPS` | Error rate meets target; no overselling |
| `Q-PERF-002` | Inventory deduction latency | P0 | Example: `P95 < 200ms`, `P99 < 500ms` | Latency meets target |
| `Q-PERF-003` | Payment callback throughput | P0 | Peak callback traffic | Callback processing remains stable |
| `Q-PERF-004` | Flash sale pressure | P0 | High concurrency with limited stock | Successful orders do not exceed stock |
| `Q-PERF-005` | MQ backlog recovery | P1 | Accumulated messages | System consumes backlog within target time |

## Q2. Reliability Test Cases

| ID | Scenario | Priority | Steps | Expected Result |
|---|---|---|---|---|
| `Q-REL-001` | Retry on payment callback failure | P0 | Simulate callback processing failure | Callback is retried and eventually succeeds |
| `Q-REL-002` | Retry on WMS sync failure | P1 | Simulate WMS API failure | Sync is retried or compensated |
| `Q-REL-003` | Timeout handling | P1 | Simulate external API timeout | System does not hang; exception is recorded |
| `Q-REL-004` | Circuit breaker | P1 | Make WMS continuously fail | Circuit breaker protects main system |
| `Q-REL-005` | Dead letter queue | P1 | Make message fail repeatedly | Message enters DLQ and alert is sent |
| `Q-REL-006` | Idempotent compensation | P0 | Execute same compensation multiple times | Final data remains correct |

## Q3. Observability Test Cases

| ID | Scenario | Priority | Validation | Expected Result |
|---|---|---|---|---|
| `Q-OBS-001` | Order trace logging | P0 | Check logs for order flow | Logs contain order ID, SKU, inventory operation, trace ID |
| `Q-OBS-002` | Inventory difference metric | P0 | Create inventory mismatch | Metric records inventory difference |
| `Q-OBS-003` | Message backlog alert | P1 | Create MQ backlog | Alert is triggered |
| `Q-OBS-004` | Stuck order alert | P0 | Create paid order not shipped for long time | Alert is triggered |
| `Q-OBS-005` | Compensation failure alert | P1 | Make compensation fail | Alert and manual ticket are generated |
| `Q-OBS-006` | Reconciliation report | P1 | Run reconciliation job | Difference report is generated |

## Q4. Security Test Cases

| ID | Scenario | Priority | Steps | Expected Result |
|---|---|---|---|---|
| `Q-SEC-001` | User order permission | P0 | User A accesses User B's order | Access is denied |
| `Q-SEC-002` | Admin permission boundary | P1 | Low-privilege user modifies order | Operation is denied |
| `Q-SEC-003` | Payment callback signature | P0 | Send callback without valid signature | Callback is rejected |
| `Q-SEC-004` | WMS callback token | P1 | Send callback with invalid token | Callback is rejected |
| `Q-SEC-005` | Sensitive data masking | P1 | Check logs and pages | Phone, address, payment data are masked |
| `Q-SEC-006` | Replay attack | P1 | Reuse old signed request | Request is rejected by timestamp/nonce/idempotency rule |

## Q5. Recoverability Test Cases

| ID | Scenario | Priority | Steps | Expected Result |
|---|---|---|---|---|
| `Q-REC-001` | Inventory service unavailable | P0 | Stop inventory service during order placement | Order fails safely; no incorrect inventory data |
| `Q-REC-002` | MQ outage and recovery | P1 | Stop and restart MQ | Messages are not lost; backlog is consumed |
| `Q-REC-003` | WMS/SC2P outage | P1 | Make WMS unavailable | Orders remain pending shipment and are retried/compensated |
| `Q-REC-004` | Data repair process | P0 | Create inconsistent order/inventory data | Repair process fixes data with audit records |
| `Q-REC-005` | Rollback after bad release | P0 | Simulate release failure | System can roll back; data repair plan is available |

---

# Release Entry Criteria

| ID | Criteria | Required |
|---|---|---|
| `RE-001` | Core requirements, order state machine, inventory rules are reviewed and approved | Yes |
| `RE-002` | Order, payment, inventory, WMS/SC2P API documents are frozen | Yes |
| `RE-003` | Test environment and test data are ready | Yes |
| `RE-004` | Payment sandbox and WMS/SC2P mock are available | Yes |
| `RE-005` | Smoke test for order, payment, shipment, sign, return passes | Yes |
| `RE-006` | Logs, metrics, alerts, and trace IDs are available in test environment | Yes |
| `RE-007` | Reconciliation and compensation jobs can be tested | Yes |
| `RE-008` | Rollback and emergency contact plan are ready | Yes |

# Release Exit Criteria

| ID | Criteria | Required |
|---|---|---|
| `RX-001` | All `P0` test cases pass | Yes |
| `RX-002` | No open blocker or critical defects | Yes |
| `RX-003` | Inventory consistency test passes with no overselling, negative stock, duplicate deduction, or duplicate restoration | Yes |
| `RX-004` | Payment callback, WMS callback, message consumption, and compensation are idempotent | Yes |
| `RX-005` | Performance targets for concurrency, latency, throughput, and error rate are met | Yes |
| `RX-006` | Monitoring and alerts are validated | Yes |
| `RX-007` | Reconciliation and data repair process are verified | Yes |
| `RX-008` | Rollback plan is verified | Yes |
| `RX-009` | Business, development, QA, and operations teams approve release risk | Yes |

---

# Test Case Tree

```text
E-commerce System Test Case Document
├── M - Models
│   ├── End-to-End Business Flow Model
│   ├── Order State Machine
│   ├── Inventory State Model
│   ├── External Interaction Model
│   └── Consistency Boundary Model
├── F - Functional
│   ├── Core Happy Path
│   ├── Inventory Synchronization Consistency
│   │   ├── Reserve Success / Failure
│   │   ├── Deduct Success / Failure
│   │   ├── Cancel and Restore
│   │   ├── Return and Inventory Restoration
│   │   ├── Duplicate Message Handling
│   │   ├── Out-of-Order Message Handling
│   │   └── Reconciliation and Compensation
│   ├── Boundary Scenarios
│   ├── Critical API Validations
│   │   ├── Order API
│   │   ├── Payment Callback API
│   │   └── WMS/SC2P Callback API
│   └── Exception Handling and Compensation
└── Q - Quality
    ├── Performance
    ├── Reliability
    ├── Observability
    ├── Security
    └── Recoverability
```

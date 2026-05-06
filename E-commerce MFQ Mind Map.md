# E-commerce System Test Plan - MFQ Mind Map

## M - Models

### End-to-End Business Flow Model

- Browse product
- Add to cart
- Place order
- Reserve inventory
- Pay order
- Deduct inventory
- Sync shipment to `WMS/SC2P`
- Ship order
- Sign order
- Return / refund
- Restore inventory if applicable

### Order State Machine

- `INIT`
  - Place order successfully -> `PENDING_PAYMENT`
  - Place order failed -> `CLOSED`
- `PENDING_PAYMENT`
  - Payment success -> `PAID`
  - User cancellation -> `CANCELLED`
  - Payment timeout -> `CANCELLED`
- `PAID`
  - Shipment order created -> `WAIT_SHIP`
  - Cancellation request -> Refund / after-sales flow
- `WAIT_SHIP`
  - Partial shipment -> `PARTIAL_SHIPPED`
  - Full shipment -> `SHIPPED`
- `PARTIAL_SHIPPED`
  - Remaining items shipped -> `SHIPPED`
- `SHIPPED`
  - Sign callback -> `SIGNED`
- `SIGNED`
  - Return request -> `RETURNING`
- `RETURNING`
  - Return inbound confirmed -> `RETURNED`
- Illegal transitions
  - `CANCELLED -> PAID`
  - `SIGNED -> PENDING_PAYMENT`
  - `RETURNED -> SHIPPED`
  - Direct shipment before payment

### Inventory State Model

- Inventory fields
  - `available_qty`
  - `reserved_qty`
  - `sold_qty`
  - `locked_qty`
  - `version`
- Order placement
  - `available_qty -= order_qty`
  - `reserved_qty += order_qty`
- Payment success
  - `reserved_qty -= order_qty`
  - `sold_qty += order_qty`
- Order cancellation before payment
  - `reserved_qty -= order_qty`
  - `available_qty += order_qty`
- Return inbound confirmation
  - `sold_qty -= return_qty`
  - `available_qty += return_qty`
- Constraints
  - No negative inventory
  - Inventory operation must be idempotent
  - Total stock should remain consistent according to business rules

### External Interaction Model

- Storefront
  - Submit order
  - View order status
  - Apply for return
- Order Service
  - Create order
  - Manage order state
  - Trigger shipment
- Inventory Service
  - Reserve inventory
  - Deduct inventory
  - Release inventory
  - Restore inventory
- Payment Service
  - Payment processing
  - Payment callback
  - Refund handling
- `WMS/SC2P`
  - Receive shipment order
  - Write back shipment status
  - Write back sign status
  - Confirm return inbound
- Message Queue
  - Async shipment sync
  - Callback consumption
  - Retry and dead-letter handling
- Reconciliation Job
  - Order-payment reconciliation
  - Order-inventory reconciliation
  - Order-WMS reconciliation

### Consistency Boundaries

- Strong consistency
  - Inventory reservation during order placement
  - Payment amount verification
  - Prevention of overselling
- Idempotent + eventual consistency
  - Payment callback processing
  - Duplicate callback handling
  - Message consumption
- Eventual consistency
  - Shipment sync to `WMS/SC2P`
  - Shipment callback
  - Sign callback
  - Return inbound callback
- Reconciliation points
  - Paid order but inventory not deducted
  - Inventory deducted but order unpaid
  - WMS shipped but order not updated
  - Inventory difference between systems

---

## F - Functional

### Core Happy Path Coverage

- Single SKU order flow
  - Place order
  - Pay order
  - Ship order
  - Sign order
  - Expected: order completes and inventory is deducted correctly
- Multiple SKU order flow
  - Place order with multiple SKUs
  - Pay order
  - Expected: each SKU inventory is updated correctly
- Cart flow
  - Add to cart
  - Modify quantity
  - Submit order
  - Expected: order uses final cart quantity and valid price
- Shipment flow
  - Payment success
  - Shipment order generated
  - WMS shipment callback received
  - Expected: order status becomes `SHIPPED` or `PARTIAL_SHIPPED`
- Return flow
  - Signed order
  - Return request
  - Return inbound confirmation
  - Expected: inventory is restored according to returned quantity

### Inventory Synchronization Consistency

#### Reserve Inventory

- Reserve success
  - Condition: `available_qty >= order_qty`
  - Expected: available decreases, reserved increases
- Reserve failure
  - Condition: insufficient stock
  - Expected: order creation fails and inventory remains unchanged
- Zero stock
  - Condition: `available_qty = 0`
  - Expected: order fails with stock error
- Last stock reservation
  - Condition: only one item left
  - Expected: only one order succeeds
- Concurrent reservation
  - Condition: multiple users order limited stock
  - Expected: no overselling or negative inventory
- Order creation failure after reservation
  - Expected: reserved inventory is released by rollback or compensation

#### Deduct Inventory

- Deduct success after payment
  - Expected: reserved decreases and sold increases
- Deduct failure after payment
  - Expected: retry, compensation, refund, or manual repair is triggered
- Duplicate payment callback
  - Expected: order and inventory are updated only once
- Delayed payment callback
  - Expected: handled according to order state machine
- Payment amount mismatch
  - Expected: callback is rejected and inventory remains unchanged

#### Cancel and Restore

- User cancels unpaid order
  - Expected: reserved inventory is released
- Payment timeout cancellation
  - Expected: order is cancelled and inventory is released
- Duplicate cancellation
  - Expected: idempotent success; inventory is not restored repeatedly
- Cancel paid order
  - Expected: follows refund / after-sales process
- Cancellation and payment callback concurrency
  - Expected: only one final state is accepted and inventory remains consistent

#### Return and Stock Restoration

- Full return
  - Expected: full returned quantity is restored
- Partial return
  - Expected: only returned SKU and quantity are restored
- Duplicate return inbound callback
  - Expected: inventory is restored once only
- Return rejected
  - Expected: after-sales status is updated and inventory remains unchanged

#### Duplicate and Out-of-Order Messages

- Duplicate shipment message
  - Expected: shipment status is updated once only
- Duplicate sign message
  - Expected: no repeated side effect
- Sign message before shipment message
  - Expected: reject, cache, or reprocess according to state machine
- Delayed cancellation after payment
  - Expected: reject illegal cancellation or enter exception flow
- Message loss
  - Expected: reconciliation job detects and repairs difference
- Message retry after timeout
  - Expected: eventually processed or moved to DLQ with alert

#### Reconciliation and Compensation

- Paid order but inventory not deducted
  - Expected: reconciliation detects difference and creates compensation task
- Inventory deducted but order unpaid
  - Expected: rollback or manual handling is triggered
- WMS shipped but order not updated
  - Expected: order status is compensated
- Repeated compensation job
  - Expected: no duplicate inventory change
- Compensation failure
  - Expected: retry or manual queue with alert

### Boundary Scenarios

- Zero stock order
- High-concurrency flash sale
- Purchase quantity exceeds limit
- SKU offline
- Price changed before checkout
- Partial shipment
- Split shipment
- Return after partial shipment
- Invalid address
- Duplicate order submission

### Critical API Validations

#### Order API

- Missing `user_id`
- Invalid `sku_id`
- Invalid quantity
- Insufficient stock
- Duplicate idempotency key
- Unauthorized user

#### Payment Callback API

- Invalid signature
- Unknown payment order
- Amount mismatch
- Duplicate callback
- Callback for cancelled order

#### `WMS/SC2P` Callback API

- Unknown shipment order
- SKU mismatch
- Quantity mismatch
- Duplicate callback
- Out-of-order callback
- Invalid callback status

### Exception Handling and Compensation

- Inventory reserved but order creation fails
  - Rollback or compensation releases inventory
- Order created but inventory reservation fails
  - Close order or reject order creation
- Payment succeeds but order update fails
  - Payment callback retry and reconciliation
- Payment succeeds but inventory deduction fails
  - Retry deduction; refund or manual repair if needed
- `WMS/SC2P` unavailable
  - Retry, circuit breaker, manual handling
- Message consumption fails repeatedly
  - Retry, dead-letter queue, alert
- Reconciliation job finds inventory difference
  - Generate compensation task
- Compensation job fails
  - Retry and create manual ticket

---

## Q - Quality

### Performance

- Order API concurrency
  - Target example: `1000 QPS`
  - Expected: error rate meets target and no overselling
- Inventory deduction latency
  - Target example: `P95 < 200ms`, `P99 < 500ms`
  - Expected: latency meets target
- Payment callback throughput
  - Expected: stable processing under peak callback traffic
- Flash sale pressure
  - Expected: successful order count does not exceed stock
- MQ backlog recovery
  - Expected: backlog is consumed within target time

### Reliability

- Retry on payment callback failure
- Retry on `WMS/SC2P` sync failure
- External API timeout handling
- Circuit breaker for unstable external services
- Dead-letter queue for repeatedly failed messages
- Idempotent compensation jobs

### Observability

- Logs
  - Order ID
  - SKU ID
  - Inventory operation type
  - Idempotency key
  - External request ID
  - Trace ID
- Metrics
  - Order success rate
  - Payment success rate
  - Inventory reservation failure rate
  - Inventory deduction failure rate
  - Inventory difference ratio
  - Message backlog
- Alerts
  - Inventory difference exceeds threshold
  - Paid order not updated
  - Message backlog exceeds threshold
  - Order stuck for too long
  - Compensation failure
- Reports
  - Order-payment reconciliation report
  - Order-inventory reconciliation report
  - Order-WMS reconciliation report

### Security

- User authentication
- User order permission boundary
- Admin permission boundary
- Payment callback signature verification
- `WMS/SC2P` callback token verification
- Anti-replay protection with timestamp, nonce, and idempotency key
- Sensitive data masking
  - Phone number
  - Address
  - Payment information
- Injection protection for request fields

### Recoverability

- Inventory service unavailable
  - Expected: order fails safely and no incorrect inventory data is produced
- MQ outage and recovery
  - Expected: messages are not lost and backlog can be consumed
- `WMS/SC2P` outage
  - Expected: orders remain traceable and can be retried or compensated
- Data repair process
  - Expected: inconsistent data can be repaired with audit records
- Bad release rollback
  - Expected: system can roll back and data repair plan is available

---

## Release Entry Criteria

- Core requirements are reviewed and approved
- Order state machine is reviewed and approved
- Inventory rules are reviewed and approved
- Order, payment, inventory, and `WMS/SC2P` API documents are frozen
- Test environment and test data are ready
- Payment sandbox is available
- `WMS/SC2P` mock or test environment is available
- Smoke test for order, payment, shipment, sign, and return passes
- Logs, metrics, alerts, and trace IDs are available
- Reconciliation and compensation jobs can be tested
- Rollback plan and emergency contacts are ready

---

## Release Exit Criteria

- All `P0` test cases pass
- No open blocker or critical defects
- Inventory consistency tests pass
  - No overselling
  - No negative stock
  - No duplicate deduction
  - No duplicate restoration
- Payment callback, `WMS/SC2P` callback, message consumption, and compensation are idempotent
- Performance targets are met
  - Concurrency
  - Latency
  - Throughput
  - Error rate
- Monitoring and alerts are validated
- Reconciliation and data repair processes are verified
- Rollback plan is verified
- Business, development, QA, and operations teams approve the release risk

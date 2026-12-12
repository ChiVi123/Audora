---
document_id: AUDORA-FR
title: Functional Requirements
version: 0.3.0
status: draft
phase: 2.2.1
last_updated: 2026-12-12
---

# AUDORA — Functional Requirements

## 1. System Actors & Roles

**Section status: APPROVED, with checkout policy updated by DEC-006**

### 1.1 Actors

| ID | Actor | Type |
|---|---|---|
| ACT-01 | Guest | Human |
| ACT-02 | Customer | Human |
| ACT-03 | Admin | Human |
| ACT-04 | Payment Gateway | External System |
| ACT-05 | Shipping Provider | External System |
| ACT-06 | AUDORA System | Internal System |

### 1.2 Guest

An unauthenticated visitor.

Permissions:
- Browse products and categories.
- Search, filter and sort products.
- View product details and specifications.
- Compare products.
- Access audio guides and knowledge base.
- Manage a session-based Guest Cart.
- Register or sign in.

Restrictions:
- Must authenticate as a Customer before checkout or order placement.
- Cannot access authenticated customer profile, order history, or private resources.
- Cannot access administrative functions.

The Guest Cart is session-based and is not a persistent customer cart.

### 1.3 Customer

An authenticated registered user.

Permissions:
- All Guest browsing capabilities.
- Manage personal profile.
- Manage a persistent Customer Cart.
- Checkout and place orders.
- Complete payment.
- View personal order history.
- Track personal orders.

Data access must be restricted to resources belonging to the authenticated customer.

### 1.4 Admin

The MVP supports one Admin role.

Permissions:
- Manage products.
- Manage categories.
- Manage product specifications.
- Manage inventory.
- Manage orders.
- Monitor payment status.
- Manually update shipping status.
- Manage buying guides and audio knowledge content.

Admin access must be enforced by the Backend.

Admin accounts cannot be registered publicly. Account provisioning must follow a controlled administrative process.

### 1.5 External Actors

**Payment Gateway**
- Receive payment requests.
- Process Sandbox transactions.
- Return transaction results.
- Send callbacks/webhooks.
- Provide transaction information for reconciliation where supported.

**Shipping Provider**
- No mandatory API integration in MVP.
- Shipping updates are handled manually by Admin.
- AUDORA maintains shipping status internally.

### 1.6 Internal Actor

**AUDORA System**
- Authentication and authorization.
- Order validation and creation.
- Order lifecycle management.
- Payment lifecycle management.
- Payment callback verification.
- Duplicate transaction prevention.
- Order and payment consistency.
- Inventory reservation and release.
- Business rule enforcement.

## 2. Role & Permission Matrix

| Capability | Guest | Customer | Admin |
|---|---|---|---|
| Browse products | Yes | Yes | Yes |
| Search and filter | Yes | Yes | Yes |
| Compare products | Yes | Yes | Yes |
| View audio guides | Yes | Yes | Yes |
| Manage profile | No | Yes | No |
| Manage cart | Session cart | Persistent cart | No |
| Checkout | No | Yes | No |
| View order history | No | Own orders | Yes |
| Manage products | No | No | Yes |
| Manage categories | No | No | Yes |
| Manage inventory | No | No | Yes |
| Manage orders | No | No | Yes |
| Update shipping status | No | No | Yes |

External integrations must use restricted integration endpoints. They must not have unrestricted database access.

## 3. Decisions

| Decision ID | Decision | Status | Notes |
|---|---|---|---|
| DEC-001 | Guest Checkout enabled | Superseded | Replaced by DEC-006 |
| DEC-002 | Single Admin role in MVP | Approved | |
| DEC-003 | Manual shipping management | Approved | |
| DEC-004 | Restricted Admin provisioning | Approved | |
| DEC-005 | SoT managed in repository using Git | Approved | |
| DEC-006 | Only authenticated Customers may checkout and place orders | Approved | Replaces DEC-001; Guest must register or sign in |

## 4. Business Constraints

1. Only authenticated Customers may checkout and place orders.
2. Guest users may browse and maintain a session-based Guest Cart but cannot create orders.
3. Customer Carts are persistent and associated with the authenticated Customer.
4. After successful authentication, Guest Cart contents are merged into the Customer Cart.
5. Cart merge sums quantities for matching product and variant lines, subject to stock and quantity-limit validation.
6. If a merge would exceed available stock or a quantity limit, the system must report the conflict and require Customer adjustment; it must not silently discard cart lines.
7. The Guest Cart is cleared only after the merge succeeds.
8. Each Order must retain sufficient immutable product, price, customer, and shipping snapshots for subsequent processing.
9. Customers can only access their own private resources and orders.
10. Admin privileges must be enforced on the Backend.
11. Admin registration must not be publicly available.
12. Shipping status is maintained and updated by Admin in MVP.
13. Payment Gateway communication must use verified integration mechanisms.
14. External actors cannot directly modify internal application data.
15. Order creation and inventory reservation must preserve transactional consistency.
16. Place Order requests must be idempotent to prevent duplicate orders.
17. Payment status must not be inferred solely from a frontend redirect.

## 5. Use Cases

### UC-01 — Place Order

**Status: DRAFT — NOT APPROVED**

| Attribute | Value |
|---|---|
| Primary Actor | ACT-02 Customer |
| Supporting Actor | ACT-06 AUDORA System |
| Related Use Case | UC-02 Initiate & Process Payment |
| Priority | Critical |
| Goal | Create a valid order from the authenticated Customer's cart, preserve checkout-time snapshots, and reserve inventory |

#### 5.1 Preconditions

1. Customer is authenticated and the session is valid.
2. Customer Cart is not empty.
3. Cart products are valid and sellable.
4. Product pricing and inventory data are available.
5. Customer can provide valid recipient and shipping information.

#### 5.2 Trigger

Customer selects **Proceed to Checkout**.

#### 5.3 Main Success Flow

1. Customer starts checkout.
2. System authenticates the Customer and authorizes access to the Customer Cart.
3. System retrieves the persistent Customer Cart.
4. System validates cart lines and product sellability.
5. System retrieves current prices and available inventory from trusted backend data.
6. System calculates and displays the order summary.
7. Customer provides or confirms recipient and shipping details.
8. Customer confirms Place Order.
9. System revalidates cart version, product status, prices, quantity limits, and inventory.
10. System recalculates all amounts on the Backend.
11. System creates immutable snapshots for product identity, price, customer/recipient, and shipping details.
12. System creates the Order and Order Items and reserves inventory within a transactionally consistent operation.
13. System sets the initial Order status to PENDING_PAYMENT.
14. System commits the operation and returns the Order ID and confirmation.
15. Customer proceeds to UC-02 to initiate payment.

UC-01 ends after successful order creation. Payment Gateway interaction is specified in UC-02.

#### 5.4 Alternative Flows

- **AF-01 Guest checkout attempt:** Require registration or sign-in; do not create an Order.
- **AF-02 Guest Cart merge:** After authentication, merge Guest Cart into Customer Cart. Matching product and variant lines have their quantities summed. Validate stock and quantity limits. Clear the Guest Cart only after successful merge.
- **AF-03 Empty cart:** Prevent checkout and direct Customer back to product discovery.
- **AF-04 Product unavailable:** Identify affected lines and require Customer to update the cart.
- **AF-05 Price changed:** Recalculate and display the new amount; require Customer confirmation before order creation.
- **AF-06 Insufficient stock:** Report available quantity and require Customer adjustment.
- **AF-07 Invalid shipping details:** Return field-level validation errors.
- **AF-08 Cart changed during checkout:** Detect the cart version change, refresh the summary, and require reconfirmation.
- **AF-09 Duplicate submission:** Use an idempotency key so retries do not create duplicate orders.
- **AF-10 Reservation failure:** Roll back order creation and report that the order could not be placed.

#### 5.5 Exception Flows

- Database or transaction failure: roll back order and reservation changes.
- Concurrent checkout: enforce atomic inventory reservation; available inventory must not become negative.
- Client disconnect after successful creation: allow the Customer to retrieve the result without creating a duplicate.
- Authentication expiry: require re-authentication and revalidate checkout data.
- Late payment callback after reservation expiry: reconcile the actual payment status before applying order or inventory changes.

#### 5.6 Business Rules

| Rule ID | Rule |
|---|---|
| BR-ORD-001 | Only authenticated Customers may place orders. |
| BR-ORD-002 | Every Order belongs to one Customer. |
| BR-ORD-003 | Cart must contain at least one valid, sellable item. |
| BR-ORD-004 | Product prices are retrieved and validated by the Backend. |
| BR-ORD-005 | Order totals are calculated by the Backend; client totals are untrusted. |
| BR-ORD-006 | Ordered quantity must not exceed available inventory or configured limits. |
| BR-ORD-007 | Order Items preserve immutable product and price snapshots. |
| BR-ORD-008 | Order creation and inventory reservation must remain consistent. |
| BR-ORD-009 | Place Order supports idempotent request handling. |
| BR-ORD-010 | Later Product or profile edits must not mutate an existing Order snapshot. |
| BR-ORD-011 | Customers may access only their own Orders. |
| BR-ORD-012 | Initial Order status is PENDING_PAYMENT. |
| BR-ORD-013 | Frontend redirect alone cannot establish successful payment. |
| BR-ORD-014 | Guest Cart is session-based and non-persistent. |
| BR-ORD-015 | Customer Cart is persistent and account-associated. |
| BR-ORD-016 | Cart merge sums matching product and variant quantities, subject to validation. |
| BR-ORD-017 | Inventory reservation TTL is configurable; default is 15 minutes via INVENTORY_RESERVATION_TTL_MINUTES. |
| BR-ORD-018 | Cart merge conflicts are reported; lines are not silently discarded. |
| BR-ORD-019 | Guest Cart is cleared only after successful merge. |
| BR-ORD-020 | Expired reservations enter the Order/Payment lifecycle; payment status must be verified before inventory is released. |

#### 5.7 Inventory Reservation Policy

- Default reservation TTL: 15 minutes.
- Configuration key: `INVENTORY_RESERVATION_TTL_MINUTES`.
- The TTL is measured from reservation creation.
- The TTL is configurable per deployment environment; it is not hard-coded into business logic.
- Reservation creation must be atomic with the order-creation operation.
- Expiry does not, by itself, prove that payment failed.
- Before releasing inventory, the system must verify payment status through a trusted backend mechanism and account for delayed gateway callbacks.
- Reservation state transitions and reconciliation details will be specified with the Order and Payment lifecycle requirements.

#### 5.8 Snapshot Scope

At successful order creation, persist immutable checkout-time snapshots for:

- **Product:** product identifier, SKU, product name, selected variant and relevant identifying attributes.
- **Price:** unit price, quantity, discount allocation, line subtotal and order totals.
- **Customer:** customer identifier and relevant buyer/recipient contact details as confirmed at checkout.
- **Shipping:** recipient, phone number, delivery address and selected delivery details.

The snapshots must remain unchanged if the live Product, Customer profile, or address book is later edited.

#### 5.9 Acceptance Criteria

**AC-01 Authentication required**
```gherkin
Given I am an unauthenticated Guest
When I attempt to proceed to checkout
Then the system requires authentication
And no order is created
```

**AC-02 Successful order creation**
```gherkin
Given I am an authenticated Customer
And my cart contains valid products
And sufficient inventory is available
When I confirm Place Order
Then the system creates an order
And its status is PENDING_PAYMENT
And inventory is reserved
And I receive an order confirmation
```

**AC-03 Price integrity**
```gherkin
Given a product price has changed since I viewed my cart
When I attempt to place an order
Then the system recalculates the order total
And requires my confirmation of the updated amount
```

**AC-04 Inventory concurrency**
```gherkin
Given only one unit of a product is available
And two Customers attempt to purchase that unit concurrently
When both requests are processed
Then no more than one order can reserve the unit
And available inventory never becomes negative
```

**AC-05 Idempotency**
```gherkin
Given I submit a Place Order request
When the same request is retried with the same idempotency key
Then the system does not create a duplicate order
```

**AC-06 Snapshot integrity**
```gherkin
Given an order has been successfully created
When product information or my profile changes
Then the existing order snapshots remain unchanged
```

**AC-07 Authorization**
```gherkin
Given an order belongs to another Customer
When I attempt to access that order
Then the system denies access
```

**AC-08 Transaction consistency**
```gherkin
Given order creation or inventory reservation fails
When the transaction is rolled back
Then no incomplete order or orphan reservation remains
```

**AC-09 Guest Cart merge**
```gherkin
Given I have a Guest Cart
And I sign in to an account with an existing Customer Cart
When the system merges both carts
Then matching product and variant quantities are summed
And stock and quantity limits are validated
And the Guest Cart is cleared only after successful merge
```

#### 5.10 Open Design Details

The following implementation details remain to be specified in the relevant lifecycle or technical design sections:
- Exact Order and Payment state-transition tables.
- Reservation expiry worker/scheduler and retry strategy.
- Reconciliation behavior for delayed or ambiguous gateway responses.
- Detailed database locking or concurrency-control implementation.
- Cart merge response contract and user-interface behavior.

### UC-02 — Initiate & Process Payment

**Status: TO BE SPECIFIED**

UC-02 will define payment initiation, gateway interaction, callback/webhook verification, idempotency, failures, timeouts, reconciliation, and the rules for transitioning Order and Payment states.

## 6. Pending Clarifications

The following details will be addressed in subsequent Functional Requirements:
- Admin account initialization and recovery.
- Detailed Order and Payment state transitions.
- Shipping status definitions and transition rules.
- Payment reconciliation and exception handling.
- Detailed reservation expiry and reconciliation process.

## 7. Change History

| Version | Date | Changes |
|---|---|---|
| 0.1.0 | 2026-12-12 | Initial System Actors & Roles draft |
| 0.2.0 | 2026-12-12 | Approved decisions incorporated; Guest Checkout enabled; manual shipping and restricted Admin provisioning established |
| 0.3.0 | 2026-12-12 | Added UC-01 draft; recorded authenticated checkout decision; defined session Guest Cart, persistent Customer Cart, merge rules, checkout snapshots, and inventory reservation policy |

**Document status:** Draft — Functional Requirements are being developed.

**Section 1 status:** Approved, subject to the recorded decision update in DEC-006.

**UC-01 status:** Draft — not approved.

---
document_id: AUDORA-FR
title: Functional Requirements
version: 0.2.0
status: draft
phase: 2.2.1
last_updated: 2026-12-12
---

# AUDORA — Functional Requirements

## 1. System Actors & Roles

**Section status: APPROVED**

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
- Manage a guest shopping cart.
- Provide checkout and shipping information.
- Place orders without registering an account.
- Register or sign in.

Restrictions:
- Cannot access authenticated customer profile.
- Cannot access authenticated order history.
- Cannot access administrative functions.

### 1.3 Customer

An authenticated registered user.

Permissions:
- All Guest browsing capabilities.
- Manage personal profile.
- Manage shopping cart.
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
- Business rule enforcement.

## 2. Role & Permission Matrix

| Capability | Guest | Customer | Admin |
|---|---|---|---|
| Browse products | Yes | Yes | Yes |
| Search and filter | Yes | Yes | Yes |
| Compare products | Yes | Yes | Yes |
| View audio guides | Yes | Yes | Yes |
| Manage profile | No | Yes | No |
| Manage cart | Yes | Yes | No |
| Checkout | Yes | Yes | No |
| View order history | No | Own orders | Yes |
| Manage products | No | No | Yes |
| Manage categories | No | No | Yes |
| Manage inventory | No | No | Yes |
| Manage orders | No | No | Yes |
| Update shipping status | No | No | Yes |

External integrations must use restricted integration endpoints. They must not have unrestricted database access.

## 3. Approved Decisions

| Decision ID | Decision | Status |
|---|---|---|
| DEC-001 | Guest Checkout enabled | Approved |
| DEC-002 | Single Admin role in MVP | Approved |
| DEC-003 | Manual shipping management | Approved |
| DEC-004 | Restricted Admin provisioning | Approved |
| DEC-005 | SoT managed in repository using Git | Approved |

## 4. Business Constraints

1. Guest Checkout does not require account registration.
2. Guest orders must retain sufficient contact and delivery information for order processing.
3. Guest users cannot access authenticated customer order history.
4. Customers can only access their own private resources.
5. Admin privileges must be enforced on the Backend.
6. Admin registration must not be publicly available.
7. Shipping status is maintained and updated by Admin in MVP.
8. Payment Gateway communication must use verified integration mechanisms.
9. External actors cannot directly modify internal application data.

## 5. Pending Clarifications

The following details will be addressed in subsequent Functional Requirements:

- Guest order lookup and order tracking mechanism.
- Guest cart persistence.
- Guest-to-Customer account association.
- Admin account initialization and recovery.
- Detailed order and payment state transitions.
- Shipping status definitions and transition rules.
- Payment reconciliation and exception handling.

These items do not invalidate the approved decisions above.

## 6. Change History

| Version | Date | Changes |
|---|---|---|
| 0.1.0 | 2026-12-12 | Initial System Actors & Roles draft |
| 0.2.0 | 2026-12-12 | Approved decisions incorporated; Guest Checkout enabled; manual shipping and restricted Admin provisioning established |

**Document status:** Draft — further Functional Requirements are being developed.

**Section 1 status:** Approved.

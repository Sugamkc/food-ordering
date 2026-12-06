# Sequence Diagrams — FoodPal

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12 | Project team | First version, based on the FoodPal UML sequence diagram |

## 1. Purpose
These diagrams show how the parts of FoodPal work together for the main use cases: the Android app (Kotlin), Firebase Authentication and database, Firebase Functions, the Khalti payment gateway, and the Admin Portal (React.js). They are a guide for writing the code and the test cases.

GitHub shows the diagrams automatically. If a viewer does not, paste the diagram text into the Mermaid Live Editor (mermaid.live).

## 2. Diagram List

| Diagram | Covers |
|---|---|
| 3.1 Search food items | Menu search and availability |
| 3.2 Place an order | Order creation, total check, promotional gift |
| 3.3 Pay for an order | Khalti payment, failed payment, cash on delivery |
| 3.4 Verify a merchant | Automatic account check and manual PAN/VAT review |
| 3.5 Prepare and assign delivery | Chef accepts, kitchen states, runner assignment |
| 3.6 Track a delivery | Live GPS location and delivery status |
| 3.7 Chat during delivery | Messages between Customer and Runner |

Not drawn: registration, login, profile, reviews, and notifications.

## 3. Diagrams

### 3.1 Search food items

```mermaid
sequenceDiagram
  actor C as Customer
  participant A as App (Kotlin)
  participant DB as Firebase Auth / DB

  C->>A: Search for food
  A->>DB: Query food items
  alt Items found
    DB-->>A: Matching items
    loop For each item
      A->>A: Check availability and price
    end
    A-->>C: Show results
  else No items or query failed
    DB-->>A: Empty result or error
    A-->>C: Show message
  end
```

### 3.2 Place an order

```mermaid
sequenceDiagram
  actor C as Customer
  participant A as App (Kotlin)
  participant DB as Firebase Auth / DB
  participant F as Firebase Functions
  participant P as Admin Portal

  C->>A: Confirm cart and address
  A->>DB: Create order (placed, payment pending)
  DB->>F: New order event
  F->>DB: Read current food prices
  F->>F: Verify order total
  alt Total is correct
    opt Order qualifies for the Coca-Cola gift
      F->>DB: Add gift to order
    end
    F->>P: Show new order and total
    F-->>A: Order confirmed with total
    A-->>C: Show order summary
  else Total is wrong
    F->>DB: Set order to cancelled
    F-->>A: Order rejected
    A-->>C: Show error
  end
```

### 3.3 Pay for an order

```mermaid
sequenceDiagram
  actor C as Customer
  participant A as App (Kotlin)
  participant F as Firebase Functions
  participant K as Khalti API
  participant DB as Firebase Auth / DB

  C->>A: Choose payment method
  alt Khalti
    A->>F: Initiate payment (orderId)
    F->>K: Initiate with amount in paisa
    K-->>F: pidx and payment URL
    F->>DB: Save pidx
    F-->>A: Payment URL
    A->>K: Open payment page
    C->>K: Complete or cancel payment
    K-->>A: Deep link callback
    A->>F: Verify payment (orderId)
    F->>K: Look up pidx
    K-->>F: Payment status and transaction ID
    alt Completed and amount matches
      F->>DB: Set paid and save transactionId
      F-->>A: Payment successful
    else Failed, cancelled, or still pending
      F->>DB: Keep pending or set failed
      F-->>A: Payment not completed
    end
  else Cash on delivery
    A->>F: Select cash on delivery
    F->>DB: Save method, payment stays pending
    F-->>A: Order accepted
  end
  A-->>C: Show result
```

### 3.4 Verify a merchant

```mermaid
sequenceDiagram
  actor M as Chef / Merchant
  participant F as Firebase Functions
  participant DB as Firebase Auth / DB
  participant P as Admin Portal
  actor AD as Admin

  M->>F: Submit account and PAN/VAT details
  F->>DB: Check account
  alt Account check passes
    F->>DB: Save as waiting for review
    F->>P: Request manual review
    AD->>P: Check PAN/VAT details
    alt Approved
      P->>F: Approve merchant
      F->>DB: Mark merchant verified
      F-->>M: Account approved
    else Rejected
      P->>F: Reject with reason
      F->>DB: Mark merchant rejected
      F-->>M: Show reason
    end
  else Account check fails
    F-->>M: Show error
  end
```

### 3.5 Prepare and assign delivery

```mermaid
sequenceDiagram
  participant F as Firebase Functions
  actor M as Chef / Merchant
  participant DB as Firebase Auth / DB
  actor R as Runner
  participant P as Admin Portal
  participant A as Customer App

  F->>M: Send order (paid or cash on delivery)
  M->>F: Accept order
  F->>DB: Set preparing
  loop Until food is ready
    M->>F: Update kitchen state
    F->>DB: Save state
    DB-->>A: Show progress
  end
  F->>R: Offer delivery
  R->>F: Accept delivery
  F->>DB: Assign runner
  F->>P: Show assigned runner
```

### 3.6 Track a delivery

```mermaid
sequenceDiagram
  actor R as Runner
  participant F as Firebase Functions
  participant DB as Firebase Auth / DB
  participant A as Customer App
  participant P as Admin Portal

  R->>F: Confirm food pick-up
  F->>DB: Set delivering
  loop While delivering
    R->>F: Send GPS location
    F->>F: Reverse geocode
    F->>DB: Save location and address
    DB-->>A: Update map
  end
  R->>F: Confirm delivery
  F->>DB: Set delivered
  DB-->>A: Show delivered
  DB-->>P: Update order state
```

### 3.7 Chat during delivery

```mermaid
sequenceDiagram
  actor C as Customer
  participant A as Customer App
  participant DB as Firebase Auth / DB
  participant RA as Runner App
  actor R as Runner

  loop While the order is active
    C->>A: Type message
    A->>DB: Save message
    DB-->>RA: Deliver message
    RA-->>R: Show message
    R->>RA: Type reply
    RA->>DB: Save reply
    DB-->>A: Deliver reply
    A-->>C: Show reply
  end
```

## 4. Notes for Implementation
- Keep the Khalti secret key only in Firebase Functions, never in the app.
- Do not trust the deep link alone. Mark an order paid only after the server lookup confirms it (diagram 3.3).
- Calculate and check totals on the server (diagram 3.2).
- Each failure branch needs a message on screen and a test case.
- Only the assigned runner may send location and delivery updates. Only the customer and that runner may read their chat.
- The condition for the promotional gift is not yet defined.

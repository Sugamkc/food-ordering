# Database Design — FoodPal

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12 | Project team | First version, based on the FoodPal ER diagram and relational schema |

## 1. Purpose
This document defines how FoodPal, a food ordering app, stores data: collections, fields, relationships, main operations, security rules, indexes, and the plan for loading data. It assumes **Cloud Firestore** with **Firebase Authentication**. Field types, security rules, and indexes are a proposed design and have not been deployed or tested.

## 2. Entity Relationships

```mermaid
erDiagram
  USERS ||--o{ ORDERS : places
  USERS ||--o{ REVIEWS : writes
  USERS ||--o{ NOTIFICATIONS : receives
  ORDERS ||--|{ ORDER_ITEMS : includes
  ORDERS ||--o| REVIEWS : "is reviewed in"
  FOOD_ITEMS ||--o{ ORDER_ITEMS : "is ordered as"
  CATEGORIES |o--o{ FOOD_ITEMS : contains

  USERS {
    string uid PK
    string name
    string email
    string phone
    array savedAddresses
    timestamp createdAt
  }
  ORDERS {
    string orderId PK
    string userId FK
    number totalAmount
    number totalPaisa
    string address
    string paymentMethod
    string paymentStatus
    string orderStatus
    string pidx
    string transactionId
    boolean isFastDelivery
    number deliveryFee
    timestamp timestamp
  }
  ORDER_ITEMS {
    string orderId PK, FK
    string foodId PK, FK
    string title
    number price
    number quantity
  }
  FOOD_ITEMS {
    string foodId PK
    string categoryId FK
    string title
    string description
    number price
    string imagePath
    number starRating
    number prepTime
    boolean isBestFood
    number calorie
  }
  CATEGORIES {
    string categoryId PK
    string name
    string imagePath
  }
  REVIEWS {
    string reviewId PK
    string orderId FK
    string userId FK
    number rating
    string feedbackText
    timestamp timestamp
  }
  NOTIFICATIONS {
    string notificationId PK
    string userId FK
    string title
    string message
    timestamp timestamp
  }
```

## 3. Collections

| Firestore path | Entity | Why this place |
|---|---|---|
| `users/{uid}` | User | `uid` is the Firebase Authentication user ID |
| `users/{uid}/notifications/{notificationId}` | Notification | Private to the user |
| `categories/{categoryId}` | Category | Shared menu data |
| `foodItems/{foodId}` | Food item | Shared menu data |
| `orders/{orderId}` | Order | Top level, so an Admin can list all orders |
| `orders/{orderId}/items/{foodId}` | Order item | Belongs to one order |
| `reviews/{orderId}` | Review | One review per order |

## 4. Data Dictionary

### 4.1 `users/{uid}`
| Field | Type | Description |
|---|---|---|
| uid | string | Same as the document ID |
| name | string | Full name |
| email | string | Email |
| phone | string | Phone number |
| savedAddresses | array of string | Delivery addresses saved by the user |
| createdAt | timestamp | Registration time |

### 4.2 `categories/{categoryId}`
| Field | Type | Description |
|---|---|---|
| categoryId | string | Same as the document ID |
| name | string | Category name |
| imagePath | string | Category image |

### 4.3 `foodItems/{foodId}`
| Field | Type | Description |
|---|---|---|
| foodId | string | Same as the document ID |
| categoryId | string (optional) | Category of the food |
| title | string | Food name |
| description | string | Short description |
| price | number | Current price |
| imagePath | string | Food image |
| starRating | number | Rating shown in the menu |
| prepTime | number | Preparation time in minutes |
| isBestFood | boolean | True if shown as a best food |
| calorie | number | Calories per serving |

### 4.4 `orders/{orderId}`
| Field | Type | Description |
|---|---|---|
| orderId | string | Same as the document ID |
| userId | string | User who placed the order |
| totalAmount | number | Total price, including the delivery fee |
| totalPaisa | number | Total in paisa (totalAmount × 100) |
| address | string | Delivery address at the time of the order |
| paymentMethod | string | For example `cash` or `online` |
| paymentStatus | string | `pending`, `paid`, or `failed` |
| orderStatus | string | `placed`, `preparing`, `delivering`, `delivered`, or `cancelled` |
| pidx | string (optional) | Payment ID from the payment gateway |
| transactionId | string (optional) | Transaction ID after payment |
| isFastDelivery | boolean | True if fast delivery was chosen |
| deliveryFee | number | Delivery charge |
| timestamp | timestamp | Order time |

### 4.5 `orders/{orderId}/items/{foodId}`
| Field | Type | Description |
|---|---|---|
| orderId | string | Parent order |
| foodId | string | Ordered food (also the document ID) |
| title | string | Food name at the time of the order |
| price | number | Unit price at the time of the order |
| quantity | number | Number ordered |

### 4.6 `reviews/{orderId}`
| Field | Type | Description |
|---|---|---|
| reviewId | string | Same as the order ID |
| orderId | string | Reviewed order |
| userId | string | User who wrote the review |
| rating | number | 1 to 5 |
| feedbackText | string | Written feedback |
| timestamp | timestamp | Review time |

### 4.7 `users/{uid}/notifications/{notificationId}`
| Field | Type | Description |
|---|---|---|
| notificationId | string | Same as the document ID |
| userId | string | Receiver |
| title | string | Short heading |
| message | string | Notification text |
| timestamp | timestamp | Time sent |

## 5. Main Operations

| Operation | Steps |
|---|---|
| Register | Create the account in Firebase Authentication, then write `users/{uid}`. |
| Browse menu | Read `categories` and `foodItems`; filter by `categoryId` or `isBestFood`. |
| Place order | In one batched write, create `orders/{orderId}` and its `items`. Payment starts as `pending` and the order as `placed`. |
| Pay online | The server starts the payment, stores `pidx`, verifies the result with the gateway, then sets `paymentStatus` and `transactionId`. |
| Update order status | The Admin changes `orderStatus`. |
| View order history | Query `orders` by `userId`, newest first. |
| Write review | After delivery, the user creates `reviews/{orderId}`. |
| Send notification | The Admin or server writes to the user's `notifications`. |

**Design assumptions**

| ID | Assumption |
|---|---|
| DA-01 | Admin accounts are marked with an `admin` custom claim in Firebase Authentication. |
| DA-02 | Order items keep their own `title` and `price`, so old orders do not change when the menu changes. |
| DA-03 | Each order can have one review. |
| DA-04 | A trusted server checks prices, totals, and payment results. Security rules alone cannot check an order total. |

## 6. Security Rules (proposed)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function isOwner(uid) { return signedIn() && request.auth.uid == uid; }
    function isAdmin() { return signedIn() && request.auth.token.admin == true; }
    function orderPath(id) { return /databases/$(database)/documents/orders/$(id); }

    match /users/{uid} {
      allow read: if isOwner(uid) || isAdmin();
      allow create, update: if isOwner(uid);
      match /notifications/{id} {
        allow read, delete: if isOwner(uid);
        allow write: if isAdmin();
      }
    }
    match /categories/{id} { allow read: if signedIn(); allow write: if isAdmin(); }
    match /foodItems/{id}  { allow read: if signedIn(); allow write: if isAdmin(); }

    match /orders/{orderId} {
      allow read: if isAdmin() || (signedIn() && resource.data.userId == request.auth.uid);
      allow create: if signedIn()
        && request.resource.data.userId == request.auth.uid
        && request.resource.data.paymentStatus == 'pending'
        && request.resource.data.orderStatus == 'placed';
      allow update: if isAdmin();

      match /items/{foodId} {
        allow read: if isAdmin()
          || (signedIn() && get(orderPath(orderId)).data.userId == request.auth.uid);
        // Items can be added only in the same batch that creates the order.
        allow create: if signedIn()
          && !exists(orderPath(orderId))
          && getAfter(orderPath(orderId)).data.userId == request.auth.uid;
      }
    }
    match /reviews/{orderId} {
      allow read: if signedIn();
      allow create: if signedIn()
        && request.resource.data.userId == request.auth.uid
        && request.resource.data.orderId == orderId
        && request.resource.data.rating >= 1
        && request.resource.data.rating <= 5
        && get(orderPath(orderId)).data.userId == request.auth.uid
        && get(orderPath(orderId)).data.orderStatus == 'delivered';
      allow delete: if isAdmin();
    }
  }
}
```

**Limits of these rules**
- Prices and totals sent by the app must be checked by a server before the order is accepted.
- Online payment status must be set only after server verification.

## 7. Indexes

| Collection | Fields | Used for |
|---|---|---|
| `orders` | `userId` ascending, `timestamp` descending | Order history |

## 8. Loading Data (seed plan)
- Load categories and food items with a small script.
- Create one Admin account and two or three test user accounts.
- Add a few sample orders and reviews for testing.
- Do not load personal data of real people.

## 9. Size and Cost Notes
- Saved addresses are a short list, so they stay inside the user document.
- Order items are separate documents, so an order list does not load every item.
- The menu is small and can be read once per session to reduce reads.

## 10. Feature Coverage

| Feature | Data used |
|---|---|
| Account and profile | `users` |
| Menu browsing | `categories`, `foodItems` |
| Ordering and order history | `orders`, `items` |
| Payment and delivery | `orders` |
| Reviews | `reviews` |
| Notifications | `notifications` |

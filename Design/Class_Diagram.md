# Class Diagram — FoodPal

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12 | Project team | First version, based on the FoodPal class diagram |

## 1. Purpose
This document describes the main classes of FoodPal, their attributes and operations, and how they relate. It is a guide for writing the code and test cases.

GitHub shows the diagram automatically. If a viewer does not, paste the diagram text into the Mermaid Live Editor (mermaid.live).

## 2. Class List

| Class | Responsibility |
|---|---|
| User | Common account data and login |
| Customer | Browses, orders, tracks, chats, and rates |
| Administrator | Manages the menu, promotions, orders, and reports |
| Rider | Accepts and completes deliveries |
| Address | A saved delivery address |
| Cart, CartItem | Items chosen before ordering, and price calculation |
| Order, OrderItem | A placed order and its items |
| Category, FoodItem | The menu |
| Delivery | Delivery times for an order |
| ChatMessage | A message about an order |
| Review | Rating and comment for an order |
| Payment | Abstract payment |
| CashOnDelivery, KhaltiPayment | The two payment types |

## 3. Class Diagram

```mermaid
classDiagram
  class User {
    +String userId
    +String fullName
    +String email
    +String phone
    +String role
    +DateTime createdAt
    +register() bool
    +login() bool
    +logout() void
    +updateProfile() void
  }
  class Customer {
    +browseMenu() List
    +search(text) List
    +addToCart(item, qty) void
    +placeOrder(cart, address, method) Order
    +trackOrder(orderId) Order
    +chat(orderId, text) void
    +rateRider(orderId, stars) void
  }
  class Administrator {
    +manageMenu() void
    +createPromotion() Promotion
    +confirmOrder(orderId) void
    +updateStatus(orderId, status) void
    +assignRider(orderId, riderId) void
    +viewReports() Report
  }
  class Rider {
    +String vehicleNo
    +Boolean isAvailable
    +acceptDelivery(orderId) void
    +markPickedUp(orderId) void
    +markDelivered(orderId) void
  }
  class Address {
    +String addressId
    +String label
    +String addressText
    +Double latitude
    +Double longitude
    +Boolean isDefault
  }
  class Cart {
    +String userId
    +Boolean fastDelivery
    +subtotal() Double
    +applyFreeGift() void
    +deliveryFee() Double
    +tax() Double
    +total() Double
  }
  class CartItem {
    +int quantity
    +Double unitPrice
    +Boolean isFreeGift
    +lineTotal() Double
  }
  class Order {
    +String orderId
    +String status
    +String deliveryMode
    +Double subtotal
    +Double tax
    +Double deliveryFee
    +Double totalAmount
    +DateTime placedAt
    +DateTime estimatedDelivery
    +save() void
    +advance(status) void
    +cancel() void
  }
  class OrderItem {
    +String itemName
    +Double unitPrice
    +int quantity
    +Boolean isFreeGift
  }
  class Category {
    +String categoryId
    +String name
    +String imageUrl
    +int sortOrder
  }
  class FoodItem {
    +String itemId
    +String name
    +String description
    +Double price
    +int discountPercent
  }
  class Delivery {
    +DateTime assignedAt
    +DateTime pickedUpAt
    +DateTime deliveredAt
  }
  class ChatMessage {
    +String messageId
    +String sender
    +String body
    +DateTime sentAt
  }
  class Review {
    +int stars
    +String comment
    +DateTime createdAt
  }
  class Payment {
    <<abstract>>
    +String paymentId
    +Double amount
    +String status
    +DateTime paidAt
    +confirm() bool
  }
  class CashOnDelivery {
    +collect(riderId) void
  }
  class KhaltiPayment {
    +String pidx
    +String transactionId
  }

  User <|-- Customer
  User <|-- Administrator
  User <|-- Rider
  Payment <|-- CashOnDelivery
  Payment <|-- KhaltiPayment

  Customer "1" --> "1" Cart : owns
  Customer "1" --> "0..*" Address : saves
  Customer "1" --> "0..*" Order : places
  Cart "1" *-- "0..*" CartItem : holds
  CartItem "0..*" --> "1" FoodItem : refers to
  Order "1" *-- "1..*" OrderItem : contains
  OrderItem "0..*" ..> "1" FoodItem : copies from
  Category "1" --> "0..*" FoodItem : groups
  Rider "1" --> "0..*" Delivery : performs
  Order "1" --> "0..1" Delivery : fulfilled by
  Order "1" *-- "0..*" ChatMessage : has
  Order "1" --> "0..1" Review : rated in
  Order "1" --> "1" Payment : paid by
```

## 4. Relationships

| Type | Where used | Meaning |
|---|---|---|
| Inheritance | User and its three subclasses; Payment and its two subclasses | A subclass has everything the parent has |
| Composition | Cart to CartItem, Order to OrderItem, Order to ChatMessage | The part does not exist without the whole |
| Association | For example Customer to Order | The objects are linked |
| Dependency | OrderItem to FoodItem | The name and price are copied when ordering |

## 5. Notes for Implementation
- OrderItem keeps its own name and price, so old orders do not change when the menu changes.
- Calculate totals again on the server. Do not trust values from the app.
- Only the server confirms a Khalti payment and keeps the secret key.
- Order status should change only in the allowed order.
- Promotion and Report are used as return types but are not yet defined.

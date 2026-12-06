# System Architecture — Data Flow Diagrams (FoodPal)

This document presents the **Context Diagram (Level 0)** followed by the **Level 1 Data Flow Diagram (DFD)** for the **FoodPal** food ordering platform.

---

## 1. Context Diagram (Level 0)

The Context Diagram represents the entire system as a single central process (**0 — FoodPal Ordering System Engine**) and illustrates all data crossing the system boundary between external entities and third-party APIs.

```mermaid
flowchart LR
    Customer["Customer"]
    Admin["Administrator"]
    Rider["Rider"]
    Maps["Google Maps API"]
    Khalti["Khalti Payment"]
    Engine(("0\nFoodPal Ordering\nSystem Engine"))

    Customer -->|"login, GPS, cart & order, payment, chat, confirmation"| Engine
    Engine -->|"menu, order status & ETA, rider & chat, proof photo"| Customer

    Admin -->|"driver approval, menu CRUD, order override, status updates"| Engine
    Engine -->|"driver IDs, live orders, payment status, analytics"| Admin

    Rider -->|"registration & ID, status & accept/reject, delivery status, proof photo"| Engine
    Engine -->|"order requests & route, earnings & settlement"| Rider

    Maps -->|"address & navigation route"| Engine
    Engine -->|"lat/lng geocoding & route"| Maps

    Khalti -->|"pidx, payment URL & status"| Engine
    Engine -->|"payment & lookup request"| Khalti
```

### External Entities & Data Flows

| External Entity | Data In (To System Engine) | Data Out (From System Engine) |
| :--- | :--- | :--- |
| **Customer** | Login, GPS, cart & order, payment, chat, confirmation | Menu, order status & ETA, rider & chat, proof photo |
| **Administrator** | Driver approval, menu CRUD, order override, status updates | Driver IDs, live orders, payment status, analytics |
| **Rider** | Registration & ID, status & accept/reject, delivery status, proof photo | Order requests & route, earnings & settlement |
| **Google Maps API** | Address & navigation route | Lat/lng geocoding & route |
| **Khalti Payment** | `pidx`, payment URL & status | Payment & lookup request |

---

## 2. Level 1 Data Flow Diagram (DFD)

The Level 1 DFD decomposes the central engine into core functional processes (`1.0`–`7.0`), data stores (`D1`–`D5`), and detailed data flows across roles and payment gateways.

```mermaid
flowchart TB
    Customer["CUSTOMER"]
    Admin["ADMIN"]
    Delivery["DELIVERY PARTNER"]
    Khalti["KHALTI GATEWAY"]

    P1(("1.0\nUser & Role\nManagement"))
    P2(("2.0\nMenu & Cart\nManagement"))
    P3(("3.0\nOrder & Payment\nProcessing"))
    P4A(("4.0\nOrder"))
    P4B(("4.1\nDispatch & Rider\nAcceptance"))
    P5(("5.0\nLive Route &\nGPS Navigation"))
    P6(("6.0\nMobile Camera\nPhoto & Live Chat"))
    P7(("7.0\nAdmin Verification\n& Settlements"))

    D1[("D1 | Users")]
    D2[("D2 | Orders")]
    D3[("D3 | FoodItems")]
    D4[("D4 | Orders")]
    D5[("D5 | Chats")]

    Customer -->|"Credentials"| P1
    P1 -->|"Auth Status / Access Token"| Customer
    P1 <-->|"User Info / Auth Profiles"| D1
    Admin -->|"Manage Users"| D1

    Customer -->|"Search & Filter"| P2
    P2 -->|"Menu Items"| Customer
    P2 <-->|"Foods Categories / Query"| D3
    Admin -->|"Modify Menu"| P2

    Customer -->|"Add to Cart"| P3
    P3 -->|"Cart Session"| Customer
    P3 -->|"Payment Req"| D3
    D4 -->|"Verification Status"| P3

    Customer -->|"Place Order"| P4A
    P4A <-->|"New Order & Order Details / Order Items"| P3
    P4A -->|"Invoice Details"| P4B
    P4A -->|"New Order / Order Details"| D2
    P4A <-->|"Live Tracking"| P5

    Delivery -->|"Driver Status / Accept Job"| P4B
    P4B -->|"Payment Status"| D2
    P4B <-->|"Update Order / Order Info"| D4
    Admin -->|"Manual Assign"| P4B
    Khalti <-->|"Manual Assign"| P4B

    Delivery -->|"Live Coordinates"| P5
    P5 <-->|"GPS Coordinates / Rider Location"| D2
    P5 -->|"Live Status & Tracking"| Customer

    Customer <-->|"Chat/Photo Upload / Recv / Get Messages"| P6
    P6 <-->|"Chat/Photo Deliver / Recv/Photo/Chat/Photos"| P5
    P6 -->|"Log Chats"| D5
    Customer -->|"Provide Feedback"| D5

    Admin -->|"Audit Check / Audit Orders / Bank Settlements"| Khalti
    P7 -->|"Settlement"| Admin
    P7 -->|"Reconcile Settlements"| D4
    Admin --> P7
```

### Processes & Data Stores Summary

* **1.0 User & Role Management:** Authenticates credentials, issues access tokens, and reads/writes user profiles in `D1 (Users)`.
* **2.0 Menu & Cart Management:** Handles menu search/filtering and admin menu updates against `D3 (FoodItems)`.
* **3.0 Order & Payment Processing:** Manages cart sessions, payment requests, and payment verification statuses with `D4 (Orders)`.
* **4.0 Order:** Captures placed orders, order items, invoice details, and live tracking links into `D2 (Orders)`.
* **4.1 Dispatch & Rider Acceptance:** Coordinates rider job acceptance, driver status, manual assignment, and payment/order status updates across `D2` and `D4`.
* **5.0 Live Route & GPS Navigation:** Tracks live rider coordinates and streams real-time delivery status to the customer.
* **6.0 Mobile Camera Photo & Live Chat:** Handles chat messaging, camera photo uploads, and chat history storage in `D5 (Chats)`.
* **7.0 Admin Verification & Settlements:** Reconciles order settlements in `D4 (Orders)` and verifies payouts with `Khalti Gateway`.
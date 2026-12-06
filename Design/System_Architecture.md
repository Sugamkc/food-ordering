# System Architecture — FoodPal

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12 | Project team | First version, based on the FoodPal architecture diagram |

## 1. Purpose
This document describes how FoodPal is built: the applications, layers, main components, technologies, and how data, payment, and location requests flow. Details not shown in the architecture diagram, such as the app layers and libraries, are proposals.

## 2. Architecture Overview
FoodPal has three client applications: a Customer app and a Runner app (both Android, Kotlin) and an Admin Web Portal (React.js). All three use Firebase as the backend. Cloud Functions connect to the Khalti payment gateway, and Google Maps services provide location features.

```mermaid
flowchart LR
  subgraph Mobile["Mobile App Suite"]
    C["Customer App<br/>(Kotlin)"]
    R["Runner App<br/>(Kotlin)"]
  end
  A["Admin Web Portal<br/>(React.js)"]
  subgraph Firebase["Firebase Platform"]
    AU["Authentication"]
    DB["Cloud Firestore"]
    FN["Cloud Functions"]
    FCM["Cloud Messaging"]
    ST["Storage"]
  end
  K["Khalti Payment Gateway"]
  M["Google Maps /<br/>Location APIs"]

  Mobile --> AU
  Mobile <--> DB
  Mobile --> FN
  Mobile --> ST
  A --> AU
  A <--> DB
  A --> FN
  FN <--> DB
  FN --> FCM
  FCM --> Mobile
  FN <--> K
  C --> K
  Mobile <--> M
  FN <--> M
```

### Layers of the Android apps

| Layer | Responsibility |
|---|---|
| UI | Jetpack Compose screens and ViewModels. Shows state and sends user actions. |
| Domain | Models (User, FoodItem, Order) and use cases. Pure Kotlin. |
| Data | Repositories for Firebase, maps, and payment requests. |
| Util | Small helpers (date, money, result types). |

## 3. Architecture Decisions

| ID | Decision | Reason | Alternative not chosen |
|---|---|---|---|
| AD-01 | MVVM with a UiState of Loading, Success, or Error | Easy to test and handles errors on every screen | MVI (more code) |
| AD-02 | Separate Customer and Runner apps | Different users, screens, and permissions | One app with two roles |
| AD-03 | React.js web portal for the Admin | Tables and analytics are easier on a large screen | Admin screens in the mobile app |
| AD-04 | Firebase Authentication for accounts | No own login server | Own login server |
| AD-05 | Cloud Firestore as the main database | Real-time updates; one database to design and secure | Using Realtime Database as well |
| AD-06 | Cloud Functions for totals, payments, and status changes | Trusted logic and secret keys stay off the devices | Logic inside the apps |
| AD-07 | Khalti for online payment, plus cash on delivery | Gives customers two payment choices | Online payment only |
| AD-08 | Google Maps and location services | Location picking, tracking, and reverse geocoding | Entering addresses by hand only |
| AD-09 | Firebase Cloud Messaging for notifications | Part of the same platform | Polling the database |
| AD-10 | Firebase Storage for images and assets | Keeps large files out of the database | Storing images in documents |

## 4. Technology Stack

| Area | Technology |
|---|---|
| Mobile apps | Kotlin, Android Studio, Jetpack Compose |
| State and injection | ViewModel, StateFlow, Coroutines, Hilt |
| Admin portal | React.js |
| Backend | Firebase Authentication, Cloud Firestore, Cloud Functions, Cloud Messaging, Storage |
| Payment | Khalti Payment Gateway |
| Maps | Google Maps and location APIs |
| Testing | JUnit, Compose UI tests, Firebase emulator |

## 5. Main Components

| Feature | Application | Component | Data source |
|---|---|---|---|
| Account | All | AuthRepository | Authentication, Firestore |
| Menu and search | Customer | MenuRepository | Firestore, Storage |
| Cart and orders | Customer | OrderRepository | Firestore, Cloud Functions |
| Payment | Customer | PaymentRepository | Cloud Functions, Khalti |
| Delivery jobs | Runner | DeliveryRepository | Firestore, Cloud Functions |
| Location and tracking | Customer, Runner | LocationRepository | Maps APIs, Firestore |
| Notifications | Customer, Runner | NotificationService | Cloud Messaging |
| Verification, analytics, audits | Admin Portal | Admin services | Firestore, Cloud Functions |

## 6. Data Flows

**Place and pay for an order**
1. The Customer app creates the order with payment status `pending`.
2. A Cloud Function checks the food prices and total.
3. For Khalti, the function starts the payment and saves the `pidx`. The app opens the payment page.
4. After the deep link returns, the function looks up the payment and marks the order paid only if the status and amount are correct.
5. For cash on delivery, the payment stays pending until the money is collected.

**Deliver an order**
1. The Runner accepts a delivery job.
2. The Runner app sends location updates during delivery.
3. The Customer app shows the location in real time.
4. Status changes go through Cloud Functions, which also send notifications.

**Admin verification**
1. The Admin opens a request in the web portal.
2. The Admin approves or rejects it.
3. A Cloud Function saves the decision and an audit record.

## 7. Security Design
- Passwords are handled only by Firebase Authentication.
- Roles (customer, runner, admin) are set by trusted server code, never by the apps.
- Security rules limit each user to their own data. Runners see only the orders they need for delivery.
- The Khalti secret key stays in Cloud Functions.
- Maps keys are restricted by application and API.
- Runner location is collected only during an active delivery.

## 8. Quality Requirements

| Quality | How the architecture meets it |
|---|---|
| Usability | Separate apps for each kind of user |
| Speed | Real-time updates and loading states |
| Reliability | Error states in the apps; payment checked on the server |
| Security and privacy | Authentication, role rules, no secret keys in clients |
| Maintainability | Layers and repositories |
| Availability | A maps failure should not stop menu browsing; cash on delivery remains if Khalti fails |
| Testability | Domain code does not depend on Android classes |

## 9. Checks Before Coding
- Check the current Firebase pricing. Cloud Functions and Storage may need the paid Blaze plan.
- Test Khalti in its test environment, including the deep link.
- Check Google Maps pricing, billing, and key limits.
- Test background location and notifications on real phones.
- Decide the minimum Android version (Android 8.0, API 26, is proposed).
- Decide which application the Chef / Merchant uses.

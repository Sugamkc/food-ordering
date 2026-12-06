# Use Case Document — FoodPal

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12 | Project team | First version, based on the FoodPal use case diagram |

## 1. Purpose
This document describes who uses FoodPal and what each user can do. Preconditions, steps and results are proposed from the diagram and should be checked against the app.

## 2. Actors

| Actor | Description |
|---|---|
| Customer | Orders and pays for food |
| Admin | Manages accounts, menu, transactions and issues |
| Rider / Delivery Partner | Delivers orders |

## 3. Use Case Diagram

Mermaid has no UML use case type, so this is drawn as a flowchart.

```mermaid
flowchart LR
  C(["Actor: Customer"])
  A(["Actor: Admin"])
  R(["Actor: Rider / Delivery Partner"])
  subgraph S["FoodPal system"]
    UCC1(["Register"])
    UCC2(["Login"])
    UCC3(["Search food"])
    UCC4(["Add item to order"])
    UCC5(["View order bill"])
    UCC6(["Set location"])
    UCC7(["Pay bill"])
    UCC8(["Track order"])
    UCC9(["Receive notifications"])
    UCC10(["Cancel order"])
    UCC11(["Give rating"])
    UCA1(["Verify chef/runner account"])
    UCA2(["Manage menu categories"])
    UCA3(["Audit platform transactions"])
    UCA4(["Resolve platform issues"])
    UCA5(["Update menu"])
    UCA6(["Monitor earnings"])
    UCR1(["Accept delivery task"])
    UCR2(["Update live delivery status"])
    UCR3(["Chat with customer"])
    UCR4(["Track earnings"])
  end
  C --- UCC1
  C --- UCC2
  C --- UCC3
  C --- UCC4
  C --- UCC5
  C --- UCC6
  C --- UCC7
  C --- UCC8
  C --- UCC9
  C --- UCC10
  C --- UCC11
  A --- UCA1
  A --- UCA2
  A --- UCA3
  A --- UCA4
  A --- UCA5
  A --- UCA6
  R --- UCR1
  R --- UCR2
  R --- UCR3
  R --- UCR4
```

## 4. Use Case List

| ID | Use case | Actor |
|---|---|---|
| UC-01 | Register | Customer |
| UC-02 | Login | Customer |
| UC-03 | Search food | Customer |
| UC-04 | Add item to order | Customer |
| UC-05 | View order bill | Customer |
| UC-06 | Set location | Customer |
| UC-07 | Pay bill | Customer |
| UC-08 | Track order | Customer |
| UC-09 | Receive notifications | Customer |
| UC-10 | Cancel order | Customer |
| UC-11 | Give rating | Customer |
| UC-12 | Verify chef/runner account | Admin |
| UC-13 | Manage menu categories | Admin |
| UC-14 | Audit platform transactions | Admin |
| UC-15 | Resolve platform issues | Admin |
| UC-16 | Update menu | Admin |
| UC-17 | Monitor earnings | Admin |
| UC-18 | Accept delivery task | Rider / Delivery Partner |
| UC-19 | Update live delivery status | Rider / Delivery Partner |
| UC-20 | Chat with customer | Rider / Delivery Partner |
| UC-21 | Track earnings | Rider / Delivery Partner |

## 5. Use Case Descriptions

### Customer

| ID | Use case | Precondition | Main step | Result |
|---|---|---|---|---|
| UC-01 | Register | None | Enter details and submit. | Account is created. |
| UC-02 | Login | Account exists | Enter email and password. | Home screen opens. |
| UC-03 | Search food | Logged in | Type a name or choose a category. | Matching food is shown. |
| UC-04 | Add item to order | Logged in | Choose a food and quantity, then add it. | Item is in the cart. |
| UC-05 | View order bill | Cart has items | Open the cart. | Subtotal, tax, delivery fee and total are shown. |
| UC-06 | Set location | Logged in | Use GPS, pick on the map or choose a saved address. | Delivery location is set. |
| UC-07 | Pay bill | Cart and location are ready | Choose Khalti or cash on delivery. | Payment is verified, or left pending for cash. |
| UC-08 | Track order | Order is placed | Open the order. | Status and location are shown. |
| UC-09 | Receive notifications | Logged in | The system sends an update. | Customer sees the notification. |
| UC-10 | Cancel order | Order can still be cancelled | Select the order and cancel. | Order is cancelled. |
| UC-11 | Give rating | Order is delivered | Choose stars and add a comment. | Rating is saved. |

### Admin

| ID | Use case | Precondition | Main step | Result |
|---|---|---|---|---|
| UC-12 | Verify chef/runner account | A request is waiting | Check the details, then approve or reject. | Account status is updated. |
| UC-13 | Manage menu categories | Admin logged in | Add, edit or remove a category. | Categories are updated. |
| UC-14 | Audit platform transactions | Admin logged in | Review transaction records. | Problems are identified. |
| UC-15 | Resolve platform issues | An issue is reported | Review it and take action. | Issue is closed. |
| UC-16 | Update menu | Admin logged in | Add, edit or remove food items. | Menu is updated. |
| UC-17 | Monitor earnings | Admin logged in | Open the earnings view. | Earnings are shown. |

### Rider / Delivery Partner

| ID | Use case | Precondition | Main step | Result |
|---|---|---|---|---|
| UC-18 | Accept delivery task | Rider is verified and available | Open the task and accept it. | Delivery is assigned to the rider. |
| UC-19 | Update live delivery status | Delivery is assigned | Update pick-up, location and delivery. | Customer sees the progress. |
| UC-20 | Chat with customer | Delivery is active | Send and read messages. | Messages are delivered. |
| UC-21 | Track earnings | Rider logged in | Open the earnings view. | Earnings are shown. |

## 6. Main Alternative Cases
- Wrong login details: show an error.
- No search result: show a message.
- Khalti payment fails or is cancelled: the order is not marked paid.
- Location cannot be found: choose it on the map or use a saved address.
- Account verification is rejected: show the reason.

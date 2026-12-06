# UI Mockup Document — FoodPal

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12 | Project team | First version, based on the screens in the mid-term presentation |

## 1. Purpose
This document shows the main screens of the FoodPal customer app, what each one contains, and how the user moves between them. The images are screenshots taken from the mid-term presentation.

## 2. Screen List

| ID | Screen |
|---|---|
| SCR-01 | Welcome |
| SCR-02 | Login |
| SCR-03 | Home |
| SCR-04 | Food Details |
| SCR-05 | My Cart and Checkout |
| SCR-06 | Checkout and Delivery Destination |
| SCR-07 | Map Location |
| SCR-08 | Khalti Payment (test page) |

## 3. Screen Flow

The flow is based on the screen contents; check it against the app.

```mermaid
flowchart TD
  W[Welcome] --> L[Login]
  L --> H[Home]
  H --> D[Food Details]
  D --> C[Cart and Checkout]
  C --> DD[Delivery Destination]
  DD <--> M[Map Location]
  DD -->|Khalti| K[Khalti Payment]
  DD -->|Cash on delivery| O[Order placed]
  K --> O
```

## 4. Screens

### SCR-01 Welcome

<img src="FoodPal_Mockups/01_Welcome.jpeg" alt="Welcome screen" width="260">

**Purpose:** First screen of the app.

**Elements**
- Food image and tagline "Food That Feels Just Right..."
- Short welcome message
- Sign Up button
- Log In button

**Next step:** Sign Up or Log In opens the account screens.

### SCR-02 Login

<img src="FoodPal_Mockups/02_Login.png" alt="Login screen" width="260">

**Purpose:** Lets a user sign in.

**Elements**
- Email field
- Password field
- Login button
- Demo / Instant Login button
- Sign Up link

**Next step:** A successful login opens the Home screen.

### SCR-03 Home

<img src="FoodPal_Mockups/03_Home.jpeg" alt="Home screen" width="260">

**Purpose:** Browse and search food.

**Elements**
- Filter and notification buttons
- Image banner
- Search bar
- Categories: Momo, Dal Bhat, Chowmein, Sel Bread, Lassi & Tea
- Popular Nepali Foods list
- Bottom navigation bar

**Next step:** Selecting a food opens Food Details.

### SCR-04 Food Details

<img src="FoodPal_Mockups/04_Food_Details.jpeg" alt="Food Details screen" width="260">

**Purpose:** Shows one dish before ordering.

**Elements**
- Food image, name, and price
- Rating, preparation time, and calories
- Quantity controls
- Description
- Total price and Order button

**Next step:** Order adds the dish to the cart.

### SCR-05 My Cart and Checkout

<img src="FoodPal_Mockups/05_Cart_Checkout.jpeg" alt="My Cart and Checkout screen" width="260">

**Purpose:** Review the cart and total.

**Elements**
- Ordered item with quantity controls
- Free Coca-Cola gift
- Fast Delivery switch
- Subtotal, tax, delivery fee, and total
- Place Order button

**Next step:** Place Order opens Delivery Destination.

### SCR-06 Checkout and Delivery Destination

<img src="FoodPal_Mockups/06_Delivery_Destination.jpeg" alt="Checkout and Delivery Destination screen" width="260">

**Purpose:** Choose payment and address.

**Elements**
- Cash on Delivery or Khalti
- Delivery speed and fee
- Current GPS / map location or saved addresses
- Verify GPS and Pick Map buttons
- Proceed to Pay & Place Order button

**Next step:** Pick Map opens Map Location. Choosing Khalti and proceeding opens Khalti Payment.

### SCR-07 Map Location

<img src="FoodPal_Mockups/07_Map_Location.jpeg" alt="Map Location screen" width="260">

**Purpose:** Pick the delivery point.

**Elements**
- Google Map with a pin
- Zoom controls
- Cancel button
- Confirm Selected Location button

**Next step:** Confirm or Cancel returns to Delivery Destination.

### SCR-08 Khalti Payment (test page)

<img src="FoodPal_Mockups/08_Khalti_Payment.jpeg" alt="Khalti Payment (test page) screen" width="260">

**Purpose:** Pay through the Khalti gateway. This page belongs to Khalti.

**Elements**
- Mobile number and MPIN fields
- OTP boxes
- Pay button with the amount

**Next step:** After payment, Khalti returns the user to the app, which verifies the result.

## 5. Style
- Orange-red main buttons
- Dark welcome screen; light screens elsewhere
- Rounded buttons, fields, and cards

## 6. Screens Not Yet Included
- Sign Up
- Added to Cart popup
- Order tracking
- Chat
- Driver rating

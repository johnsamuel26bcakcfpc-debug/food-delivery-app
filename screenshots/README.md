# Food Emergency (Wild Bite) — App UI Flow

A UI/UX prototype for a food ordering app named **Food Emergency** (tagline: "Wild Bite").

## Overview

This project maps the screen flow for a mobile food delivery app, from the home screen through category browsing to per-category carts.

## Screen Flow

### 1. Home Screen
- App branding: "Food Emergency" logo with tagline "Wild Bite"
- Promo banner ("Saptiya?")
- Featured food imagery
- Entry point into "Today's Offer"

### 2. Today's Offer
- Search bar ("taste everything")
- Filter chips (e.g. non-veg, chicken, biriyani)
- Grid of meal category thumbnails linking to individual category screens:
  - Fried Rice
  - Biriyani
  - Fitness Meals
  - Spice Route
  - Veg Meals
  - Non-Veg Meals
  - Non-Veg Meals (variant)

### 3. Category Detail Screens
Each category (Fried Rice, Biriyani, Fitness Meal, Spice Route, Veg Meals, Non-Veg Meals) follows a consistent template:
- Back navigation
- Hero food image with favorite/heart icon
- Item name and ingredients list
- Price
- Quantity selector
- **Add to Cart** and **Buy** action buttons
- "More like this" recommendation carousel

### 4. Cart Screens (per category)
Each category has a corresponding cart screen:
- Back navigation to "Your Cart"
- Promo banner ("Get your 20% daily discount now!" / "Order now")
- Line item with image, price, and **Buy** button
- "Add some more" link
- A final consolidated **Cart** screen aggregates items across categories

## Category → Cart Mapping

| Category Screen | Cart Screen |
|---|---|
| Fried Rice | cart(friedrice) |
| Biriyani | cart(biriyani) |
| Fitness Meal | cart(fitness) |
| Spice Route | cart(spiceroute) |
| Veg Meals | cart(vegmeals) |
| Non-Veg Meals | cart(nonveg) |
| Non-Veg Meals (variant) | cart(nonveg variant) |
| — | cart (final/combined) |

## Notes
- Design uses a dark navy home screen with a light blue/white content area for browsing and cart screens.
- Consistent action pattern across all category pages: **Add to Cart** + **Buy**.
- Recurring 20% discount promo appears on every cart screen to encourage checkout.

## Tech Stack (Suggested)
Since this is currently a design-only prototype, a suggested stack for implementation:
- **Frontend (Mobile):** Flutter or React Native for cross-platform screens
- **State Management:** Provider/Riverpod (Flutter) or Redux/Context API (React Native)
- **Backend:** Node.js (Express) or Django REST Framework
- **Database:** PostgreSQL or MongoDB for menu items, categories, orders
- **Auth & Payments:** Firebase Auth, Razorpay/Stripe for checkout
- **Design Tool:** Figma (for the current screen mockups)

## Future Scope
- Order tracking and delivery status screen
- User authentication (login/signup) and profile management
- Ratings & reviews for meals
- Push notifications for offers and order updates
- Search and filter enhancements (cuisine type, price range, dietary tags)
- Payment gateway integration and order history

## Status
This is a design prototype (screens only) — no functional implementation included yet.

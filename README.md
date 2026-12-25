# STHLM Hotel – Corporate Booking & MICE Portal

## Project Purpose & Rationale 
STHLM Hotel is a full-stack e-commerce booking platform designed for corporate travel managers, executive assistants, and event planners. Traditional hotel booking engines rarely support negotiated corporate rates, multi-room group bookings, or customizable conference packages (MICE) in a single checkout flow. This platform solves that friction by combining transparent tiered corporate pricing with a dynamic conference package builder.

## Target Audience
1. **Corporate Bookers (B2B Clients):** Companies looking to book negotiated room rates, day conferences, or full-board events with clear ex-VAT and inc-VAT pricing.
2. **Hotel Revenue & Sales Managers (Admin):** Staff managing room inventory, conference venues, seasonal/demand-based dynamic pricing, and corporate tier discounts.

## E-Commerce Business Model 
The platform operates on a **B2B Direct E-Commerce & Tiered Membership Model**:
* **Transactional Sales (Single Checkout):** Direct online booking and Stripe payment for hotel rooms, conference venues, spa passes, and F&B add-ons.
* **Tiered Corporate Agreements (Subscription / Partner Levels):** Companies register for a corporate account (Standard, Bronze, Silver, Gold) or subscribe to a Corporate Partner Plan via Stripe to unlock automated percentage discounts across all bookings.
* **Dynamic Yield Logic:** Base prices (stored ex-VAT) automatically adjust based on corporate tier, weekday demand, and high-occupancy thresholds.

## Database Schema & ERD 

The application uses a relational PostgreSQL database structured around five custom models (`CompanyProfile`, `Space`, `PackageOption`, `Booking`, and `BookingItem`) connected to Django's built-in `User` model. All base monetary values are stored excluding VAT (`ex_vat`) to allow dynamic corporate discount and VAT calculations in Python.

```mermaid
erDiagram
    USER ||--|| COMPANY_PROFILE : "has one"
    COMPANY_PROFILE ||--o{ BOOKING : "places"
    BOOKING ||--|{ BOOKING_ITEM : "contains"
    SPACE ||--o{ BOOKING_ITEM : "booked in"
    PACKAGE_OPTION ||--o{ BOOKING_ITEM : "selected as base package"
    PACKAGE_OPTION }o--o{ BOOKING_ITEM : "added as F&B addon"

    USER {
        int id PK
        string username
        string email
        string password
        boolean is_staff
    }

    COMPANY_PROFILE {
        int id PK
        int user_id FK
        string company_name
        string org_number
        string tier
        boolean is_subscribed
        string stripe_customer_id
    }

    SPACE {
        int id PK
        string name
        string slug
        string category
        int capacity
        int total_inventory
        decimal base_price_ex_vat
        text description
        string image
    }

    PACKAGE_OPTION {
        int id PK
        string name
        string option_type
        decimal price_per_person_ex_vat
        text included_details
    }

    BOOKING {
        int id PK
        string booking_number
        int company_id FK
        datetime created_at
        decimal total_ex_vat
        decimal vat_amount
        decimal grand_total
        string stripe_pid
    }

    BOOKING_ITEM {
        int id PK
        int booking_id FK
        int space_id FK
        int package_id FK
        date check_in
        date check_out
        int guests
        int quantity
        decimal line_total_ex_vat
    }
```

### Model Relationships Summary
* **`User` ↔ `CompanyProfile` (One-to-One):** Extends Django's authentication model with corporate B2B details, organization number, and partner discount tier (`Standard`, `Bronze`, `Silver`, `Gold`).
* **`CompanyProfile` ↔ `Booking` (One-to-Many):** Links each completed Stripe order to a corporate client for booking history and account management.
* **`Booking` ↔ `BookingItem` (One-to-Many):** Allows a single corporate checkout to include multiple rooms, conference venues, and spa passes.
* **`Space` ↔ `BookingItem` (One-to-Many):** Connects each booked line item to a specific room category, conference hall, or facility.
* **`PackageOption` ↔ `BookingItem` (One-to-Many & Many-to-Many):** Supports selecting one base conference package (e.g., *Day Conference* or *Full Board*) alongside multiple optional F&B add-ons (e.g., *Coffee*, *Lunch*, *Dinner*).

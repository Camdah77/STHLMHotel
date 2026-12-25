# STHLM Hotel – Corporate Booking & MICE Portal

## Project Purpose & Rationale (LO2.4)
STHLM Hotel is a full-stack e-commerce booking platform designed for corporate travel managers, executive assistants, and event planners. Traditional hotel booking engines rarely support negotiated corporate rates, multi-room group bookings, or customizable conference packages (MICE) in a single checkout flow. This platform solves that friction by combining transparent tiered corporate pricing with a dynamic conference package builder.

## Target Audience
1. **Corporate Bookers (B2B Clients):** Companies looking to book negotiated room rates, day conferences, or full-board events with clear ex-VAT and inc-VAT pricing.
2. **Hotel Revenue & Sales Managers (Admin):** Staff managing room inventory, conference venues, seasonal/demand-based dynamic pricing, and corporate tier discounts.

## E-Commerce Business Model (LO6.1)
The platform operates on a **B2B Direct E-Commerce & Tiered Membership Model**:
* **Transactional Sales (Single Checkout):** Direct online booking and Stripe payment for hotel rooms, conference venues, spa passes, and F&B add-ons.
* **Tiered Corporate Agreements (Subscription / Partner Levels):** Companies register for a corporate account (Standard, Bronze, Silver, Gold) or subscribe to a Corporate Partner Plan via Stripe to unlock automated percentage discounts across all bookings.
* **Dynamic Yield Logic:** Base prices (stored ex-VAT) automatically adjust based on corporate tier, weekday demand, and high-occupancy thresholds.

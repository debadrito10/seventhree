# 73 — System Non-Negotiables

## 1) What 73 is
73 is a luxury art archive where garments are treated as one-of-one collectible objects.
Commerce exists, but is secondary and tightly controlled.

The experience should feel like a quiet gallery: minimal, dark, restrained, premium.

## 2) Backend is the Authority (this is non-negotiable)
The backend is the final decision-maker for:
- whether a piece can be purchased
- who owns it
- whether an order is valid
- whether payment is confirmed

The frontend may display information, but it must never be trusted to enforce scarcity.

## 3) Scarcity Invariants (the rules that must never break)
1. One garment = one buyer = one PAID order = SOLD forever.
2. A product can be purchased only when Product.status = AVAILABLE.
3. Once Product.status becomes SOLD, it must never return to AVAILABLE.
4. An Order represents exactly one Product (no cart, no multiple items).
5. Payment is considered successful only after Razorpay webhook verification.
   Client-side “payment success” is not final.

## 4) Explicit Non-Goals (scope guardrails)
We will NOT build:
- cart, quantity selection, multi-item checkout
- discounts, coupons, dynamic pricing
- wishlist, favorites, recommendations
- search, filters, “infinite browsing” mechanics
- reviews, ratings, comments
- delivery/rider logistics
- microservices, Redis, Kafka, event buses
- heavy admin dashboards

## 5) Data Model Principles (design constraints)
- No generic ecommerce schema (no cart tables, no order_items).
- An Order belongs to exactly one Product and one User.
- Product lifecycle is a finite state machine: AVAILABLE → SOLD / ARCHIVED.
- Order lifecycle is controlled: PENDING → PAID / FAILED.

## 6) Security & Production Principles (baseline hygiene)
- Secrets never committed to git.
- Environment configuration is profile-based (local vs prod).
- Any transition affecting scarcity must be validated server-side.
- Webhooks must be verified and idempotent (safe to retry).
---
Owner: Engineering (Debadrito) • Version: v0.1 • Last updated: 2025-12-18

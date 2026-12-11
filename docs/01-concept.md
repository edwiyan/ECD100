# Tiangge: concept (Milestone 1, Topic 1)

Tiangge is a multi-seller online marketplace, in the spirit of Shopee and Lazada. Shoppers buy from many shops in one cart. Sellers open their own shops and sell any kind of product. A platform admin approves shops and keeps the marketplace running.

It is the ECD100 instructor's demo project. Each milestone matches one course topic, so students can see the same ideas they build in a single store applied to a full marketplace.

## Users and roles

| Role | Who they are | What they do |
| --- | --- | --- |
| Shopper | Anyone who signs up | Browses, searches, adds items from many shops to one cart, pays, tracks orders |
| Seller | A shopper who opens a shop | Applies for a shop, lists products, manages stock, ships orders, sees earnings |
| Admin | Platform staff | Approves or suspends shops, manages categories, sees platform sales and commission |

One account can be both a shopper and a seller.

## Business model

- **Type:** marketplace, mostly C2C (small sellers to consumers) and B2C (brands with official shops).
- **Revenue:** a **5% commission** on every paid order item. Sellers join for free.
- **Payouts:** simulated. The seller dashboard shows "earnings = sales − 5% commission"; no real money moves.
- **Payments:** PayMongo in test mode (GCash, Maya, card). Cash on delivery is shown as an option for discussion but disabled.

## Key flows

1. **Buy:** browse or search → product page → add to cart (items from several shops) → checkout → pay with test GCash, Maya or card → one order per shop is created → shopper tracks each.
2. **Sell:** sign up → apply for a shop → admin approves → add products → receive an order → mark it shipped, then delivered.
3. **Run the platform:** admin reviews shop applications, manages the category list, watches sales and commission.

## Sitemap (web)

```
/                       Home: banners, categories, featured and new products
/search?q=              Search results with category and price filters
/c/[category]           Category page
/p/[slug]               Product page
/shop/[slug]            Shop page: profile and the shop's products
/cart                   Cart grouped by shop
/checkout               Address, review, pay
/orders                 My orders (one per shop), status tracking
/login  /register
/seller                 Seller dashboard: products, stock, orders, earnings
/seller/apply           Open a shop
/admin                  Admin: shop approvals, categories, platform sales
```

The mobile app (Expo) mirrors the shopper side: home, search, product, shop, cart, checkout, orders, account.

## Features by milestone

| Milestone | Topic | Features |
| --- | --- | --- |
| M1 | 1 | This concept |
| M2 | 2 | Architecture, data model draft, repo skeleton |
| M3 | 3 | Wireframes for web and mobile |
| M4 | 4 | Next.js storefront on mock data |
| M5 | 5 | Laravel API with seed data; storefront on live data |
| M6 | 6 | Accounts and roles, cart across shops, orders split per shop |
| M7 | 7 | PayMongo test checkout and webhook |
| M8 | 8 | Mobile approach decision |
| M9 | 9 | Expo app: browse screens |
| M10 | 10 | Expo app: cart, login, checkout, push notification |
| M11 | 11 | PWA: installable storefront, offline page |
| M12 | 12 | Seller dashboard and admin panel, commission reports |
| M13 | 13 | Security checklist, deployment to Vercel and Railway |
| M14 | 14 | SEO, structured data, Google Analytics 4 events |

## Out of scope

Real payouts to sellers, shipping-courier integration, chat between shopper and seller, product reviews (possible stretch goal), vouchers.

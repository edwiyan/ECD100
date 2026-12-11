# Tiangge: architecture (Milestone 2, Topic 2)

Tiangge is a **headless** setup: one Laravel REST API serves both the Next.js website and the React Native app. MySQL holds the data. PayMongo handles payments and tells the API when a payment succeeds through a webhook.

## Components

```mermaid
flowchart LR
    subgraph Clients
        WEB["Next.js storefront<br/>web/ (Vercel)"]
        APP["Expo mobile app<br/>mobile/"]
    end
    subgraph Server["Laravel API — api/ (Railway)"]
        AUTH[Auth<br/>Sanctum tokens]
        CAT[Catalog<br/>shops, categories, products]
        CART[Cart]
        ORD[Orders<br/>split per shop]
        PAY[Payments<br/>checkout + webhook]
        ADM[Seller and admin<br/>dashboards]
    end
    DB[(MySQL<br/>Railway)]
    PM[PayMongo<br/>test mode]
    PUSH[Expo push service]

    WEB -- REST / JSON --> Server
    APP -- REST / JSON --> Server
    Server --> DB
    PAY -- create checkout session --> PM
    PM -- webhook: payment paid --> PAY
    ORD -- order status push --> PUSH --> APP
```

## Webstore component ecosystem, mapped to Tiangge

| Component | In Tiangge |
| --- | --- |
| Catalog | Products from many shops, categories, search and filters |
| Cart | One cart holding items from several shops, grouped by shop |
| Checkout | One payment for the whole cart |
| Payments | PayMongo Checkout Session (GCash, Maya, card), test mode |
| Orders | One order per shop, each with its own status |
| Inventory | Stock per product, reduced when an order is paid |
| Admin / back office | Seller dashboard per shop; platform admin for the whole marketplace |

## Data model (draft; becomes Laravel migrations in M5–M6)

```mermaid
erDiagram
    users ||--o| shops : "owns"
    users ||--o{ cart_items : "has"
    users ||--o{ checkouts : "pays"
    shops ||--o{ products : "lists"
    categories ||--o{ products : "groups"
    products ||--o{ product_images : "has"
    products ||--o{ cart_items : "in"
    checkouts ||--|{ orders : "splits into"
    shops ||--o{ orders : "receives"
    orders ||--|{ order_items : "contains"

    users { bigint id string name string email string password string role "shopper | admin" }
    shops { bigint id bigint user_id string name string slug string status "pending | approved | suspended" }
    categories { bigint id string name string slug bigint parent_id }
    products { bigint id bigint shop_id bigint category_id string name string slug decimal price int stock string status }
    product_images { bigint id bigint product_id string url int sort }
    cart_items { bigint id bigint user_id bigint product_id int quantity }
    checkouts { bigint id bigint user_id decimal total string paymongo_session_id string status }
    orders { bigint id bigint checkout_id bigint shop_id string status decimal subtotal decimal commission }
    order_items { bigint id bigint order_id bigint product_id string name decimal price int quantity }
```

A **checkout** is the one payment the shopper makes; it splits into one **order** per shop. Each order stores its 5% **commission**, so seller earnings and platform revenue are simple sums.

## Monolith vs headless

| | Monolith (one app renders pages and data) | Headless (Tiangge) |
| --- | --- | --- |
| Example | WooCommerce, a plain Laravel Blade store | Next.js + Laravel API + Expo app |
| Good for | Small stores, one team, fast start | Many front ends (web + mobile) sharing one back end |
| Cost | Simpler to deploy | Two or three deployments, CORS and auth to set up |

## Repository layout

```
ECD100/
├── web/      Next.js storefront, seller and admin pages
├── api/      Laravel REST API
├── mobile/   Expo (React Native) shopper app
└── docs/     Concept, architecture, wireframes, milestone notes
```

Each milestone is tagged in Git (`m01-concept`, `m02-architecture`, …) so the demo can be shown exactly as it stood at each topic.

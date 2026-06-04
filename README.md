# marketplace-system-design

> Scalable marketplace architecture — buyer/seller flows, search, inventory, payments, fulfillment, and fraud prevention for two-sided platforms.

![Rails](https://img.shields.io/badge/Rails-7.1-CC0000?logo=rubyonrails&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8-005571?logo=elasticsearch&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Connect-635BFF?logo=stripe&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Production-FF9900?logo=amazonaws&logoColor=white)
![Status: Active](https://img.shields.io/badge/Status-Active-success)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

---

## Why this repository exists

Marketplaces are not just "two sign-up forms and a Stripe button." A marketplace is the simultaneous operation of three different products — a buyer product, a seller product, and an operations product — that must stay in sync transactionally and emotionally.

This repository documents architecture patterns I have built and operated for production marketplaces including [Diamond Board of Trade](https://app.diamondboardoftrade.org/about), [Skillsoniq](https://skillsoniq.com), and the marketplace surface of [Qore Portal DBE](https://dbe.qoreportal.com/).

It is the reference I send founders when they ask "how do we structure this?"

---

## Table of contents

1. [Marketplace business models](#marketplace-business-models)
2. [Architecture at a glance](#architecture-at-a-glance)
3. [Folder structure](#folder-structure)
4. [Buyer / seller / admin architecture](#buyer--seller--admin-architecture)
5. [Search architecture](#search-architecture)
6. [Inventory management](#inventory-management)
7. [Payments with Stripe Connect](#payments-with-stripe-connect)
8. [Order management](#order-management)
9. [Fulfillment workflows](#fulfillment-workflows)
10. [Reporting architecture](#reporting-architecture)
11. [Notification systems](#notification-systems)
12. [Fraud prevention](#fraud-prevention)
13. [AWS infrastructure](#aws-infrastructure)
14. [Database design](#database-design)
15. [Scaling strategies](#scaling-strategies)
16. [Future enhancements](#future-enhancements)
17. [Contributing](#contributing)
18. [License](#license)

---

## Marketplace business models

The model shapes the architecture. Choose before you build.

| Model | Examples | Key constraint |
|---|---|---|
| **Listing / lead gen** | Skillsoniq, Zillow | Buyer/seller meet off-platform. Search and matching dominate. |
| **Managed transaction** | Airbnb, Upwork | Payment held in escrow. Platform mediates disputes. |
| **Procurement / B2B** | Diamond Board of Trade | Quoting, RFQs, negotiated pricing, invoicing. |
| **Pure commerce** | Etsy, Faire | Inventory, shipping, returns. Highest operational load. |
| **Service marketplace** | TaskRabbit, Thumbtack | Scheduling, on-site work, ratings critical. |

Most "we are a marketplace" startups are actually one of these five with marketing copy. Pick one and architect for it.

---

## Architecture at a glance

```mermaid
flowchart TB
  subgraph Edge
    CDN[CloudFront]
    LB[ALB]
  end

  subgraph App["Application"]
    Buyer[Buyer Web/App]
    Seller[Seller Dashboard]
    Admin[Operations Console]
    API[REST + GraphQL API]
  end

  subgraph Domain["Domain Services"]
    Catalog[Catalog Service]
    Search[Search Service]
    Inventory[Inventory Service]
    Pricing[Pricing Engine]
    Order[Order Service]
    Payment[Payment Service]
    Fulfillment[Fulfillment]
    Trust[Trust & Safety]
  end

  subgraph Data
    PG[(PostgreSQL)]
    ES[(Elasticsearch)]
    Redis[(Redis)]
    S3[(S3)]
  end

  subgraph External
    Stripe
    Shippers[Shipping APIs]
    KYC[KYC / Sanctions]
    Email[SES]
  end

  CDN --> LB --> API
  Buyer & Seller & Admin --> API
  API --> Catalog & Search & Inventory & Pricing & Order & Payment & Fulfillment & Trust
  Catalog --> PG
  Search --> ES
  Inventory --> PG
  Order --> PG
  Payment --> Stripe
  Trust --> KYC
  Fulfillment --> Shippers
```

**Even in a Rails monolith, treat the bold-faced names as services with hard interface boundaries.** They will become extractable when you need them to be.

---

## Folder structure

```
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   ├── 01-business-models.md
│   ├── 02-roles.md
│   ├── 03-search.md
│   ├── 04-inventory.md
│   ├── 05-payments.md
│   ├── 06-orders.md
│   ├── 07-fulfillment.md
│   ├── 08-reporting.md
│   ├── 09-notifications.md
│   ├── 10-trust-safety.md
│   ├── 11-aws.md
│   └── 12-scaling.md
├── diagrams/
│   ├── order-lifecycle.mmd
│   ├── stripe-connect.mmd
│   ├── search-pipeline.mmd
│   └── fraud-pipeline.mmd
└── examples/
    ├── listing_model.rb
    ├── search_query.rb
    ├── checkout_service.rb
    ├── payout_job.rb
    └── trust_score.rb
```

---

## Buyer / seller / admin architecture

A marketplace is **three apps in one codebase**:

```mermaid
flowchart LR
  subgraph Frontend
    BUYER[Buyer Frontend<br/>Next.js]
    SELLER[Seller Dashboard<br/>React]
    ADMIN[Ops Console<br/>Rails + Hotwire]
  end

  subgraph Backend["Rails Backend"]
    BAPI[/api/buyer/]
    SAPI[/api/seller/]
    AAPI[/admin/]
    Core[Domain Services]
  end

  BUYER --> BAPI
  SELLER --> SAPI
  ADMIN --> AAPI
  BAPI & SAPI & AAPI --> Core
```

**Why three surfaces, not one:**

- Buyer pages are SEO-critical and need server-rendered marketing landing pages.
- Seller dashboards are dense data UIs — best served by a React SPA.
- Admin is high-trust, lower-traffic, and benefits from Rails-native speed (Hotwire / Turbo).

Each surface authenticates differently:
- **Buyer**: email/password + social, optional guest checkout.
- **Seller**: requires email verification, business identity verification before payouts unlock.
- **Admin**: SSO only, 2FA required, IP-restricted in production.

---

## Search architecture

Search is the marketplace product. If it is bad, the marketplace is bad.

```mermaid
flowchart LR
  PG[(Postgres)] -->|CDC / outbox| Indexer[Indexer Job]
  Indexer --> ES[(Elasticsearch)]
  Buyer --> API[Search API]
  API --> Query[Query Builder]
  Query --> ES
  ES --> Ranker[Ranker]
  Ranker --> Personalize[Personalization]
  Personalize --> API
  API --> Buyer
```

### Indexing

- **Outbox pattern**: writes to Postgres also write a row to `search_index_events`. A worker drains it into Elasticsearch.
- **Re-index from source of truth** on schema changes. Never edit ES documents in place from multiple writers.
- **Per-environment alias swap** for zero-downtime reindexing (`listings_v3` → alias `listings`).

### Ranking

Search ranking is a layered function:

1. **Filter** — hard constraints (price range, category, in-stock).
2. **Match** — BM25 on title/description, synonym expansion.
3. **Boost** — seller rating, freshness, sponsored placement, personalization.
4. **Diversify** — prevent any one seller from dominating page 1.
5. **A/B test** — every ranking change ships behind an experiment.

### Querying

```ruby
class ListingSearch
  def initialize(buyer:, params:)
    @buyer = buyer
    @params = params
  end

  def call
    ListingIndex.search(
      query: query_clause,
      filters: filter_clause,
      sort: sort_clause,
      page: @params[:page],
      per_page: 24
    ).then { |result| Ranker.apply(result, buyer: @buyer) }
  end
end
```

---

## Inventory management

The hardest problem in marketplace inventory is **honesty under concurrency**: two buyers reaching for the last unit.

```mermaid
sequenceDiagram
  participant B1 as Buyer A
  participant B2 as Buyer B
  participant API
  participant DB as Postgres

  B1->>API: Add to cart (qty 1)
  B2->>API: Add to cart (qty 1)
  API->>DB: SELECT FOR UPDATE on inventory row
  API->>DB: Reserve 1 unit
  Note over DB: 1 unit remaining
  API->>DB: SELECT FOR UPDATE
  API->>DB: 1 unit available, reserve
  Note over DB: 0 units remaining
  B1->>API: Checkout
  B2->>API: Add another (qty 1)
  API-->>B2: Out of stock
```

**Patterns:**

- **Row-level lock (`SELECT FOR UPDATE`)** for reservation. Optimistic locks (`version` column) for low-contention items.
- **Reservation has a TTL.** Carts expire; the inventory goes back.
- **Multi-location stock** is modeled as `inventory_levels(listing_id, location_id, on_hand, reserved)`.
- **Replenishment is auditable.** Every change to `on_hand` writes a `stock_ledger` row with reason (sale, return, manual adjust, recount).
- **Oversell is a P1 alert.** If `on_hand < 0`, the system pages ops.

---

## Payments with Stripe Connect

For managed-transaction marketplaces, Stripe Connect (Standard, Express, or Custom) is almost always the answer. I have used all three.

| Stripe Connect type | When I use it |
|---|---|
| **Standard** | Sellers already have Stripe accounts; minimal liability on platform. |
| **Express** | Most common. Stripe handles KYC, dashboard, payouts. |
| **Custom** | Only when the UX must be fully native (no Stripe-branded screens) and you can afford the compliance work. |

```mermaid
sequenceDiagram
  participant B as Buyer
  participant P as Platform
  participant S as Stripe
  participant Sl as Seller

  B->>P: Checkout
  P->>S: PaymentIntent (destination=seller, application_fee=10%)
  S-->>B: 3DS / collect payment
  B->>S: Pay
  S->>P: webhook payment_intent.succeeded
  P->>P: Mark order paid, hold escrow if needed
  P->>P: Release on fulfillment confirmation
  S->>Sl: Payout (per Stripe schedule)
```

**Patterns:**

- **Destination charges** for most platforms — funds flow to seller minus platform fee, with platform liability minimized.
- **Separate charges and transfers** when escrow is required (funds sit on platform until fulfillment).
- **Application fee, not manual transfer**, for the platform's cut. Reconciliation is automatic.
- **Connected account onboarding is its own product surface.** Verification status, missing requirements, and capability gates are surfaced in the seller dashboard.
- **Payout cadence is per-seller.** New sellers on weekly; established sellers can request daily.

---

## Order management

Orders are the spine. Every other domain hangs off them.

```mermaid
stateDiagram-v2
  [*] --> Cart
  Cart --> Placed: checkout
  Placed --> Paid: payment_intent.succeeded
  Paid --> Fulfilling: seller accepts
  Paid --> Cancelled: buyer cancels in window
  Fulfilling --> Shipped: tracking attached
  Shipped --> Delivered: carrier confirms
  Delivered --> Closed: return window expires
  Delivered --> ReturnRequested: buyer requests return
  ReturnRequested --> Refunded: approved
  ReturnRequested --> Closed: denied
  Paid --> Disputed: chargeback
  Disputed --> Refunded: lost
  Disputed --> Closed: won
```

**Modeling rules:**

- The state machine lives in code (`aasm` or a hand-rolled one), with every transition writing to `order_events`.
- **Money is stored in integer cents**, with currency on the order. No floats. Ever.
- **Line items snapshot product data** at order time. Renaming a product does not rewrite history.
- **Taxes, shipping, discounts, and fees are separate line items**, not deductions baked into price.
- **Refunds are partial-aware** at the line-item level.

---

## Fulfillment workflows

```mermaid
flowchart LR
  Order[Order Paid] --> Route{Fulfillment Type}
  Route -->|Self-ship| Seller[Seller Dashboard Task]
  Route -->|3PL| ThreePL[3PL API Push]
  Route -->|Dropship| Vendor[Vendor PO]
  Route -->|Digital| Issue[Issue License / File]
  Seller & ThreePL & Vendor --> Track[Tracking Number]
  Track --> Carrier[Carrier Webhook]
  Carrier --> Update[Update Order State]
  Update --> Notify[Notify Buyer]
```

- **Carrier-agnostic tracking layer.** Aftership, EasyPost, or similar — never write code against a single carrier's API.
- **Shipping rate calculation at checkout** uses the actual carrier rate, not estimates.
- **Fulfillment SLAs per seller**, surfaced as a metric on their dashboard. Repeated misses degrade their search rank.

---

## Reporting architecture

Reporting on the OLTP database is how you take production down. Don't.

```mermaid
flowchart LR
  PG[(Postgres OLTP)] -->|logical replication| PGR[(Replica)]
  PG -->|CDC| Warehouse[(Snowflake / Redshift)]
  PGR --> AdminReports[Operational Reports]
  Warehouse --> dbt[dbt Models]
  dbt --> Metabase[Metabase / Looker]
  dbt --> Internal[Internal Dashboards]
  PG --> RealTime[Materialized Views<br/>for live KPIs]
```

**Patterns:**

- **Operational reports** (yesterday's sales, today's open orders) run on the read replica.
- **Analytical reports** (LTV cohorts, GMV trends, search funnel) run in the warehouse via dbt.
- **Live KPIs** (homepage GMV ticker) use materialized views refreshed every 60s.
- **Seller-facing reports** are cached per seller, expired on order state change.

---

## Notification systems

```mermaid
flowchart LR
  Event[Domain Event] --> Dispatcher
  Dispatcher --> Pref[Preference Filter]
  Pref --> Email[SES]
  Pref --> SMS[Twilio]
  Pref --> Push[Web Push / APNs]
  Pref --> InApp[In-App Inbox]
  Dispatcher --> Audit[(notifications)]
```

Two-sided notification surfaces:

| Event | Buyer channels | Seller channels |
|---|---|---|
| Order placed | Email + in-app | Email + SMS + in-app |
| Order shipped | Email + push | — |
| Question asked | Email + push + in-app | Email + SMS + in-app |
| Payout sent | — | Email + in-app |
| Dispute opened | Email | Email + SMS + in-app |

Sellers default to **more aggressive channels** because a missed seller notification costs them money.

---

## Fraud prevention

The marketplace fraud surfaces I have had to handle:

| Vector | Detection | Mitigation |
|---|---|---|
| Stolen card | Stripe Radar + velocity checks | Block, hold funds, require 3DS |
| Account takeover | Login anomalies, device fingerprint | Step-up auth, email/SMS notify |
| Seller collusion (wash trades) | Buyer/seller graph analysis | Manual review queue |
| Counterfeit listings | Image hash matches, keyword detection | Auto-takedown + appeal |
| Triangulation fraud | Address mismatch, shipping anomaly | Hold first payout, manual review |
| Refund fraud | Repeated refund pattern per buyer | Tighten return policy per buyer score |

```mermaid
flowchart LR
  Order --> Signals[Signal Collection]
  Signals --> Score[Trust Score]
  Score --> Decision{Decision}
  Decision -->|allow| Proceed
  Decision -->|review| Queue[Manual Review Queue]
  Decision -->|deny| Block
  Queue --> Ops[Ops Reviewer]
  Ops --> Feedback[Feedback to Model]
```

- **Trust scores are explainable.** Reviewers see *why* an order was flagged, not just a number.
- **Decisions are reversible.** False positives must be unstuck quickly or buyers churn.
- **Models are retrained from labeled outcomes.** Every reviewer action is labeled data.

---

## AWS infrastructure

```mermaid
flowchart TB
  subgraph VPC
    subgraph Public
      ALB
      NAT
    end
    subgraph PrivateApp
      ECS[ECS Fargate<br/>Web + Workers]
    end
    subgraph PrivateData
      RDS[(RDS Postgres<br/>Multi-AZ)]
      RDSR[(Read Replica)]
      EC[(ElastiCache Redis)]
      ES[(OpenSearch)]
    end
  end

  R53[Route 53] --> CF[CloudFront] --> WAF --> ALB
  ALB --> ECS
  ECS --> RDS & RDSR & EC & ES
  ECS --> S3[(S3)]
  ECS --> SES
  ECS --> SQS
  SQS --> Lambda[Lambda Workers]
```

**Choices and why:**

- **ECS Fargate over EKS** for most marketplaces. Lower ops cost; you do not need K8s primitives for this workload.
- **OpenSearch over self-hosted ES.** AWS handles patching; cluster restarts on Black Friday are not where you want to be.
- **SQS for async work that does not need Sidekiq's UI**, especially for cross-service events.
- **S3 with CloudFront** for all product imagery, with on-the-fly resize via Lambda@Edge or Imgix.

---

## Database design

### Core tables (abbreviated)

```mermaid
erDiagram
  SELLERS ||--o{ LISTINGS : owns
  LISTINGS ||--o{ INVENTORY_LEVELS : has
  LISTINGS ||--o{ LISTING_IMAGES : has
  BUYERS ||--o{ ORDERS : places
  ORDERS ||--o{ ORDER_ITEMS : contains
  ORDER_ITEMS }o--|| LISTINGS : references
  ORDERS ||--o{ PAYMENTS : has
  ORDERS ||--o{ SHIPMENTS : has
  ORDERS ||--o{ ORDER_EVENTS : logs
  SELLERS ||--o{ PAYOUTS : receives
  ORDERS ||--o{ REVIEWS : produces
```

### Schema discipline

- **Money is `bigint` cents + `currency` text** on every monetary row.
- **Timestamps are `timestamptz`.**
- **Public IDs use prefixed slugs** (`lst_`, `ord_`, `slr_`) — easier in logs, harder to enumerate.
- **`order_events` is append-only.** No edits; reconstruct state from the log if needed.
- **Soft delete (`discarded_at`) on listings and sellers.** Hard delete on PII per data retention policy.
- **Partitioning** on `order_events` and `audit_logs` by month once the table passes ~50M rows.

---

## Scaling strategies

The order I reach for things, having operated marketplaces from 10 to 100k orders/day:

1. **Cache the listing page.** Vary by listing version. Page 1 of search is hit 100x more than page 50.
2. **Read replicas for seller dashboards and admin.**
3. **Move search to Elasticsearch / OpenSearch.** Postgres full-text is fine until it isn't.
4. **CDN the product images aggressively.** They are 80% of marketplace bytes.
5. **Async every external API call.** Stripe, shipping, KYC — none of these belong in a request cycle.
6. **Separate Sidekiq fleets per workload.** Don't let a slow KYC backlog block order confirmations.
7. **Materialized views for live KPIs.**
8. **Partition append-only tables** before they become unmanageable.
9. **Pre-compute seller payout statements** nightly; they don't need to be real-time.

---

## Future enhancements

- Reference Terraform for the full marketplace stack
- Worked example of multi-currency settlement (FX handling, hedging)
- Auction / RFQ patterns for B2B procurement marketplaces
- Recommendation system architecture (collaborative + content-based)
- Trust & safety case studies (with sanitized incident timelines)
- GraphQL schema patterns for buyer + seller surfaces

---

## Contributing

Pull requests welcome. If you have operated a marketplace and have lessons that contradict the patterns here, file an issue. The map is not the territory and I have made every mistake at least once.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).

---

## Author

Built by an engineer who has shipped production marketplaces across B2B procurement, services, and e-commerce. Reach out via the project links above.

# Software/System Design Document (SSD)

# SEO-First Owned Commerce Platform

---

# 1. System Overview

## 1.1 Purpose

Dokumen ini mendefinisikan architecture dan technical design untuk platform ecommerce SEO-first yang ditujukan untuk brand owner dan UMKM Indonesia.

SSD menjadi reference utama untuk:

* implementation architecture
* AI-assisted development
* engineering consistency
* deployment strategy
* scalability direction

---

# 1.2 Architecture Philosophy

## Core Principles

```txt id="m4x8pk"
SSR-first
Server-centric
SEO-first
Modular monolith
TDD-first
Low operational complexity
Maintainable architecture
Explicit over clever
```

---

# 1.3 System Goals

System dirancang untuk:

* fast storefront rendering
* SEO optimization
* low infrastructure cost
* maintainable codebase
* small-team operation
* fast iteration
* AI coding friendliness

---

# 2. High-Level Architecture

# 2.1 Architecture Style

System menggunakan:

```txt id="r7n2qw"
Modular Monolith
```

Semua domain berjalan dalam:

* single codebase
* shared database
* shared deployment

Namun domain tetap isolated secara logical.

---

# 2.2 High-Level Flow

```txt id="q3v9mk"
Browser
→ Cloudflare CDN
→ SvelteKit SSR
→ Domain Services
→ PostgreSQL
```

---

# 2.3 Core System Components

## Frontend Layer

Responsibilities:

* SSR rendering
* storefront UI
* admin UI
* routing
* forms

Technology:

* SvelteKit
* Tailwind CSS

---

## Application Layer

Responsibilities:

* server actions
* route handling
* orchestration

---

## Domain Layer

Responsibilities:

* business rules
* pricing
* inventory
* checkout logic
* order transitions

Location:

```txt id="u5m1px"
packages/domain
```

---

## Persistence Layer

Responsibilities:

* database access
* repositories
* migrations

Technology:

* PostgreSQL
* Drizzle ORM

---

# 3. Infrastructure Design

# 3.1 Hosting Architecture

## Platform

```txt id="h2q8vr"
Cloudflare Pages
```

---

## CDN

```txt id="j6m4pk"
Cloudflare CDN
```

---

## Object Storage

```txt id="d8v1qx"
Cloudflare R2
```

---

## Database

```txt id="a3r7mw"
Supabase PostgreSQL
```

---

# 3.2 Deployment Strategy

## MVP Deployment

```txt id="k9x2mq"
1 deployment = 1 merchant
```

---

## Why

Chosen to reduce:

* multi-tenant complexity
* auth complexity
* operational overhead
* SEO complexity

---

# 3.3 Environment Structure

## Environments

```txt id="w5n8pk"
local
staging
production
```

---

# 4. Application Structure

# 4.1 Monorepo Structure

```txt id="f7m3qx"
apps/
  web/

packages/
  auth/
  db/
  domain/
  validation/
  ui/
  shared/
  testing/
```

---

# 4.2 Web Application Structure

```txt id="t1q9vr"
apps/web/
  src/
    routes/
    lib/
```

---

# 4.3 Domain Layer Structure

```txt id="x4m2pk"
packages/domain/
  catalog/
  inventory/
  cart/
  checkout/
  orders/
  payments/
  customers/
  cms/
  seo/
  analytics/
  media/
```

---

# 5. Request Flow Design

# 5.1 Storefront Rendering Flow

```txt id="n8v5mq"
Browser Request
→ SvelteKit Route
→ Domain Service
→ Repository
→ PostgreSQL
→ SSR HTML Response
```

---

# 5.2 Checkout Flow

```txt id="d2q7pk"
Customer Checkout
→ Validate Cart
→ Reserve Inventory
→ Calculate Totals
→ Create Order
→ Reduce Stock
→ Return Payment Instructions
```

---

# 5.3 Payment Verification Flow

```txt id="a7m3rx"
Customer Upload Proof
→ Admin Verification
→ Update Payment Status
→ Update Order Status
→ Trigger Notification
```

---

# 5.4 Inventory Reservation Flow

```txt id="w1q8mv"
Checkout Start
→ Reserve Stock
→ Create Expiration
→ Successful Checkout OR Expiry
→ Finalize OR Release Stock
```

---

# 6. Database Design

# 6.1 Database Type

```txt id="r5x2pk"
PostgreSQL
```

---

# 6.2 ORM

```txt id="v8m1qt"
Drizzle ORM
```

---

# 6.3 Database Design Principles

* normalized entities
* explicit relationships
* immutable order snapshots
* SEO-friendly structure
* reservation-safe inventory

---

# 6.4 Critical Database Domains

## Catalog

Tables:

* products
* product_variants
* categories

---

## Orders

Tables:

* orders
* order_items
* order_status_logs

---

## Inventory

Tables:

* inventory_transactions
* inventory_reservations

---

## CMS

Tables:

* pages
* page_sections

---

# 6.5 Money Handling

Never use float.

Use:

* NUMERIC
  or
* integer cents

---

# 7. Domain Design

# 7.1 Catalog Domain

Responsibilities:

* product management
* variants
* categories
* SEO metadata

---

## Core Services

```txt id="u6q3pk"
createProduct()
publishProduct()
searchProducts()
generateSlug()
```

---

# 7.2 Inventory Domain

Responsibilities:

* stock validation
* stock reservation
* stock transactions

---

## Core Services

```txt id="p9m4vr"
reserveInventory()
releaseInventory()
validateInventory()
```

---

# 7.3 Cart Domain

Responsibilities:

* cart state
* pricing calculations
* coupon logic

---

## Core Services

```txt id="x2n7qw"
calculateCart()
applyCoupon()
validateCart()
```

---

# 7.4 Checkout Domain

Responsibilities:

* checkout orchestration
* order creation
* payment instruction generation

---

## Core Services

```txt id="k4m8px"
createCheckout()
createOrder()
validateCheckout()
```

---

# 7.5 Orders Domain

Responsibilities:

* order lifecycle
* order transitions
* fulfillment flow

---

## Core Services

```txt id="d7q2mv"
updateOrderStatus()
completeOrder()
```

---

# 7.6 CMS Domain

Responsibilities:

* landing pages
* modular sections
* template rendering

---

# 7.7 SEO Domain

Responsibilities:

* metadata
* sitemap
* JSON-LD
* canonical URLs
* redirects

---

# 8. SEO System Design

# 8.1 SEO Philosophy

SEO is treated as:

* platform-level architecture concern

NOT:

* optional marketing feature

---

# 8.2 SEO Rendering Strategy

All public pages:

* SSR rendered
* crawlable
* metadata complete

---

# 8.3 URL Structure

```txt id="m3v8pk"
/:category_slug/:product_slug
```

---

# 8.4 Structured Data

Automatically generated:

* Product schema
* Breadcrumb schema
* Organization schema

---

# 8.5 Sitemap Strategy

Automatically include:

* published products
* categories
* landing pages

Exclude:

* drafts
* admin pages

---

# 9. CMS Design

# 9.1 CMS Model

CMS menggunakan:

* modular section architecture

---

# 9.2 Section Structure

```txt id="q6m1vt"
page
└── sections[]
```

---

# 9.3 Supported Sections

* hero
* featured products
* testimonials
* FAQ
* CTA
* rich text
* image banner

---

# 9.4 Template Types

## Catalog Template

Focus:

* product browsing
* category SEO

---

## Digital Product Template

Focus:

* PAS/AIDA sales pages

---

## Service Template

Focus:

* lead generation

---

# 10. Inventory System Design

# 10.1 Reservation-Based Inventory

Inventory uses:

* reservation-first approach

---

# 10.2 Reservation Rules

Checkout:

* reserves stock
* creates expiration
* prevents overselling

---

# 10.3 Stock Rules

```txt id="f2q8mk"
stock >= 0
```

always enforced.

---

# 10.4 Inventory Safety

System must prevent:

* negative stock
* concurrent overselling
* duplicate reservations

---

# 11. Payment System Design

# 11.1 MVP Payment Strategy

Use:

* manual bank transfer

---

# 11.2 Payment Flow

```txt id="j5m9qx"
checkout
→ upload proof
→ admin verify
→ order paid
```

---

# 11.3 Reasoning

Chosen to:

* reduce integration complexity
* accelerate launch
* reduce operational cost

---

# 12. Search Design

# 12.1 Search Technology

Use PostgreSQL native search.

---

## Extensions

```sql id="v4q7pk"
pg_trgm
unaccent
```

---

# 12.2 Search Features

* keyword search
* category filtering
* sorting

---

# 12.3 Avoid Early

Do not use:

* Elasticsearch
* Algolia
* vector search
* AI search

---

# 13. Security Design

# 13.1 Authentication

Use:

* Better Auth

---

# 13.2 Authorization

MVP roles:

* owner
* customer

---

# 13.3 File Upload Security

Uploads validated for:

* mime type
* extension
* size

---

# 13.4 Protected Areas

Protected:

* admin routes
* customer account pages

---

# 14. Performance Design

# 14.1 Performance Priorities

Prioritize:

* fast TTFB
* low JS payload
* SSR rendering
* edge caching

---

# 14.2 Image Optimization

Images:

* optimized automatically
* delivered via CDN

---

# 14.3 Caching Strategy

Use:

* Cache-Control
* stale-while-revalidate
* edge caching

---

# 15. Testing Design

# 15.1 TDD Strategy

Development flow:

```txt id="r8m2qx"
1. failing test
2. minimal implementation
3. passing test
4. refactor
```

---

# 15.2 Testing Pyramid

## Unit Tests

Focus:

* pricing
* inventory
* discounts
* order transitions

---

## Integration Tests

Focus:

* checkout flow
* auth flow
* DB operations

---

## E2E Tests

Focus:

* storefront
* checkout
* admin operations

---

# 15.3 Critical TDD Domains

Highest testing priority:

```txt id="y1q7pk"
inventory
checkout
pricing
discounts
orders
SEO rendering
```

---

# 16. Operational Design

# 16.1 Merchant Onboarding

Flow:

```txt id="u4m9vq"
merchant form
→ spreadsheet import
→ storefront setup
→ review
→ go live
```

---

# 16.2 Product Import

Supported:

* Excel
* Google Sheets

---

# 16.3 Media Workflow

* upload media
* assign to products/pages
* optimize automatically

---

# 17. Future Scalability Direction

# Allowed Future Expansion

Possible later:

* Midtrans
* Xendit
* shipping APIs
* blog engine
* marketing automation
* multi-tenant SaaS

---

# Explicitly Deferred

Do NOT build early:

```txt id="c7m3pk"
microservices
event bus
plugin marketplace
advanced realtime
enterprise RBAC
drag-drop builders
```

---

# 18. Final Architecture Principles

```txt id="z2q8mv"
Prefer boring systems.
Prefer maintainability over cleverness.
Prefer server-side rendering.
Prefer explicit domain boundaries.
Prefer iteration speed over premature scale.
```

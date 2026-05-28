# Task Breakdown — SEO-First Commerce Platform MVP

> Merged from issues.md + task.md

# Task Breakdown Philosophy

Task breakdown dirancang untuk:

* AI-assisted implementation
* sprint planning
* solo founder execution
* domain isolation
* incremental shipping

Setiap task harus:

* independently implementable
* testable
* reviewable
* deployable

---

# PHASE 0 — Foundation Setup

# 0.1 Monorepo Setup

## Tasks

* initialize pnpm workspace
* setup apps/web
* setup packages/*
* configure TypeScript
* configure ESLint
* configure Prettier
* configure environment variables
* setup path aliases

---

# Acceptance

* workspace runs correctly
* packages import correctly
* hot reload working

---

# 0.2 SvelteKit Setup

## Tasks

* initialize SvelteKit SSR app
* setup Tailwind CSS
* setup shadcn-svelte
* configure layouts
* configure routing groups

---

# Acceptance

* SSR rendering works
* Tailwind styles render correctly

---

# 0.3 Database Setup

## Tasks

* setup PostgreSQL connection
* configure Drizzle ORM
* setup migration system
* setup schema folder structure
* create migration scripts

---

# Acceptance

* migrations run successfully
* schema sync works

---

# 0.4 Auth Setup

## Tasks

* install Better Auth
* configure auth provider
* setup sessions
* setup protected routes
* implement login flow
* implement register flow

---

# Acceptance

* customer registration works
* login/logout works
* admin routes protected

---

# 0.5 Testing Setup

## Tasks

* setup Vitest
* setup Playwright
* setup Testing Library
* create testing helpers
* configure test environment

---

# Acceptance

* unit tests runnable
* E2E tests runnable

---

# PHASE 1 — Catalog & Storefront

# 1.1 Category Schema

## Tasks

* create categories table
* create category repository
* implement category CRUD
* implement category slug generation
* write category validators
* write category tests

---

# Acceptance

* categories manageable
* category slugs unique

---

# 1.2 Product Schema

## Tasks

* create products table
* create product variants table
* create tags tables
* create media relations
* implement repositories
* implement validators
* implement CRUD services

---

# Acceptance

* products creatable
* products editable
* variants manageable

---

# 1.3 Product SEO

## Tasks

* implement slug generation
* implement slug uniqueness validation
* implement canonical URLs
* implement redirects table
* implement SEO metadata fields

---

# Acceptance

* SEO URLs generated
* redirects created after slug changes

---

# 1.4 Media System

## Tasks

* configure Cloudflare R2
* implement image upload
* implement media library
* implement image optimization
* implement alt text support

---

# Acceptance

* images upload correctly
* media reusable
* images optimized

---

# 1.5 Storefront Homepage

## Tasks

* build storefront layout
* build navigation
* build footer
* build homepage template
* implement responsive layout

---

# Acceptance

* homepage SSR rendered
* mobile responsive

---

# 1.6 Product Detail Page

## Tasks

* build PDP route
* implement product fetching
* build gallery UI
* build variant selector
* build add-to-cart CTA
* build related products section

---

# Acceptance

* variants update correctly
* add to cart works

---

# 1.7 Category Pages

## Tasks

* build category routes
* implement product listing
* implement sorting
* implement filtering
* implement pagination

---

# Acceptance

* products filter correctly
* sorting works correctly

---

# 1.8 Search System

## Tasks

* configure pg_trgm
* configure unaccent
* implement product search
* implement search filtering
* implement search sorting

---

# Acceptance

* keyword search works
* search performance acceptable

---

# 1.9 SEO Engine

## Tasks

* generate metadata
* generate sitemap.xml
* generate robots.txt
* implement JSON-LD
* implement canonical URLs

---

# Acceptance

* pages indexable
* structured data valid

---

# PHASE 2 — Cart, Inventory & Checkout

# 2.1 Cart Schema

## Tasks

* create carts table
* create cart items table
* implement repositories
* implement cart services
* implement cart calculations

---

# Acceptance

* cart persistence works
* totals calculated correctly

---

# 2.2 Inventory System

## Tasks

* create inventory transactions table
* create reservations table
* implement reserve inventory service
* implement release inventory service
* implement stock validation

---

# Acceptance

* overselling prevented
* reservations expire correctly

---

# 2.3 Add To Cart Flow

## Tasks

* implement add-to-cart action
* implement quantity update
* implement remove item
* implement cart validation

---

# Acceptance

* cart updates correctly
* invalid stock blocked

---

# 2.4 Customer Accounts

## Tasks

* create customer profile tables
* implement address management
* implement account dashboard
* implement order history

---

# Acceptance

* customer data manageable
* order history visible

---

# 2.5 Checkout Flow

## Tasks

* build checkout step 1
* build checkout step 2
* implement address validation
* implement pricing calculations
* implement shipping calculations
* implement order review

---

# Acceptance

* checkout completes successfully
* order summary accurate

---

# 2.6 Order Creation

## Tasks

* create orders tables
* create order items tables
* implement order snapshots
* implement order creation service
* implement order status logs

---

# Acceptance

* orders immutable
* snapshots preserved

---

# PHASE 3 — Payments & Fulfillment

# 3.1 Payment Proof Upload

## Tasks

* create payment proof schema
* implement upload flow
* implement validation
* implement proof viewer

---

# Acceptance

* proof uploads correctly
* invalid uploads rejected

---

# 3.2 Payment Verification

## Tasks

* implement verify payment action
* implement reject payment action
* update order status logic
* implement payment logs

---

# Acceptance

* verified payment updates order
* duplicate verification blocked

---

# 3.3 Order Management

## Tasks

* build orders list page
* build order detail page
* build status timeline
* build fulfillment actions

---

# Acceptance

* merchant manages orders correctly

---

# 3.4 Shipping Workflow

## Tasks

* implement tracking number field
* implement shipped action
* implement completed action

---

# Acceptance

* tracking stored correctly
* status transitions valid

---

# 3.5 Email Notifications

## Tasks

* setup email provider
* implement order created email
* implement payment verified email
* implement order shipped email
* implement email logs

---

# Acceptance

* emails sent correctly
* failed emails logged

---

# PHASE 4 — CMS & Landing Pages

# 4.1 CMS Schema

## Tasks

* create pages table
* create sections table
* implement repositories
* implement page services

---

# Acceptance

* pages manageable
* sections persisted correctly

---

# 4.2 Section Renderer

## Tasks

* implement section renderer
* implement dynamic rendering
* implement section ordering

---

# Acceptance

* sections render SSR
* section ordering works

---

# 4.3 CMS Sections

## Tasks

* build hero section
* build featured products section
* build FAQ section
* build testimonials section
* build CTA section
* build rich text section

---

# Acceptance

* sections editable
* pages publishable

---

# 4.4 Landing Pages

## Tasks

* implement landing page routes
* implement SEO metadata
* implement template selection

---

# Acceptance

* landing pages SEO optimized

---

# PHASE 5 — Merchant Operations

# 5.1 Product Import

## Tasks

* build import parser
* build spreadsheet validator
* implement import preview
* implement error reporting

---

# Acceptance

* spreadsheet imports successfully
* invalid rows reported

---

# 5.2 Discounts

## Tasks

* create coupons table
* implement coupon validation
* implement discount calculations
* implement usage limits

---

# Acceptance

* discounts calculate correctly
* expired coupons blocked

---

# 5.3 Analytics Dashboard

## Tasks

* implement sales aggregation
* implement order aggregation
* implement best sellers calculation
* implement low stock warnings

---

# Acceptance

* dashboard metrics accurate

---

# 5.4 Customer Management

## Tasks

* build customer list page
* implement customer search
* implement notes
* implement tags

---

# Acceptance

* customer management usable

---

# PHASE 6 — Polish & Production Hardening

# 6.1 Performance Optimization

## Tasks

* optimize SSR rendering
* optimize image delivery
* reduce JS payload
* implement edge caching

---

# Acceptance

* Lighthouse performance high
* mobile performance acceptable

---

# 6.2 SEO Validation

## Tasks

* validate metadata
* validate structured data
* validate sitemap
* validate canonical URLs

---

# Acceptance

* SEO audit passes

---

# 6.3 Security Hardening

## Tasks

* validate uploads
* validate auth guards
* implement rate limiting
* secure admin routes

---

# Acceptance

* protected routes secure
* uploads validated safely

---

# 6.4 Error Handling

## Tasks

* implement error boundaries
* implement empty states
* implement fallback UI
* implement logging

---

# Acceptance

* app fails gracefully

---

# CRITICAL TDD TASKS

# Highest Priority Tests

## Inventory

* reservation logic
* concurrent checkout
* stock release

---

## Checkout

* totals calculation
* coupon application
* shipping calculation

---

## Orders

* status transitions
* order snapshots
* immutable totals

---

## SEO

* metadata generation
* canonical generation
* sitemap generation

---

# Suggested Sprint Sequence

# Sprint 1

```txt id="k3m8vq"
foundation
auth
database
testing
```

---

# Sprint 2

```txt id="n6q1pk"
catalog
media
SEO
storefront
```

---

# Sprint 3

```txt id="v2m7qx"
cart
inventory
checkout
orders
```

---

# Sprint 4

```txt id="r5q9mv"
payments
fulfillment
notifications
dashboard
```

---

# Sprint 5

```txt id="p8m2pk"
CMS
landing pages
discounts
analytics
```

---

# Final Execution Principle

```txt id="x1q7mr"
Ship vertical slices.
Keep domains isolated.
Avoid premature complexity.
Test business-critical logic first.
Optimize for iteration speed.
```

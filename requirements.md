# Software Requirements Specification (SRS)

# SEO-First Owned Commerce Platform

---

# 1. Introduction

## 1.1 Purpose

Dokumen ini mendefinisikan kebutuhan software untuk platform ecommerce SEO-first yang membantu brand owner dan UMKM Indonesia membangun storefront sendiri di luar marketplace.

SRS ini menjadi reference utama untuk:

* engineering implementation
* AI-assisted coding
* testing
* QA
* system validation

---

## 1.2 Product Scope

Platform menyediakan:

* SEO-first storefront
* product management
* inventory management
* checkout flow
* manual payment verification
* modular CMS
* customer management
* analytics dashboard

Target utama:

* brand owner Indonesia
* UMKM
* reseller
* digital product seller
* service business

---

## 1.3 Design Goals

System harus:

* SSR-first
* SEO optimized
* maintainable
* low operational complexity
* scalable secara modular
* fast to iterate
* AI-coding friendly

---

# 2. System Overview

## 2.1 System Architecture

Architecture menggunakan:

* modular monolith
* server-centric rendering
* SSR-first storefront
* PostgreSQL relational database

---

## 2.2 Technology Stack

### Frontend & Fullstack

* SvelteKit
* Tailwind CSS
* shadcn-svelte

---

### Backend

* SvelteKit server actions
* Node/Bun runtime

---

### Database

* PostgreSQL
* Supabase
* Drizzle ORM

---

### Storage

* Cloudflare R2

---

### Infrastructure

* Cloudflare Pages
* Cloudflare CDN

---

### Validation

* Zod

---

### Testing

* Vitest
* Playwright
* Testing Library

---

# 3. Functional Requirements

# 3.1 Authentication System

## Requirements

### AUTH-001

System harus mendukung:

* customer registration
* customer login
* customer logout

---

### AUTH-002

System harus mencegah duplicate email registration.

---

### AUTH-003

Admin area hanya dapat diakses oleh owner role.

---

### AUTH-004

Customer wajib login sebelum checkout.

---

# 3.2 Product Catalog

## Requirements

### CAT-001

Merchant dapat:

* create product
* update product
* publish/unpublish product
* delete product

---

### CAT-002

Product wajib memiliki:

* title
* slug
* description
* thumbnail
* price
* stock

---

### CAT-003

Product dapat memiliki multiple variants.

---

### CAT-004

Variant mendukung:

* custom price
* custom stock
* custom SKU
* custom image

---

### CAT-005

Draft products tidak boleh muncul di storefront.

---

### CAT-006

Published products harus:

* publicly accessible
* searchable
* included in sitemap

---

# 3.3 Inventory System

## Requirements

### INV-001

Stock tidak boleh negatif.

---

### INV-002

Stock dikurangi saat checkout berhasil dibuat.

---

### INV-003

System harus mendukung stock reservation.

---

### INV-004

Expired reservation harus otomatis release stock.

---

### INV-005

Concurrent checkout tidak boleh menyebabkan overselling.

---

# 3.4 Cart System

## Requirements

### CART-001

Customer dapat:

* add item
* remove item
* update quantity

---

### CART-002

Cart harus:

* validate stock
* calculate subtotal
* calculate discount
* calculate shipping

---

### CART-003

Cart harus support:

* percentage coupon
* fixed coupon
* free shipping coupon

---

# 3.5 Checkout System

## Requirements

### CHECKOUT-001

Checkout menggunakan 2-step flow.

---

### CHECKOUT-002

Step 1:

* customer information
* shipping address

---

### CHECKOUT-003

Step 2:

* order review
* shipping selection
* payment instructions

---

### CHECKOUT-004

Successful checkout membuat order dengan status:

```txt id="v7p3qx"
pending_payment
```

---

### CHECKOUT-005

Order totals immutable setelah order dibuat.

---

# 3.6 Payment System

## Requirements

### PAY-001

MVP payment method:

* manual bank transfer

---

### PAY-002

Customer dapat upload payment proof.

---

### PAY-003

Admin dapat:

* verify payment
* reject payment proof

---

### PAY-004

Verified payment mengubah order status menjadi:

```txt id="a4n8pk"
paid
```

---

# 3.7 Order Management

## Requirements

### ORDER-001

System mendukung status:

```txt id="t9q2mw"
pending_payment
paid
processing
shipped
completed
```

---

### ORDER-002

Invalid order status transitions harus ditolak.

---

### ORDER-003

Merchant dapat:

* update order status
* input tracking number
* complete order

---

### ORDER-004

System harus menyimpan order timeline.

---

# 3.8 CMS System

## Requirements

### CMS-001

Merchant dapat membuat:

* landing pages
* content pages

---

### CMS-002

Page builder menggunakan modular sections.

---

### CMS-003

Supported sections:

* hero
* featured products
* FAQ
* testimonials
* CTA
* image banner
* rich text

---

### CMS-004

Pages harus SSR rendered.

---

# 3.9 SEO System

## Requirements

### SEO-001

Storefront harus SSR rendered.

---

### SEO-002

System harus generate:

* metadata
* JSON-LD
* canonical URLs
* sitemap.xml
* robots.txt

---

### SEO-003

URLs harus:

* readable
* stable
* keyword friendly

---

### SEO-004

Product URL structure:

```txt id="k6m1rv"
/:category_slug/:product_slug
```

---

### SEO-005

Slug harus editable manual.

---

### SEO-006

Changing slug harus create redirect otomatis.

---

# 3.10 Search System

## Requirements

### SEARCH-001

Customer dapat search product berdasarkan keyword.

---

### SEARCH-002

Search support:

* category filtering
* sorting

---

### SEARCH-003

Supported sorting:

* newest
* price ascending
* price descending
* best selling

---

# 3.11 Analytics Dashboard

## Requirements

### ANALYTICS-001

Dashboard menampilkan:

* total sales
* total orders
* best selling products
* customer count
* low stock warning

---

### ANALYTICS-002

Dashboard harus load cepat.

---

# 3.12 Media System

## Requirements

### MEDIA-001

Merchant dapat upload images.

---

### MEDIA-002

Images harus:

* optimized automatically
* CDN delivered
* reusable

---

### MEDIA-003

Media support:

* alt text
* gallery usage
* variant image usage

---

# 3.13 Product Import System

## Requirements

### IMPORT-001

Merchant onboarding menggunakan:

* Excel
* Google Sheets

---

### IMPORT-002

Import system harus:

* validate rows
* report errors
* allow correction

---

# 4. Non-Functional Requirements

# 4.1 Performance

## PERF-001

Public storefront pages harus SSR rendered.

---

## PERF-002

Storefront optimized untuk mobile devices.

---

## PERF-003

Image optimization wajib aktif.

---

## PERF-004

Storefront harus memiliki:

* fast TTFB
* low JS payload

---

# 4.2 SEO

## SEO-NF-001

Published pages harus crawlable.

---

## SEO-NF-002

Draft pages tidak boleh indexable.

---

## SEO-NF-003

Structured data harus valid.

---

# 4.3 Security

## SEC-001

Protected routes wajib authenticated.

---

## SEC-002

Admin routes hanya untuk owner.

---

## SEC-003

Uploads wajib validate:

* mime type
* size
* file extension

---

## SEC-004

Passwords wajib hashed securely.

---

# 4.4 Maintainability

## MAINT-001

Business logic harus berada di domain layer.

---

## MAINT-002

Routes tidak boleh memiliki business logic.

---

## MAINT-003

Critical business flows wajib memiliki tests.

---

# 4.5 Scalability

## SCALE-001

Architecture menggunakan modular monolith.

---

## SCALE-002

1 deployment = 1 merchant store.

---

## SCALE-003

Avoid premature distributed systems.

---

# 5. Data Requirements

# 5.1 Core Entities

## Required Entities

* users
* customer_profiles
* customer_addresses
* categories
* products
* product_variants
* carts
* cart_items
* orders
* order_items
* coupons
* pages
* media

---

# 5.2 Required Global Fields

Major entities wajib memiliki:

```txt id="z8q2pk"
id
created_at
updated_at
deleted_at
```

---

# 5.3 Money Rules

Never use float.

Use:

* NUMERIC
  or
* integer cents

---

# 6. Business Rules

# 6.1 Inventory Rules

* stock tidak boleh negatif
* checkout reserve stock
* expired reservation restore stock

---

# 6.2 Order Rules

* order totals immutable
* order snapshots immutable
* valid transitions only

---

# 6.3 SEO Rules

* published pages included in sitemap
* draft pages excluded
* canonical URLs generated otomatis

---

# 7. Testing Requirements

# 7.1 Unit Tests

Highest priority:

* pricing logic
* inventory logic
* coupon calculations
* status transitions

---

# 7.2 Integration Tests

Focus:

* checkout flow
* auth flow
* DB operations
* payment verification

---

# 7.3 E2E Tests

Focus:

* storefront browsing
* add to cart
* checkout
* admin product creation

---

# 8. Deployment Requirements

# DEPLOY-001

Store deployed using:

* Cloudflare Pages

---

# DEPLOY-002

Object storage:

* Cloudflare R2

---

# DEPLOY-003

Database:

* Supabase PostgreSQL

---

# 9. Constraints

# Technical Constraints

Avoid early:

* microservices
* realtime infra
* plugin systems
* complex event buses
* advanced RBAC

---

# Operational Constraints

Prioritize:

* low infra cost
* fast iteration
* maintainability
* small-team operation

---

# 10. Success Criteria

System dianggap berhasil jika:

* merchant berhasil launch storefront
* merchant menerima order real
* storefront SEO indexable
* checkout stable
* inventory consistent
* merchant memiliki customer database sendiri
* system maintainable oleh small team

---

# Final System Principle

```txt id="w1m8qx"
Prefer boring systems.
Prefer explicit flows.
Prefer maintainability over cleverness.
Prefer iteration speed over premature scale.
```

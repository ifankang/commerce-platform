# Core PRD — SEO-First Owned Commerce Platform

## Product Overview

### Summary

Platform ecommerce SEO-first untuk brand owner dan UMKM Indonesia yang ingin membangun traffic dan customer sendiri di luar marketplace seperti Shopee dan TikTok Shop.

Platform membantu merchant memiliki:

* website brand sendiri
* SEO-friendly storefront
* customer database sendiri
* kontrol penuh terhadap transaksi dan branding

Fokus utama bukan menjadi marketplace baru, tetapi membantu merchant membangun “owned audience” dan “owned traffic”.

---

## Problem Statement

Banyak brand owner dan UMKM Indonesia bergantung penuh pada marketplace.

Masalah utama:

* margin tergerus komisi dan ads
* sulit membangun brand sendiri
* customer data dimiliki marketplace
* traffic tidak bisa dimiliki
* kompetisi sangat red ocean
* repeat customer rendah
* toko sulit berkembang tanpa ads

Solusi ecommerce existing terlalu:

* generic
* kompleks
* tidak SEO-first
* dibuat untuk pasar global, bukan workflow Indonesia

Merchant membutuhkan solusi yang:

* cepat launch
* SEO-friendly
* mudah dikelola
* biaya rendah
* fokus menghasilkan traffic organik dan customer sendiri

---

# Target Users

## Primary Target

### Brand Owner Indonesia

Brand yang:

* sudah jualan di marketplace
* mulai sadar ketergantungan platform
* ingin membangun brand asset sendiri
* ingin mendapatkan traffic dari Google

Contoh:

* skincare
* fashion
* herbal
* aksesoris
* home living
* local D2C brands

---

## Secondary Target

### UMKM & Reseller

Seller yang:

* lelah perang harga di marketplace
* ingin punya website sendiri
* ingin ranking di Google
* ingin membangun customer database

---

# Product Positioning

## Core Positioning

“SEO-first owned-commerce platform untuk brand Indonesia.”

Bukan:

* marketplace
* no-code website builder
* enterprise commerce suite

Tetapi:

* commerce platform yang membantu merchant mendapatkan traffic sendiri dan memiliki customer sendiri.

---

# Product Strategy

## Initial Strategy

Platform dimulai sebagai:

* assisted onboarding commerce platform

Bukan:

* self-serve SaaS

Tim membantu:

* setup storefront
* import produk
* konfigurasi awal
* publish store

Pendekatan ini dipilih untuk:

* mempercepat launch
* mengurangi complexity
* meningkatkan feedback loop
* mengurangi onboarding friction
* menjaga kualitas implementasi awal

---

# MVP Goals

Merchant dapat:

* memiliki storefront sendiri
* upload dan publish produk
* menerima order
* menerima pembayaran transfer manual
* mengelola customer
* memiliki halaman SEO-friendly
* mulai mendapatkan traffic organik

---

# Success Metric

## Primary Success Metric

Minimal 1 merchant aktif berhasil:

* launch store
* menerima order
* terbantu keluar dari ketergantungan marketplace

---

# Core Product Principles

## SEO-First Architecture

SEO bukan fitur tambahan.

SEO harus menjadi concern utama di:

* routing
* rendering
* CMS
* URL structure
* metadata
* internal linking
* performance

---

## SSR-First

Storefront menggunakan SSR untuk:

* fast indexing
* fast rendering
* SEO performance
* low client complexity

---

## Low Operational Complexity

Prioritas:

* development cepat
* biaya server rendah
* maintainability tinggi

Menghindari:

* microservices
* realtime complexity
* infra berlebihan
* overengineering

---

# MVP Scope

# 1. Storefront

## Features

* SSR storefront
* SEO-friendly URLs
* product pages
* category/collection pages
* landing pages
* cart
* checkout
* customer login
* responsive layout
* selectable templates

---

# 2. Product Catalog

## Product Fields

* title
* description
* thumbnail
* gallery
* price
* stock
* category
* tags
* SKU
* SEO title
* SEO description
* status draft/published
* weight
* dimensions

---

## Product Variants

Variant support:

* custom price
* custom stock
* custom SKU
* custom image

Examples:

* size
* color

---

# 3. Inventory System

## Rules

* stock tidak boleh negatif
* stock dikurangi saat checkout
* reserve stock sementara
* reserve expired otomatis
* digital products tetap menggunakan stock

---

# 4. Checkout & Orders

## Checkout Flow

### Step 1

* customer information
* shipping address

### Step 2

* order review
* shipping selection
* payment instructions

---

## Order Status

* pending_payment
* paid
* processing
* shipped
* completed

---

# 5. Payment System

## MVP Payment Flow

* manual bank transfer
* upload payment proof
* admin verification manual

Flow:
checkout → upload proof → admin verify → paid

---

# 6. Shipping

## MVP Shipping

Merchant menentukan ongkir manual.

Tidak ada:

* shipping API
* courier automation
* live shipping rates

---

# 7. CMS & SEO

## SEO Core Features

* collection/category SEO
* product SEO
* landing page SEO
* clean URLs
* custom slugs
* sitemap auto generation
* robots.txt auto generation
* JSON-LD auto generation
* internal linking

---

## CMS Structure

Page builder berbasis modular sections.

Examples:

* hero
* featured products
* FAQ
* testimonials
* CTA
* rich text
* image banner

Tidak menggunakan drag-drop builder.

---

# 8. Store Templates

## MVP Templates

### Catalog Store

Untuk:

* physical products
* UMKM
* reseller

### Digital Product Template

Untuk:

* digital products
* courses
* info products

### Service Business Template

Untuk:

* jasa
* konsultasi
* agency
* personal services

---

# 9. Customer System

## Customer Data

* full name
* email
* phone
* addresses
* order history
* notes
* tags

Customer login wajib untuk checkout.

---

# 10. Media System

## Features

* image upload
* reusable media library
* automatic optimization
* alt text support

---

# 11. Analytics Dashboard

## Primary Metrics

* total sales
* total orders
* best selling products
* low stock warning
* customer count

---

# 12. Discount System

## Supported Discounts

* percentage coupon
* fixed amount coupon
* free shipping

Rules:

* expiration date
* minimum purchase
* usage limit

---

# Merchant Onboarding Flow

## Assisted Onboarding

1. Merchant isi form bisnis
2. Merchant upload spreadsheet produk
3. Tim setup storefront
4. Merchant review
5. Store go live

---

# Product Import

## Import Method

Primary onboarding method:

* Excel
* Google Sheet

Menggunakan template import yang ditentukan platform.

Image upload dilakukan manual/setelah import.

---

# Architecture Direction

## Deployment Strategy

MVP menggunakan:

* single-store deployment per merchant

Bukan:

* multi-tenant SaaS penuh

Tujuan:

* mempercepat development
* mengurangi complexity
* mempermudah SEO
* mempermudah maintenance

---

# Technical Priorities

## Prioritas Utama

* fast SSR
* SEO performance
* maintainable architecture
* low server cost
* modular commerce engine
* TDD-first critical domains

---

# Out of Scope (Post-MVP)

Tidak termasuk MVP:

* marketplace multi-vendor
* AI features
* advanced automation
* realtime features
* live shopping
* advanced analytics
* loyalty system
* marketing automation
* advanced shipping integrations
* plugin marketplace
* drag-drop page builder
* advanced RBAC
* subscription commerce
* recommendation engine

---

# Final Product Vision

Membantu brand Indonesia:

* memiliki customer sendiri
* memiliki traffic sendiri
* membangun brand asset sendiri
* keluar dari ketergantungan marketplace
* membangun ecommerce yang sustainable

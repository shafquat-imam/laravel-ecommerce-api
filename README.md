<div align="center">

# Laravel E-Commerce REST API

**Production-ready headless e-commerce API built with
Laravel 11 — authentication, Stripe checkout, full docs.**

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=flat&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat&logo=php&logoColor=white)](https://php.net)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=flat&logo=stripe&logoColor=white)](https://stripe.com)
[![Docs](https://img.shields.io/badge/API-Docs-0ea5e9?style=flat)](https://yourname.dev/api-docs)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[API Docs](https://yourname.dev/api-docs) ·
[Postman Collection](https://documenter.getpostman.com/your-link) ·
[Case Study](https://yourname.dev/projects/ecommerce-api)

</div>

---

## Overview

A fully production-ready REST API for a headless e-commerce
frontend. Designed to demonstrate senior-level API architecture:
proper auth, rate limiting, caching, versioning, and Scribe
documentation. Any frontend (React, Vue, mobile) can plug in
within minutes.

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Register user |
| POST | `/api/v1/auth/login` | Login, returns token |
| POST | `/api/v1/auth/logout` | Revoke token |
| GET | `/api/v1/products` | List products (filterable) |
| GET | `/api/v1/products/{id}` | Single product |
| POST | `/api/v1/cart/items` | Add to cart |
| GET | `/api/v1/cart` | View cart |
| DELETE | `/api/v1/cart/items/{id}` | Remove item |
| POST | `/api/v1/orders` | Create order |
| POST | `/api/v1/checkout` | Stripe checkout session |
| GET | `/api/v1/orders/{id}` | Order detail |
| POST | `/api/v1/webhooks/stripe` | Stripe webhook handler |

Full docs: [yourname.dev/api-docs](https://yourname.dev/api-docs)

## Key Technical Decisions

**Authentication:** Laravel Sanctum with token rotation.
Token expiry configurable per client application.

**Rate limiting:** Tiered — 60 req/min for guests,
120 req/min for authenticated users, 1000 req/min for partners.

**Caching:** Product list cached in Redis (10 min TTL),
invalidated on product update.

**Versioning:** URL-based (`/api/v1/`) with support for
`Accept: application/vnd.api+json; version=1` header.

**Stripe integration:** Payment Intent flow (not Checkout
hosted pages) for full UI control on the frontend.

## Tech Stack

| | |
|---|---|
| Framework | Laravel 11 |
| Auth | Laravel Sanctum |
| Payments | Stripe PHP SDK |
| Docs | Scribe (OpenAPI 3.0) |
| Cache | Redis |
| Queue | Laravel Horizon |
| Tests | PHPUnit + Pest |

## Quick Start

```bash
git clone https://github.com/shafquatimam/laravel-ecommerce-api.git
cd laravel-ecommerce-api

composer install
cp .env.example .env
php artisan key:generate

# Add to .env:
# STRIPE_KEY=pk_test_...
# STRIPE_SECRET=sk_test_...
# STRIPE_WEBHOOK_SECRET=whsec_...

php artisan migrate --seed
php artisan serve
```

## Testing the API

```bash
# Run all tests
php artisan test

# Import Postman collection
# File: /docs/postman_collection.json

# Or use the generated Scribe docs:
php artisan scribe:generate
# Docs at: http://localhost:8000/docs
```

## Example Response

```json
GET /api/v1/products/1

{
    "data": {
        "id": 1,
        "name": "Wireless Headphones",
        "slug": "wireless-headphones",
        "price": 9999,
        "price_formatted": "$99.99",
        "stock": 47,
        "images": [
            { "url": "https://...", "alt": "Front view" }
        ],
        "category": { "id": 3, "name": "Electronics" }
    },
    "meta": { "cached": true, "cache_age": 142 }
}
```

---

**Built by [Shafquat Imam](https://yourname.dev)**
Senior Laravel Developer · Available for freelance

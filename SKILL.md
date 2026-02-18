---
name: lemon-squeezy
description: Sell digital products, subscriptions, and license keys via Lemon Squeezy. Use when the user wants to create products, check orders, manage customers, generate checkout links, handle license keys, or track revenue through Lemon Squeezy.
version: 1.0.0
metadata: {"openclaw":{"emoji":"🍋"}}
---

# 🍋 Lemon Squeezy

Manage your Lemon Squeezy store via the REST API. Sell digital products, track orders, manage license keys, and generate checkout links.

## Setup

Store your API key in environment or OpenClaw auth profiles:
```
LEMONSQUEEZY_API_KEY=your_api_key_here
```

Get your API key: https://app.lemonsqueezy.com/settings/api

**Test mode**: Create a test-mode API key to develop without real charges.

## API Reference

Base URL: `https://api.lemonsqueezy.com/v1`
Auth: `Authorization: Bearer <API_KEY>`
Format: JSON:API (responses have `data`, `meta`, `links` structure)
Rate limit: 300 requests/minute

## Common Operations

### List Products
```bash
curl -s -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/products"
```

### Get Product
```bash
curl -s -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/products/{id}"
```

### List Orders
```bash
curl -s -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/orders"
```

### Generate Checkout Link
```bash
curl -s -X POST -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Content-Type: application/vnd.api+json" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/checkouts" \
  -d '{
    "data": {
      "type": "checkouts",
      "attributes": {
        "checkout_data": {
          "email": "customer@example.com",
          "name": "Customer Name"
        }
      },
      "relationships": {
        "store": { "data": { "type": "stores", "id": "STORE_ID" } },
        "variant": { "data": { "type": "variants", "id": "VARIANT_ID" } }
      }
    }
  }'
```

### List License Keys
```bash
curl -s -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/license-keys"
```

### Validate License Key
```bash
curl -s -X POST "https://api.lemonsqueezy.com/v1/licenses/validate" \
  -H "Content-Type: application/json" \
  -d '{"license_key": "KEY_HERE"}'
```

### Activate License Key
```bash
curl -s -X POST "https://api.lemonsqueezy.com/v1/licenses/activate" \
  -H "Content-Type: application/json" \
  -d '{"license_key": "KEY_HERE", "instance_name": "my-device"}'
```

### Deactivate License Key
```bash
curl -s -X POST "https://api.lemonsqueezy.com/v1/licenses/deactivate" \
  -H "Content-Type: application/json" \
  -d '{"license_key": "KEY_HERE", "instance_id": "INSTANCE_ID"}'
```

### List Customers
```bash
curl -s -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/customers"
```

### List Subscriptions
```bash
curl -s -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/subscriptions"
```

### Cancel Subscription
```bash
curl -s -X DELETE -H "Authorization: Bearer $LEMONSQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  "https://api.lemonsqueezy.com/v1/subscriptions/{id}"
```

## Filtering & Pagination

Filter: `?filter[store_id]=123&filter[status]=paid`
Paginate: `?page[number]=1&page[size]=10`
Include relations: `?include=store,order-items`

## Key Endpoints

| Resource | Endpoint | Methods |
|----------|----------|---------|
| Stores | `/v1/stores` | GET |
| Products | `/v1/products` | GET |
| Variants | `/v1/variants` | GET |
| Checkouts | `/v1/checkouts` | GET, POST |
| Orders | `/v1/orders` | GET |
| Subscriptions | `/v1/subscriptions` | GET, PATCH, DELETE |
| License Keys | `/v1/license-keys` | GET, PATCH |
| License Validate | `/v1/licenses/validate` | POST |
| License Activate | `/v1/licenses/activate` | POST |
| License Deactivate | `/v1/licenses/deactivate` | POST |
| Customers | `/v1/customers` | GET, PATCH |
| Discounts | `/v1/discounts` | GET, POST, DELETE |
| Webhooks | `/v1/webhooks` | GET, POST, PATCH, DELETE |

## Webhooks

Set up webhooks to get notified on events:
- `order_created`, `order_refunded`
- `subscription_created`, `subscription_updated`, `subscription_cancelled`
- `license_key_created`, `license_key_updated`

## Pricing
- 5% + $0.50 per transaction (no monthly fee)
- Merchant of Record (handles all tax compliance)

## SDKs
- **JavaScript**: `@lmsqueezy/lemonsqueezy.js`
- **Python**: `lemonsqueepy`
- **PHP/Laravel/Go/Ruby/Rust/Swift** also available

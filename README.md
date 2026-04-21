# Sales Assistant REST API

A lightweight Express backend for the generated sales-assistant data.

## Data sources
- `data/call_center_data.json`
- `data/sales_data.json`

## Features
- Customer search and summary
- Item search and summary
- Customer-specific pricing lookup
- Cross-sell recommendations
- Contact, account, and phone search from the call-center dataset

## Install

```bash
npm install
```

## Run

```bash
npm start
```

For development:

```bash
npm run dev
```

## Base URL

```text
http://localhost:3000
```

## Endpoints

### Health
```http
GET /health
```

### Metadata
```http
GET /api/meta
```

### Customers
```http
GET /api/customers?search=zulal&limit=10
GET /api/customers/:customerId/summary
```

Example:
```http
GET /api/customers/Zulal%20Water/summary
```

### Items
```http
GET /api/items?search=membrane&limit=10
GET /api/items/:itemId/summary
```

### Pricing lookup
```http
GET /api/pricing?customer_name=Zulal%20Water&item_name=Manual%20MPV%20F56A1%20Runxin%201%22
```

### Cross-sell
```http
GET /api/cross-sell?customer_name=Zulal%20Water&limit=10
```

### Contacts / Accounts / Phones
```http
GET /api/contacts?search=john&limit=10
GET /api/contacts/:contactId
GET /api/accounts?search=zulal&limit=10
GET /api/accounts/:accountId
GET /api/phones?search=0710&limit=10
```

## Notes
- `customerId` and `itemId` are URL-encoded names.
- Data is loaded from JSON into memory at startup, which is fine for the current dataset size.
- For production, move the same structure into MongoDB and replace in-memory filtering with indexed queries.


## Quotation creation

This version adds quotation creation from the **third sheet** (`Item Rate Summary`) of the uploaded workbook.

New endpoints:
- `GET /api/quote/catalog?search=membrane&limit=10`
- `GET /api/quote/items/:itemId`
- `POST /api/quotations/preview`

Sample preview payload:
```json
{
  "customer_name": "Zulal Water",
  "currency": "KES",
  "notes": "Draft quotation",
  "items": [
    { "item_name": "Manual MPV F56A1 Runxin 1\"", "qty": 2, "pricing_strategy": "most_recent" },
    { "item_name": "Spun Catridge 20' 5 Mic", "qty": 10, "pricing_strategy": "average" }
  ]
}
```

Pricing strategies supported:
- `minimum`
- `average`
- `most_common`
- `most_recent`
- `maximum`
- or pass `unit_rate` manually on a line
# improved-lamp

## Data Model
**1. Purpose of Layers**\
RAW - Stores original Olist CSV data unchanged. Used as the source of truth.\
CLEAN - Store reusable, cleaned relational data.\
STAGING - Combines and prepares data from multiple clean tables for business transformations.\
CURATED - Contains final business-ready tables used for reporting.

**2. ERD **\
RAW - orders, order_items, products, customers, order_reviews\
CLEAN - clean.orders, clean.order_items, clean.products, clean.customers\
STAGING - stg.sales, stg.delivery\
CURATED - finance.sales, opearations.delivery

```text
orders
   │
   ├── 1 ─── N ── order_items
   │                │
   │                └── N ─── 1 ── products
   │
   └── N ─── 1 ── customers
```

**3. Relationships**\
orders.order_id → order_items.order_id\
order_items.product_id → products.product_id\
orders.customer_id → customers.customer_id

**4. Constraints**\
Primary Keys:\
- `orders.order_id`
- `order_items.(order_id, order_item_id)`
- `products.product_id`
- `customers.customer_id`

Foreign Keys:\
- `order_items.order_id → orders.order_id`
- `order_items.product_id → products.product_id`
- `orders.customer_id → customers.customer_id`
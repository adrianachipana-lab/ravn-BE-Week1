# T-Shirt Store ERD

This folder contains the Week 1 ERD for the T-Shirt Store capstone.

- `tshirt-store-erd.dbml`: DBML source that can be imported into dbdiagram.io.

## Design Notes

The model separates products from SKUs because stock and price are tracked per
variant, not per product. A single t-shirt can exist in multiple sizes and
colors, and each size/color combination needs its own stock count.

Orders keep snapshots of product names, SKU codes, size names, color names,
prices, totals, and shipping address data. This preserves the historical
purchase record even if product data or user addresses change later.

Inventory movements are tracked separately from the current SKU stock so the
system can explain why stock changed over time, such as sales, restocks,
cancellations, refunds, or manual adjustments.

The schema also supports user roles, carts, likes, promo codes, payment
providers, payments, payment webhook events, order status history, delivery
assignment, and queued notifications.

Fixed values such as order statuses, payment methods, discount types, movement
types, countries, currencies, webhook event types, and notification types are
modeled as enums. This keeps validation close to the schema without adding
catalog tables for values that are not expected to be maintained from an admin
tool. Most tables also include audit fields so changes can be traced without
losing historical order and payment data.

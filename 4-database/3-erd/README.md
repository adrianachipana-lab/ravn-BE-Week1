# T-Shirt Store ERD

This folder contains the Week 1 ERD for the T-Shirt Store capstone.

- `tshirt-store-erd.dbml`: DBML source that can be imported into dbdiagram.io.
- `tshirt-store-erd.png`: exported visual diagram.

## Design Notes

The model separates products from SKUs because stock and price are tracked per
variant, not per product. A single t-shirt can exist in multiple sizes and
colors, and each size/color combination needs its own stock count.

Orders keep snapshots of product names, SKU codes, size names, color names,
prices, totals, and shipping address data. This preserves the historical
purchase record even if catalog data or user addresses change later.

Inventory movements are tracked separately from the current SKU stock so the
system can explain why stock changed over time, such as sales, restocks,
cancellations, refunds, or manual adjustments.

The schema also supports user roles, carts, likes, promo codes, payments,
webhook idempotency, order status history, delivery assignment, and queued
notifications.

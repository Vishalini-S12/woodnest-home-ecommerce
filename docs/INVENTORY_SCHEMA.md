
# WoodNest Home – Inventory Database Schema

## 1. InventoryMovements Table

Records every stock increase and decrease.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| productId | UUID | Optional Foreign Key → Products.id |
| variantId | UUID | Optional Foreign Key → ProductVariants.id |
| movementType | VARCHAR(30) | Required |
| quantity | INTEGER | Required, Non-zero |
| referenceType | VARCHAR(50) | Optional |
| referenceId | UUID | Optional |
| reason | TEXT | Optional |
| createdBy | UUID | Optional Foreign Key → Users.id |
| createdAt | TIMESTAMP | Default current time |

## 2. Movement Types

- STOCK_IN – New stock received.
- STOCK_OUT – Stock removed or sold.
- ADJUSTMENT – Manual stock correction.
- RETURN – Customer returned a product.
- RESERVED – Stock reserved for an order.
- RELEASED – Previously reserved stock released.

## 3. Relationships

1. One product can have multiple inventory movement records.
2. One product variant can have multiple inventory movement records.
3. An inventory movement can optionally be associated with an order or another business operation.
4. An admin user can create inventory movement records.

## 4. Design Rules

- Every stock movement must be recorded.
- Quantity must not be zero.
- Stock must never become negative.
- Only authorized admins can manually adjust stock.
- Stock changes must happen through backend operations.
- Use database transactions for stock updates during checkout.
- Prevent two simultaneous orders from purchasing the same remaining stock.
- Keep a complete inventory movement history for auditing.
- Product and variant stock must be handled consistently.

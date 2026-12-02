
# WoodNest Home – Coupons Database Schema

## 1. Coupons Table

Stores discount coupon information.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| code | VARCHAR(50) | Required, Unique |
| description | TEXT | Optional |
| discountType | VARCHAR(30) | Required |
| discountValue | DECIMAL(12,2) | Required, Positive |
| minimumOrderAmount | DECIMAL(12,2) | Default 0 |
| maximumDiscount | DECIMAL(12,2) | Optional |
| usageLimit | INTEGER | Optional |
| usagePerUser | INTEGER | Optional |
| usedCount | INTEGER | Default 0 |
| startsAt | TIMESTAMP | Required |
| expiresAt | TIMESTAMP | Required |
| isActive | BOOLEAN | Default true |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 2. Coupon Usage Table

Tracks which customers used which coupons.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| couponId | UUID | Foreign Key → Coupons.id |
| userId | UUID | Optional Foreign Key → Users.id |
| orderId | UUID | Foreign Key → Orders.id |
| discountAmount | DECIMAL(12,2) | Required |
| usedAt | TIMESTAMP | Default current time |

## 3. Discount Types

- PERCENTAGE – Example: 10% discount.
- FIXED – Example: ₹500 discount.

## 4. Relationships

1. One coupon can be used in multiple orders.
2. One customer can use multiple coupons.
3. One order can have one applied coupon.
4. CouponUsage records each successful coupon redemption.

## 5. Design Rules

- Coupon codes must be unique.
- Coupon codes should be case-insensitive.
- Discount values must be positive.
- Percentage discounts must not exceed 100%.
- Fixed discounts must not exceed the eligible order amount.
- Minimum order amount must be non-negative.
- Maximum discount applies to percentage coupons.
- Coupon validity must be checked using start and expiry dates.
- Global and per-user usage limits must be enforced by the backend.
- Coupon usage must be recorded only after successful order placement according to the checkout transaction design.
- The backend must calculate the discount; never trust frontend-calculated values.
- Expired or inactive coupons must be rejected.

# WoodNest Home – Database Design

## 1. Database

- Database: PostgreSQL
- ORM: Prisma
- Primary identifier: UUID
- Currency: INR

## 2. User Management

| Table | Purpose |
|---|---|
| Users | Customer and admin account information |
| Addresses | Customer delivery addresses |
| Roles | Admin and customer roles |
| Permissions | Access permissions |
| UserRoles | Connects users with roles |
| RolePermissions | Connects roles with permissions |
| RefreshTokens | Manages login sessions |
| OtpChallenges | Manages email OTP verification |

## 3. Product Management

| Table | Purpose |
|---|---|
| Categories | Product categories and subcategories |
| Products | Main product information |
| ProductCategories | Connects products with categories |
| ProductImages | Product gallery images |
| ProductVariants | Size, colour, material and other variants |
| InventoryMovements | Records stock changes |

## 4. Shopping Management

| Table | Purpose |
|---|---|
| Carts | Customer shopping carts |
| CartItems | Products added to carts |
| Wishlists | Customer wishlist |
| WishlistItems | Products saved in wishlists |
| Coupons | Discount codes |

## 5. Order Management

| Table | Purpose |
|---|---|
| Orders | Customer order information |
| OrderItems | Products included in orders |
| OrderStatusHistory | Tracks order status changes |
| Payments | Payment transactions |
| Invoices | GST invoice information |

## 6. Custom Orders

| Table | Purpose |
|---|---|
| CustomOrders | Custom furniture and woodwork requests |

Custom order information includes:

- Customer details
- Product type
- Required dimensions
- Preferred wood type
- Design description
- Reference image
- Request status
- Admin quotation

## 7. Customer Feedback

| Table | Purpose |
|---|---|
| Reviews | Product ratings and customer feedback |

## 8. Important Relationships

1. One user can have multiple addresses.
2. One user can place multiple orders.
3. One order can contain multiple order items.
4. One product can have multiple images.
5. One product can have multiple variants.
6. One category can contain multiple products.
7. One user can maintain one cart.
8. One user can have multiple wishlist items.
9. One user can submit multiple custom orders.
10. One product can receive multiple reviews.

## 9. Database Design Rules

- Every table must have a primary key.
- Foreign keys must maintain relationships.
- Customer email must be unique.
- Product prices cannot be negative.
- Product stock cannot be negative.
- Order item quantities must be positive.
- Review ratings must be between 1 and 5.
- Important financial records must be preserved.
- Product categories must support future expansion.

## 10. Future Expansion

The database must support additional categories without requiring structural changes:

- Kitchen & Dining
- Bathroom
- Storage
- Pooja & Traditional
- Garden & Outdoor
- Hardware & Raw Materials

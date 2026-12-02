
# WoodNest Home – Shopping Database Schema

## 1. Carts Table

Stores each customer's active shopping cart.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Optional Foreign Key → Users.id |
| guestSessionId | VARCHAR(255) | Optional, Unique |
| status | VARCHAR(30) | Default ACTIVE |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 2. CartItems Table

Stores the products added to a cart.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| cartId | UUID | Foreign Key → Carts.id |
| productId | UUID | Foreign Key → Products.id |
| variantId | UUID | Optional Foreign Key → ProductVariants.id |
| quantity | INTEGER | Required, Minimum 1 |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 3. Wishlists Table

Stores a customer's wishlist.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Required, Unique Foreign Key → Users.id |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 4. WishlistItems Table

Stores products saved by the customer.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| wishlistId | UUID | Foreign Key → Wishlists.id |
| productId | UUID | Foreign Key → Products.id |
| createdAt | TIMESTAMP | Default current time |

Unique Constraint: wishlistId + productId.

## 5. Relationships

1. One user can have one wishlist.
2. One wishlist can contain multiple wishlist items.
3. One cart can contain multiple cart items.
4. One cart item belongs to one cart.
5. One cart item refers to one product.
6. A cart item can optionally refer to a product variant.
7. A guest cart can exist without a registered user.

## 6. Design Rules

- Cart quantity must always be at least 1.
- A cart must belong to a registered user or a guest session.
- Guest cart data should be associated with a secure, randomly generated session token.
- When a guest logs in, their cart can be merged with their account cart.
- A customer can save the same product only once in their wishlist.
- Cart prices must be revalidated using the latest product price during checkout.
- Stock availability must be checked again before order confirmation.
- Customers must only access their own carts and wishlists.

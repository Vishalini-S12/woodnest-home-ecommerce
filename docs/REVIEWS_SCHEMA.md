
# WoodNest Home – Product Reviews Database Schema

## 1. Reviews Table

Stores customer ratings and feedback for products.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Required, Foreign Key → Users.id |
| productId | UUID | Required, Foreign Key → Products.id |
| orderItemId | UUID | Optional, Foreign Key → OrderItems.id |
| rating | INTEGER | Required, Between 1 and 5 |
| title | VARCHAR(150) | Optional |
| comment | TEXT | Optional |
| isVerifiedPurchase | BOOLEAN | Default false |
| isApproved | BOOLEAN | Default false |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 2. Relationships

1. One user can write multiple reviews.
2. One product can receive multiple reviews.
3. One review belongs to one user.
4. One review belongs to one product.
5. A review can optionally reference a purchased order item.

## 3. Design Rules

- Rating must be between 1 and 5.
- Only authenticated customers can submit reviews.
- A customer can review only products they have purchased and received.
- A customer can submit only one review per purchased product order item.
- Verified purchase status must be determined by the backend.
- Admins can approve or reject reviews.
- Customers can edit or delete their own reviews according to the review policy.
- Review text must be validated and safely displayed.
- Average product rating should be calculated from approved reviews.

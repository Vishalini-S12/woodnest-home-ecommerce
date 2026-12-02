
# WoodNest Home – Custom Orders Database Schema

## 1. CustomOrders Table

Stores customer requests for personalized products.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| requestNumber | VARCHAR(50) | Required, Unique |
| userId | UUID | Optional Foreign Key → Users.id |
| customerName | VARCHAR(150) | Required |
| email | VARCHAR(255) | Required |
| phone | VARCHAR(20) | Required |
| productType | VARCHAR(100) | Required |
| description | TEXT | Required |
| width | DECIMAL(10,2) | Optional |
| height | DECIMAL(10,2) | Optional |
| depth | DECIMAL(10,2) | Optional |
| measurementUnit | VARCHAR(20) | Default CM |
| woodType | VARCHAR(100) | Optional |
| designPreferences | TEXT | Optional |
| referenceImageUrl | TEXT | Optional |
| estimatedBudget | DECIMAL(12,2) | Optional |
| quotedPrice | DECIMAL(12,2) | Optional |
| status | VARCHAR(30) | Default SUBMITTED |
| adminNotes | TEXT | Optional |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 2. Custom Order Status Values

- SUBMITTED
- UNDER_REVIEW
- NEEDS_INFORMATION
- QUOTED
- ACCEPTED
- REJECTED
- IN_PRODUCTION
- COMPLETED
- CANCELLED

## 3. Relationships

1. One registered user can submit multiple custom order requests.
2. A guest customer can submit a request without creating an account.
3. Each custom order request belongs to one customer.
4. An accepted custom order can later be converted into a regular order.

## 4. Design Rules

- Customer name, email and phone are required.
- Dimensions must be positive when provided.
- Measurement unit must be clearly recorded.
- Reference images must be uploaded to secure cloud storage.
- Store the image URL in the database, not the image binary.
- Admin notes must not be exposed to customers.
- Only authorized admins can change quotations and request statuses.
- Customer must be able to view their own requests.
- Validate uploaded image file types and file sizes.
- Quoted price must be calculated and approved by an authorized admin.

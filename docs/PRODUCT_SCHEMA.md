# WoodNest Home – Product Database Schema

## 1. Categories Table

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(100) | Required |
| slug | VARCHAR(120) | Required, Unique |
| description | TEXT | Optional |
| parentId | UUID | Optional, Self-referencing Foreign Key |
| imageUrl | TEXT | Optional |
| isActive | BOOLEAN | Default true |
| sortOrder | INTEGER | Default 0 |
| createdAt | TIMESTAMP | Default current time |

## 2. Products Table

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(200) | Required |
| slug | VARCHAR(220) | Required, Unique |
| description | TEXT | Optional |
| basePrice | DECIMAL(12,2) | Required, Non-negative |
| compareAtPrice | DECIMAL(12,2) | Optional |
| sku | VARCHAR(100) | Unique |
| gstRate | DECIMAL(5,2) | Configurable |
| status | VARCHAR(30) | Default DRAFT |
| isFeatured | BOOLEAN | Default false |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 3. ProductImages Table

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| productId | UUID | Foreign Key → Products.id |
| imageUrl | TEXT | Required |
| altText | VARCHAR(200) | Optional |
| sortOrder | INTEGER | Default 0 |
| isPrimary | BOOLEAN | Default false |

## 4. ProductVariants Table

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| productId | UUID | Foreign Key → Products.id |
| sku | VARCHAR(100) | Required, Unique |
| name | VARCHAR(150) | Required |
| attributes | JSONB | Optional |
| price | DECIMAL(12,2) | Required, Non-negative |
| stockQuantity | INTEGER | Default 0, Non-negative |
| isActive | BOOLEAN | Default true |

## 5. ProductCategories Table

| Column | Data Type | Constraints |
|---|---|---|
| productId | UUID | Foreign Key → Products.id |
| categoryId | UUID | Foreign Key → Categories.id |

Composite Primary Key: productId + categoryId.

## 6. Relationships

1. One category can have multiple subcategories.
2. One product can belong to multiple categories.
3. One category can contain multiple products.
4. One product can have multiple images.
5. One product can have multiple variants.

## 7. Design Rules

- Category slugs must be unique.
- Product slugs must be unique.
- Product and variant prices cannot be negative.
- Stock quantities cannot be negative.
- Product categories must be database-driven.
- Product variants must have unique SKUs.
- GST rates must be configurable.

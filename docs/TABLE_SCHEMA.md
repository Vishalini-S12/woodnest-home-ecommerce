# WoodNest Home – Database Table Schema

## 1. Users Table

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(100) | Required |
| email | VARCHAR(255) | Required, Unique |
| passwordHash | VARCHAR(255) | Required |
| phone | VARCHAR(20) | Optional |
| isActive | BOOLEAN | Default true |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 2. Addresses Table

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Foreign Key → Users.id |
| fullName | VARCHAR(100) | Required |
| phone | VARCHAR(20) | Required |
| addressLine1 | VARCHAR(255) | Required |
| addressLine2 | VARCHAR(255) | Optional |
| city | VARCHAR(100) | Required |
| state | VARCHAR(100) | Required |
| postalCode | VARCHAR(10) | Required |
| country | VARCHAR(100) | Default India |
| isDefault | BOOLEAN | Default false |
| createdAt | TIMESTAMP | Default current time |

## 3. Relationship

One user can have multiple addresses.

Each address belongs to exactly one user.

## 4. Security Rules

- Store password hashes, never plain-text passwords.
- Customer email must be unique.
- Validate phone numbers and postal codes.
- A customer can access only their own addresses.

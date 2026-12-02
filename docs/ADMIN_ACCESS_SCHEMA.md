
# WoodNest Home – Admin Roles and Permissions Schema

## 1. Roles Table

Stores available user roles.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(100) | Required, Unique |
| description | TEXT | Optional |
| createdAt | TIMESTAMP | Default current time |

## 2. Permissions Table

Stores individual system permissions.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(150) | Required, Unique |
| description | TEXT | Optional |
| createdAt | TIMESTAMP | Default current time |

## 3. UserRoles Table

Connects users with their assigned roles.

| Column | Data Type | Constraints |
|---|---|---|
| userId | UUID | Foreign Key → Users.id |
| roleId | UUID | Foreign Key → Roles.id |
| assignedAt | TIMESTAMP | Default current time |

Composite Primary Key: userId + roleId.

## 4. RolePermissions Table

Connects roles with their allowed permissions.

| Column | Data Type | Constraints |
|---|---|---|
| roleId | UUID | Foreign Key → Roles.id |
| permissionId | UUID | Foreign Key → Permissions.id |

Composite Primary Key: roleId + permissionId.

## 5. Example Roles

- SUPER_ADMIN
- PRODUCT_MANAGER
- ORDER_MANAGER
- INVENTORY_MANAGER
- CUSTOMER_SUPPORT

## 6. Example Permissions

- product:create
- product:read
- product:update
- product:delete
- order:read
- order:update
- inventory:manage
- coupon:manage
- custom_order:manage
- user:manage
- analytics:read
- role:manage

## 7. Relationships

1. One user can have multiple roles.
2. One role can be assigned to multiple users.
3. One role can have multiple permissions.
4. One permission can belong to multiple roles.

## 8. Design Rules

- Only authorized users can access admin APIs.
- Permissions must be checked by the backend.
- Frontend menu visibility alone is not security.
- Only SUPER_ADMIN or an authorized role manager can assign sensitive roles.
- Regular customers must not receive admin permissions.
- Access must follow the principle of least privilege.
- All sensitive admin actions should be logged.

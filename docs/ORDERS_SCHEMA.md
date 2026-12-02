
# WoodNest Home – Orders and Payments Database Schema

## 1. Orders Table

Stores the main order information.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| orderNumber | VARCHAR(50) | Required, Unique |
| userId | UUID | Foreign Key → Users.id |
| addressId | UUID | Optional Foreign Key → Addresses.id |
| status | VARCHAR(30) | Default PENDING |
| paymentStatus | VARCHAR(30) | Default PENDING |
| paymentMethod | VARCHAR(30) | Required |
| subtotal | DECIMAL(12,2) | Required, Non-negative |
| discountAmount | DECIMAL(12,2) | Default 0 |
| gstAmount | DECIMAL(12,2) | Default 0 |
| shippingAmount | DECIMAL(12,2) | Default 0 |
| totalAmount | DECIMAL(12,2) | Required, Non-negative |
| notes | TEXT | Optional |
| createdAt | TIMESTAMP | Default current time |
| updatedAt | TIMESTAMP | Updated automatically |

## 2. OrderItems Table

Stores the products purchased in an order.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| orderId | UUID | Foreign Key → Orders.id |
| productId | UUID | Optional Foreign Key → Products.id |
| variantId | UUID | Optional Foreign Key → ProductVariants.id |
| productName | VARCHAR(200) | Required |
| sku | VARCHAR(100) | Optional |
| quantity | INTEGER | Required, Minimum 1 |
| unitPrice | DECIMAL(12,2) | Required |
| gstRate | DECIMAL(5,2) | Required |
| gstAmount | DECIMAL(12,2) | Required |
| lineTotal | DECIMAL(12,2) | Required |

## 3. Payments Table

Stores payment transaction information.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| orderId | UUID | Foreign Key → Orders.id |
| paymentGateway | VARCHAR(50) | Optional |
| gatewayOrderId | VARCHAR(150) | Optional, Unique |
| gatewayPaymentId | VARCHAR(150) | Optional, Unique |
| amount | DECIMAL(12,2) | Required |
| currency | VARCHAR(10) | Default INR |
| method | VARCHAR(30) | Required |
| status | VARCHAR(30) | Default PENDING |
| failureReason | TEXT | Optional |
| paidAt | TIMESTAMP | Optional |
| createdAt | TIMESTAMP | Default current time |

## 4. OrderStatusHistory Table

Maintains the complete order status timeline.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| orderId | UUID | Foreign Key → Orders.id |
| status | VARCHAR(30) | Required |
| description | TEXT | Optional |
| changedBy | UUID | Optional Foreign Key → Users.id |
| createdAt | TIMESTAMP | Default current time |

## 5. Invoices Table

Stores invoice information.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| orderId | UUID | Required, Unique Foreign Key → Orders.id |
| invoiceNumber | VARCHAR(100) | Required, Unique |
| invoiceUrl | TEXT | Optional |
| issuedAt | TIMESTAMP | Default current time |

## 6. Relationships

1. One user can place multiple orders.
2. One order can contain multiple order items.
3. One order can have multiple payment attempts.
4. One order can have multiple status history records.
5. One order can have one invoice.
6. One order item refers to a product and optionally a variant.

## 7. Design Rules

- Every order must have a unique order number.
- Store product name, SKU, unit price and GST rate as snapshots in OrderItems.
- Never calculate the final payable amount using frontend values alone.
- The backend must calculate prices, discounts, GST and shipping.
- Payment success must be verified using the Razorpay server-side signature or verified webhook.
- Never store card numbers, CVV or UPI PINs.
- COD orders must have an appropriate payment status until collection.
- Order status and payment status must be maintained separately.
- Order status changes must be recorded in OrderStatusHistory.
- Invoice numbers must be unique.
- Stock must be checked and updated safely during order processing.

# Day 77 – Courier Payout Normalization

## 1. Original Table

The original courier payout table stores courier, order,
customer, restaurant, and payout information in one table.

Primary Key: payout_id

## 2. Data Anomalies

### A. Update Anomaly

Courier C001 is named Abebe and has phone number
0911000001 in multiple rows.

If Abebe changes his phone number, multiple records
must be updated.

If one row is not updated, the database contains
inconsistent courier information.

### B. Insert Anomaly

A new courier cannot be stored independently
without creating a payout record.

For example, courier C006 may be registered before
receiving the first delivery.

The original table does not support this properly.

### C. Delete Anomaly

If payout P010 is deleted, information about
order O110 and its customer may also be lost.

This happens because several different entities
are stored in one table.

## 3. First Normal Form (1NF)

Rules:

- Every column contains atomic values.
- Each row is unique.
- No repeating groups exist.

Relation:

COURIER_PAYOUTS(
payout_id PK,
courier_id,
courier_name,
courier_phone,
order_id,
order_date,
customer_name,
restaurant_id,
restaurant_name,
delivery_fee,
bonus,
payout_status
)

All columns contain one value per cell.

## 4. Second Normal Form (2NF)

Rules:

- Must satisfy 1NF.
- No partial dependency on part of a composite key.

The original table uses payout_id as its primary key.
However, courier and restaurant information belongs
to separate entities.

Split the data into:

COURIERS(
courier_id PK,
courier_name,
courier_phone
)

RESTAURANTS(
restaurant_id PK,
restaurant_name
)

CUSTOMERS(
customer_id PK,
customer_name
)

ORDERS(
order_id PK,
courier_id FK,
customer_id FK,
restaurant_id FK,
order_date
)

PAYOUTS(
payout_id PK,
order_id FK,
delivery_fee,
bonus,
payout_status
)

## 5. Third Normal Form (3NF)

Rules:

- Must satisfy 2NF.
- No transitive dependencies.
- Non-key attributes depend on the key,
  the whole key, and nothing but the key.

Final relations:

1. COURIERS(
   courier_id PK,
   courier_name,
   courier_phone
   )

2. RESTAURANTS(
   restaurant_id PK,
   restaurant_name
   )

3. CUSTOMERS(
   customer_id PK,
   customer_name
   )

4. ORDERS(
   order_id PK,
   courier_id FK,
   customer_id FK,
   restaurant_id FK,
   order_date
   )

5. PAYOUTS(
   payout_id PK,
   order_id FK,
   delivery_fee,
   bonus,
   payout_status
   )

## 6. Foreign Key Delete Rules

| Foreign Key          | Delete Rule | Reason                                       |
| -------------------- | ----------- | -------------------------------------------- |
| orders.courier_id    | RESTRICT    | Do not delete a courier with existing orders |
| orders.customer_id   | RESTRICT    | Preserve customer order history              |
| orders.restaurant_id | RESTRICT    | Preserve restaurant order history            |
| payouts.order_id     | CASCADE     | A payout belongs to its order                |

## 7. Conclusion

The database is separated into five relations.

Each relation has a primary key.
Foreign keys maintain referential integrity.
The design reduces update, insert, and delete anomalies.

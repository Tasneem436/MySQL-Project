# Shipment & Delivery Tracking System (SQL Project)

A relational database project built in MySQL that models a shipment and delivery tracking system, with queries covering core to advanced SQL concepts.

## Database Design
5 related tables:
- **Client_Details** — client records (name, city)
- **Delivery_Partners** — courier/partner records (name, city)
- **Shipments** — shipment records linked to clients and partners (date, weight, status, delivery time)
- **Tracking_Updates** — status history per shipment
- **Payments** — billing per shipment (base amount, tax)

## SQL Concepts Covered
- Table creation with primary keys and foreign key relationships
- Arithmetic operations (calculated totals, discounts)
- `LIKE` pattern matching
- `ORDER BY`, `LIMIT`, `OFFSET`
- `DISTINCT`
- `GROUP BY` with `HAVING`
- Multi-table `JOIN`s
- Subqueries
- Window functions (`RANK`, `DENSE_RANK`)
- Views

## How to Run
1. Install MySQL (or use any MySQL-compatible client, e.g. MySQL Workbench).
2. Open `Project_mysql.sql`.
3. Run the script top to bottom — it creates the database, tables, inserts sample data, and includes example queries for each concept above.

## Author
Tasneem Dhamangoanwala — [LinkedIn](https://linkedin.com/in/tasneem-dhamangoanwala) | [GitHub](https://github.com/Tasneem436)

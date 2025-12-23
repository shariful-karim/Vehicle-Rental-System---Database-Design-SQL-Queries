# Vehicle Rental System Database Queries

This README.md file provides an overview of the SQL queries for a vehicle rental system database. The database consists of three tables: `Users`, `Vehicles`, and `Bookings`. Below, we include the table schemas, the SQL queries for four specific requirements, and detailed explanations for each.

## Table Schemas

### Users Table
- `user_id` (INT, Primary Key)
- `name` (VARCHAR)
- `email` (VARCHAR)
- `phone` (VARCHAR)
- `role` (VARCHAR)

### Vehicles Table
- `vehicle_id` (INT, Primary Key)
- `name` (VARCHAR)
- `type` (VARCHAR)
- `model` (INT)
- `registration_number` (VARCHAR)
- `rental_price` (INT)
- `status` (VARCHAR)

### Bookings Table
- `booking_id` (INT, Primary Key)
- `user_id` (INT, Foreign Key to Users)
- `vehicle_id` (INT, Foreign Key to Vehicles)
- `start_date` (DATE)
- `end_date` (DATE)
- `status` (VARCHAR)
- `total_cost` (INT)

## Queries and Explanations

### Query 1: Retrieve Booking Information with Customer and Vehicle Names
**Requirement**: Fetch booking details along with the customer's name and vehicle's name using JOIN.

**SQL Query**:
```sql
SELECT
    b.booking_id,
    u.name AS customer_name,
    v.name AS vehicle_name,
    b.start_date,
    b.end_date,
    b.status
FROM bookings b
INNER JOIN users u ON b.user_id = u.user_id
INNER JOIN vehicles v ON b.vehicle_id = v.vehicle_id;
```

**Explanation**:
- This query uses `INNER JOIN` to combine data from `bookings`, `users`, and `vehicles` tables.
- It matches rows based on `user_id` and `vehicle_id`.
- The output includes booking ID, customer name (from users), vehicle name (from vehicles), dates, and status.
- Expected output: Lists all bookings with associated names.

### Query 2: Find Vehicles That Have Never Been Booked
**Requirement**: Identify vehicles not present in any bookings using EXISTS.

**SQL Query**:
```sql
SELECT
    v.vehicle_id,
    v.name,
    v.type,
    v.model,
    v.registration_number,
    v.rental_price,
    v.status
FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.vehicle_id = v.vehicle_id
);
```

**Explanation**:
- Uses `NOT EXISTS` to check for vehicles without any matching bookings.
- The subquery looks for bookings with the same `vehicle_id`; if none exist, the vehicle is included.
- Output: Details of unbooked vehicles (e.g., Yamaha R15 and Ford F-150).

### Query 3: Retrieve Available Vehicles of a Specific Type
**Requirement**: Get available cars using WHERE clause.

**SQL Query**:
```sql
SELECT
    vehicle_id,
    name,
    type,
    model,
    registration_number,
    rental_price,
    status
FROM vehicles
WHERE type = 'car' AND status = 'available';
```

**Explanation**:
- Filters the `vehicles` table for rows where `type` is 'car' and `status` is 'available'.
- Simple `WHERE` conditions ensure only matching vehicles are returned.
- Output: Details of available cars (e.g., Toyota Corolla).

### Query 4: Total Bookings per Vehicle with More Than 2 Bookings
**Requirement**: Count bookings per vehicle and filter for those with more than 2 using GROUP BY and HAVING.

**SQL Query**:
```sql
SELECT
    v.name AS vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM bookings b
INNER JOIN vehicles v ON b.vehicle_id = v.vehicle_id
GROUP BY v.name
HAVING COUNT(b.booking_id) > 2;
```

**Explanation**:
- Joins `bookings` and `vehicles` on `vehicle_id`.
- Groups by vehicle name and counts bookings using `COUNT()`.
- `HAVING` filters groups with more than 2 bookings.
- Output: Vehicle names with their booking counts (e.g., Honda Civic with 3 bookings).

## How to Use
1. Set up the database using the provided CREATE TABLE scripts (from previous interactions).
2. Run the queries in a SQL client (e.g., MySQL Workbench).
3. Verify outputs match the expected results.

## Notes
- Assumes standard SQL syntax (compatible with MySQL/PostgreSQL).
- Dates are in 'YYYY-MM-DD' format.
- For any modifications, ensure foreign key constraints are respected.
# Vehicle Rental Management System – SQL Queries

## 📌 Project Overview
This project demonstrates the use of core SQL concepts by writing queries on a **Vehicle Rental Management System** database.  
The database consists of three main tables:

- **Users** – stores customer and admin information
- **Vehicles** – stores vehicle details and availability
- **Bookings** – stores booking history of vehicles by users

The goal of this project is to practice and showcase SQL concepts such as:
- INNER JOIN
- WHERE clause
- EXISTS / NOT EXISTS
- GROUP BY
- HAVING
- Aggregate functions (COUNT)

All queries are written based on the provided schema and sample data, and the results match the expected outputs.

---

## 🗂️ Database Tables

### Users
| Column | Description |
|------|------------|
| user_id | Primary key |
| name | User name |
| email | User email |
| phone | Contact number |
| role | Customer or Admin |

---

### Vehicles
| Column | Description |
|------|------------|
| vehicle_id | Primary key |
| name | Vehicle name |
| type | car, bike, truck, etc. |
| model | Manufacturing year |
| registration_number | Unique registration number |
| rental_price | Price per day |
| status | available, rented, maintenance |

---

### Bookings
| Column | Description |
|------|------------|
| booking_id | Primary key |
| user_id | Foreign key (Users) |
| vehicle_id | Foreign key (Vehicles) |
| start_date | Rental start date |
| end_date | Rental end date |
| status | booking status |
| total_cost | Total rental cost |

---

## 🧪 SQL Queries Explanation

### 🔹 Query 1: Retrieve Booking Details Using JOIN
**Objective:**  
Retrieve booking information along with the **customer name** and **vehicle name**.

**Concepts Used:**  
- INNER JOIN

**Explanation:**  
This query joins the `bookings` table with `users` and `vehicles` tables using foreign keys to display meaningful booking details.

---

### 🔹 Query 2: Find Vehicles That Have Never Been Booked
**Objective:**  
Find all vehicles that do not exist in the bookings table.

**Concepts Used:**  
- NOT EXISTS

**Explanation:**  
The query checks for vehicles for which no matching booking record exists.

---

### 🔹 Query 3: Retrieve Available Vehicles of a Specific Type
**Objective:**  
Get all vehicles that are **available** and belong to a specific type (e.g. car).

**Concepts Used:**  
- SELECT
- WHERE

**Explanation:**  
The WHERE clause filters vehicles based on `type` and `status`.

---

### 🔹 Query 4: Vehicles With More Than 2 Bookings
**Objective:**  
Find vehicles that have been booked more than two times.

**Concepts Used:**  
- GROUP BY
- HAVING
- COUNT

**Explanation:**  
The query groups bookings by vehicle and uses HAVING to filter vehicles with booking counts greater than 2.

---

## 📁 Files Included

- `queries.sql` → Contains all SQL queries with solutions
- `README.md` → Project documentation and explanation

---

## ✅ Conclusion
This project provides a clear demonstration of essential SQL querying techniques commonly used in real-world applications such as rental systems, booking platforms, and inventory management systems.

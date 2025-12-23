# Vehicle Rental Management System - Database Assignment

This repository contains the database design and SQL implementation for a **Vehicle Rental Management System**. The project includes an Entity-Relationship Diagram (ERD), Table Schemas, and complex SQL queries to manage users, vehicles, and bookings.

---

## Project Overview

The system allows users to book different types of vehicles (Cars, Bikes, Trucks). It manages:

- **Users:** Customer and Admin roles.
- **Vehicles:** Tracking availability and rental prices.
- **Bookings:** Managing the relationship between users and vehicles.

---

## Part 1: ERD (Entity Relationship Diagram)

The database follows a Relational Model with the following relationships:

- **One-to-Many:** One User can make multiple Bookings.
- **Many-to-One:** Multiple Bookings can be associated with a single Vehicle.

> **Lucidchart Link:** [Insert Your Lucidchart Link Here]

---

## 💻 Part 2: SQL Implementation

### 1. Database Schema (DDL)

The system consists of three main tables: `users`, `vehicles`, and `bookings`.

```sql
-- Table: Users
create table
users (
user_id serial primary key,
name varchar(50) not null,
email varchar(100) unique not null,
phone varchar(20) not null,
role varchar(20) not null check (role in ('Admin', 'Customer'))
);

-- Table: Vehicles
create table
vehicles (
vehicle_id serial primary key,
name varchar(50) not null,
type
varchar(20) not null,
model varchar(20) not null,
registration_number varchar(50) unique not null,
rental_price decimal(10, 2) not null,
status varchar(20) not null check (status in ('available', 'rented', 'maintenance'))
);

-- Table: Bookings
create table
bookings (
booking_id serial primary key,
user_id int references users (user_id),
vehicle_id int references vehicles (vehicle_id),
start_date date not null,
end_date date not null,
status varchar(20) not null check (
status in ('pending', 'confirmed', 'completed', 'cancelled')
),
total_cost decimal(10, 2) not null
)
```

2. Sample Data Insertion

Query 1: JOIN
Requirement: Retrieve booking information along with Customer name and Vehicle name.

select
bookings.booking_id,
users.name as customer_name,
vehicles.name as vehicle_name,
bookings.start_date,
bookings.end_date,
bookings.status
from
bookings
inner join vehicles on bookings.vehicle_id = vehicles.vehicle_id
inner join users on bookings.user_id = users.user_id;

Query 2: EXISTS
Requirement: Find all vehicles that have never been booked.

select

- from
  vehicles
  where
  not exists (
  select
  1
  from
  bookings
  where
  bookings.vehicle_id = vehicles.vehicle_id
  );

Query 3: WHERE
Requirement: Retrieve all available vehicles of a specific type (e.g. cars).

select

- from
  vehicles
  where
  type
  = 'car'
  and status = 'available';

Query 4: GROUP BY and HAVING
Requirement: Find the total number of bookings for each vehicle and display only those vehicles that have more than 2 bookings

select
vehicles.name as vehicle_name,
count(bookings.booking_id) as total_bookings
from
bookings
inner join vehicles on bookings.vehicle_id = vehicles.vehicle_id
group by
vehicles.name
having
count(bookings.booking_id) > 2;

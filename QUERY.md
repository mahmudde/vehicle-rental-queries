create table
users (
user_id serial primary key,
name varchar(50) not null,
email varchar(100) unique not null,
phone varchar(20) not null,
role varchar(20) not null check (role in ('Admin', 'Customer'))
);

insert into
users (name, email, phone, role)
values
(
'Alice',
'alice@example.com',
'1234567890',
'Customer'
),
('Bob', 'bob@example.com', '0987654321', 'Admin'),
(
'Charlie',
'charlie@example.com',
'1122334455',
'Customer'
);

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

insert into
vehicles (
name,
type
,
model,
registration_number,
rental_price,
status
)
values
(
'Toyota Corolla',
'car',
'2022',
'ABC-123',
50.00,
'available'
),
(
'Honda Civic',
'car',
'2021',
'DEF-456',
60.00,
'rented'
),
(
'Yamaha R15',
'bike',
'2023',
'GHI-789',
30.00,
'available'
),
(
'Ford F-150',
'truck',
'2020',
'JKL-012',
100.00,
'maintenance'
);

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
insert into
bookings (
user_id,
vehicle_id,
start_date,
end_date,
status,
total_cost
)
values
(
1,
2,
'2023-10-01',
'2023-10-05',
'completed',
240.00
),
(
1,
2,
'2023-11-01',
'2023-11-03',
'completed',
120.00
),
(
3,
2,
'2023-12-01',
'2023-12-02',
'confirmed',
60.00
),
(
1,
1,
'2023-12-10',
'2023-12-12',
'pending',
100.00
);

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

select

- from
  vehicles
  where
  type
  = 'car'
  and status = 'available';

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

# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

EventHive is an event-booking system. Organizers create events with a fixed number of seats and a ticket price, and users book one or more tickets for an event. A booking can later be cancelled, which releases its seats back to the event while keeping the booking in the history. This repository contains the SQL queries for reporting on that data; the database design is shown in the ERD linked below. No backend or deployment is part of this assignment.

**ERD:** <https://drawsql.app/teams/mdaburayhanmondal/diagrams/eventhive-erd>

## Database design

The database has three tables. Every table has a `SERIAL` primary key named `id`, plus `created_at` and `updated_at` timestamps that are populated automatically. All fields are required (`NOT NULL`).

### `users`

Stores every account: `id`, `name`, unique `email`, hashed `password`, and `role`. The role is an enum with two values, `attendee` (the default) and `organizer`. Both roles can book tickets, but an organizer can only book tickets for events run by someone else.

### `events`

Stores each event: `id`, `title`, `description`, `category`, `date` (date and time, `TIMESTAMPTZ`), `location`, `total_seats`, `available_seats`, ticket `price`, and `organizer_id`. Capacity must be positive, available seats must stay between zero and the capacity, and the price can be zero but never negative. Money is stored as `DECIMAL(10, 2)`. Different events are allowed to share the same title.

### `bookings`

Stores each booking: `id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, and `status`. The status is an enum with two values, `confirmed` (the default) and `cancelled`. A booking reserves at least one ticket, and the same user may book the same event more than once. A confirmed booking reduces the event's available seats, and a booking is rejected if there are not enough seats. Cancelling restores the seats and keeps the record, but cancelled bookings are excluded from ticket sales and revenue. `total_price` is the number of tickets multiplied by the ticket price at the time of booking, so later price changes do not change earlier booking totals.

## Table relationships

| Relationship | Cardinality | Meaning |
| --- | --- | --- |
| `users.id` → `events.organizer_id` | 1:N | One organizer can run zero or more events; each event belongs to exactly one organizer. |
| `users.id` → `bookings.attendee_id` | 1:N | One user can make zero or more bookings; each booking belongs to exactly one user. |
| `events.id` → `bookings.event_id` | 1:N | One event can receive zero or more bookings; each booking is for exactly one event. |

Attendance itself is a many-to-many (M:N) relationship — a user can attend many events, and an event can have many attendees. It is modelled through the `bookings` table using the last two relationships above, so `bookings` works as the connecting table between `users` and `events` while also storing the ticket quantity, total price, and status of each booking. The organizer relationship is separate from attendance.

## SQL queries

All four queries are in [`queries.sql`](queries.sql), labelled `-- Query 1` to `-- Query 4`.

1. **Booking history** — every booking, including cancelled ones, with the attendee's name and event title, ordered by booking ID. Uses `INNER JOIN` across all three tables.
2. **Events with no booking history** — events that have never received a booking (an event with only cancelled bookings still has history), ordered by event ID. Uses `NOT EXISTS`.
3. **Available tech events** — `tech` events with at least one available seat starting on or after 1 February 2027 at 09:00 (Dhaka time), ordered by start time and then event ID. Uses `WHERE`, `AND`, and `ORDER BY`.
4. **Ticket sales and revenue** — events with more than two confirmed bookings, showing confirmed booking count, tickets sold, and revenue from confirmed bookings only, highest revenue first. Uses `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`. Events with the same title are kept separate by grouping on the event ID.

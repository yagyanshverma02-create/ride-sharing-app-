# PostgreSQL Database Design & Migration Specification

## 1. Database Objective

The database must support the core product loop:

**User → Commute → Ride → Match → Booking → Payment → Completion → Rating → Reliability**

The design prioritizes:

- Strong relational integrity
- Safe concurrent bookings
- Recurring rides
- Trust/reliability
- Geographic search readiness
- Transparent pricing
- Payment tracking
- Safety reporting
- Auditability
- Beginner-manageable implementation

### Recommended database

**PostgreSQL 16+**

### Migration tool

**Flyway**

### MVP geographic approach

Store latitude/longitude using PostgreSQL `DOUBLE PRECISION`.

PostGIS is intentionally **not required for the first MVP**. It can be added later if geographic query volume makes it necessary.

---

# 2. MVP Entity Relationship Diagram

## 2.1 ER Diagram Description

```text
                         ┌──────────────────┐
                         │      users       │
                         │──────────────────│
                         │ PK user_id       │
                         │ phone            │
                         │ name             │
                         │ reliability      │
                         └────────┬─────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
             ┌────────────┐ ┌───────────┐ ┌──────────────┐
             │  vehicles  │ │ commutes  │ │  user_blocks │
             │────────────│ │───────────│ └──────────────┘
             │ PK vehicle │ │ PK commute│
             │ FK user    │ │ FK user   │
             └────────────┘ └─────┬─────┘
                                   │
                                   ▼
                            ┌──────────────┐
                            │ ride_instances│
                            │──────────────│
                            │ PK ride_id   │
                            │ FK commute   │
                            │ FK vehicle   │
                            │ pickup_point │
                            └──────┬───────┘
                                   │
                   ┌───────────────┼────────────────┐
                   │               │                │
                   ▼               ▼                ▼
             ┌──────────┐   ┌────────────┐   ┌──────────────┐
             │ bookings │   │ ride_events│   │ pickup_points│
             │──────────│   │────────────│   │──────────────│
             │ PK id    │   │ PK id      │   │ PK id        │
             │ FK ride  │   │ FK ride    │   │              │
             │ FK user  │   │ FK user    │   │              │
             └────┬─────┘   └────────────┘   └──────────────┘
                  │
          ┌───────┼──────────────┐
          │       │              │
          ▼       ▼              ▼
      ┌────────┐ ┌─────────┐ ┌───────────────┐
      │payments│ │ ratings │ │ safety_reports│
      └────────┘ └─────────┘ └───────────────┘

users
  │
  ├──── reliability_events
  │
  ├──── refresh_tokens
  │
  └──── notifications
```

---

# 3. Tables

The MVP contains the following **13 core tables**:

1. `users`
2. `refresh_tokens`
3. `vehicles`
4. `commutes`
5. `pickup_points`
6. `ride_instances`
7. `bookings`
8. `payments`
9. `ratings`
10. `reliability_events`
11. `safety_reports`
12. `user_blocks`
13. `notifications`

An additional `ride_events` table is recommended for operational/audit events and is included below.

Therefore the practical MVP database contains **14 tables**.

---

# 4. UUID Strategy

Use PostgreSQL-generated UUIDs rather than sequential integer IDs.

Advantages:

- Safer API exposure
- Better distributed-system compatibility later
- IDs are harder to enumerate
- Easier future migration to services

Recommended:

```sql
gen_random_uuid()
```

Requires:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

---

# 5. Table: users

Stores the application's core user account and trust information.

```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    phone VARCHAR(20) NOT NULL UNIQUE,

    name VARCHAR(100) NOT NULL,

    email VARCHAR(255),

    profile_photo_url TEXT,

    gender VARCHAR(20),

    occupation VARCHAR(100),

    reliability_score NUMERIC(5,2) NOT NULL DEFAULT 100.00,

    punctuality_score NUMERIC(5,2) NOT NULL DEFAULT 100.00,

    completed_ride_count INTEGER NOT NULL DEFAULT 0,

    verification_status VARCHAR(20) NOT NULL DEFAULT 'UNVERIFIED',

    account_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_users_reliability
        CHECK (reliability_score >= 0 AND reliability_score <= 100),

    CONSTRAINT chk_users_punctuality
        CHECK (punctuality_score >= 0 AND punctuality_score <= 100),

    CONSTRAINT chk_users_completed_rides
        CHECK (completed_ride_count >= 0),

    CONSTRAINT chk_users_verification_status
        CHECK (verification_status IN (
            'UNVERIFIED',
            'PHONE_VERIFIED',
            'VERIFIED'
        )),

    CONSTRAINT chk_users_account_status
        CHECK (account_status IN (
            'ACTIVE',
            'SUSPENDED',
            'BLOCKED',
            'DEACTIVATED'
        ))
);
```

### Design decision

Do not create a separate `user_profiles` table for the MVP.

The profile is small and tightly coupled to the account.

---

# 6. Table: refresh_tokens

Required if the backend supports revocable refresh tokens.

```sql
CREATE TABLE refresh_tokens (
    refresh_token_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL,

    token_hash VARCHAR(255) NOT NULL UNIQUE,

    expires_at TIMESTAMPTZ NOT NULL,

    revoked_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_refresh_tokens_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE
);
```

### Important security rule

Never store the raw refresh token.

Store a hash.

---

# 7. Table: vehicles

Represents vehicles owned/used by drivers.

```sql
CREATE TABLE vehicles (
    vehicle_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    owner_id UUID NOT NULL,

    vehicle_type VARCHAR(30) NOT NULL,

    model VARCHAR(100) NOT NULL,

    registration_number VARCHAR(30),

    seat_capacity SMALLINT NOT NULL,

    verification_status VARCHAR(20) NOT NULL DEFAULT 'UNVERIFIED',

    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_vehicles_owner
        FOREIGN KEY (owner_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE,

    CONSTRAINT chk_vehicle_seats
        CHECK (seat_capacity BETWEEN 1 AND 8),

    CONSTRAINT chk_vehicle_verification
        CHECK (verification_status IN (
            'UNVERIFIED',
            'VERIFIED',
            'REJECTED'
        ))
);
```

### Index

```sql
CREATE INDEX idx_vehicles_owner
ON vehicles(owner_id);
```

---

# 8. Table: commutes

A commute is a **recurring ride definition**.

Example:

> Indirapuram → Sector 62, 8:30 AM, Monday-Friday

```sql
CREATE TABLE commutes (
    commute_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    owner_id UUID NOT NULL,

    vehicle_id UUID NOT NULL,

    origin_lat DOUBLE PRECISION NOT NULL,

    origin_lng DOUBLE PRECISION NOT NULL,

    destination_lat DOUBLE PRECISION NOT NULL,

    destination_lng DOUBLE PRECISION NOT NULL,

    origin_label VARCHAR(255),

    destination_label VARCHAR(255),

    departure_time TIME NOT NULL,

    recurrence_days SMALLINT[] NOT NULL,

    available_seats SMALLINT NOT NULL,

    contribution_amount NUMERIC(10,2) NOT NULL,

    currency CHAR(3) NOT NULL DEFAULT 'INR',

    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_commutes_owner
        FOREIGN KEY (owner_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_commutes_vehicle
        FOREIGN KEY (vehicle_id)
        REFERENCES vehicles(vehicle_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_commute_latitude
        CHECK (
            origin_lat BETWEEN -90 AND 90
            AND destination_lat BETWEEN -90 AND 90
        ),

    CONSTRAINT chk_commute_longitude
        CHECK (
            origin_lng BETWEEN -180 AND 180
            AND destination_lng BETWEEN -180 AND 180
        ),

    CONSTRAINT chk_commute_seats
        CHECK (available_seats BETWEEN 1 AND 7),

    CONSTRAINT chk_commute_price
        CHECK (contribution_amount >= 0),

    CONSTRAINT chk_commute_days
        CHECK (
            cardinality(recurrence_days) BETWEEN 1 AND 7
        ),

    CONSTRAINT chk_commute_status
        CHECK (status IN (
            'ACTIVE',
            'PAUSED',
            'CANCELLED'
        ))
);
```

### Recurrence representation

Use:

```text
1 = Monday
2 = Tuesday
3 = Wednesday
4 = Thursday
5 = Friday
6 = Saturday
7 = Sunday
```

Example:

```sql
ARRAY[1,2,3,4,5]
```

means Monday-Friday.

### Why not create a `commute_days` table?

Because the MVP only needs a small seven-value schedule.

A separate many-to-many table would add complexity without meaningful benefit.

---

# 9. Important Commute Constraint

The vehicle must belong to the commute owner.

PostgreSQL cannot express this simple ownership relationship with the current foreign key alone.

Therefore enforce it in the service layer.

The backend must verify:

```text
commute.owner_id == vehicle.owner_id
```

before creating/updating a commute.

---

# 10. Table: pickup_points

Stores the actual selected pickup point for a ride.

```sql
CREATE TABLE pickup_points (
    pickup_point_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    name VARCHAR(255) NOT NULL,

    latitude DOUBLE PRECISION NOT NULL,

    longitude DOUBLE PRECISION NOT NULL,

    walking_distance_meters INTEGER,

    driver_detour_meters INTEGER,

    driver_detour_seconds INTEGER,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_pickup_latitude
        CHECK (latitude BETWEEN -90 AND 90),

    CONSTRAINT chk_pickup_longitude
        CHECK (longitude BETWEEN -180 AND 180),

    CONSTRAINT chk_pickup_walking_distance
        CHECK (
            walking_distance_meters IS NULL
            OR walking_distance_meters >= 0
        ),

    CONSTRAINT chk_pickup_detour
        CHECK (
            driver_detour_meters IS NULL
            OR driver_detour_meters >= 0
        ),

    CONSTRAINT chk_pickup_detour_time
        CHECK (
            driver_detour_seconds IS NULL
            OR driver_detour_seconds >= 0
        )
);
```

### Important simplification

Do **not** create a permanent `locations` table for every user location in the MVP.

Most locations are one-time search inputs.

Store only the pickup point actually associated with a ride.

---

# 11. Table: ride_instances

A ride is one concrete occurrence of a recurring commute.

```sql
CREATE TABLE ride_instances (
    ride_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    commute_id UUID NOT NULL,

    driver_id UUID NOT NULL,

    vehicle_id UUID NOT NULL,

    ride_date DATE NOT NULL,

    departure_time TIME NOT NULL,

    pickup_point_id UUID,

    available_seats SMALLINT NOT NULL,

    contribution_amount NUMERIC(10,2) NOT NULL,

    currency CHAR(3) NOT NULL DEFAULT 'INR',

    status VARCHAR(20) NOT NULL DEFAULT 'SCHEDULED',

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_rides_commute
        FOREIGN KEY (commute_id)
        REFERENCES commutes(commute_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_rides_driver
        FOREIGN KEY (driver_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_rides_vehicle
        FOREIGN KEY (vehicle_id)
        REFERENCES vehicles(vehicle_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_rides_pickup
        FOREIGN KEY (pickup_point_id)
        REFERENCES pickup_points(pickup_point_id)
        ON DELETE SET NULL,

    CONSTRAINT chk_ride_seats
        CHECK (available_seats >= 0),

    CONSTRAINT chk_ride_price
        CHECK (contribution_amount >= 0),

    CONSTRAINT chk_ride_status
        CHECK (status IN (
            'SCHEDULED',
            'OPEN',
            'FULL',
            'IN_PROGRESS',
            'COMPLETED',
            'CANCELLED'
        )),

    CONSTRAINT uq_commute_ride_date
        UNIQUE (commute_id, ride_date)
);
```

### Why `ride_instances`?

This is one of the most important architectural decisions.

A recurring commute:

```text
Monday-Friday
```

is not itself a booking.

The system generates:

```text
Monday ride
Tuesday ride
Wednesday ride
Thursday ride
Friday ride
```

This makes cancellations and individual skips easy.

---

# 12. Ride Indexes

```sql
CREATE INDEX idx_rides_date_status
ON ride_instances(ride_date, status);

CREATE INDEX idx_rides_driver_date
ON ride_instances(driver_id, ride_date);

CREATE INDEX idx_rides_commute_date
ON ride_instances(commute_id, ride_date);

CREATE INDEX idx_rides_departure
ON ride_instances(ride_date, departure_time);
```

These support the most important MVP queries.

---

# 13. Table: bookings

Represents a passenger's reservation/request.

```sql
CREATE TABLE bookings (
    booking_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    ride_id UUID NOT NULL,

    passenger_id UUID NOT NULL,

    seats_requested SMALLINT NOT NULL DEFAULT 1,

    status VARCHAR(20) NOT NULL DEFAULT 'REQUESTED',

    requested_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    accepted_at TIMESTAMPTZ,

    cancelled_at TIMESTAMPTZ,

    completed_at TIMESTAMPTZ,

    cancellation_reason VARCHAR(255),

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_bookings_ride
        FOREIGN KEY (ride_id)
        REFERENCES ride_instances(ride_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_bookings_passenger
        FOREIGN KEY (passenger_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_booking_seats
        CHECK (seats_requested BETWEEN 1 AND 7),

    CONSTRAINT chk_booking_status
        CHECK (status IN (
            'REQUESTED',
            'ACCEPTED',
            'REJECTED',
            'CANCELLED',
            'COMPLETED',
            'NO_SHOW'
        ))
);
```

---

# 14. Preventing Duplicate Bookings

Create a partial unique index:

```sql
CREATE UNIQUE INDEX uq_active_passenger_booking
ON bookings(ride_id, passenger_id)
WHERE status IN ('REQUESTED', 'ACCEPTED');
```

This prevents the same passenger from having two active bookings for the same ride.

---

# 15. Booking Indexes

```sql
CREATE INDEX idx_bookings_ride_status
ON bookings(ride_id, status);

CREATE INDEX idx_bookings_passenger
ON bookings(passenger_id, created_at DESC);

CREATE INDEX idx_bookings_status
ON bookings(status);
```

---

# 16. Booking Concurrency

This cannot be solved with a normal database constraint alone.

The Spring Boot booking service must use a transaction.

Conceptually:

```sql
BEGIN;

SELECT available_seats
FROM ride_instances
WHERE ride_id = ?
FOR UPDATE;

-- Validate available seats.

UPDATE ride_instances
SET available_seats = available_seats - ?
WHERE ride_id = ?;

INSERT INTO bookings (...);

COMMIT;
```

The `FOR UPDATE` lock prevents two simultaneous bookings from consuming the same seat.

This is a critical production requirement.

---

# 17. Table: payments

Payments are associated with bookings.

```sql
CREATE TABLE payments (
    payment_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    booking_id UUID NOT NULL UNIQUE,

    payer_id UUID NOT NULL,

    amount NUMERIC(10,2) NOT NULL,

    currency CHAR(3) NOT NULL DEFAULT 'INR',

    platform_fee NUMERIC(10,2) NOT NULL DEFAULT 0,

    driver_amount NUMERIC(10,2) NOT NULL DEFAULT 0,

    provider VARCHAR(50),

    provider_order_id VARCHAR(255),

    provider_payment_id VARCHAR(255),

    status VARCHAR(30) NOT NULL DEFAULT 'CREATED',

    paid_at TIMESTAMPTZ,

    refunded_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_payments_booking
        FOREIGN KEY (booking_id)
        REFERENCES bookings(booking_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_payments_payer
        FOREIGN KEY (payer_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_payment_amount
        CHECK (amount >= 0),

    CONSTRAINT chk_platform_fee
        CHECK (platform_fee >= 0),

    CONSTRAINT chk_driver_amount
        CHECK (driver_amount >= 0),

    CONSTRAINT chk_payment_status
        CHECK (status IN (
            'CREATED',
            'PENDING',
            'SUCCESS',
            'FAILED',
            'REFUND_REQUESTED',
            'REFUNDED'
        ))
);
```

### Why store `platform_fee` and `driver_amount`?

Because the payment breakdown must remain historically accurate.

If pricing rules change later, an old payment must not change retrospectively.

---

# 18. Payment Provider Indexes

```sql
CREATE UNIQUE INDEX uq_provider_order
ON payments(provider, provider_order_id)
WHERE provider_order_id IS NOT NULL;

CREATE UNIQUE INDEX uq_provider_payment
ON payments(provider, provider_payment_id)
WHERE provider_payment_id IS NOT NULL;
```

This also helps prevent duplicate payment processing.

---

# 19. Table: ratings

Only completed rides should produce ratings.

```sql
CREATE TABLE ratings (
    rating_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    ride_id UUID NOT NULL,

    reviewer_id UUID NOT NULL,

    reviewed_user_id UUID NOT NULL,

    rating SMALLINT NOT NULL,

    comment VARCHAR(1000),

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_ratings_ride
        FOREIGN KEY (ride_id)
        REFERENCES ride_instances(ride_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_ratings_reviewer
        FOREIGN KEY (reviewer_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_ratings_reviewed
        FOREIGN KEY (reviewed_user_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_rating_value
        CHECK (rating BETWEEN 1 AND 5),

    CONSTRAINT chk_rating_not_self
        CHECK (reviewer_id <> reviewed_user_id),

    CONSTRAINT uq_rating_per_ride_user
        UNIQUE (ride_id, reviewer_id, reviewed_user_id)
);
```

The backend must additionally verify that both users actually participated in the ride.

---

# 20. Table: reliability_events

This table is critical to the product's trust model.

```sql
CREATE TABLE reliability_events (
    reliability_event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL,

    ride_id UUID,

    event_type VARCHAR(40) NOT NULL,

    score_change NUMERIC(6,2) NOT NULL,

    reason VARCHAR(500),

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_reliability_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_reliability_ride
        FOREIGN KEY (ride_id)
        REFERENCES ride_instances(ride_id)
        ON DELETE SET NULL,

    CONSTRAINT chk_reliability_event_type
        CHECK (event_type IN (
            'RIDE_COMPLETED',
            'ON_TIME',
            'LATE_CANCELLATION',
            'NO_SHOW',
            'POSITIVE_BEHAVIOR',
            'ADMIN_ADJUSTMENT'
        ))
);
```

### Why keep this table?

Never make the reliability score a mysterious number.

Instead:

```text
User score = 94

Why?

Completed rides: +X
Late cancellation: -3
No-show: -10
```

This gives you an audit trail.

---

# 21. Reliability Indexes

```sql
CREATE INDEX idx_reliability_user
ON reliability_events(user_id, created_at DESC);

CREATE INDEX idx_reliability_ride
ON reliability_events(ride_id);
```

---

# 22. Table: safety_reports

Keep safety/reporting simple in MVP.

```sql
CREATE TABLE safety_reports (
    report_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    reporter_id UUID NOT NULL,

    reported_user_id UUID NOT NULL,

    ride_id UUID,

    category VARCHAR(40) NOT NULL,

    description VARCHAR(2000),

    status VARCHAR(30) NOT NULL DEFAULT 'OPEN',

    resolution VARCHAR(2000),

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    resolved_at TIMESTAMPTZ,

    CONSTRAINT fk_reports_reporter
        FOREIGN KEY (reporter_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_reports_reported
        FOREIGN KEY (reported_user_id)
        REFERENCES users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_reports_ride
        FOREIGN KEY (ride_id)
        REFERENCES ride_instances(ride_id)
        ON DELETE SET NULL,

    CONSTRAINT chk_report_category
        CHECK (category IN (
            'UNSAFE_BEHAVIOR',
            'HARASSMENT',
            'VEHICLE_MISMATCH',
            'NO_SHOW',
            'PICKUP_ISSUE',
            'PAYMENT_ISSUE',
            'OTHER'
        )),

    CONSTRAINT chk_report_status
        CHECK (status IN (
            'OPEN',
            'UNDER_REVIEW',
            'RESOLVED',
            'DISMISSED'
        )),

    CONSTRAINT chk_report_not_self
        CHECK (reporter_id <> reported_user_id)
);
```

---

# 23. Safety Report Indexes

```sql
CREATE INDEX idx_reports_status
ON safety_reports(status, created_at DESC);

CREATE INDEX idx_reports_reported_user
ON safety_reports(reported_user_id);

CREATE INDEX idx_reports_reporter
ON safety_reports(reporter_id);
```

---

# 24. Table: user_blocks

A separate table is appropriate because blocking is a relationship between users.

```sql
CREATE TABLE user_blocks (
    blocker_id UUID NOT NULL,

    blocked_id UUID NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY (blocker_id, blocked_id),

    CONSTRAINT fk_blocks_blocker
        FOREIGN KEY (blocker_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_blocks_blocked
        FOREIGN KEY (blocked_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE,

    CONSTRAINT chk_block_not_self
        CHECK (blocker_id <> blocked_id)
);
```

### Why composite primary key?

There is no need for an artificial `block_id`.

The natural identity is:

```text
blocker + blocked
```

---

# 25. Table: notifications

Store notification history.

```sql
CREATE TABLE notifications (
    notification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL,

    type VARCHAR(40) NOT NULL,

    title VARCHAR(255) NOT NULL,

    body VARCHAR(1000) NOT NULL,

    reference_type VARCHAR(40),

    reference_id UUID,

    read_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_notifications_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE
);
```

---

# 26. Notification Index

```sql
CREATE INDEX idx_notifications_user
ON notifications(user_id, created_at DESC);
```

---

# 27. Table: ride_events

This is the lightweight operational event history.

```sql
CREATE TABLE ride_events (
    ride_event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    ride_id UUID NOT NULL,

    user_id UUID,

    event_type VARCHAR(40) NOT NULL,

    metadata JSONB,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_ride_events_ride
        FOREIGN KEY (ride_id)
        REFERENCES ride_instances(ride_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_ride_events_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE SET NULL
);
```

Examples:

```text
RIDE_CREATED
RIDE_CANCELLED
DRIVER_STARTED
PASSENGER_CONFIRMED
RIDE_COMPLETED
NO_SHOW_REPORTED
```

### Why JSONB?

Only lightweight event metadata belongs here.

Don't turn this into an unstructured replacement for relational tables.

---

# 28. Complete Index Strategy

The MVP should use indexes around actual queries.

```sql
-- Users
CREATE INDEX idx_users_account_status
ON users(account_status);

-- Vehicles
CREATE INDEX idx_vehicles_owner
ON vehicles(owner_id);

-- Commutes
CREATE INDEX idx_commutes_owner
ON commutes(owner_id);

CREATE INDEX idx_commutes_status_departure
ON commutes(status, departure_time);

-- Rides
CREATE INDEX idx_rides_date_status
ON ride_instances(ride_date, status);

CREATE INDEX idx_rides_departure
ON ride_instances(ride_date, departure_time);

CREATE INDEX idx_rides_driver_date
ON ride_instances(driver_id, ride_date);

-- Bookings
CREATE INDEX idx_bookings_ride_status
ON bookings(ride_id, status);

CREATE INDEX idx_bookings_passenger
ON bookings(passenger_id, created_at DESC);

-- Reliability
CREATE INDEX idx_reliability_user
ON reliability_events(user_id, created_at DESC);

-- Notifications
CREATE INDEX idx_notifications_user
ON notifications(user_id, created_at DESC);

-- Reports
CREATE INDEX idx_reports_status
ON safety_reports(status, created_at DESC);
```

Don't create indexes on every column.

Every index increases write cost and storage usage.

---

# 29. Updated_at Trigger

Most mutable tables need automatic update timestamps.

Create one reusable function:

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

Apply it:

```sql
CREATE TRIGGER trg_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_vehicles_updated_at
BEFORE UPDATE ON vehicles
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_commutes_updated_at
BEFORE UPDATE ON commutes
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_rides_updated_at
BEFORE UPDATE ON ride_instances
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_bookings_updated_at
BEFORE UPDATE ON bookings
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_payments_updated_at
BEFORE UPDATE ON payments
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

---

# 30. Database-Level Business Rules vs Application Rules

Not every rule belongs in PostgreSQL.

## Database should enforce

- Required values
- Valid ranges
- Foreign keys
- Unique values
- Valid status values
- No self-blocking
- No self-rating
- Valid coordinates
- No duplicate active booking

## Spring Boot should enforce

- Complex matching
- Reliability calculation
- Driver owns vehicle
- Passenger cannot book own ride
- Passenger participated before rating
- Cancellation windows
- Pickup optimization
- Payment provider verification
- Ride state transitions

This separation keeps the database manageable.

---

# 31. Critical State Rules

## Ride

```text
SCHEDULED
    ↓
OPEN
    ↓
FULL
    ↓
IN_PROGRESS
    ↓
COMPLETED
```

Cancellation can occur from valid states:

```text
SCHEDULED → CANCELLED
OPEN → CANCELLED
FULL → CANCELLED
```

The backend should reject invalid transitions.

---

# 32. Booking

```text
REQUESTED
   ├── ACCEPTED
   │      ├── COMPLETED
   │      ├── CANCELLED
   │      └── NO_SHOW
   │
   └── REJECTED
```

Do not allow arbitrary status changes.

---

# 33. Payment

```text
CREATED
   ↓
PENDING
   ├── SUCCESS
   │     ↓
   │   REFUND_REQUESTED
   │     ↓
   │   REFUNDED
   │
   └── FAILED
```

The payment provider webhook should be the authoritative confirmation.

---

# 34. Migration Structure

Use Flyway.

Recommended structure:

```text
src/main/resources/db/migration/

V1__enable_extensions.sql
V2__create_users.sql
V3__create_refresh_tokens.sql
V4__create_vehicles.sql
V5__create_commutes.sql
V6__create_pickup_points.sql
V7__create_ride_instances.sql
V8__create_bookings.sql
V9__create_payments.sql
V10__create_ratings.sql
V11__create_reliability_events.sql
V12__create_safety_reports.sql
V13__create_user_blocks.sql
V14__create_notifications.sql
V15__create_ride_events.sql
V16__create_indexes.sql
V17__create_updated_at_triggers.sql
```

This is preferable to one enormous migration once development begins.

---

# 35. V1 — Extensions

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

---

# 36. V2 — Users

```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone VARCHAR(20) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255),
    profile_photo_url TEXT,
    gender VARCHAR(20),
    occupation VARCHAR(100),

    reliability_score NUMERIC(5,2) NOT NULL DEFAULT 100.00,
    punctuality_score NUMERIC(5,2) NOT NULL DEFAULT 100.00,
    completed_ride_count INTEGER NOT NULL DEFAULT 0,

    verification_status VARCHAR(20) NOT NULL DEFAULT 'UNVERIFIED',
    account_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_users_reliability
        CHECK (reliability_score BETWEEN 0 AND 100),

    CONSTRAINT chk_users_punctuality
        CHECK (punctuality_score BETWEEN 0 AND 100),

    CONSTRAINT chk_users_verification
        CHECK (verification_status IN (
            'UNVERIFIED',
            'PHONE_VERIFIED',
            'VERIFIED'
        )),

    CONSTRAINT chk_users_status
        CHECK (account_status IN (
            'ACTIVE',
            'SUSPENDED',
            'BLOCKED',
            'DEACTIVATED'
        ))
);
```

---

# 37. V3 — Refresh Tokens

```sql
CREATE TABLE refresh_tokens (
    refresh_token_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL,

    token_hash VARCHAR(255) NOT NULL UNIQUE,

    expires_at TIMESTAMPTZ NOT NULL,

    revoked_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_refresh_tokens_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE
);
```

---

# 38. V4–V15

The remaining migration files should contain the `CREATE TABLE` definitions specified in Sections 7–27 in dependency order:

```text
V4  vehicles
V5  commutes
V6  pickup_points
V7  ride_instances
V8  bookings
V9  payments
V10 ratings
V11 reliability_events
V12 safety_reports
V13 user_blocks
V14 notifications
V15 ride_events
```

This order ensures referenced tables exist before foreign keys are created.

---

# 39. V16 — Indexes

```sql
CREATE INDEX idx_refresh_tokens_user
ON refresh_tokens(user_id);

CREATE INDEX idx_vehicles_owner
ON vehicles(owner_id);

CREATE INDEX idx_commutes_owner
ON commutes(owner_id);

CREATE INDEX idx_commutes_status_departure
ON commutes(status, departure_time);

CREATE INDEX idx_rides_date_status
ON ride_instances(ride_date, status);

CREATE INDEX idx_rides_departure
ON ride_instances(ride_date, departure_time);

CREATE INDEX idx_rides_driver_date
ON ride_instances(driver_id, ride_date);

CREATE INDEX idx_bookings_ride_status
ON bookings(ride_id, status);

CREATE INDEX idx_bookings_passenger
ON bookings(passenger_id, created_at DESC);

CREATE INDEX idx_ratings_reviewed_user
ON ratings(reviewed_user_id, created_at DESC);

CREATE INDEX idx_reliability_user
ON reliability_events(user_id, created_at DESC);

CREATE INDEX idx_reports_status
ON safety_reports(status, created_at DESC);

CREATE INDEX idx_reports_reported_user
ON safety_reports(reported_user_id);

CREATE INDEX idx_notifications_user
ON notifications(user_id, created_at DESC);

CREATE INDEX idx_ride_events_ride
ON ride_events(ride_id, created_at DESC);
```

---

# 40. V16 — Partial Booking Index

```sql
CREATE UNIQUE INDEX uq_active_passenger_booking
ON bookings(ride_id, passenger_id)
WHERE status IN ('REQUESTED', 'ACCEPTED');
```

---

# 41. V16 — Payment Provider Indexes

```sql
CREATE UNIQUE INDEX uq_provider_order
ON payments(provider, provider_order_id)
WHERE provider_order_id IS NOT NULL;

CREATE UNIQUE INDEX uq_provider_payment
ON payments(provider, provider_payment_id)
WHERE provider_payment_id IS NOT NULL;
```

---

# 42. V17 — Updated Timestamp Function

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

Triggers:

```sql
CREATE TRIGGER trg_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_vehicles_updated_at
BEFORE UPDATE ON vehicles
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_commutes_updated_at
BEFORE UPDATE ON commutes
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_rides_updated_at
BEFORE UPDATE ON ride_instances
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_bookings_updated_at
BEFORE UPDATE ON bookings
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_payments_updated_at
BEFORE UPDATE ON payments
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

---

# 43. Complete MVP Relationship Map

```text
users
 │
 ├──< refresh_tokens
 │
 ├──< vehicles
 │       │
 │       └──< commutes
 │                │
 │                └──< ride_instances
 │                         │
 │                         ├──< bookings
 │                         │      │
 │                         │      └── payments
 │                         │
 │                         ├──< ratings
 │                         │
 │                         ├──< reliability_events
 │                         │
 │                         ├──< safety_reports
 │                         │
 │                         ├──< ride_events
 │                         │
 │                         └── pickup_points
 │
 ├──< reliability_events
 │
 ├──< safety_reports
 │
 ├──< notifications
 │
 └── user_blocks
```

---

# 44. Tables Deliberately NOT Included

To prevent MVP over-engineering, do **not** create these tables yet:

| Table | Why excluded |
|---|---|
| `chat_messages` | V2 |
| `communities` | V2 |
| `community_members` | V2 |
| `company_verifications` | V2 |
| `college_verifications` | V2 |
| `live_locations` | V2 |
| `saved_places` | Not necessary |
| `search_history` | Not necessary |
| `favorite_drivers` | Can be added later |
| `coupons` | Not core |
| `loyalty_points` | Not core |
| `subscriptions` | Not MVP |
| `fraud_models` | V3 |
| `ml_predictions` | V3 |
| `demand_forecasts` | V3 |

This keeps the initial database understandable.

---

# 45. Important Optimization: Don't Store Match Results

A tempting design would be:

```text
matches
-------
match_id
ride_id
user_id
score
```

I would **not create this table in the MVP**.

Why?

Match results are dynamic.

If:

- another passenger books a seat,
- reliability changes,
- a ride gets cancelled,
- pickup changes,

the match score can become stale.

Instead:

```text
Search
  ↓
Matching engine
  ↓
Calculate matches
  ↓
Return results
```

Only persist the resulting booking.

This eliminates unnecessary database writes.

---

# 46. Important Optimization: Don't Store Every GPS Update

Do not create:

```text
location_history
--------------
user_id
lat
lng
timestamp
```

for the MVP.

Continuous location tracking creates:

- Huge write volume
- Privacy concerns
- Battery usage
- Data retention issues

The MVP only needs locations necessary for:

- Search
- Matching
- Pickup
- Route calculation

---

# 47. Important Optimization: Don't Store Derived Match Data Permanently

Avoid storing:

```text
route_overlap_score
pickup_score
time_score
```

inside rides.

Those are **derived values**.

The source data is:

```text
origin
destination
departure_time
pickup
reliability
```

The matching engine calculates the score.

---

# 48. Recommended Data Ownership

| Data | Owner module |
|---|---|
| users | User |
| refresh_tokens | Auth |
| vehicles | Vehicle |
| commutes | Commute |
| ride_instances | Ride |
| pickup_points | Ride/Location |
| bookings | Booking |
| payments | Payment |
| ratings | Trust |
| reliability_events | Trust |
| safety_reports | Safety |
| user_blocks | Safety |
| notifications | Notification |
| ride_events | Ride |

This mirrors the modular-monolith architecture.

---

# 49. MVP Data Flow

```text
                         USER
                           │
                           ▼
                       COMMUTE
                           │
                  Generate future rides
                           │
                           ▼
                    RIDE INSTANCE
                           │
                           ▼
                    MATCHING ENGINE
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
            Route         Time       Reliability
              │            │            │
              └────────────┼────────────┘
                           ▼
                     RANKED RESULTS
                           │
                           ▼
                        BOOKING
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                 PAYMENT       RIDE
                    │             │
                    └──────┬──────┘
                           ▼
                       COMPLETED
                           │
                 ┌─────────┼─────────┐
                 ▼         ▼         ▼
              RATING   RELIABILITY  EVENT
```

---

# 50. Production Considerations

## Backups

PostgreSQL production database should have:

- Automated backups
- Point-in-time recovery where supported
- Tested restore procedure

## Connection Pooling

Spring Boot should use a connection pool such as HikariCP.

Do not create a new database connection for every request.

## Transactions

Use transactions for:

- Booking
- Payment state changes
- Ride completion
- Reliability updates
- Cancellation processing

## Migrations

Never manually modify production schema.

All schema changes go through Flyway.

---

# 51. Recommended MVP Database Size

The database is intentionally small:

### Core tables

**14**

### Core relationships

Approximately **15–20**

### No microservice databases

**1 PostgreSQL database**

### No required Redis

**0**

### No required Kafka

**0**

### No required PostGIS

**0 initially**

This is exactly the level of complexity I recommend for the first production release.

---

# 52. Final Architecture Decision

The database should be built around three concepts:

## 1. Commute

**What the driver intends to do repeatedly.**

## 2. Ride

**One actual occurrence of that commute.**

## 3. Booking

**A passenger's participation in that ride.**

Everything else supports those three concepts:

```text
USER
 ↓
COMMUTE
 ↓
RIDE
 ↓
BOOKING
 ↓
PAYMENT
 ↓
COMPLETION
 ↓
TRUST
```

That gives the application a clean foundation for the approved product strategy:

> **Find the right person → meet at the right place → complete the commute → build trust → get better matches next time.**

The database is deliberately designed so that **V2/V3 features can be added without forcing a rewrite of the MVP schema**, while avoiding speculative tables and infrastructure that the first release doesn't need.
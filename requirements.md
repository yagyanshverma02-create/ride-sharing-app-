# Software Requirements Specification (SRS)

## Trusted Daily-Commute Carpooling Application

**Version:** 1.0\
**Status:** Approved PRD → Software Requirements Specification\
**Target Market:** India\
**Platforms:** Android / iOS\
**Frontend:** Flutter\
**Backend:** Spring Boot\
**Database:** PostgreSQL\
**Architecture:** Modular Monolith\
**Migration Tool:** Flyway

------------------------------------------------------------------------

# 1. Document Purpose

This document converts the approved product requirements into a
software-level specification for a trusted daily-commute carpooling
application.

The system is designed for Indian users who regularly travel between
home, office, college, residential societies, metro stations, and
business/education hubs.

The application focuses on:

-   Trusted matching
-   Smart pickup points
-   Reliability scores
-   Recurring commutes
-   Transparent pricing
-   Cancellation accountability
-   Basic safety
-   Backup ride discovery

The MVP intentionally avoids unnecessary complexity such as
microservices, AI-based matching, continuous GPS tracking, chat
infrastructure, communities, and advanced predictive systems.

------------------------------------------------------------------------

# 2. Product Vision

> Make everyday commuting predictable, affordable, safe, and trusted.

The product should not behave like a traditional taxi-booking
application.

Its primary purpose is to connect people who are already traveling
similar routes at similar times and help them develop reliable recurring
commute relationships.

------------------------------------------------------------------------

# 3. Product Definition

The application is a daily-commute carpooling platform that connects
verified users traveling along similar routes, recommends practical
shared pickup points, provides transparent pricing, measures
reliability, supports recurring rides, and provides alternatives when a
confirmed ride fails.

------------------------------------------------------------------------

# 4. Target Users

## 4.1 Passenger

A user looking for an available seat in another user's vehicle.

## 4.2 Driver

A user offering one or more available seats in a vehicle they are using
for their own commute.

## 4.3 Hybrid User

A user who can both offer and request rides.

## 4.4 Administrator

A platform operator responsible for users, rides, reports, verification,
moderation, and operational analytics.

## 4.5 Support / Moderation Staff

A future role for handling safety cases and support operations.

------------------------------------------------------------------------

# 5. Release Definitions

  Release   Definition
  --------- --------------------------------------------------------------
  MVP       Required for the first usable production/beta release
  V2        Important improvements after MVP validation
  V3        Advanced capabilities introduced after sufficient scale/data

------------------------------------------------------------------------

# 6. MVP Product Principles

1.  Reliability is more important than the number of rides.
2.  Trust is more important than growth hacks.
3.  Recurring commutes are more important than one-time rides.
4.  Shared pickup points are preferred over exact home pickup.
5.  Transparent pricing is mandatory.
6.  Matching should be explainable.
7.  AI should not be used until sufficient data exists.
8.  The system should remain simple enough for a small engineering team
    to operate.

------------------------------------------------------------------------

# 7. System Scope

## 7.1 In Scope for MVP

-   Phone/OTP authentication
-   User profiles
-   Driver/passenger roles
-   Vehicle registration
-   Basic verification
-   Create commute
-   Search rides
-   Route matching
-   Time matching
-   Match scoring
-   Smart pickup recommendations
-   Walking-distance calculation
-   Driver-detour calculation
-   Recurring commutes
-   Skip individual recurring rides
-   Booking requests
-   Driver acceptance/rejection
-   Cancellation
-   No-show reporting
-   Reliability score
-   Ratings
-   Transparent pricing
-   Backup ride discovery
-   Basic notifications
-   User blocking
-   Safety reporting
-   Admin dashboard
-   Basic payment integration
-   Audit/operational events

## 7.2 V2 Scope

-   In-app ride chat
-   Quick replies
-   One-tap delay notifications
-   Advanced identity verification
-   Women-focused matching preferences
-   College communities
-   Company communities
-   Residential communities
-   Advanced trust profiles
-   Rating-abuse detection
-   Multilingual support
-   Enhanced safety workflows
-   Multiple vehicles per user
-   Advanced geographic optimization

## 7.3 V3 Scope

-   Predictive matching
-   Cancellation prediction
-   Demand forecasting
-   Intelligent pickup learning
-   Advanced fraud detection
-   Multi-city optimization
-   Corporate APIs
-   Advanced personalization
-   Predictive backup matching
-   Advanced route optimization

------------------------------------------------------------------------

# 8. System Architecture

The system shall use a modular monolith.

``` text
Flutter Mobile Application
          |
       HTTPS/REST
          |
          v
+------------------------------------+
|          Spring Boot              |
|        Modular Monolith           |
|                                    |
| Auth | User | Vehicle | Commute   |
| Ride | Matching | Booking         |
| Pricing | Payment | Trust         |
| Safety | Notification | Admin     |
+----------------+-------------------+
                 |
                 v
          PostgreSQL Database
                 |
       +---------+---------+
       |         |         |
      Maps    Payments    FCM
```

The first deployment should contain one Spring Boot application and one
PostgreSQL database.

------------------------------------------------------------------------

# 9. Architectural Decisions

## 9.1 Modular Monolith

**Priority:** MVP

The application shall use one deployable Spring Boot application with
logically separated modules.

### Reason

Microservices would introduce unnecessary:

-   Service discovery
-   Network communication
-   Distributed transactions
-   Multiple deployments
-   Multiple databases
-   Complex monitoring
-   Operational overhead

The modular monolith preserves clean boundaries while remaining
beginner-manageable.

------------------------------------------------------------------------

## 9.2 PostgreSQL

**Priority:** MVP

PostgreSQL shall be the source of truth for transactional application
data.

### Reason

The application requires:

-   Strong consistency
-   Transactions
-   Foreign keys
-   Unique constraints
-   Concurrent booking protection
-   Reliable payment state management
-   Relational data

------------------------------------------------------------------------

## 9.3 Redis

**Priority:** V2

Redis shall not be required for the initial MVP.

It may later be used for:

-   Caching
-   Rate limiting
-   Short-lived match results
-   Frequently requested route data

PostgreSQL remains the source of truth.

------------------------------------------------------------------------

## 9.4 Kafka / Message Broker

**Priority:** V3 / Scale-Driven

Kafka or another broker shall not be introduced in the MVP.

Internal Spring application events are sufficient initially.

------------------------------------------------------------------------

## 9.5 AI Matching

**Priority:** V3

The initial matching system shall use deterministic rules.

AI/ML matching shall only be introduced after sufficient historical ride
data exists.

------------------------------------------------------------------------

# 10. Functional Requirements

## 10.1 Authentication

### FR-AUTH-01 --- Phone Authentication

**Release:** MVP

The system shall allow users to register and authenticate using an
Indian mobile number and OTP.

### FR-AUTH-02 --- OTP Verification

**Release:** MVP

The system shall verify the OTP before activating the user session.

### FR-AUTH-03 --- Token-Based Session

**Release:** MVP

After successful authentication, the backend shall issue secure access
and refresh credentials.

### FR-AUTH-04 --- Logout

**Release:** MVP

The user shall be able to terminate the current session.

### FR-AUTH-05 --- Refresh Token Revocation

**Release:** MVP

Refresh tokens shall be revocable.

------------------------------------------------------------------------

# 11. User Requirements

### FR-USER-01 --- Profile Creation

**Release:** MVP

Users shall provide:

-   Name
-   Profile photo
-   Gender
-   Occupation
-   Phone number

### FR-USER-02 --- Profile Editing

**Release:** MVP

Users shall be able to update editable profile information.

### FR-USER-03 --- Account Deactivation

**Release:** MVP

Users shall be able to deactivate their account.

### FR-USER-04 --- Public Trust Profile

**Release:** MVP

Relevant ride participants shall be able to view:

-   Name
-   Profile photo
-   Reliability
-   Completed rides
-   Punctuality
-   Verification indicators

### FR-USER-05 --- Advanced Trust Profile

**Release:** V2

The system shall provide enhanced trust information and community
verification.

------------------------------------------------------------------------

# 12. Vehicle Requirements

### FR-VEH-01 --- Add Vehicle

**Release:** MVP

Drivers shall be able to register a vehicle.

Required information:

-   Vehicle type
-   Vehicle model
-   Registration information where required
-   Seat capacity

### FR-VEH-02 --- Vehicle Verification

**Release:** MVP

The system shall support a vehicle verification status.

### FR-VEH-03 --- Vehicle Activation

**Release:** MVP

Users shall be able to activate/deactivate vehicles.

### FR-VEH-04 --- Multiple Vehicles

**Release:** V2

Users may register multiple vehicles.

------------------------------------------------------------------------

# 13. Commute Requirements

A commute represents a recurring travel intention.

Example:

> Indirapuram → Noida Sector 62, 8:30 AM, Monday-Friday.

### FR-COM-01 --- Create Commute

**Release:** MVP

A driver shall be able to create a commute containing:

-   Origin
-   Destination
-   Departure time
-   Recurrence days
-   Vehicle
-   Available seats
-   Contribution amount

### FR-COM-02 --- Edit Commute

**Release:** MVP

The owner shall be able to edit future commute settings.

### FR-COM-03 --- Pause Commute

**Release:** MVP

The owner shall be able to pause a recurring commute.

### FR-COM-04 --- Cancel Commute

**Release:** MVP

The owner shall be able to cancel a recurring commute.

### FR-COM-05 --- Recurring Days

**Release:** MVP

The system shall support selected weekdays.

### FR-COM-06 --- Skip One Occurrence

**Release:** MVP

A user shall be able to skip an individual future ride without disabling
the recurring commute.

### FR-COM-07 --- Commute History

**Release:** MVP

Users shall be able to view upcoming and historical commute activity.

------------------------------------------------------------------------

# 14. Ride Requirements

A ride is one actual occurrence of a recurring commute.

### FR-RIDE-01 --- Generate Ride Instances

**Release:** MVP

The system shall generate individual ride instances from recurring
commute definitions.

### FR-RIDE-02 --- Ride Date

**Release:** MVP

Each ride shall have a specific date.

### FR-RIDE-03 --- Ride Status

**Release:** MVP

Ride states shall include:

-   SCHEDULED
-   OPEN
-   FULL
-   IN_PROGRESS
-   COMPLETED
-   CANCELLED

### FR-RIDE-04 --- Available Seats

**Release:** MVP

The system shall maintain the number of available seats.

### FR-RIDE-05 --- Ride History

**Release:** MVP

Users shall be able to view completed and cancelled rides.

------------------------------------------------------------------------

# 15. Search Requirements

### FR-SEARCH-01 --- Search by Origin

**Release:** MVP

Passengers shall be able to specify an origin.

### FR-SEARCH-02 --- Search by Destination

**Release:** MVP

Passengers shall be able to specify a destination.

### FR-SEARCH-03 --- Search by Date

**Release:** MVP

Passengers shall select a ride date.

### FR-SEARCH-04 --- Search by Time

**Release:** MVP

Passengers shall specify a preferred departure time or acceptable time
window.

### FR-SEARCH-05 --- Search by Seats

**Release:** MVP

Passengers shall specify required seats.

------------------------------------------------------------------------

# 16. Matching Requirements

### FR-MATCH-01 --- Route Compatibility

**Release:** MVP

The matching engine shall evaluate route overlap between the passenger's
desired commute and available rides.

### FR-MATCH-02 --- Time Compatibility

**Release:** MVP

The matching engine shall evaluate departure-time compatibility.

### FR-MATCH-03 --- Pickup Compatibility

**Release:** MVP

The matching engine shall evaluate the passenger's ability to reach a
suitable pickup point.

### FR-MATCH-04 --- Destination Compatibility

**Release:** MVP

The system shall evaluate destination proximity and route deviation.

### FR-MATCH-05 --- Reliability Ranking

**Release:** MVP

Driver reliability shall influence match ranking.

### FR-MATCH-06 --- Verification Ranking

**Release:** MVP

Verification status may influence ranking.

### FR-MATCH-07 --- Previous Partner Priority

**Release:** MVP

Previously successful commute partners should receive ranking preference
where appropriate.

### FR-MATCH-08 --- Explainable Match Score

**Release:** MVP

Each match shall provide a score and major reasons.

Example:

``` text
94% Match

92% route overlap
3-minute pickup walk
5-minute time difference
97% driver reliability
```

### FR-MATCH-09 --- Predictive Matching

**Release:** V3

The system may use ML models to predict successful matches.

------------------------------------------------------------------------

# 17. Match Scoring

Initial score:

  Factor                    Weight
  ----------------------- --------
  Route compatibility          30%
  Time compatibility           20%
  Pickup convenience           15%
  Destination deviation        10%
  Reliability                  15%
  Verification                  5%
  Preferences                   5%

The scoring weights shall be configurable on the backend.

------------------------------------------------------------------------

# 18. Matching Process

``` text
Search Request
     |
     v
Hard Filters
     |
     +-- Ride date
     +-- Seat availability
     +-- Time compatibility
     +-- Route compatibility
     +-- Blocked-user exclusion
     +-- Detour limit
     |
     v
Candidate Rides
     |
     v
Match Scoring
     |
     +-- Route
     +-- Time
     +-- Pickup
     +-- Destination
     +-- Reliability
     +-- Verification
     +-- Preferences
     |
     v
Ranked Matches
```

------------------------------------------------------------------------

# 19. Pickup Requirements

### FR-PICK-01 --- Pickup Recommendations

**Release:** MVP

The system shall recommend practical pickup locations.

### FR-PICK-02 --- Shared Pickup Points

**Release:** MVP

Recommended pickup points may include:

-   Metro stations
-   Society gates
-   Petrol pumps
-   Malls
-   Major intersections
-   Office gates
-   Public landmarks

### FR-PICK-03 --- Walking Distance

**Release:** MVP

The system shall calculate approximate passenger walking distance.

### FR-PICK-04 --- Driver Detour

**Release:** MVP

The system shall calculate estimated driver detour distance/time.

### FR-PICK-05 --- Pickup Ranking

**Release:** MVP

Pickup points shall be ranked using:

-   Walking distance
-   Driver detour
-   Route compatibility
-   Practicality/safety metadata where available

### FR-PICK-06 --- Custom Pickup Selection

**Release:** MVP

Users may select an alternative supported pickup point.

### FR-PICK-07 --- Pickup Learning

**Release:** V3

The system may learn which pickup points produce successful rides.

------------------------------------------------------------------------

# 20. Location Requirements

### FR-LOC-01 --- Coordinate Capture

**Release:** MVP

The Flutter application shall obtain location coordinates when required
for search and pickup.

### FR-LOC-02 --- Coordinate Storage

**Release:** MVP

The backend shall store required latitude/longitude values.

### FR-LOC-03 --- Home Privacy

**Release:** MVP

The system shall not expose a user's exact residential location to
another user by default.

### FR-LOC-04 --- Shared Pickup Default

**Release:** MVP

Shared/public pickup points shall be preferred over exact home pickup.

### FR-LOC-05 --- Continuous Tracking

**Release:** V2

Continuous ride tracking may be introduced later.

------------------------------------------------------------------------

# 21. Booking Requirements

### FR-BOOK-01 --- Booking Request

**Release:** MVP

Passengers shall be able to request available seats.

### FR-BOOK-02 --- Driver Acceptance

**Release:** MVP

Drivers shall accept or reject requests.

### FR-BOOK-03 --- Booking Confirmation

**Release:** MVP

A booking becomes confirmed after driver acceptance and required payment
conditions are satisfied.

### FR-BOOK-04 --- Seat Validation

**Release:** MVP

The system shall prevent overbooking.

### FR-BOOK-05 --- Booking Status

**Release:** MVP

Booking states shall include:

-   REQUESTED
-   ACCEPTED
-   REJECTED
-   CANCELLED
-   COMPLETED
-   NO_SHOW

### FR-BOOK-06 --- Booking History

**Release:** MVP

Users shall be able to view booking history.

### FR-BOOK-07 --- Concurrent Booking Protection

**Release:** MVP

The system shall use database transactions/locking to prevent two users
from consuming the same final seat.

------------------------------------------------------------------------

# 22. Cancellation Requirements

### FR-CAN-01 --- Passenger Cancellation

**Release:** MVP

Passengers shall be able to cancel bookings.

### FR-CAN-02 --- Driver Cancellation

**Release:** MVP

Drivers shall be able to cancel rides.

### FR-CAN-03 --- Cancellation Timestamp

**Release:** MVP

The system shall record cancellation time.

### FR-CAN-04 --- Late Cancellation Classification

**Release:** MVP

The system shall classify cancellations according to configurable time
thresholds.

### FR-CAN-05 --- Reliability Impact

**Release:** MVP

Late cancellations and no-shows shall negatively affect reliability.

### FR-CAN-06 --- Backup Rides

**Release:** MVP

When a driver cancels a confirmed ride, the system shall attempt to
provide alternative rides.

### FR-CAN-07 --- Cancellation Prediction

**Release:** V3

The system may predict high-risk cancellations.

------------------------------------------------------------------------

# 23. Reliability Requirements

### FR-TRUST-01 --- Reliability Score

**Release:** MVP

Every active user shall have a reliability score.

### FR-TRUST-02 --- Reliability Factors

**Release:** MVP

The score shall consider:

-   Completed rides
-   Late cancellations
-   No-shows
-   Punctuality
-   Relevant positive behavior

### FR-TRUST-03 --- Reliability Events

**Release:** MVP

Each score-changing event shall be recorded.

### FR-TRUST-04 --- Reliability Explanation

**Release:** MVP

Users shall be able to understand major score changes.

### FR-TRUST-05 --- Punctuality Score

**Release:** MVP

The system shall maintain an on-time percentage where enough data
exists.

### FR-TRUST-06 --- Trust Graph

**Release:** V3

The system may build a richer trust model from repeated successful
relationships.

------------------------------------------------------------------------

# 24. Rating Requirements

### FR-RATE-01 --- Post-Ride Rating

**Release:** MVP

Users shall be able to rate completed rides.

### FR-RATE-02 --- Rating Range

**Release:** MVP

Ratings shall use a 1--5 scale.

### FR-RATE-03 --- Rating Eligibility

**Release:** MVP

Only actual ride participants may rate one another.

### FR-RATE-04 --- One Rating per Participant Pair

**Release:** MVP

A user shall not submit duplicate ratings for the same participant in
the same ride.

### FR-RATE-05 --- Rating Comments

**Release:** V2

Optional text comments may be supported.

### FR-RATE-06 --- Rating Abuse Detection

**Release:** V2

The system may detect suspicious rating patterns.

------------------------------------------------------------------------

# 25. Pricing Requirements

### FR-PRICE-01 --- Transparent Pricing

**Release:** MVP

The final payable amount shall be visible before booking confirmation.

### FR-PRICE-02 --- Price Breakdown

**Release:** MVP

The system shall display:

-   Contribution amount
-   Platform fee
-   Total payable amount

### FR-PRICE-03 --- Suggested Contribution

**Release:** MVP

The backend shall calculate a suggested contribution using configured
route/distance rules.

### FR-PRICE-04 --- Monthly Estimate

**Release:** MVP

Recurring rides shall display estimated monthly cost.

### FR-PRICE-05 --- Savings Estimate

**Release:** MVP

The system may display estimated savings against alternative
transportation.

### FR-PRICE-06 --- Surge Pricing

**Release:** V3

Dynamic surge pricing is explicitly excluded from MVP.

------------------------------------------------------------------------

# 26. Payment Requirements

### FR-PAY-01 --- Payment Order

**Release:** MVP

The backend shall create a payment order through the configured payment
provider.

### FR-PAY-02 --- Payment Verification

**Release:** MVP

The backend shall verify payment status independently of the mobile
client.

### FR-PAY-03 --- Payment Webhook

**Release:** MVP

Provider webhooks shall update payment status.

### FR-PAY-04 --- Payment State

**Release:** MVP

Payment states shall include:

-   CREATED
-   PENDING
-   SUCCESS
-   FAILED
-   REFUND_REQUESTED
-   REFUNDED

### FR-PAY-05 --- Historical Breakdown

**Release:** MVP

Payment records shall preserve:

-   Total amount
-   Platform fee
-   Driver amount
-   Currency
-   Provider transaction identifiers

### FR-PAY-06 --- Refund

**Release:** MVP

The system shall support refunds according to the configured
business/cancellation rules and payment provider capabilities.

------------------------------------------------------------------------

# 27. Notification Requirements

### FR-NOTIF-01 --- Ride Request

**Release:** MVP

Drivers shall receive ride-request notifications.

### FR-NOTIF-02 --- Ride Acceptance

**Release:** MVP

Passengers shall receive acceptance notifications.

### FR-NOTIF-03 --- Cancellation

**Release:** MVP

Participants shall receive cancellation notifications.

### FR-NOTIF-04 --- Pickup Reminder

**Release:** MVP

Users shall receive pickup reminders.

### FR-NOTIF-05 --- Backup Ride

**Release:** MVP

Passengers shall receive notifications when suitable backup rides are
available.

### FR-NOTIF-06 --- Push Provider

**Release:** MVP

Firebase Cloud Messaging or an equivalent push provider shall be used.

### FR-NOTIF-07 --- Delay Notification

**Release:** V2

Users may send one-tap delay notifications.

------------------------------------------------------------------------

# 28. Communication Requirements

### FR-COMMS-01 --- Ride Chat

**Release:** V2

Users may communicate with other participants within a specific ride.

### FR-COMMS-02 --- Quick Replies

**Release:** V2

The system may provide predefined messages such as:

-   "I'm at the pickup point."
-   "I'm running 5 minutes late."
-   "Where are you?"

Chat is excluded from MVP to reduce complexity.

------------------------------------------------------------------------

# 29. Safety Requirements

### SR-01 --- Phone Verification

**Release:** MVP

Users must have verified phone numbers.

### SR-02 --- User Reporting

**Release:** MVP

Users shall be able to report safety/behavior issues.

### SR-03 --- User Blocking

**Release:** MVP

Users shall be able to block another user.

### SR-04 --- Ride Association

**Release:** MVP

Safety reports should reference the relevant ride when applicable.

### SR-05 --- Emergency Workflow

**Release:** MVP

The application shall provide an accessible emergency/SOS workflow
appropriate to the launch jurisdiction and operating model.

### SR-06 --- Ride Sharing

**Release:** MVP

Users should be able to share relevant ride information with a trusted
contact where supported.

### SR-07 --- Exact Home Privacy

**Release:** MVP

The system shall not expose exact residential locations by default.

### SR-08 --- Data Minimization

**Release:** MVP

Only information required for functionality, safety, operations, and
applicable legal requirements shall be collected.

### SR-09 --- Women-Focused Preferences

**Release:** V2

The system may provide women-focused matching preferences where legally
and operationally appropriate.

### SR-10 --- Advanced Safety

**Release:** V2

Enhanced identity verification, community verification, and advanced
safety workflows may be introduced.

------------------------------------------------------------------------

# 30. Safety Report Categories

MVP categories:

-   UNSAFE_BEHAVIOR
-   HARASSMENT
-   VEHICLE_MISMATCH
-   NO_SHOW
-   PICKUP_ISSUE
-   PAYMENT_ISSUE
-   OTHER

Report states:

-   OPEN
-   UNDER_REVIEW
-   RESOLVED
-   DISMISSED

------------------------------------------------------------------------

# 31. Business Rules

## BR-01 --- Account Eligibility

A user must have a verified account before participating in rides.

**Release:** MVP

## BR-02 --- Driver Ownership

A driver may only create a commute using a vehicle they own/control
according to the platform's verification rules.

**Release:** MVP

## BR-03 --- Seat Capacity

Bookings must never exceed available seats.

**Release:** MVP

## BR-04 --- Recurring Ride Generation

The system shall generate ride instances from recurring commute
definitions.

**Release:** MVP

## BR-05 --- Skip Rule

Skipping one occurrence shall not disable the recurring commute.

**Release:** MVP

## BR-06 --- Cancellation Window

The system shall classify cancellations using configurable time
thresholds.

**Release:** MVP

## BR-07 --- Reliability

Repeated late cancellations and no-shows reduce reliability.

**Release:** MVP

## BR-08 --- Rating Eligibility

Only participants in a completed ride may submit a rating.

**Release:** MVP

## BR-09 --- Match Ranking

Route, time, pickup convenience, reliability, and verification shall
influence ranking.

**Release:** MVP

## BR-10 --- Driver Detour

Matches exceeding the configured detour threshold should not be
recommended.

**Release:** MVP

## BR-11 --- Pricing

The total payable amount must be displayed before booking.

**Release:** MVP

## BR-12 --- No MVP Surge Pricing

The MVP shall not use demand-based surge pricing.

**Release:** MVP

## BR-13 --- Backup Ride

When a driver cancels, the system should search for alternatives.

**Release:** MVP

## BR-14 --- Previous Partner

Previously successful commute partners may be prioritized over
equivalent new matches.

**Release:** MVP

## BR-15 --- Duplicate Booking

A passenger cannot maintain multiple active bookings for the same ride.

**Release:** MVP

## BR-16 --- Reliability Manipulation

Users cannot directly edit reliability scores.

**Release:** MVP

## BR-17 --- Admin Suspension

Authorized administrators may suspend or block accounts.

**Release:** MVP

## BR-18 --- Payment Source of Truth

Payment success must be confirmed by the backend/provider and not
trusted solely from the client.

**Release:** MVP

------------------------------------------------------------------------

# 32. Non-Functional Requirements

## 32.1 Performance

### NFR-PERF-01

**Release:** MVP

Normal API requests should target approximately 2 seconds or less under
expected MVP load.

### NFR-PERF-02

**Release:** MVP

Ride searches and matching should target approximately 3 seconds or less
under normal conditions.

### NFR-PERF-03

**Release:** MVP

The Flutter application should remain usable on commonly used mid-range
Android devices.

------------------------------------------------------------------------

# 33. Availability

### NFR-AVL-01

**Release:** MVP

The backend should target at least 99.5% monthly availability during the
initial production phase.

### NFR-AVL-02

**Release:** MVP

Critical transactional operations shall use database transactions.

### NFR-AVL-03

**Release:** V2

The deployment should support horizontal backend scaling if required.

------------------------------------------------------------------------

# 34. Scalability

### NFR-SCALE-01

**Release:** MVP

The system shall support initial operation in one or a small number of
geographic corridors.

### NFR-SCALE-02

**Release:** V2

The backend should support multiple application instances behind a load
balancer.

### NFR-SCALE-03

**Release:** V3

The architecture may evolve toward selectively extracted services based
on actual scale.

------------------------------------------------------------------------

# 35. Security Requirements

### NFR-SEC-01

**Release:** MVP

All client-server communication shall use HTTPS.

### NFR-SEC-02

**Release:** MVP

Access credentials shall not be stored in plaintext.

### NFR-SEC-03

**Release:** MVP

Refresh tokens shall be stored securely and revocably.

### NFR-SEC-04

**Release:** MVP

Role-based authorization shall protect administrative operations.

### NFR-SEC-05

**Release:** MVP

Resource ownership shall be validated in addition to role checks.

### NFR-SEC-06

**Release:** MVP

All client-provided data shall be validated server-side.

### NFR-SEC-07

**Release:** MVP

Secrets shall not be committed to source control.

### NFR-SEC-08

**Release:** V2

Advanced fraud and suspicious-account detection may be introduced.

------------------------------------------------------------------------

# 36. Privacy Requirements

### NFR-PRIV-01

**Release:** MVP

The application shall minimize exposure of:

-   Phone numbers
-   Exact home addresses
-   Identity information
-   Vehicle registration information

### NFR-PRIV-02

**Release:** MVP

Exact residential coordinates shall not be exposed by default.

### NFR-PRIV-03

**Release:** MVP

Appropriate privacy notices and consent mechanisms shall be provided.

### NFR-PRIV-04

**Release:** MVP

Sensitive data shall only be accessible to authorized services/users.

### NFR-PRIV-05

**Release:** V2

Advanced user privacy controls may be introduced.

------------------------------------------------------------------------

# 37. Logging Requirements

The backend shall use structured logging.

Each important request/event should include:

-   Request ID
-   Timestamp
-   User ID where appropriate
-   Endpoint/event
-   Status
-   Duration

Sensitive values must never be logged.

Do not log:

-   OTP
-   Password
-   Access token
-   Refresh token
-   Payment secret
-   Sensitive identity information

------------------------------------------------------------------------

# 38. Observability Requirements

## MVP

-   Application logs
-   Error logs
-   Health checks
-   Basic metrics
-   Database monitoring

## V2

-   Centralized logs
-   Advanced dashboards
-   Alerting
-   More detailed performance monitoring

## V3

-   Distributed tracing
-   Advanced observability
-   Model monitoring

------------------------------------------------------------------------

# 39. API Requirements

All REST APIs shall use:

``` text
/api/v1/
```

Example:

``` text
/api/v1/auth
/api/v1/users
/api/v1/commutes
/api/v1/rides
/api/v1/bookings
```

------------------------------------------------------------------------

# 40. Authentication APIs

### POST `/api/v1/auth/send-otp`

**Release:** MVP

Send OTP.

### POST `/api/v1/auth/verify-otp`

**Release:** MVP

Verify OTP and authenticate user.

### POST `/api/v1/auth/refresh`

**Release:** MVP

Refresh access credentials.

### POST `/api/v1/auth/logout`

**Release:** MVP

Invalidate current refresh/session credentials.

------------------------------------------------------------------------

# 41. User APIs

### GET `/api/v1/users/me`

**Release:** MVP

Return authenticated user profile.

### PUT `/api/v1/users/me`

**Release:** MVP

Update profile.

### GET `/api/v1/users/{userId}`

**Release:** MVP

Return permitted public profile/trust information.

### GET `/api/v1/users/{userId}/reliability`

**Release:** MVP

Return reliability information.

### POST `/api/v1/users/{userId}/block`

**Release:** MVP

Block a user.

### POST `/api/v1/users/{userId}/report`

**Release:** MVP

Report a user.

------------------------------------------------------------------------

# 42. Vehicle APIs

### POST `/api/v1/vehicles`

**Release:** MVP

Create vehicle.

### GET `/api/v1/vehicles`

**Release:** MVP

List user's vehicles.

### PUT `/api/v1/vehicles/{vehicleId}`

**Release:** MVP

Update vehicle.

### DELETE `/api/v1/vehicles/{vehicleId}`

**Release:** MVP

Deactivate/delete vehicle.

------------------------------------------------------------------------

# 43. Commute APIs

### POST `/api/v1/commutes`

**Release:** MVP

Create recurring commute.

### GET `/api/v1/commutes`

**Release:** MVP

List user's commutes.

### GET `/api/v1/commutes/{commuteId}`

**Release:** MVP

Retrieve commute details.

### PUT `/api/v1/commutes/{commuteId}`

**Release:** MVP

Update commute.

### DELETE `/api/v1/commutes/{commuteId}`

**Release:** MVP

Cancel commute.

### POST `/api/v1/commutes/{commuteId}/skip`

**Release:** MVP

Skip a specific future ride occurrence.

------------------------------------------------------------------------

# 44. Ride Search and Matching APIs

### POST `/api/v1/rides/search`

**Release:** MVP

Search compatible rides.

Request:

``` json
{
  "origin": {
    "latitude": 28.64,
    "longitude": 77.37
  },
  "destination": {
    "latitude": 28.61,
    "longitude": 77.36
  },
  "date": "2026-08-17",
  "preferredDepartureTime": "08:30",
  "requiredSeats": 1
}
```

Response should include:

-   Ride ID
-   Driver profile
-   Match score
-   Reliability
-   Pickup point
-   Walking distance
-   Driver detour
-   Price
-   Available seats

### GET `/api/v1/rides/{rideId}/matches`

**Release:** MVP

Return candidate matches for the ride.

### GET `/api/v1/matches/{matchId}`

**Release:** MVP

Return detailed match information.

Note: match results do not need to be permanently stored in an MVP
`matches` table.

------------------------------------------------------------------------

# 45. Pickup APIs

### POST `/api/v1/pickup/recommendations`

**Release:** MVP

Generate recommended pickup points.

Request:

-   Origin
-   Destination
-   Driver route
-   Time

Response:

-   Pickup name
-   Coordinates
-   Walking distance
-   Driver detour
-   Suitability score

------------------------------------------------------------------------

# 46. Booking APIs

### POST `/api/v1/bookings`

**Release:** MVP

Create booking request.

### GET `/api/v1/bookings`

**Release:** MVP

List user bookings.

### GET `/api/v1/bookings/{bookingId}`

**Release:** MVP

Retrieve booking details.

### POST `/api/v1/bookings/{bookingId}/accept`

**Release:** MVP

Accept request.

### POST `/api/v1/bookings/{bookingId}/reject`

**Release:** MVP

Reject request.

### POST `/api/v1/bookings/{bookingId}/cancel`

**Release:** MVP

Cancel booking.

### POST `/api/v1/bookings/{bookingId}/complete`

**Release:** MVP

Complete booking/ride participation.

### POST `/api/v1/bookings/{bookingId}/no-show`

**Release:** MVP

Report no-show.

------------------------------------------------------------------------

# 47. Rating APIs

### POST `/api/v1/rides/{rideId}/ratings`

**Release:** MVP

Submit rating.

### GET `/api/v1/users/{userId}/ratings`

**Release:** MVP

Retrieve rating summary.

------------------------------------------------------------------------

# 48. Payment APIs

### POST `/api/v1/payments/order`

**Release:** MVP

Create payment order.

### POST `/api/v1/payments/verify`

**Release:** MVP

Verify payment.

### POST `/api/v1/payments/webhook`

**Release:** MVP

Receive provider webhook.

### GET `/api/v1/payments/{paymentId}`

**Release:** MVP

Retrieve payment status.

### POST `/api/v1/payments/{paymentId}/refund`

**Release:** MVP

Initiate permitted refund.

------------------------------------------------------------------------

# 49. Notification APIs

### GET `/api/v1/notifications`

**Release:** MVP

Retrieve notifications.

### POST `/api/v1/notifications/{id}/read`

**Release:** MVP

Mark notification as read.

### POST `/api/v1/devices`

**Release:** MVP

Register push-notification device.

------------------------------------------------------------------------

# 50. Safety APIs

### POST `/api/v1/safety/report`

**Release:** MVP

Create safety report.

### POST `/api/v1/safety/block`

**Release:** MVP

Block user.

### GET `/api/v1/safety/reports/{reportId}`

**Release:** MVP

Retrieve report status where permitted.

### POST `/api/v1/safety/emergency`

**Release:** MVP

Trigger supported emergency workflow.

------------------------------------------------------------------------

# 51. Admin APIs

### GET `/api/v1/admin/users`

**Release:** MVP

Search users.

### PATCH `/api/v1/admin/users/{userId}/status`

**Release:** MVP

Suspend/reactivate users.

### GET `/api/v1/admin/rides`

**Release:** MVP

View rides.

### GET `/api/v1/admin/reports`

**Release:** MVP

View safety reports.

### PATCH `/api/v1/admin/reports/{reportId}`

**Release:** MVP

Update report status.

### GET `/api/v1/admin/analytics`

**Release:** MVP

Retrieve operational metrics.

------------------------------------------------------------------------

# 52. API Design Rules

### API-01

**Release:** MVP

All APIs shall return consistent JSON responses.

Example:

``` json
{
  "success": true,
  "data": {},
  "error": null
}
```

### API-02

**Release:** MVP

Errors shall use stable machine-readable codes.

Example:

``` json
{
  "success": false,
  "data": null,
  "error": {
    "code": "RIDE_FULL",
    "message": "This ride no longer has an available seat."
  }
}
```

### API-03

**Release:** MVP

Authentication shall be required for protected endpoints.

### API-04

**Release:** MVP

Authorization shall check both user role and resource ownership.

### API-05

**Release:** MVP

Booking/payment operations that may be retried shall support
idempotency.

### API-06

**Release:** MVP

All request bodies shall be validated server-side.

### API-07

**Release:** V2

More extensive rate limiting and abuse controls shall be introduced.

------------------------------------------------------------------------

# 53. Database Requirements

## 53.1 Database

**PostgreSQL 16+**

## 53.2 Migration Tool

**Flyway**

## 53.3 ID Strategy

UUID primary keys using PostgreSQL `gen_random_uuid()`.

## 53.4 Source of Truth

PostgreSQL shall be the source of truth for transactional data.

------------------------------------------------------------------------

# 54. Core Database Tables

MVP tables:

1.  `users`
2.  `refresh_tokens`
3.  `vehicles`
4.  `commutes`
5.  `pickup_points`
6.  `ride_instances`
7.  `bookings`
8.  `payments`
9.  `ratings`
10. `reliability_events`
11. `safety_reports`
12. `user_blocks`
13. `notifications`
14. `ride_events`

------------------------------------------------------------------------

# 55. Users Table

``` sql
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

------------------------------------------------------------------------

# 56. Refresh Tokens Table

``` sql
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

Raw refresh tokens must never be stored.

------------------------------------------------------------------------

# 57. Vehicles Table

``` sql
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

------------------------------------------------------------------------

# 58. Commutes Table

``` sql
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
        CHECK (cardinality(recurrence_days) BETWEEN 1 AND 7),

    CONSTRAINT chk_commute_status
        CHECK (status IN (
            'ACTIVE',
            'PAUSED',
            'CANCELLED'
        ))
);
```

Recurrence day convention:

``` text
1 = Monday
2 = Tuesday
3 = Wednesday
4 = Thursday
5 = Friday
6 = Saturday
7 = Sunday
```

Example:

``` sql
ARRAY[1,2,3,4,5]
```

means Monday-Friday.

------------------------------------------------------------------------

# 59. Pickup Points Table

``` sql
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

------------------------------------------------------------------------

# 60. Ride Instances Table

``` sql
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

------------------------------------------------------------------------

# 61. Bookings Table

``` sql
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

------------------------------------------------------------------------

# 62. Payments Table

``` sql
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

------------------------------------------------------------------------

# 63. Ratings Table

``` sql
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

------------------------------------------------------------------------

# 64. Reliability Events Table

``` sql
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

------------------------------------------------------------------------

# 65. Safety Reports Table

``` sql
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

------------------------------------------------------------------------

# 66. User Blocks Table

``` sql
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

------------------------------------------------------------------------

# 67. Notifications Table

``` sql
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

------------------------------------------------------------------------

# 68. Ride Events Table

``` sql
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

------------------------------------------------------------------------

# 69. Required Indexes

``` sql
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

CREATE INDEX idx_reliability_ride
ON reliability_events(ride_id);

CREATE INDEX idx_reports_status
ON safety_reports(status, created_at DESC);

CREATE INDEX idx_reports_reported_user
ON safety_reports(reported_user_id);

CREATE INDEX idx_notifications_user
ON notifications(user_id, created_at DESC);

CREATE INDEX idx_ride_events_ride
ON ride_events(ride_id, created_at DESC);
```

------------------------------------------------------------------------

# 70. Duplicate Booking Protection

``` sql
CREATE UNIQUE INDEX uq_active_passenger_booking
ON bookings(ride_id, passenger_id)
WHERE status IN ('REQUESTED', 'ACCEPTED');
```

------------------------------------------------------------------------

# 71. Payment Provider Protection

``` sql
CREATE UNIQUE INDEX uq_provider_order
ON payments(provider, provider_order_id)
WHERE provider_order_id IS NOT NULL;

CREATE UNIQUE INDEX uq_provider_payment
ON payments(provider, provider_payment_id)
WHERE provider_payment_id IS NOT NULL;
```

------------------------------------------------------------------------

# 72. Updated Timestamp Trigger

``` sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

Apply to mutable tables:

``` sql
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

------------------------------------------------------------------------

# 73. Database Business Rules

The database shall enforce:

-   Required fields
-   Valid coordinates
-   Valid rating ranges
-   Valid score ranges
-   Valid status values
-   Foreign-key relationships
-   Unique phone numbers
-   Unique active booking per passenger/ride
-   Unique payment provider identifiers
-   No self-rating
-   No self-blocking
-   Valid seat counts

The Spring Boot service layer shall enforce:

-   Driver owns vehicle
-   Passenger cannot book own ride
-   Participant eligibility
-   Complex booking state transitions
-   Cancellation windows
-   Reliability calculations
-   Match scoring
-   Pickup optimization
-   Payment verification
-   Ride participation before rating

------------------------------------------------------------------------

# 74. Booking Transaction Requirement

Booking must be transactional.

Conceptual flow:

``` text
BEGIN TRANSACTION

Lock ride row

Check available seats

Check passenger eligibility

Check duplicate active booking

Reduce available seats

Create booking

COMMIT
```

PostgreSQL row locking should be used to prevent race conditions.

------------------------------------------------------------------------

# 75. Payment Transaction Requirement

Payment state changes must be idempotent.

The backend must not create duplicate successful payment records if the
same provider webhook is received more than once.

Provider transaction identifiers must be unique where present.

------------------------------------------------------------------------

# 76. Data Retention Principles

The system should retain enough data for:

-   Ride history
-   Payment reconciliation
-   Safety investigation
-   Reliability calculation
-   Support operations

Data should not be collected simply because it might be useful in the
future.

------------------------------------------------------------------------

# 77. Database Tables Explicitly Excluded from MVP

The following are intentionally excluded:

-   chat_messages
-   communities
-   community_members
-   company_verifications
-   college_verifications
-   live_locations
-   saved_places
-   search_history
-   favorite_drivers
-   coupons
-   loyalty_points
-   subscriptions
-   fraud_models
-   ml_predictions
-   demand_forecasts

These can be introduced in V2/V3 when justified by actual product usage.

------------------------------------------------------------------------

# 78. Why Match Results Are Not Stored

A persistent `matches` table is not required in the MVP.

Match scores are dynamic.

They depend on:

-   Available seats
-   Route
-   Time
-   Pickup point
-   Reliability
-   Verification
-   User preferences

Therefore:

``` text
Search
  ↓
Calculate matches
  ↓
Return ranked results
  ↓
Persist only booking
```

This avoids stale match data and unnecessary writes.

------------------------------------------------------------------------

# 79. Why Continuous Location History Is Not Stored

The MVP should not continuously record GPS coordinates.

Reasons:

-   Privacy
-   Battery consumption
-   Storage
-   Backend traffic
-   Data retention complexity

Location is used only when necessary for:

-   Search
-   Matching
-   Pickup selection
-   Route calculation

Continuous tracking can be added in V2 if the product proves that it
needs it.

------------------------------------------------------------------------

# 80. Why There Is No Separate Profile Table

The user profile is small and tightly connected to the account.

Keeping it in `users` avoids an unnecessary one-to-one table.

A separate profile module/table can be introduced later if profile
complexity grows significantly.

------------------------------------------------------------------------

# 81. Why There Is No Separate Location Table

Most search locations are temporary inputs.

The MVP only needs to persist:

-   Commute origin/destination
-   Selected pickup point

A general-purpose location table would add complexity without solving a
current requirement.

------------------------------------------------------------------------

# 82. Data Ownership by Module

  Module         Tables
  -------------- --------------------------------------------
  Auth           refresh_tokens
  User           users
  Vehicle        vehicles
  Commute        commutes
  Ride           ride_instances, pickup_points, ride_events
  Booking        bookings
  Payment        payments
  Trust          ratings, reliability_events
  Safety         safety_reports, user_blocks
  Notification   notifications

------------------------------------------------------------------------

# 83. ER Relationship Summary

``` text
users
 ├── refresh_tokens
 ├── vehicles
 ├── commutes
 ├── reliability_events
 ├── safety_reports
 ├── notifications
 └── user_blocks

vehicles
 └── commutes

commutes
 └── ride_instances

ride_instances
 ├── bookings
 ├── ratings
 ├── reliability_events
 ├── safety_reports
 ├── ride_events
 └── pickup_points

bookings
 └── payments

users
 └── ratings
```

------------------------------------------------------------------------

# 84. MVP Acceptance Criteria

## Scenario A --- Passenger Finds Ride

1.  User authenticates.
2.  User enters origin/destination.
3.  User selects date/time.
4.  Backend searches compatible rides.
5.  Matching engine filters candidates.
6.  Matching engine calculates scores.
7.  User sees ranked rides.
8.  User sees reliability.
9.  User sees pickup point.
10. User sees price.
11. User requests a ride.
12. Driver accepts.
13. Booking becomes confirmed.

------------------------------------------------------------------------

## Scenario B --- Recurring Commute

1.  Driver creates recurring commute.
2.  System generates future ride instances.
3.  Passenger books recurring commute occurrences.
4.  Passenger skips one day.
5.  Other occurrences remain active.

------------------------------------------------------------------------

## Scenario C --- Driver Cancellation

1.  Passenger has confirmed booking.
2.  Driver cancels.
3.  System records cancellation.
4.  Driver reliability is updated.
5.  Passenger receives notification.
6.  Backend searches for backup rides.
7.  Passenger sees alternatives.

------------------------------------------------------------------------

## Scenario D --- Safe Pickup

1.  Passenger provides approximate origin.
2.  Backend obtains route/pickup candidates.
3.  System ranks pickup points.
4.  Passenger selects a pickup point.
5.  Selected pickup point is associated with the ride.
6.  Exact home location is not exposed.

------------------------------------------------------------------------

## Scenario E --- Trust

1.  Passenger opens driver profile.
2.  System displays reliability.
3.  System displays completed ride count.
4.  System displays punctuality.
5.  System displays verification.
6.  Passenger can make an informed decision.

------------------------------------------------------------------------

## Scenario F --- Payment

1.  Passenger confirms booking.
2.  Backend creates payment order.
3.  User completes payment.
4.  Provider sends confirmation/webhook.
5.  Backend verifies payment.
6.  Payment becomes SUCCESS.
7.  Booking/payment state is updated transactionally.

------------------------------------------------------------------------

# 85. MVP Deployment Requirements

Recommended production architecture:

``` text
Internet
   |
HTTPS
   |
Load Balancer / Reverse Proxy
   |
Spring Boot Container
   |
PostgreSQL
   |
Automated Backup
```

External services:

``` text
Maps API
Payment Provider
Firebase Cloud Messaging
Object Storage
OTP Provider
```

The MVP does not require:

-   Kubernetes
-   Kafka
-   Service mesh
-   Multiple application databases
-   Multiple backend services
-   Redis cluster

------------------------------------------------------------------------

# 86. CI/CD Requirements

Recommended pipeline:

``` text
GitHub
   |
Pull Request
   |
Automated Tests
   |
Build
   |
Docker Image
   |
Staging
   |
Production
```

Backend pipeline:

1.  Checkout source
2.  Run unit tests
3.  Run integration tests
4.  Build Spring Boot application
5.  Build Docker image
6.  Deploy staging
7.  Run smoke tests
8.  Deploy production

------------------------------------------------------------------------

# 87. Environment Requirements

At minimum:

``` text
Development
Staging
Production
```

Each environment must have separate:

-   Database
-   API credentials
-   Payment configuration
-   Firebase configuration
-   Secrets

Production credentials must never be used during local development.

------------------------------------------------------------------------

# 88. Recommended Technology Stack

  Layer                Technology
  -------------------- -----------------------------
  Mobile               Flutter
  Language             Dart
  State Management     Riverpod
  Backend              Spring Boot
  Backend Language     Java
  Security             Spring Security
  ORM                  Spring Data JPA / Hibernate
  Database             PostgreSQL
  Migrations           Flyway
  API                  REST
  Authentication       OTP + secure tokens
  Push Notifications   Firebase Cloud Messaging
  Maps                 External Maps API
  Payments             Indian payment gateway
  File Storage         Object Storage
  Cache                Redis V2
  Container            Docker
  CI/CD                GitHub Actions

------------------------------------------------------------------------

# 89. Final MVP Architecture

``` text
                    Flutter
                       |
                    HTTPS
                       |
                       v
              Spring Boot Monolith
                       |
        +--------------+---------------+
        |                              |
   Business Modules                Security
        |
 +------+------+------+------+------+
 |      |      |      |      |      |
Auth  User  Commute  Ride  Match  Booking
                                  |
                          +-------+-------+
                          |       |       |
                       Pricing Payment Trust
                                          |
                                       Safety
                                          |
                                    Notification
        |
        v
     PostgreSQL
```

------------------------------------------------------------------------

# 90. Final Product Data Loop

The entire system should optimize one loop:

``` text
COMMUTE
   ↓
MATCH
   ↓
BOOK
   ↓
PAY
   ↓
RIDE
   ↓
COMPLETE
   ↓
RATE
   ↓
RELIABILITY
   ↓
BETTER FUTURE MATCH
```

This loop is more important than any individual feature.

------------------------------------------------------------------------

# 91. Final MVP Scope

The MVP should be considered complete when it can reliably answer:

1.  Who should I ride with?
2.  Can I trust them?
3.  Where should we meet?
4.  How much will I pay?
5.  What happens if the ride fails?

The system should solve these five questions before introducing advanced
features.

------------------------------------------------------------------------

# 92. Final Architectural Principle

> Keep business logic inside well-defined modules, keep external vendors
> behind interfaces, keep PostgreSQL as the transactional source of
> truth, and keep the first deployment simple.

The application should begin as:

``` text
Flutter
   ↓
Spring Boot Modular Monolith
   ↓
PostgreSQL
```

with external integrations for:

``` text
Maps
Payments
OTP
FCM
Object Storage
```

As the product gains real users and real traffic, complexity can be
introduced only where measurements justify it.

------------------------------------------------------------------------

# 93. Requirement Priority Summary

## MVP --- Must Build

-   Authentication
-   User profiles
-   Vehicle management
-   Recurring commutes
-   Ride instances
-   Search
-   Route matching
-   Time matching
-   Match score
-   Smart pickup
-   Driver detour
-   Booking
-   Cancellation
-   Backup rides
-   Reliability
-   Ratings
-   Transparent pricing
-   Payments
-   Notifications
-   Safety reporting
-   Blocking
-   Admin operations
-   PostgreSQL persistence
-   Logging
-   Basic monitoring

## V2 --- Build After Validation

-   Chat
-   Quick replies
-   Delay notifications
-   Advanced verification
-   Women-focused preferences
-   Communities
-   Multilingual UI
-   Advanced safety
-   Advanced geospatial optimization
-   Redis

## V3 --- Build at Scale

-   AI matching
-   Demand prediction
-   Cancellation prediction
-   Intelligent pickup learning
-   Advanced fraud detection
-   Multi-city optimization
-   Corporate APIs
-   Predictive personalization
-   Advanced route optimization

------------------------------------------------------------------------

# 94. Definition of Done for MVP

The MVP is technically ready for controlled launch when:

-   All P0 requirements are implemented.
-   Database migrations run successfully from an empty database.
-   Booking concurrency tests pass.
-   Payment webhook handling is idempotent.
-   Authorization tests prevent cross-user resource access.
-   Reliability events are auditable.
-   Exact home locations are not exposed by default.
-   Ride state transitions are validated.
-   Critical API endpoints have automated tests.
-   Production secrets are externalized.
-   Database backups are configured.
-   Health checks are working.
-   Error logging is available.
-   Staging deployment works independently of production.
-   A complete passenger booking journey works end-to-end.
-   A complete driver ride-offering journey works end-to-end.
-   Driver cancellation and backup matching work end-to-end.

------------------------------------------------------------------------

# 95. Final Requirement Statement

The system shall provide a reliable daily-commute carpooling experience
in which users can create or discover recurring rides, receive
explainable trusted matches, meet at practical shared pickup points,
book and pay securely, recover from cancellations through backup
options, and build a reputation through completed rides and reliable
behavior.

The MVP shall prioritize **trust, reliability, matching quality,
recurring usage, pickup convenience, transparent pricing, and safety**
while deliberately avoiding unnecessary technical complexity.

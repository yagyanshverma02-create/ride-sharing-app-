# 🚗 DailyRide — Trusted Daily-Commute Carpooling

> A trusted, reliable and affordable carpooling platform built for everyday commuting in India.

DailyRide is a daily-commute ride-sharing application designed to solve common problems with existing carpooling platforms: unreliable matches, inconvenient pickup locations, unclear pricing, last-minute cancellations, weak trust signals, and poor support for recurring commutes.

The project is being built with **Flutter + Spring Boot + PostgreSQL** using a **modular monolith architecture** so that the system remains production-ready while still being manageable for a small/beginner engineering team.

---

## 📌 Project Status

**Current stage:** Architecture & database implementation

**MVP status:** 🚧 In Development

| Area | Status |
|---|---|
| Product Requirements | ✅ Approved |
| Software Requirements Specification | ✅ Defined |
| System Architecture | ✅ Defined |
| PostgreSQL Database Design | ✅ Defined |
| ER/Data Model | ✅ Defined |
| API Specification | ✅ Defined |
| Flutter App | 🚧 In Development |
| Spring Boot Backend | 🚧 In Development |
| Matching Engine | 🚧 In Development |
| Payment Integration | ⏳ Planned |
| Notifications | ⏳ Planned |
| Admin Dashboard | ⏳ Planned |
| Production Deployment | ⏳ Planned |

---

# 🎯 Problem

Daily commuters often face:

- Expensive daily transportation
- Empty seats in private cars
- Unreliable ride availability
- Poor route matching
- Inconvenient pickup locations
- Last-minute cancellations
- Lack of trust between strangers
- Unclear pricing
- Weak recurring-commute support
- Limited backup options when a ride fails

DailyRide is designed around the idea that **daily commuting should be predictable, trusted and convenient**, rather than treated like a one-time taxi booking.

---

# 💡 Solution

DailyRide connects people who are already traveling in similar directions at similar times.

The platform focuses on six core ideas:

### 🤝 Trusted Matching
Match passengers and drivers using route, time, pickup convenience, reliability and verification.

### 📍 Smart Pickup Points
Recommend practical shared pickup locations instead of exposing exact home addresses.

### ⭐ Reliability Scores
Build trust using completed rides, punctuality, cancellations and no-show history.

### 🔁 Recurring Rides
Create recurring commute schedules such as:

```text
Monday → Friday
8:30 AM
Home → Office
```

### 💰 Transparent Pricing
Show the contribution amount, platform fee and total payable amount before confirmation.

### 🛡️ Safety
Provide verification indicators, blocking, reporting and safety workflows.

---

# ✨ Core Features

## MVP

- 📱 Phone/OTP authentication
- 👤 User profiles
- 🚗 Vehicle management
- 🔁 Recurring commute creation
- 🗓️ Individual ride instances
- 🔎 Ride search
- 🧠 Explainable ride matching
- 📍 Smart pickup recommendations
- 🚶 Walking-distance information
- 🛣️ Driver-detour calculation
- 🎟️ Booking requests
- ✅ Driver acceptance/rejection
- ❌ Cancellation handling
- 🔄 Backup ride discovery
- ⭐ Reliability score
- 🕐 Punctuality score
- 🌟 Post-ride ratings
- 💰 Transparent pricing
- 💳 Payment integration
- 🔔 Push notifications
- 🚨 Safety reporting
- 🚫 User blocking
- 🛠️ Basic admin operations
- 📊 Operational logging

---

# 🛣️ Roadmap

## Phase 1 — Foundation

- Repository setup
- Project documentation
- Development environment
- Git workflow
- Backend skeleton
- Flutter skeleton
- PostgreSQL setup

## Phase 2 — Authentication & Users

- OTP authentication
- User registration
- Login/session management
- User profile
- Authorization
- Refresh-token handling

## Phase 3 — Driver & Commute Management

- Vehicle registration
- Vehicle verification status
- Create recurring commute
- Edit commute
- Pause/cancel commute
- Skip individual ride occurrences

## Phase 4 — Ride Discovery & Matching

- Ride generation
- Ride search
- Route compatibility
- Time compatibility
- Pickup compatibility
- Reliability ranking
- Explainable match score

## Phase 5 — Booking & Payments

- Booking request
- Driver acceptance
- Seat management
- Concurrent booking protection
- Payment order
- Payment verification
- Payment webhook
- Refund handling

## Phase 6 — Trust & Safety

- Reliability events
- Ratings
- No-show handling
- User blocking
- Safety reports
- Account suspension

## Phase 7 — Notifications & Backup Rides

- Push notifications
- Ride reminders
- Cancellation notifications
- Backup ride search
- Backup ride notifications

## Phase 8 — Testing & Deployment

- Unit tests
- Integration tests
- API tests
- Database migration tests
- Security testing
- Performance testing
- Docker deployment
- Staging
- Production deployment

---

# 🏗️ Architecture

DailyRide uses a **modular monolith**, not microservices.

```text
                   ┌──────────────────┐
                   │   Flutter App    │
                   │ Android / iOS    │
                   └────────┬─────────┘
                            │
                         HTTPS/REST
                            │
                            ▼
             ┌─────────────────────────────┐
             │      Spring Boot API        │
             │       Modular Monolith      │
             │                             │
             │ Auth                        │
             │ User                        │
             │ Vehicle                     │
             │ Commute                     │
             │ Ride                        │
             │ Matching                    │
             │ Booking                     │
             │ Pricing                     │
             │ Payment                     │
             │ Trust                       │
             │ Safety                      │
             │ Notification                │
             │ Admin                       │
             └──────────────┬──────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │   PostgreSQL    │
                   │   Source of     │
                   │     Truth       │
                   └─────────────────┘

External integrations:
    ├── Maps / Routing API
    ├── OTP Provider
    ├── Payment Gateway
    ├── Firebase Cloud Messaging
    └── Object Storage
```

---

# 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Mobile | Flutter |
| Language | Dart |
| State Management | Riverpod |
| Backend | Spring Boot |
| Backend Language | Java |
| Security | Spring Security |
| ORM | Spring Data JPA / Hibernate |
| Database | PostgreSQL 16+ |
| Database Migration | Flyway |
| API | REST |
| Authentication | OTP + Token-based Authentication |
| Push Notifications | Firebase Cloud Messaging |
| Maps | External Maps/Routing API |
| Payments | Indian Payment Gateway |
| Containerization | Docker |
| CI/CD | GitHub Actions |

---

# 🧩 Backend Modules

The Spring Boot application is organized into logical modules:

```text
backend/
└── src/
    └── main/
        └── java/
            └── ...
                ├── auth/
                ├── user/
                ├── vehicle/
                ├── commute/
                ├── ride/
                ├── matching/
                ├── booking/
                ├── pricing/
                ├── payment/
                ├── trust/
                ├── safety/
                ├── notification/
                └── admin/
```

Each module should own its business logic and expose only the interfaces required by other modules.

---

# 📱 Flutter Structure

Recommended structure:

```text
mobile/
└── lib/
    ├── core/
    │   ├── network/
    │   ├── storage/
    │   ├── theme/
    │   ├── routing/
    │   └── utils/
    │
    ├── features/
    │   ├── auth/
    │   ├── home/
    │   ├── profile/
    │   ├── vehicles/
    │   ├── commutes/
    │   ├── rides/
    │   ├── matching/
    │   ├── bookings/
    │   ├── payments/
    │   ├── notifications/
    │   └── safety/
    │
    └── main.dart
```

---

# 🗄️ Database

DailyRide uses PostgreSQL as the transactional source of truth.

## Core Tables

```text
users
refresh_tokens
vehicles
commutes
pickup_points
ride_instances
bookings
payments
ratings
reliability_events
safety_reports
user_blocks
notifications
ride_events
```

## Core Data Flow

```text
User
  ↓
Commute
  ↓
Ride Instance
  ↓
Booking
  ↓
Payment
  ↓
Ride Completion
  ↓
Rating
  ↓
Reliability
  ↓
Better Future Matching
```

---

# 🧠 Matching Engine

The MVP uses deterministic matching rather than AI.

A match score is calculated from:

| Factor | Weight |
|---|---:|
| Route compatibility | 30% |
| Time compatibility | 20% |
| Pickup convenience | 15% |
| Destination deviation | 10% |
| Reliability | 15% |
| Verification | 5% |
| Preferences | 5% |

Example:

```text
94% Match

✓ Strong route overlap
✓ 3-minute walking distance
✓ 5-minute departure difference
✓ 97% driver reliability
✓ Verified user
```

The weights should remain configurable on the backend.

---

# 📍 Smart Pickup

The system should prefer shared and practical pickup points such as:

- Metro stations
- Society gates
- Petrol pumps
- Major intersections
- Office gates
- Malls
- Public landmarks

The pickup recommendation considers:

```text
Passenger walking distance
          +
Driver detour
          +
Route compatibility
          +
Pickup practicality
```

The application should avoid exposing exact residential locations by default.

---

# ⭐ Reliability System

Reliability is one of the core differentiators.

The system tracks events such as:

```text
Ride completed       → positive
On-time arrival      → positive
Late cancellation    → negative
No-show              → strongly negative
Admin adjustment     → controlled/manual
```

Example:

```text
Reliability: 96/100

Completed rides: 42
On-time rate: 95%
Late cancellations: 1
No-shows: 0
```

Reliability changes should always have an auditable event behind them.

---

# 💰 Pricing

The MVP uses transparent contribution-based pricing.

Users should see:

```text
Ride contribution     ₹80
Platform fee           ₹5
-------------------------
Total                 ₹85
```

The application intentionally avoids surge pricing in the MVP.

---

# 🔐 Security

Security requirements include:

- HTTPS for all API communication
- OTP verification
- Secure access/refresh tokens
- Hashed refresh tokens
- Spring Security authorization
- Server-side validation
- Resource ownership checks
- No secrets in Git
- No OTP/token logging
- Payment webhook verification
- Idempotent payment processing
- Rate limiting as the system scales

---

# 🛡️ Safety

MVP safety features:

- Phone verification
- User verification indicators
- User blocking
- Safety reporting
- No-show reporting
- Vehicle mismatch reporting
- Exact-home-location privacy
- Emergency workflow
- Ride-linked safety reports

Advanced identity/community verification can be added in V2.

---

# 🔌 API Structure

All APIs use versioned REST endpoints:

```text
/api/v1/
```

Examples:

```text
POST   /api/v1/auth/send-otp
POST   /api/v1/auth/verify-otp

GET    /api/v1/users/me
PUT    /api/v1/users/me

POST   /api/v1/vehicles
GET    /api/v1/vehicles

POST   /api/v1/commutes
GET    /api/v1/commutes
PUT    /api/v1/commutes/{id}

POST   /api/v1/rides/search

POST   /api/v1/bookings
POST   /api/v1/bookings/{id}/accept
POST   /api/v1/bookings/{id}/cancel

POST   /api/v1/payments/order
POST   /api/v1/payments/webhook

POST   /api/v1/rides/{id}/ratings

POST   /api/v1/safety/report
```

---

# 🔄 Booking Flow

```text
Passenger
    │
    ▼
Search Ride
    │
    ▼
View Ranked Matches
    │
    ▼
Select Ride
    │
    ▼
Request Seat
    │
    ▼
Driver Accepts
    │
    ▼
Payment
    │
    ▼
Booking Confirmed
    │
    ▼
Ride
    │
    ▼
Completion
    │
    ▼
Rating + Reliability Update
```

---

# ⚡ Concurrency Protection

Seat allocation must be protected against simultaneous bookings.

Conceptually:

```sql
BEGIN;

SELECT available_seats
FROM ride_instances
WHERE ride_id = ?
FOR UPDATE;

-- Validate seats

UPDATE ride_instances
SET available_seats = available_seats - ?
WHERE ride_id = ?;

INSERT INTO bookings (...);

COMMIT;
```

This prevents two simultaneous users from consuming the same final seat.

---

# 💳 Payment Safety

Payment success must never be trusted solely from the Flutter client.

The flow is:

```text
Flutter
   ↓
Spring Boot
   ↓
Create Payment Order
   ↓
Payment Provider
   ↓
Provider Webhook
   ↓
Spring Boot Verification
   ↓
PostgreSQL
```

Payment provider identifiers must be unique and webhook handling must be idempotent.

---

# 🔔 Notifications

MVP notifications include:

- Booking request
- Booking acceptance
- Booking rejection
- Driver cancellation
- Passenger cancellation
- Ride reminder
- Backup ride availability
- Payment status

Firebase Cloud Messaging is the recommended push notification provider.

---

# 🚫 What We Are NOT Building in MVP

To prevent over-engineering, MVP deliberately excludes:

- ❌ Microservices
- ❌ Kubernetes
- ❌ Kafka
- ❌ AI matching
- ❌ Continuous GPS tracking
- ❌ In-app chat
- ❌ Communities
- ❌ Loyalty points
- ❌ Subscriptions
- ❌ Surge pricing
- ❌ Predictive cancellation
- ❌ Demand forecasting
- ❌ Advanced fraud ML
- ❌ Complex social features

These can be considered only after the core product loop is validated.

---

# 📂 Recommended Repository Structure

```text
dailyride/
│
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
│
├── docs/
│   ├── PRD.md
│   ├── SRS.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── API.md
│   ├── SECURITY.md
│   ├── ROADMAP.md
│   └── diagrams/
│       ├── architecture.png
│       ├── er-diagram.png
│       └── booking-flow.png
│
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       └── test/
│
├── mobile/
│   ├── pubspec.yaml
│   ├── lib/
│   └── test/
│
├── database/
│   ├── migrations/
│   └── seed/
│
├── infra/
│   ├── docker/
│   └── deployment/
│
└── .github/
    └── workflows/
        ├── backend-ci.yml
        └── mobile-ci.yml
```

---

# 🧪 Testing Strategy

## Backend

- Unit tests
- Repository tests
- Service tests
- Controller/API tests
- Integration tests
- Database migration tests
- Security tests
- Concurrency tests
- Payment webhook tests

## Flutter

- Unit tests
- Widget tests
- Integration tests

## Critical test scenarios

```text
✓ User registration
✓ OTP verification
✓ Create commute
✓ Generate recurring rides
✓ Search rides
✓ Calculate match score
✓ Recommend pickup
✓ Book final available seat concurrently
✓ Accept booking
✓ Cancel ride
✓ Find backup ride
✓ Update reliability
✓ Submit rating
✓ Process payment
✓ Process duplicate payment webhook
✓ Block user
✓ Submit safety report
```

---

# 🚀 Getting Started

## Prerequisites

Install:

- Git
- Java 21+
- Maven
- Flutter SDK
- Android Studio / Xcode as applicable
- PostgreSQL 16+
- Docker Desktop (recommended)

Verify:

```bash
git --version
java -version
mvn -version
flutter --version
psql --version
docker --version
```

---

# ⚙️ Environment Variables

Create a local environment configuration based on `.env.example`.

Example:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dailyride
DB_USERNAME=postgres
DB_PASSWORD=your_local_password

JWT_SECRET=change_me_for_local_development

OTP_PROVIDER_URL=
OTP_PROVIDER_KEY=

PAYMENT_PROVIDER_KEY=
PAYMENT_PROVIDER_SECRET=

MAPS_API_KEY=

FCM_PROJECT_ID=
FCM_PRIVATE_KEY=
```

Never commit real credentials.

---

# 🐘 Run PostgreSQL with Docker

Example local setup:

```bash
docker run --name dailyride-postgres \
  -e POSTGRES_DB=dailyride \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  -d postgres:16
```

Check:

```bash
docker ps
```

---

# ☕ Run Backend

From the backend directory:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend should start on the configured local port, for example:

```text
http://localhost:8080
```

---

# 📱 Run Flutter

From the mobile directory:

```bash
cd mobile
flutter pub get
flutter run
```

Check connected devices:

```bash
flutter devices
```

---

# 🗃️ Database Migrations

Flyway migrations should live under:

```text
backend/src/main/resources/db/migration/
```

Recommended migration sequence:

```text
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

Never modify an already-applied production migration.

Create a new migration instead.

---

# 🌿 Git Workflow

Recommended branches:

```text
main
develop
feature/*
bugfix/*
hotfix/*
```

Example:

```bash
git checkout -b feature/authentication
```

Commit:

```bash
git add .
git commit -m "feat: implement phone OTP authentication"
```

Push:

```bash
git push origin feature/authentication
```

Create a Pull Request into `develop`.

---

# 📝 Commit Convention

Use conventional commits:

```text
feat: add recurring commute creation
fix: prevent duplicate bookings
docs: update database requirements
test: add booking concurrency tests
refactor: simplify matching service
chore: update dependencies
security: secure refresh token storage
```

---

# 🔀 Pull Request Requirements

Every PR should include:

- What changed?
- Why was it changed?
- Which requirement does it implement?
- Tests performed
- Screenshots for UI changes
- API changes, if any
- Database migration details, if any

Example:

```text
## What
Implemented recurring commute creation.

## Why
Implements FR-COM-01 and FR-COM-05.

## Testing
- Unit tests
- API test
- PostgreSQL migration test

## Database
Added V18__add_commute_constraints.sql
```

---

# 📋 Issue Labels

Recommended GitHub labels:

```text
feature
bug
documentation
backend
frontend
database
security
testing
devops
MVP
V2
V3
good-first-issue
help-wanted
```

---

# 🗺️ MVP Milestones

## Milestone 1 — Project Foundation

- [ ] Repository structure
- [ ] Flutter project
- [ ] Spring Boot project
- [ ] PostgreSQL
- [ ] Flyway
- [ ] Environment configuration
- [ ] GitHub Actions

## Milestone 2 — Authentication

- [ ] OTP flow
- [ ] Access token
- [ ] Refresh token
- [ ] Logout
- [ ] Authorization

## Milestone 3 — Driver Flow

- [ ] Vehicle
- [ ] Commute
- [ ] Recurrence
- [ ] Ride generation

## Milestone 4 — Passenger Flow

- [ ] Search
- [ ] Matching
- [ ] Pickup recommendations
- [ ] Ride details

## Milestone 5 — Booking

- [ ] Booking request
- [ ] Acceptance
- [ ] Seat locking
- [ ] Cancellation
- [ ] Backup rides

## Milestone 6 — Trust & Safety

- [ ] Reliability
- [ ] Ratings
- [ ] Blocking
- [ ] Reporting
- [ ] Admin moderation

## Milestone 7 — Payments & Notifications

- [ ] Payment provider
- [ ] Webhook
- [ ] Refunds
- [ ] Push notifications

## Milestone 8 — Production

- [ ] Automated tests
- [ ] Security review
- [ ] Performance testing
- [ ] Docker
- [ ] Staging
- [ ] Production
- [ ] Monitoring
- [ ] Backups

---

# 📊 Success Metrics

The MVP should be evaluated using product metrics rather than only technical metrics.

## Core Metrics

### Match Success Rate

Percentage of searches that result in a successful booking.

### Ride Completion Rate

Percentage of confirmed rides that are completed.

### Cancellation Rate

Percentage of confirmed rides cancelled before completion.

### No-Show Rate

Percentage of participants who fail to appear.

### Repeat Commute Rate

Percentage of users who use the service again for a recurring commute.

### Backup Recovery Rate

Percentage of cancelled rides for which the passenger finds an alternative.

### Average Match Score

Average score of rides selected by users.

### Reliability Distribution

Distribution of reliability scores among active users.

---

# 🎯 North Star Metric

A useful initial North Star Metric is:

> **Successful recurring commute journeys per week**

A successful journey means:

```text
Matched
  ↓
Booked
  ↓
Paid
  ↓
Completed
```

For the long term, the goal is not simply to maximize bookings.

The goal is to create **reliable repeated commuting relationships**.

---

# 🧭 Product Principles

### 1. Trust Before Growth

A smaller network of reliable users is more valuable than a large unreliable network.

### 2. Convenience Over Exactness

A practical shared pickup point is often better than door-to-door pickup.

### 3. Recurring Over One-Time

The product should optimize for repeated daily commuting.

### 4. Explainable Over Magical

Users should understand why a ride is recommended.

### 5. Transparent Over Clever

Pricing should be clear before payment.

### 6. Simple Before Scalable

Do not introduce infrastructure before the product requires it.

---

# 🧑‍💻 Development Principles

- Keep modules independent.
- Keep controllers thin.
- Put business logic in services/use cases.
- Validate all input on the server.
- Never trust client-side payment state.
- Use transactions for critical operations.
- Write migrations for every schema change.
- Never commit secrets.
- Write tests for business-critical flows.
- Prefer simple deterministic logic before AI.
- Avoid premature microservices.
- Document architectural decisions.

---

# 🔒 Security Rules for Contributors

Never commit:

```text
.env
API keys
Payment secrets
JWT secrets
Firebase private keys
OTP credentials
Database production passwords
Private certificates
```

Use:

```text
.env.example
```

for configuration templates.

If a secret is accidentally committed, rotate it immediately.

---

# 🤝 Contributing

1. Fork the repository.
2. Create a feature branch.
3. Implement the change.
4. Add/update tests.
5. Update documentation if required.
6. Run the test suite.
7. Push the branch.
8. Open a Pull Request.

Before submitting:

```bash
git status
```

Make sure no secrets or generated files are included.

---

# 📄 Documentation

Project documentation should be maintained under:

```text
docs/
```

Recommended documents:

| File | Purpose |
|---|---|
| `PRD.md` | Product requirements |
| `SRS.md` | Software requirements |
| `ARCHITECTURE.md` | Technical architecture |
| `DATABASE.md` | Database design |
| `API.md` | REST API specification |
| `SECURITY.md` | Security requirements |
| `ROADMAP.md` | Product roadmap |
| `CONTRIBUTING.md` | Contribution guidelines |

---

# 🏁 Definition of MVP Success

The first version is successful when a real user can:

```text
Create account
     ↓
Create recurring commute
     ↓
Search for a compatible ride
     ↓
See trusted/explainable matches
     ↓
Select a practical pickup point
     ↓
See transparent price
     ↓
Book a seat
     ↓
Pay securely
     ↓
Complete the commute
     ↓
Rate the participant
     ↓
Build reliability
     ↓
Repeat the commute
```

And if something goes wrong:

```text
Driver cancels
     ↓
Passenger gets notified
     ↓
System searches alternatives
     ↓
Passenger gets backup options
```

---

# 🚀 Long-Term Vision

DailyRide can evolve from a simple carpooling platform into a **trusted daily mobility network**.

Potential future capabilities:

```text
Recurring commute networks
        ↓
Trusted commute communities
        ↓
Corporate / college mobility
        ↓
Predictive matching
        ↓
Demand forecasting
        ↓
Intelligent pickup optimization
        ↓
Multi-city mobility network
```

The key principle remains:

> **Build the simplest reliable system first, measure real user behavior, and add complexity only when the data proves it is necessary.**

---

# 📜 License

Add the project's chosen license before public release.

Example:

```text
MIT License
```

Do not claim a license until the project owner has selected one.

---

# 👨‍💻 Project

**DailyRide**

**Type:** Daily-commute carpooling platform  
**Market:** India  
**Architecture:** Modular Monolith  
**Frontend:** Flutter  
**Backend:** Spring Boot  
**Database:** PostgreSQL

---

## ⭐ If this project is useful

Star the repository and follow the development of DailyRide.


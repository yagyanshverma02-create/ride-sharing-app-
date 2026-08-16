# Product Requirements Document (PRD)

## 1. Product Overview

### Working Product Name
**[To Be Decided] — Trusted Daily Commute Carpooling**

### Product Vision

Build India's most trusted platform for **daily office and college commuting**, where people traveling along similar routes can safely share rides with one another at transparent, predictable prices.

The product should solve the major problems users face with existing carpooling platforms:

- Unreliable ride availability
- Last-minute cancellations
- Poor pickup coordination
- Low trust between strangers
- Unclear pricing
- Difficulty finding recurring commute partners
- Too many irrelevant ride matches
- Lack of accountability
- Poor experience for women and safety-conscious users
- Carpooling apps behaving too much like taxi-booking platforms

### Core Product Principle

> **"Don't find a ride. Find a reliable commute partner."**

The product should optimize for **repeated, predictable journeys**, not one-off trips.

---

# 2. Problem Statement

Millions of Indians travel the same routes every day between:

- Home → Office
- Home → College
- PG/Hostel → Office
- Metro/Railway station → Office
- Residential societies → Business parks
- Nearby cities → Work hubs

At the same time, many private cars travel these routes with empty seats.

Existing transportation options create several problems:

| Problem | User Pain |
|---|---|
| Solo driving | Fuel + toll + parking costs |
| Cab services | Expensive for daily commuting |
| Public transport | Crowding, limited last-mile connectivity |
| Existing carpooling | Low reliability and trust |
| Exact-location pickup | Difficult and sometimes unsafe |
| One-time matching | No long-term commute relationship |
| Last-minute cancellation | Driver/passenger gets stranded |
| Pricing uncertainty | Users don't know whether the fare is fair |
| Weak reputation systems | Difficult to identify reliable users |
| Poor matching | Users receive irrelevant rides |

The product should make carpooling feel like a **daily transportation system**, not a random stranger marketplace.

---

# 3. Target Users

## Primary Users

### 3.1 Daily Office Commuter

Age: 21–45

Typical characteristics:

- Travels 5–40 km daily
- Commutes Monday–Friday
- Wants to reduce travel cost
- Has a predictable schedule
- Values reliability and safety
- May either own a car or need a seat

### 3.2 College Student

Age: 18–25

Typical characteristics:

- Travels between home/hostel and college
- Price sensitive
- Often follows a fixed schedule
- Wants affordable transportation
- Prefers verified users

### 3.3 Car Owner

A person who already drives to work/college and has 1–3 empty seats.

Primary motivations:

- Recover fuel costs
- Reduce commuting expenses
- Reduce environmental impact
- Find reliable passengers

### 3.4 Passenger

A person who wants to share someone else's commute.

Primary motivations:

- Save money
- Avoid driving
- Reduce commute stress
- Find a predictable daily ride

---

# 4. Product Goals

## Primary Goals

1. Make daily carpooling **reliable**.
2. Make matching **trust-focused**, not just route-focused.
3. Reduce pickup and coordination problems.
4. Encourage recurring rides.
5. Provide transparent and predictable pricing.
6. Make users accountable through reliability scores.
7. Build strong safety mechanisms without over-engineering the MVP.
8. Reach meaningful repeat usage rather than maximizing one-time bookings.

## Secondary Goals

- Reduce empty car seats.
- Reduce daily commuting costs.
- Encourage sustainable transportation.
- Create small communities of trusted commuters.

---

# 5. Non-Goals for MVP

The MVP should **not** attempt to build everything.

### Do NOT build initially:

- Full taxi/driver marketplace
- Professional driver onboarding
- Food delivery
- Intercity travel
- Advanced AI voice assistant
- Complex social networking
- In-app wallet
- Loyalty points
- Cryptocurrency/rewards
- Sophisticated dynamic pricing
- Real-time ride tracking for every trip
- Automated insurance marketplace
- Complex corporate transportation management
- Multiple vehicle categories
- Autonomous matching with dozens of parameters

These can be considered later.

---

# 6. Core Value Proposition

### For Passengers

**"Find a trusted person already going your way."**

### For Drivers

**"Turn your empty seats into predictable savings."**

### For Both

**"Same route. Same schedule. Trusted people. Every day."**

---

# 7. Key Differentiators

The product should differentiate itself through six core systems.

## 7.1 Trusted Matching

Matching should consider more than route proximity.

Suggested MVP matching factors:

1. Route overlap
2. Pickup proximity
3. Destination proximity
4. Departure time
5. Recurring schedule
6. Reliability score
7. Verification status
8. Gender/safety preferences
9. Previous successful rides
10. User preferences

The system should prioritize **quality of match over quantity of matches**.

---

# 8. Smart Pickup Points

Exact home pickup should not be the default.

Instead, the app should recommend **safe shared pickup points**.

Examples:

- Metro stations
- Society gates
- Petrol pumps
- Major intersections
- Shopping complexes
- Office gates
- Public landmarks

### Example

Instead of:

> "Pickup from House #43"

The app could suggest:

> **Recommended pickup: Shipra Mall Gate 2**  
> 450 m from you  
> 3 min walk  
> Used by 18 commuters

### Benefits

- Better privacy
- Safer pickup
- Less route deviation
- Faster boarding
- Easier navigation
- Better matching

### MVP Approach

Use maps/location APIs to identify nearby points.

Do **not** build a proprietary geospatial engine initially.

---

# 9. Reliability Score

Reliability should become one of the most important product features.

Every user receives a **Reliability Score**.

Example:

### 92% Reliable

Based on:

- Ride completion
- Cancellation behavior
- No-show history
- On-time behavior
- Booking confirmation
- Ride participation
- Other user feedback

### Example

**Yagyansh**

Reliability: **94%**

- 43 completed rides
- 1 cancellation
- 0 no-shows
- Verified phone
- Verified profile

### Important Rule

Do not allow users to artificially manipulate ratings.

The MVP can use a simple weighted score rather than a sophisticated machine-learning model.

---

# 10. Recurring Rides

This should be a **core MVP feature**, not a future feature.

Users should be able to create:

> Home → Office  
> Monday–Friday  
> 8:30 AM  
> 18 km  
> ₹80/seat

The system then helps them find compatible recurring commuters.

### Recurring Ride Options

- Monday–Friday
- Selected weekdays
- Specific days
- Morning commute
- Evening commute

### Why It Matters

A daily commuter does not want to search for a ride every morning.

The product should turn:

**One ride → Repeated commute → Trusted commute group**

---

# 11. Commute Groups

Once users repeatedly ride together, the system can create a lightweight **Commute Group**.

Example:

### "Noida → Gurgaon Morning"

Members:

- Driver A
- Passenger B
- Passenger C

Schedule:

**8:15 AM — Monday to Friday**

The group can be reused every day.

### MVP

Keep this extremely simple.

Users should be able to:

- See recurring members
- Confirm ride
- Cancel
- Message
- See schedule

Do not build a full social network.

---

# 12. Transparent Pricing

Pricing should be predictable.

The app should show:

### Passenger pays

**₹70**

### Driver receives

**₹65**

### Platform fee

**₹5**

Or whatever the actual pricing model establishes.

Users should never encounter unexpected charges.

### Pricing Principles

- Clear before booking
- No surge pricing for normal daily commuting
- Show estimated cost per ride
- Show weekly/monthly estimated savings
- Clearly separate platform fee

### Example

**Your commute**

₹75/ride

20 rides/month

**Monthly cost: ₹1,500**

Estimated savings vs cab:

**₹3,200/month**

---

# 13. Safety System

Safety should be visible but not cumbersome.

## MVP Safety Features

### Account Verification

- Phone number verification
- Basic profile information
- Optional government ID verification
- Profile photo
- Vehicle information for drivers

### Ride Safety

- Share ride details
- Emergency/SOS button
- Report user
- Block user
- Ride history

### Women Safety

Provide optional preferences such as:

- Women-only matching
- Women-preferred matching
- Verified users only

These should be configurable rather than forced upon every user.

---

# 14. User Profiles

A profile should communicate trust quickly.

### Passenger Profile

**Name**

Yagyansh

**Profile**

Student

**Reliability**

94%

**Rides**

43

**Verification**

✓ Phone verified

**Member since**

2026

### Driver Profile

**Name**

Rahul

**Reliability**

97%

**Vehicle**

Hyundai i20

**Seats available**

2

**Rides completed**

126

**Verification**

✓ Phone  
✓ Vehicle

---

# 15. User Journey

## New User

### Step 1 — Sign Up

- Phone number
- OTP

### Step 2 — Basic Profile

- Name
- Profile photo
- Gender
- Occupation
- Optional verification

### Step 3 — Select Intent

**I want to:**

- Find a ride
- Offer a ride
- Both

### Step 4 — Enter Commute

- Starting area
- Destination
- Departure time
- Days
- Seats

### Step 5 — Get Matches

The app displays the best matches.

### Step 6 — Select Match

User sees:

- Route overlap
- Pickup point
- Arrival estimate
- Price
- Reliability score
- Verification
- Previous ride information

### Step 7 — Request Ride

Driver accepts.

### Step 8 — Pickup

Both users receive:

- Pickup point
- Time
- Contact/messaging option

### Step 9 — Ride Complete

Both confirm completion.

### Step 10 — Feedback

Simple:

**How was your ride?**

★★★★★

---

# 16. Matching Algorithm — MVP

Do not use AI initially.

A rule-based scoring system is sufficient.

### Example Match Score

**Match Score =**

- Route overlap — 30%
- Time compatibility — 20%
- Pickup proximity — 15%
- Destination proximity — 10%
- Reliability — 15%
- Verification — 5%
- User preferences — 5%

Example:

| Factor | Score |
|---|---:|
| Route overlap | 28/30 |
| Time | 18/20 |
| Pickup | 14/15 |
| Destination | 9/10 |
| Reliability | 14/15 |
| Verification | 5/5 |
| Preferences | 5/5 |
| **Total** | **93/100** |

Display:

### ⭐ 93% Match

This makes matching understandable.

---

# 17. Booking Flow

### Passenger

Search commute → View matches → Select ride → Request → Driver accepts → Ride confirmed

### Driver

Create recurring ride → Receive requests → Accept passenger → Ride confirmed

---

# 18. Cancellation Policy

Reliability depends heavily on cancellations.

### Suggested MVP Policy

Cancellation categories:

**Free cancellation**
- Sufficiently early before departure

**Late cancellation**
- Close to departure

**No-show**
- User does not appear

Repeated late cancellations should reduce the reliability score.

### Example

| Behavior | Impact |
|---|---|
| Completed ride | Positive |
| Early cancellation | Neutral |
| Late cancellation | Negative |
| No-show | Strong negative |
| Repeated cancellations | Major negative |

Avoid monetary penalties in the earliest MVP unless legally and operationally validated.

---

# 19. Notifications

Keep notifications useful.

### Important Notifications

- New ride request
- Ride accepted
- Ride rejected
- Pickup reminder
- Driver/passenger approaching
- Ride cancellation
- Recurring ride reminder
- Reliability warning

Avoid excessive promotional notifications.

---

# 20. Messaging

MVP messaging should be limited.

Users can communicate about:

- Pickup location
- Delay
- Vehicle identification
- Meeting point

Suggested quick replies:

> "I'm at the pickup point."

> "I'll be 5 minutes late."

> "Where are you?"

A basic in-app chat can be added, but the MVP could initially use masked phone/contact functionality if technically and legally appropriate.

---

# 21. Home Screen

The home screen should immediately answer:

### "What's your commute today?"

Example:

**Good morning, Yagyansh 👋**

### Today's commute

**Home → Office**

8:25 AM

**₹70**

**2 trusted matches available**

[View Rides]

---

# 22. Main Navigation

Keep navigation minimal.

### Bottom Navigation

**Home | Rides | Offer | Messages | Profile**

Do not create 10+ navigation items.

---

# 23. Driver Experience

### Offer a Ride

Driver enters:

- Starting point
- Destination
- Departure time
- Recurring days
- Available seats
- Preferred pickup points
- Price

The system generates a suggested price.

Example:

> Suggested contribution: ₹65–₹80

Driver can accept the suggested price within allowed limits.

---

# 24. Passenger Experience

### Find a Ride

Enter:

**From:** Indirapuram

**To:** Noida Sector 62

**Time:** 8:30 AM

**Days:** Monday–Friday

The system displays:

### Best Match

**Rahul — 96% Reliable**

8:25 AM

Pickup: Shipra Mall Gate

₹70

2 seats available

[Request Ride]

---

# 25. Pricing Model

The platform can use a small service fee.

### Example

Driver contribution:

₹70

Platform fee:

₹5

Passenger pays:

₹75

The exact fee structure should be validated against Indian regulations and the platform's legal/business model before launch.

### Important

The product should avoid looking like a traditional taxi service if the business model is intended to operate as peer-to-peer carpooling.

---

# 26. Business Model

Potential revenue streams:

### Primary

Platform fee per completed ride.

### Future

- Corporate subscriptions
- Premium verification
- Corporate commute programs
- Reserved commute groups
- Subscription plans
- Parking partnerships
- Insurance partnerships

### MVP

Use **one monetization mechanism**.

Recommended:

> Small platform fee per completed ride.

---

# 27. Corporate/College Expansion

After consumer-market validation, introduce:

### Corporate Communities

Example:

**TCS Noida Campus**

Only verified employees can join.

Benefits:

- Higher trust
- Better matching
- Recurring schedules
- Large user density

### College Communities

Example:

**ABES Engineering College**

Students can find other students traveling similar routes.

This could become a strong growth channel.

---

# 28. Admin Dashboard

The MVP requires a simple admin panel.

### Admin Features

#### Users

- View users
- Verify users
- Suspend users
- Block users

#### Rides

- View rides
- Cancel rides
- Investigate reports

#### Safety

- View reports
- View complaints
- Review suspicious accounts

#### Analytics

- Active users
- Completed rides
- Cancellation rate
- Match success
- Revenue
- Repeat users

---

# 29. Core Data Model

The initial database can contain:

### User

- user_id
- name
- phone
- email
- gender
- profile_photo
- verification_status
- reliability_score
- created_at

### Vehicle

- vehicle_id
- user_id
- model
- registration_number
- seats

### Ride

- ride_id
- driver_id
- source
- destination
- pickup_point
- departure_time
- recurring_days
- seats_available
- price
- status

### Booking

- booking_id
- ride_id
- passenger_id
- status
- booking_time

### Review

- review_id
- ride_id
- reviewer_id
- reviewed_user_id
- rating
- comment

### Report

- report_id
- reporter_id
- reported_user_id
- ride_id
- reason
- status

---

# 30. Suggested MVP Tech Stack

Keep the architecture simple.

## Mobile App

**Flutter**

One codebase for:

- Android
- iOS

Alternatively:

**React Native**

if the development team is stronger in JavaScript/TypeScript.

## Backend

**Node.js + Express/NestJS**

or

**Java + Spring Boot**

For a CSE student/team already comfortable with Java, Spring Boot is a strong option.

## Database

**PostgreSQL**

## Authentication

OTP-based authentication.

## Maps

Use an established maps/location API rather than building mapping infrastructure.

## Notifications

Firebase Cloud Messaging.

## Hosting

AWS / Google Cloud / Azure / managed cloud infrastructure.

## Admin Panel

React-based web dashboard.

---

# 31. High-Level Architecture

```text
                ┌─────────────────────┐
                │     Mobile App      │
                │ Flutter / React     │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │      API Layer      │
                │   Backend Server    │
                └──────────┬──────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   ┌────────────┐   ┌────────────┐   ┌────────────┐
   │ PostgreSQL │   │ Matching   │   │ Notification│
   │  Database  │   │  Engine    │   │   Service  │
   └────────────┘   └────────────┘   └────────────┘
          │                │
          └────────────────┼────────────────┐
                           ▼                ▼
                    ┌────────────┐   ┌────────────┐
                    │ Maps/API   │   │ Admin Panel│
                    └────────────┘   └────────────┘
```

---

# 32. MVP Feature Prioritization

## P0 — Absolutely Required

- Phone/OTP authentication
- User profile
- Create ride
- Search ride
- Route matching
- Smart pickup points
- Booking/request system
- Recurring rides
- Reliability score
- Ratings/reviews
- Basic verification
- Transparent pricing
- Cancellation tracking
- Basic notifications
- Report/block
- Admin dashboard

## P1 — Important After MVP

- In-app chat
- Women-only matching
- Corporate communities
- Advanced verification
- Better route optimization
- Ride reminders
- Commute groups

## P2 — Future

- AI-powered matching
- Dynamic route prediction
- Subscription plans
- Corporate APIs
- Loyalty/rewards
- Parking integration
- Insurance integration
- Advanced fraud detection

---

# 33. What Makes This Different From Existing Carpool Apps?

The product should not compete primarily on:

> "We have more rides."

Instead, compete on:

> **"Our rides are more trustworthy and more predictable."**

### Differentiation Matrix

| Feature | Typical Carpool App | Our Product |
|---|---|---|
| One-time rides | ✓ | ✓ |
| Recurring commute | Limited | **Core feature** |
| Reliability score | Basic | **Core feature** |
| Smart pickup | Basic | **Core feature** |
| Trusted matching | Basic route matching | **Multi-factor matching** |
| Transparent pricing | ✓ | **Highly transparent** |
| Cancellation accountability | Limited | **Strong** |
| Commute groups | Limited | **Core growth feature** |
| Safety preferences | Limited | **Strong** |
| Daily commute focus | Partial | **Primary purpose** |

---

# 34. Success Metrics

Do not measure success only by downloads.

## North Star Metric

### **Successful Repeat Commutes**

Number of rides completed where the user participates in a recurring commute.

This measures whether the product actually solves daily transportation.

---

## Primary KPIs

### Acquisition

- New registrations
- Registration completion rate
- Cost per acquired user

### Activation

- % users creating first commute
- % users requesting first ride
- % drivers offering first ride

### Matching

- Match success rate
- Average number of relevant matches
- Search → booking conversion

### Reliability

- Ride completion rate
- Cancellation rate
- No-show rate
- Average reliability score

### Retention

- Weekly active users
- Monthly active users
- 7-day retention
- 30-day retention
- Recurring ride retention

### Business

- Completed rides
- GMV
- Platform revenue
- Revenue per active user

---

# 35. MVP Success Criteria

The MVP should be considered successful if:

1. Users can create and discover recurring rides.
2. Matching produces relevant commute partners.
3. Users can complete rides without excessive coordination.
4. Cancellation/no-show behavior is measurable.
5. Users trust reliability information.
6. A meaningful percentage of first-time users repeat the ride.
7. Users create recurring commute relationships.
8. The platform can operate without manual intervention for normal rides.

### Suggested Early Targets

These should be treated as validation targets, not guaranteed outcomes:

- ≥60% search-to-relevant-match rate
- ≥30% search-to-booking conversion
- ≥80% completed-booking rate
- <10% late cancellation rate
- <5% no-show rate
- ≥30% 30-day active-user retention
- ≥40% of active users using recurring rides

---

# 36. Launch Strategy

Do **not** launch across all of India initially.

The biggest challenge is **liquidity**.

If there are 10,000 users spread across 100 cities, most users will see no relevant rides.

Instead:

### Launch in one high-density corridor.

For example:

**Ghaziabad → Noida**

or

**Noida → Gurgaon**

or

**Bengaluru residential areas → IT corridors**

The exact launch location should be selected using commuter density, route demand, competition, and acquisition cost.

---

# 37. Launch Strategy — Phase 1

### Phase 1: One Corridor

Target:

- 1 city/corridor
- 5–10 major residential areas
- 5–10 major office/college destinations

Acquire:

- 100 drivers
- 500 passengers

Focus on:

**Making matches happen.**

---

# 38. Phase 2 — Build Commute Density

Once the first corridor works:

Add nearby routes.

Example:

```text
Indirapuram
      ↓
Noida Sector 62
      ↓
Noida Sector 16
      ↓
Greater Noida
```

Users should increasingly see multiple relevant options.

---

# 39. Phase 3 — Corporate Communities

Partner with:

- IT companies
- Universities
- Business parks
- Large residential societies

Offer private communities.

Example:

> "ABES Verified Commute Network"

or

> "Company X Employee Carpool"

This dramatically improves trust and liquidity.

---

# 40. Risks

## Risk 1 — Not Enough Drivers

Without drivers, passengers see no rides.

### Solution

Initially incentivize car owners and target dense office corridors.

---

## Risk 2 — Not Enough Passengers

Drivers stop offering rides.

### Solution

Create demand clusters through corporate/college communities.

---

## Risk 3 — Safety Incident

A single major safety incident can severely damage trust.

### Solution

- Verification
- Reporting
- Blocking
- Safety preferences
- Clear emergency process
- Strong moderation

---

## Risk 4 — Last-Minute Cancellations

Repeated cancellations destroy the product's value.

### Solution

Reliability score + cancellation history + behavioral consequences.

---

## Risk 5 — Legal/Regulatory Issues

Carpooling and passenger transportation can be subject to applicable Indian central/state/local rules.

### Solution

Obtain appropriate legal advice before commercial launch and design the pricing/business model accordingly.

---

# 41. Product Principles

The team should follow these rules.

### Principle 1

**Reliability > Number of rides**

### Principle 2

**Trust > Growth hacks**

### Principle 3

**Recurring rides > One-time rides**

### Principle 4

**Simple UX > Feature overload**

### Principle 5

**Safe pickup > Exact pickup**

### Principle 6

**Transparent pricing > Hidden fees**

### Principle 7

**Human-friendly matching > Black-box AI**

---

# 42. AI Strategy

AI should **not** be the centerpiece of the MVP.

Initially use deterministic algorithms.

Once sufficient ride data exists, AI can improve:

### Future AI Applications

- Predict likely ride cancellations
- Predict demand by route/time
- Recommend better pickup points
- Predict driver availability
- Detect suspicious accounts
- Improve route matching
- Predict recurring commute compatibility
- Recommend optimal departure times

The principle:

> **Collect reliable data first. Apply AI when it creates measurable improvement.**

---

# 43. Future "Trust Graph"

A long-term competitive advantage could be a user's **commute reputation**.

Instead of only:

> ⭐ 4.8 rating

The platform could understand:

> "This person has successfully completed 86 rides, usually arrives within 4 minutes of the scheduled time, and has regularly commuted with 7 verified users."

This creates a much stronger trust layer than traditional star ratings.

---

# 44. Example End-to-End Scenario

### User A — Driver

Leaves:

**Indirapuram**

At:

**8:15 AM**

Destination:

**Noida Sector 62**

Seats:

**2**

Recurring:

**Monday–Friday**

Suggested contribution:

**₹70**

---

### User B — Passenger

Needs:

**Indirapuram → Sector 62**

Departure:

**8:20 AM**

The system identifies:

### 94% Match

**Rahul**

97% Reliability

126 rides

Verified profile

Pickup:

**Shipra Mall Gate 2**

Departure:

**8:15 AM**

Price:

**₹70**

User requests.

Driver accepts.

The ride becomes part of their recurring commute.

After several successful rides:

> **"You and Rahul have completed 18 rides together."**

The system can then prioritize this match for future commutes.

---

# 45. MVP Development Roadmap

## Sprint 1 — Foundation

- Product architecture
- Database
- Authentication
- User profiles
- Basic UI

## Sprint 2 — Ride Creation

- Create ride
- Search ride
- Ride details
- Basic route handling

## Sprint 3 — Matching

- Route matching
- Time matching
- Pickup point selection
- Match score

## Sprint 4 — Booking

- Ride request
- Driver acceptance
- Booking confirmation
- Cancellation

## Sprint 5 — Trust

- Reliability score
- Ratings
- Verification
- Reports/blocking

## Sprint 6 — Recurring Commute

- Recurring rides
- Weekday selection
- Recurring booking
- Commute groups

## Sprint 7 — Notifications & Admin

- Push notifications
- Admin dashboard
- User moderation
- Ride monitoring

## Sprint 8 — Beta

- Internal testing
- 50–100 users
- One commute corridor
- Fix reliability issues

---

# 46. MVP Screen List

The initial application should contain approximately:

1. Splash Screen
2. Login
3. OTP Verification
4. Profile Setup
5. Home
6. Find a Ride
7. Ride Results
8. Ride Details
9. Request Ride
10. Booking Confirmation
11. My Rides
12. Create Ride
13. Recurring Ride Setup
14. Driver Requests
15. Pickup Point
16. Notifications
17. Profile
18. Reliability Details
19. Report User
20. Help/Safety

**Target: ~20 core screens.**

Avoid creating unnecessary screens.

---

# 47. Final MVP Definition

The MVP is **not**:

> "Uber but with carpooling."

The MVP is:

> **A trusted recurring commute network that connects people already traveling the same route.**

The first version needs only five things to work exceptionally well:

### 1. Find the right person
**Trusted matching**

### 2. Meet at the right place
**Smart pickup points**

### 3. Know who you can trust
**Reliability score**

### 4. Avoid searching every day
**Recurring rides**

### 5. Know exactly what you pay
**Transparent pricing**

Everything else is secondary.

---

# 48. Product North Star

## **"Make everyday commuting predictable, affordable and trusted."**

If the team can make a user say:

> **"I don't need to search for a ride every morning anymore. I already have my trusted commute."**

then the product has solved the core problem.

---

# 49. One-Sentence Product Definition

**An Indian daily-commute carpooling platform that intelligently connects verified commuters traveling similar routes, recommends safe shared pickup points, rewards reliable behavior, supports recurring rides, and keeps pricing transparent.**

---

# 50. Recommended MVP Priority

### BUILD NOW

**Trust + Matching + Recurring + Pickup + Pricing**

### BUILD NEXT

**Chat + Communities + Corporate verification + Advanced safety**

### BUILD LATER

**AI + subscriptions + predictive demand + advanced personalization**

The key product-management decision is to **avoid building a huge transportation platform before proving that people will repeatedly share their daily commute with trusted strangers.**
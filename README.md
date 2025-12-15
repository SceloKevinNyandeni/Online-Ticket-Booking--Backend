# Online-Ticket-Booking--Backend
# 🗄️ PRASA Online Ticket Purchasing System
## Entity Relationship Diagram (ERD) – Initial Design

This ERD represents the **first-phase database design** for the Online Ticket Purchasing Backend System. It focuses on **core entities** required to support authentication, ticket purchasing, routes, and payments.

---

## 📌 Core Entities

### 👤 User
Represents all system users (Passengers, Admins, Inspectors).

**User**
- user_id (PK)
- first_name
- last_name
- email (unique)
- password_hash
- role (PASSENGER, ADMIN, INSPECTOR)
- created_at
- status (ACTIVE, SUSPENDED)

---

### 🚉 Station
Represents train stations.

**Station**
- station_id (PK)
- station_name
- location

---

### 🛤️ Route
Represents a train route between two stations.

**Route**
- route_id (PK)
- origin_station_id (FK → Station)
- destination_station_id (FK → Station)
- distance_km
- base_fare

---

### 🕒 Schedule
Represents train schedules for routes.

**Schedule**
- schedule_id (PK)
- route_id (FK → Route)
- departure_time
- arrival_time
- available_seats

---

### 🎟️ Ticket
Represents a purchased ticket.

**Ticket**
- ticket_id (PK)
- user_id (FK → User)
- schedule_id (FK → Schedule)
- ticket_code (unique)
- purchase_date
- status (ACTIVE, USED, EXPIRED)

---

### 💳 Payment
Represents a payment transaction.

**Payment**
- payment_id (PK)
- ticket_id (FK → Ticket)
- amount
- payment_method
- payment_status (SUCCESS, FAILED, PENDING)
- payment_date

---

## 🔗 Relationships Summary

- **User (1) → (M) Ticket**
- **Route (1) → (M) Schedule**
- **Schedule (1) → (M) Ticket**
- **Ticket (1) → (1) Payment**
- **Station (1) → (M) Route** (origin & destination)

---

## 🧠 Design Notes

- Roles are stored as an ENUM for simplicity in early stages
- Payments are separated from tickets for audit and scalability
- Ticket validation can be extended later using QR codes
- Schedule entity allows real-time seat availability tracking

---

## 🚀 Next Step

➡️ Convert this ERD into:
- MySQL tables
- JPA entities (@Entity)
- Repository interfaces

This ERD will evolve as features like refunds, inspectors, and real-time tracking are added.


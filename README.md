# 🚚 Transport & Logistics Tracker

> A modern, secure and AI-assisted **Transport & Logistics Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Book, dispatch, track, deliver, prove and bill every shipment, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

Logistics Tracker centralises everything a transport or courier company needs: customers, shipments, fleet, drivers, trips, live GPS tracking, proof of delivery, hubs, maintenance and billing. It replaces phone calls, paper waybills and spreadsheets with a single, auditable and secure platform, for one company or several.

Every shipment has a **tracking number** and an **append-only history** of events, so anyone entitled to know can see where it is and how it got there. 📍

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages companies, roles and settings |
| 🏢 **Company Admin** | Manages branches, staff, tariffs, approvals and reports |
| 🗺️ **Dispatcher** | Plans trips, assigns vehicles and drivers, monitors the live map and handles exceptions |
| 🚛 **Fleet Manager** | Manages vehicles, documents, maintenance and fuel |
| 🧑‍✈️ **Driver** | Follows assigned trips, updates status, captures proof of delivery |
| 🏭 **Warehouse / Hub Staff** | Receives, sorts, scans and loads parcels |
| 💰 **Finance Officer** | Handles tariffs, invoices, payments, cash on delivery and driver settlements |
| 🧑‍💼 **Customer** | Books shipments, tracks them live, downloads documents and pays invoices |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵 (customers only)
- [ ] Customer registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff and driver accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `COMPANY_ADMIN`, `DISPATCHER`, `FLEET_MANAGER`, `DRIVER`, `WAREHOUSE_STAFF`, `FINANCE_OFFICER`, `CUSTOMER`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (a driver sees **only their trips**, a customer sees **only their shipments**)
- [ ] Strict **company isolation**: no company can read another company's data 🧱
- [ ] Separate **device tokens** for GPS trackers, revocable per device
- [ ] Account lock after repeated failed logins, logout, token revocation and 2FA for staff

### 🧑‍💼 2. Customers & Contracts
- [ ] Individual and business customers with contacts and saved addresses
- [ ] Customer accounts, credit limits and payment terms
- [ ] Contract rates and service levels (standard, express, same day)
- [ ] Pickup and delivery instructions
- [ ] Bulk import of customers (CSV / Excel)

### 📦 3. Shipments & Orders
- [ ] Create shipments from the back office, the portal or bulk import (CSV / Excel)
- [ ] Unique, **non-guessable tracking number** with barcode / QR label 🏷️
- [ ] Parcel details: weight, dimensions, declared value, number of pieces
- [ ] Flags for fragile, perishable and dangerous goods ⚠️
- [ ] Status: `CREATED → PICKED_UP → IN_TRANSIT → OUT_FOR_DELIVERY → DELIVERED`, or `FAILED` / `RETURNED`
- [ ] **Append-only tracking events**: corrections add an event, nothing is rewritten
- [ ] Waybill and label generation (PDF) 📄
- [ ] Cancellation, rescheduling and returns

### 🚛 4. Fleet & Vehicles
- [ ] Vehicle register: plate, type, capacity (weight and volume), fuel type and status
- [ ] Vehicle documents with **expiry reminders**: insurance, roadworthiness, permits ⏰
- [ ] Odometer and utilisation tracking
- [ ] Vehicle status: `AVAILABLE`, `ON_TRIP`, `MAINTENANCE`, `OUT_OF_SERVICE`
- [ ] Trailers and equipment register
- [ ] GPS tracker registration per vehicle

### 🧑‍✈️ 5. Drivers
- [ ] Driver profiles, licences, categories and **licence expiry reminders**
- [ ] Availability, leave and shift schedules
- [ ] Working-hours and rest-time limits, with warnings
- [ ] Driver to vehicle assignment history
- [ ] Safety and delivery performance summary

### 🗺️ 6. Trips, Dispatch & Routing
- [ ] Plan single-stop and multi-stop trips
- [ ] Assign vehicle and driver with **double-assignment prevention** 🚫
- [ ] Load check against vehicle capacity
- [ ] Trip status: `PLANNED → DISPATCHED → IN_PROGRESS → COMPLETED / CANCELLED`
- [ ] Route planning with distance and **ETA** estimates
- [ ] Stop-order optimisation (future)
- [ ] Reassign trips and handle breakdowns
- [ ] Dispatch board with filters by status, vehicle and driver

### 📍 7. Live GPS Tracking
- [ ] Position ingestion from driver app and GPS devices
- [ ] **Idempotent pings**: a device retrying a ping never creates a duplicate
- [ ] Live map of vehicles with latest position, speed and status 🛰️
- [ ] Trip history playback
- [ ] **Geofences** for hubs and customer sites, with arrival and departure events
- [ ] Alerts for route deviation, long idle, speeding and tracker offline 🚨
- [ ] Offline buffering in the driver app and late-arriving ping handling
- [ ] Retention and archiving rules for location history

### ✅ 8. Delivery & Proof of Delivery
- [ ] Driver app workflow: arrive, deliver, fail, return
- [ ] Proof of delivery: signature, photo, recipient name or one-time code 🔢
- [ ] Geotagged and time-stamped delivery events
- [ ] Failed delivery reasons and re-attempt scheduling
- [ ] Cash on delivery (COD) collection recording
- [ ] POD stored in object storage and shared with the customer

### 🏭 9. Warehouses & Hubs
- [ ] Hubs, depots and pickup points
- [ ] Parcel receiving, sorting and **scan in / scan out**
- [ ] Transfers between hubs with manifests
- [ ] Loading and unloading lists per trip
- [ ] Exceptions: damaged, missing and misrouted parcels
- [ ] Storage and handling records (future)

### 🔧 10. Maintenance, Fuel & Expenses
- [ ] Preventive maintenance schedules by distance and date
- [ ] Pre-trip inspection checklists
- [ ] Service records, work orders and vendors
- [ ] Fuel logs and consumption per vehicle
- [ ] Tyres, repairs, tolls and other trip expenses with receipts
- [ ] Breakdown and accident reports

### 💳 11. Tariffs, Billing & Payments
- [ ] Tariffs by distance, weight, volume, zone and service level
- [ ] Surcharges, discounts and taxes
- [ ] Automatic invoice generation (PDF), stored in object storage 🧾
- [ ] Cash, card, mobile money and bank transfer; online payments via a gateway (e.g. **Stripe**) 💵
- [ ] **COD reconciliation** between drivers and the office
- [ ] Driver and subcontractor settlements
- [ ] Idempotent payment handling and webhooks
- [ ] Outstanding balance and receivables reports

### 📁 12. Documents Management
- [ ] Waybills, PODs, invoices, vehicle documents and driver licences
- [ ] Document categories, versioning and retention rules
- [ ] Secure access with **pre-signed URLs**
- [ ] Customs and cross-border documents (future)

### 📣 13. Notifications & Communication
- [ ] Transactional emails via **Resend** (booking confirmed, out for delivery, delivered, invoice ready)
- [ ] In-app notifications for staff (delay, geofence alert, failed delivery, expiring document)
- [ ] Tracking updates to customers and receivers
- [ ] SMS / WhatsApp notifications (future)

### 🌐 14. Portals & Driver App
- [ ] Customer portal: book, track, download documents, pay and view history
- [ ] **Public tracking page** by tracking number, with limited information
- [ ] Dispatch dashboard with live map
- [ ] Driver app in Flutter (future) 📱

### 🤖 15. AI-Powered Features (Spring AI)
- [ ] Tracking assistant chatbot: "where is my parcel?", answered only from the customer's own shipments 💬
- [ ] Plain-language summaries of delays and exceptions for dispatchers ✍️
- [ ] Address cleanup suggestions for review
- [ ] Natural-language report queries (future)
- [ ] Demand forecasting and delay prediction (future)

### 📈 16. Reporting & Analytics
- [ ] On-time delivery rate and first-attempt success
- [ ] Shipment volumes by customer, route and service level
- [ ] Fleet utilisation, idle time and cost per km
- [ ] Fuel consumption and maintenance cost
- [ ] Driver performance
- [ ] Revenue, receivables and COD balances
- [ ] Export to CSV / Excel / PDF

### 🛠️ 17. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable tariffs, currencies, taxes, service levels, status reasons and templates
- [ ] **Audit logs** of shipment, trip, payment and permission changes 📜
- [ ] Data backup, disaster recovery and retention policies

### 🧱 18. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: driver location is personal data, so collect it only for work purposes and align with applicable data protection law
- [ ] **Performance**: high-volume location ingestion, Redis for latest positions, pagination, indexed queries
- [ ] **Reliability**: idempotent pings, status updates and payments; works with unreliable mobile networks
- [ ] **Observability**: structured logging, Actuator health and metrics, ingestion lag monitoring
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 19. Future Modules *(to be added)*
- [ ] Passenger transport and ticketing
- [ ] Cold-chain temperature monitoring
- [ ] Subcontractor and carrier marketplace
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional, customers) |
| 🐘 Database | **PostgreSQL** (+ PostGIS for geofencing) | Primary datastore and location history |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching, latest vehicle positions & rate-limit counters |
| 🗂️ Storage | **S3-compatible** (SeaweedFS locally) | Proof of delivery, documents, invoices |
| 💳 Payments | **Stripe** (optional) | Online invoice payments |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Tracking assistant & summaries |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito + Testcontainers** | Unit & integration tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Dispatch dashboard and portals |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
   ┌────────────────────────┐        ┌──────────────────────────┐
   │     Angular 22 SPA     │        │ Driver app / GPS devices │
   │ (Dispatch / Customer)  │        │   (Flutter, trackers)    │
   └───────────┬────────────┘        └─────────────┬────────────┘
               │ HTTPS + JWT · WebSocket           │ HTTPS + device token
               └──────────────────┬────────────────┘
                     ┌────────────▼────────────┐
                     │   Spring Boot 4.2 API   │
                     │  Controller → Service → │
                     │ Repository (+DTO/Mapper)│
                     └──┬──────┬──────┬─────┬──┘
        ┌───────────────┘      │      │     └────────────────┐
 ┌──────▼──────┐   ┌───────────▼┐  ┌──▼──────────┐  ┌────────▼────────┐
 │ PostgreSQL  │   │   Redis    │  │ S3 Storage  │  │ External APIs   │
 │ + Flyway    │   │ (cache,    │  │ (POD, docs) │  │ Resend·Firebase │
 │             │   │ live pos.) │  └─────────────┘  │ Stripe·Maps·AI  │
 └─────────────┘   └────────────┘                   └─────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Tenancy rule:** every business record belongs to a **company**, and every query is filtered by it. 🔒

**Tracking rule:** GPS pings are written idempotently. The **latest position** of each vehicle lives in Redis for the live map, and the full history lives in PostgreSQL. 📍

---

## 📂 Project Structure

```
logisticTracker/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohLogistics/logisticTracker/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, S3, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, shipment/trip/vehicle status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (geo, distance, money, JWT, dates…)
│   │   │   └── 📄 LogisticTrackerApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, invoice, waybill & delivery note templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Development (laptop and shared server)
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # Tests (mirrors main packages)
├── 📄 .env.example
├── 📄 docker-compose.yml
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `logistics-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohLogistics.logisticTracker`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd logisticTracker

# 2️⃣ Create your local env file, then fill in the values (see Configuration)
cp .env.example .env

# 3️⃣ Start infrastructure (PostgreSQL, Redis, S3 storage)
docker compose up -d postgres redis storage

# 4️⃣ Load the variables and run the API with the "dev" profile
set -a; source .env; set +a
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[^#].*=' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  Set-Item "env:$($name.Trim())" $value.Trim()
}
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| S3 endpoint | http://localhost:8333 |

### 🅰️ Run the Frontend

```bash
cd logistics-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **synthetic test data only** in dev and test environments. Never copy real customer, driver or shipment data into a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop with Docker services, and the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=logistics
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ S3-compatible storage
S3_ENDPOINT=http://localhost:8333
S3_ACCESS_KEY=logistics_local
S3_SECRET_KEY=change_me
S3_BUCKET=logistics-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key (driver licence numbers, national IDs)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 🚚 Logistics defaults
BASE_CURRENCY=XAF
BUSINESS_TIMEZONE=Africa/Douala

# 🗺️ Routing and geocoding provider (optional)
MAPS_API_KEY=xxx

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_fleet_trips_and_tracking.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how PostgreSQL can **stop a vehicle or driver being on two trips at once**, **ignore duplicate GPS pings** and keep **tracking history append-only**. Companies, customers and drivers live in other migrations, so their foreign keys are left out here.

```sql
-- V1__create_fleet_trips_and_tracking.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE vehicles (
    id           BIGSERIAL PRIMARY KEY,
    company_id   BIGINT        NOT NULL,
    plate_number VARCHAR(20)   NOT NULL,
    capacity_kg  NUMERIC(10,2) NOT NULL CHECK (capacity_kg > 0),
    status       VARCHAR(30)   NOT NULL DEFAULT 'AVAILABLE',
    created_at   TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    UNIQUE (company_id, plate_number),
    UNIQUE (id, company_id)
);

CREATE TABLE trips (
    id            BIGSERIAL PRIMARY KEY,
    company_id    BIGINT      NOT NULL,
    vehicle_id    BIGINT      NOT NULL,
    driver_id     BIGINT      NOT NULL,
    planned_start TIMESTAMPTZ NOT NULL,
    planned_end   TIMESTAMPTZ NOT NULL,
    status        VARCHAR(30) NOT NULL DEFAULT 'PLANNED',
    version       BIGINT      NOT NULL DEFAULT 0,   -- optimistic locking
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (planned_end > planned_start),
    -- a trip and its vehicle must belong to the same company
    FOREIGN KEY (vehicle_id, company_id) REFERENCES vehicles (id, company_id),
    -- a vehicle or a driver cannot be on two active trips at overlapping times
    EXCLUDE USING gist (vehicle_id WITH =, tstzrange(planned_start, planned_end) WITH &&)
        WHERE (status <> 'CANCELLED'),
    EXCLUDE USING gist (driver_id WITH =, tstzrange(planned_start, planned_end) WITH &&)
        WHERE (status <> 'CANCELLED')
);

CREATE TABLE shipments (
    id              BIGSERIAL PRIMARY KEY,
    company_id      BIGINT        NOT NULL,
    tracking_number VARCHAR(30)   NOT NULL UNIQUE,   -- random, not sequential
    trip_id         BIGINT        REFERENCES trips(id),
    weight_kg       NUMERIC(10,2) NOT NULL CHECK (weight_kg > 0),
    status          VARCHAR(30)   NOT NULL DEFAULT 'CREATED',
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE tracking_events (
    id          BIGSERIAL PRIMARY KEY,
    shipment_id BIGINT        NOT NULL REFERENCES shipments(id),
    status      VARCHAR(30)   NOT NULL,
    latitude    NUMERIC(9,6)  CHECK (latitude  BETWEEN  -90 AND  90),
    longitude   NUMERIC(9,6)  CHECK (longitude BETWEEN -180 AND 180),
    note        VARCHAR(500),
    occurred_at TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    CHECK ((latitude IS NULL) = (longitude IS NULL))
);

CREATE TABLE location_pings (
    vehicle_id  BIGINT       NOT NULL REFERENCES vehicles(id),
    recorded_at TIMESTAMPTZ  NOT NULL,                -- device time
    latitude    NUMERIC(9,6) NOT NULL CHECK (latitude  BETWEEN  -90 AND  90),
    longitude   NUMERIC(9,6) NOT NULL CHECK (longitude BETWEEN -180 AND 180),
    speed_kmh   NUMERIC(5,1) CHECK (speed_kmh >= 0),
    -- a retried ping for the same vehicle and time is a duplicate
    PRIMARY KEY (vehicle_id, recorded_at)
);

CREATE INDEX idx_trips_company_status ON trips (company_id, status);
CREATE INDEX idx_shipments_trip       ON shipments (trip_id);
CREATE INDEX idx_events_shipment_time ON tracking_events (shipment_id, occurred_at);

-- tracking history is append-only
CREATE FUNCTION forbid_event_change() RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Tracking events are immutable; add a new event instead';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_events_immutable
    BEFORE UPDATE OR DELETE ON tracking_events
    FOR EACH ROW EXECUTE FUNCTION forbid_event_change();
```

> 💡 Insert pings with `INSERT ... ON CONFLICT DO NOTHING` so device retries are harmless. Checking a load against `capacity_kg` is a business rule for the service layer. For high volume, partition `location_pings` by time and archive old partitions.

---

## 🔐 Security & Data Privacy

Customer addresses, delivery signatures and **driver locations** are personal data. 🛡️ Treat them accordingly, and follow the transport, labour and data protection laws that apply where you operate.

- 🔑 **JWT**: short-lived access token + rotating refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus company, assignment and ownership checks in services
- 📡 **Device tokens** for GPS trackers: one per device, revocable, accepted only on the ingestion endpoint
- 🧪 Validate every ping: coordinate ranges, timestamp not far in the future and plausible speed
- 📍 Track drivers only for work purposes, tell them what is collected, and stop outside working hours
- 👀 Share a live vehicle position with a customer only while their shipment is **out for delivery**, and never expose driver personal details
- 🏷️ Use **random tracking numbers** and rate-limit the public tracking page so numbers cannot be guessed
- 🔒 **Encryption**: licence numbers and national IDs encrypted at rest (field-level); TLS everywhere in transit
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📜 **Audit trail** for status changes, dispatch, payments, COD, configuration and permission changes
- 🚫 Never log tokens, passwords, signatures, exact home addresses or personal identifiers
- 🧯 Rate limiting on login, password-reset, public tracking and ping endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🔗 Private documents (POD photos, invoices, licences) are served via **short-lived pre-signed URLs**
- 🗑️ Apply retention rules to location history and POD images
- 🧪 Use anonymised or synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send identifiable customer, receiver or driver data to an external model** unless it is de-identified and your company has approved the provider and a data-processing agreement
- AI is **assistive only**. It never dispatches trips, changes a shipment status, promises a delivery time, issues refunds or approves payments
- The tracking chatbot answers only from the signed-in customer's **own** shipments and published company information
- Label AI-generated content clearly in the UI and keep a record of what was generated
- Treat user messages and uploaded documents as untrusted input (prompt injection)
- Never show AI prompts or interactions to drivers while a vehicle is moving
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block dispatch or tracking

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

Example requests:

Create a shipment:

```http
POST /api/v1/shipments
Authorization: Bearer <token>
Content-Type: application/json

{
  "customerId": 25,
  "pickupAddressId": 301,
  "deliveryAddressId": 412,
  "weightKg": "12.5",
  "serviceLevel": "EXPRESS"
}
```

A GPS device or driver app sends a position (it may safely retry):

```http
POST /api/v1/tracking/pings
X-Device-Token: <device-token>
Content-Type: application/json

{
  "vehicleId": 7,
  "recordedAt": "2026-12-12T10:15:30Z",
  "latitude": 4.0511,
  "longitude": 9.7679,
  "speedKmh": 42.5
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=TripServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🐘 Test trip overlap constraints against **real PostgreSQL** with Testcontainers, not H2
- 🧾 Name tests clearly: `shouldRejectTrip_whenVehicleIsAlreadyAssigned()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test distance, ETA, tariff and invoice calculations with edge cases (zero distance, rounding, currencies, time zones)
- 🔐 Test access rules: a customer cannot track another customer's shipment, a driver cannot see another driver's trips
- 🔁 Test duplicate and out-of-order GPS pings, concurrent status updates and repeated payment webhooks
- 🚫 No real network calls (Resend, Firebase, Stripe, maps and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure. It reads its values from your `.env` file.

```yaml
services:
  postgres:
    image: postgis/postgis:16-3.5
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports: ["127.0.0.1:5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["127.0.0.1:6379:6379"]

  storage:
    image: chrislusf/seaweedfs   # pin a version tag for shared environments
    command: mini -dir=/data
    environment:
      AWS_ACCESS_KEY_ID: ${S3_ACCESS_KEY}
      AWS_SECRET_ACCESS_KEY: ${S3_SECRET_KEY}
      S3_BUCKET: ${S3_BUCKET}
    ports: ["127.0.0.1:8333:8333"]
    volumes: [s3data:/data]

volumes:
  pgdata:
  s3data:
```

> 💡 Use **path-style access** in your S3 client when pointing it at SeaweedFS.

Build the API image (requires a `Dockerfile` in the project root):

```bash
./mvnw clean package
docker build -t logistics-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] 🔏 Read the data privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/LT-21-live-tracking` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(trip): block vehicle double assignment
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(tracking): cover duplicate GPS ping handling
refactor(shipment): extract tracking number generator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1 approval**, or **2** for dispatch, payment and security changes
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 💰 Use `BigDecimal` for money and rates, never `float` or `double`; always pair an amount with its **currency**; state the `RoundingMode`
- 🔄 Use `@Transactional` on service methods that modify data
- 🧱 Filter every query by **company** and check ownership or assignment in the service layer
- 📤 Never call external services inside a database transaction; use a **transactional outbox**
- 📝 Payments and tracking history are never overwritten or hard deleted: use reversals and new versions
- 🌍 Store timestamps in UTC; keep due dates as `LocalDate`
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/shipments`, `/api/v1/trips/{id}`
- Correct HTTP verbs and status codes (`201` on create, `404`, `409` for conflicts, `422` for business rule failures, `429` for rate limits)
- Require an `Idempotency-Key` header on every payment `POST`
- Send amounts as **decimal strings** with a currency code
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Vehicle 7 is already assigned to a trip at this time",
  "path": "/api/v1/trips"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (vehicle types, tariffs, hubs, currencies)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Keep each vehicle's **latest position** in Redis with a short TTL; the database is the source of truth for history
- **Never** decide whether access rights from a stale cache

### 🗂️ File Upload Rules (S3 Storage)

- Validate content type and size, and scan for malware before accepting a file
- Store files under structured keys: `companies/{companyId}/shipments/{shipmentId}/pod/{uuid}.jpg`, `companies/{companyId}/vehicles/{vehicleId}/documents/{uuid}.pdf`
- Use opaque keys: no names or national IDs in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check and audit entry

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] No customer or driver data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules, company isolation and audit logging reviewed for new endpoints
- [ ] Dispatch, tracking and payment flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Flyway migrations do not run | Spring Boot 4 needs `spring-boot-starter-flyway`, plus `flyway-database-postgresql` |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| `gist operator class` / `tstzrange` error in migration | Enable the extension first: `CREATE EXTENSION IF NOT EXISTS btree_gist;` |
| `409 Conflict` when assigning a trip | The vehicle or driver is already on another trip at that time |
| Duplicate GPS ping ignored | That vehicle already has a ping for that timestamp, so device retries are safe |
| `403 Forbidden` on a shipment or trip | The user is outside the company, assignment or ownership scope |
| `docker compose` cannot pull `minio/minio` | That image is no longer published. Use the `storage` service shown above |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/8333 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, companies, global error handling, audit logs
- [ ] 🧑‍💼 Customers and 📦 shipments
- [ ] 🚛 Fleet, 🧑‍✈️ drivers and 🗺️ trips
- [ ] 📍 Live GPS tracking and geofences
- [ ] ✅ Proof of delivery and 🏭 hubs
- [ ] 💳 Tariffs, billing and COD
- [ ] 🔧 Maintenance and fuel
- [ ] 🌐 Customer portal and public tracking
- [ ] 📱 Driver app (Flutter)
- [ ] 📈 Analytics & reporting
- [ ] 🤖 AI tracking assistant
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>
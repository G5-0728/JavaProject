# NestLink — Residential Society Management System

**NestLink** is a console-based community management application built with **Java 21**, **JDBC**, and **MySQL**. Designed to replace scattered paper logs and chat groups in housing societies, it provides residents with a single, authenticated platform to manage maintenance complaints, events, polls, visitors, deliveries, marketplace listings, and community reports.

---

## Key Features

- **Resident Authentication & Transactions:** Secure account registration and login powered by SHA-256 password hashing. Registration runs inside an atomic JDBC transaction that links new accounts to pre-seeded resident records or creates a new resident profile.
- **12 Community Modules (18 Record Types):**
  1. Residents
  2. Notices
  3. Maintenance Requests
  4. Events & RSVPs
  5. Polls, Options & Votes
  6. Service Providers & Local Services
  7. Visitors & Deliveries *(private per resident)*
  8. Lost and Found
  9. Marketplace Listings
  10. Community Help Requests
  11. Pets & Pet Community Posts
  12. Safety Reports
- **Metadata-Driven Console Forms (`ModuleMenu`):** Instead of duplicating UI code for 18 tables, a single reusable console form reads `ModuleConfig` and `ModuleField` metadata to handle prompts, type/regex/date validation, step-back (`B`) and cancel (`C`) navigation, review screens, and per-user ownership checks.
- **Hybrid Data Access Layer:** Uses strongly typed DAOs (`ResidentDAO`, `MaintenanceRequestDAO`) implementing a generic `CrudDAO<T>` interface for core entities with custom business rules, while dynamically generating parameterized SQL for the remaining 16 tables.
- **Community Reports (`ReportService`):**
  1. **Urgent Pending Requests:** Ranked most-urgent first using a `PriorityQueue` and `Comparable`.
  2. **Status vs. Priority Matrix:** Cross-tabulated summary built with a 2D array (`int[4][4]`).
  3. **Latest Activity & Category Breakdown:** Powered by Java Streams and `TreeMap`.
- **SQL Injection Protection:** Every user-supplied value is bound safely via `PreparedStatement` placeholders (`?`).

---

## Architecture & Project Structure

```text
NestLink/
├── database/
│   └── nestlink_database.sql      # Complete 19-table schema, foreign keys, constraints & seed data
├── docs/
│   ├── index.html                 # Interactive browser prototype (no database required)
│   ├── REPORT.md                  # Detailed project report & testing summary
│   └── STRUCTURE.md               # Mermaid architecture & ER diagrams
├── src/
│   ├── Main.java                  # Entry point, auth menus, module routing & metadata definitions
│   ├── ModuleMenu.java            # Generic Add/View/Update/Delete console screen & input validator
│   ├── ModuleConfig.java          # Table metadata (table name, keys, fields, owner column)
│   ├── ModuleField.java           # Column metadata (type, nullability, allowed choices)
│   ├── DatabaseOperations.java    # Bridges menus with typed DAOs and metadata-driven SQL
│   ├── CrudDAO.java               # Generic CRUD interface (add, findAll, update, deleteById)
│   ├── ResidentDAO.java           # Typed DAO for residents (syncs login phone in a transaction)
│   ├── MaintenanceRequestDAO.java # Typed DAO for maintenance requests
│   ├── AccountDAO.java            # Registration (transactional) & SHA-256 login authentication
│   ├── DBConnection.java          # Centralized MySQL JDBC connection factory
│   ├── Resident.java              # Immutable Resident domain model
│   ├── MaintenanceRequest.java    # Immutable MaintenanceRequest model (implements Comparable)
│   ├── UserAccount.java           # Immutable authenticated session model
│   ├── ReportService.java         # PriorityQueue, 2D array & Stream analytics
│   ├── RecordFormatter.java       # Aligned, word-wrapped console output formatter
│   └── InvalidInputException.java # Custom unchecked exception for validation errors
└── README.md
```

---

## Tech Stack

- **Language:** Java 21 (JDK 21)
- **Database:** MySQL / MariaDB (19 relational tables in 3NF)
- **Connectivity:** JDBC (`mysql-connector-j`)
- **Core Concepts Applied:** OOP (Encapsulation, Polymorphism, Abstraction), Generics, Collections (`PriorityQueue`, `TreeMap`, `ArrayList`), Java Streams & Lambdas, Custom Exceptions, Strict Date/Time API (`ResolverStyle.STRICT`), and ACID Transactions.

---

## Setup & Local Execution

### 1. Prerequisites
- **Java Development Kit (JDK) 21** or higher
- **MySQL Server** (or MariaDB)
- **MySQL Connector/J** (`.jar` driver)

### 2. Clone the Repository
```bash
git clone https://github.com/G5-0725/NestLink.git
cd NestLink
```

### 3. Initialize the Database
Import the schema and sample data into MySQL:
```bash
mysql -u root -p < database/nestlink_database.sql
```
This creates `nestlink_database` with all 19 tables and pre-seeded resident and community records.

### 4. Configure Database Credentials
Open `src/DBConnection.java` and update the connection constants to match your local MySQL setup:
```java
private static final String URL = "jdbc:mysql://localhost:3306/nestlink_database";
private static final String USER = "root";
private static final String PASSWORD = "your_mysql_password";
```

### 5. Compile & Run
**On Windows (PowerShell / CMD):**
```powershell
javac -d bin src/*.java
java -cp "bin;path\to\mysql-connector-j.jar" Main
```

**On macOS / Linux:**
```bash
javac -d bin src/*.java
java -cp "bin:path/to/mysql-connector-j.jar" Main
```

> **Quick Browser Demo:** Want to preview the console flow without setting up MySQL? Open `docs/index.html` in any web browser and sign in with the demo credentials (`9000000001` / `demo1234`).

---

## Sample Test Scenarios

| Scenario | Input / Action | Expected Behavior |
| :--- | :--- | :--- |
| **Claim Seeded Resident** | Register as `Arjun Mehta`, House `A-101`, Mobile `9000000001` | Links new account to existing resident record in one transaction |
| **Input Validation** | Enter invalid priority (e.g., `SUPER`) or invalid date (`2026-02-30`) | Rejected immediately with clear format instructions |
| **Ownership Protection** | Attempt to update/delete another resident's request | Blocked with `"No record with that key belongs to you."` |
| **Privacy Enforcement** | Select `View all` inside Visitors or Deliveries | Automatically filters to display only the logged-in resident's records |
| **Constraint Handling** | Add a duplicate house number or RSVP to a non-existent event ID | Catches MySQL error codes (`1062`, `1452`) and prints friendly messages |

---


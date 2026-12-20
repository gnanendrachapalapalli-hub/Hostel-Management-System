# Hostel Student Room Management System

Spring Boot 3 (Java 21) · Thymeleaf + Bootstrap 5 · Spring Security · Spring Data JPA · MySQL · Maven

## Features
| Module | What it does |
|---|---|
| Login | Role based: **ADMIN** (username) and **STUDENT** (roll number). BCrypt passwords. |
| Student management | Register / edit / search / delete students; admin can reset a password. |
| Room management | Add/edit rooms, capacity, floor, maintenance flag. Status AVAILABLE / FULL / MAINTENANCE is automatic. |
| Room allocation | Allocate, vacate and transfer students. Capacity is enforced (pessimistic lock prevents over-booking). Full room history is kept. |
| Fee management | Create fee demands (one student or all), mark as paid with mode, pending balance per student. |
| Complaints | Students raise WATER / ELECTRICITY / CLEANING / MAINTENANCE / OTHER complaints; admin updates status and remarks. |
| Staff | Wardens, cleaners, security etc. |
| Bed map | Visual layout of every floor, room and bed: who sleeps where, free beds, hover details, filters (all / free / full / maintenance). Students see their own room's bed map with roommates. |
| Mess food menu | Weekly menu (breakfast, lunch, snacks, dinner) edited by the admin, viewed by students; today's menu shows on both dashboards. |
| Notice board | Admin posts and pins announcements; students see the latest on their home page. |
| Leave / outpass | Students apply with dates and reason; admin approves or rejects with a remark. |
| Visitor log | Check visitors in and out; dashboard shows how many are inside. |
| Fee receipts | Printable receipt for every paid fee (browser Print or Save as PDF), for admin and the student. |
| Profile & account | Students edit their phone, email and address; admin changes their own password. |
| Dashboard & reports | Students, full/vacant rooms, bed occupancy %, fees collected/pending, complaint counts; CSV export of fee and allocation reports. |
| REST API | Read endpoints plus allocate/vacate under `/api/**` (HTTP Basic, admin) for Postman. |

## Database and server (three ways)

**A. Docker (easiest: database + server together)**
```
docker compose up --build
```
MySQL 8 and the app start together. Open http://localhost:8080. Data is kept in a Docker volume.

**B. Local MySQL + Maven**
1. Install JDK 21, Maven 3.9+ and MySQL 8, and start MySQL.
2. Create the database with sample data:
   - Linux/Mac: `./scripts/setup-database.sh`
   - Windows: double-click `scripts\setup-database.bat`
3. Start the server: `./scripts/run-server.sh` (Windows: `scripts\run-server.bat`).

Settings can be changed with environment variables, no code edits needed:
`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `PORT`.

**C. No MySQL at all (demo only)**: `mvn spring-boot:run -Dspring-boot.run.profiles=h2` (data is lost on restart).

Database files: `database/schema.sql` (tables) and `database/seed.sql` (admin, 5 students, 12 rooms, allocations, fees, complaints, staff).
Skip `seed.sql` if you want an empty system; the app still creates the `admin` user on first start.

## Run it
Prerequisites: JDK 21, Maven 3.9+, MySQL 8 (optional, see H2 below).

1. Edit `src/main/resources/application.properties` and set your MySQL username/password
   (the database `hostel_db` is created automatically; `database/schema.sql` is a reference copy).
2. `mvn spring-boot:run`
3. Open http://localhost:8080

**No MySQL?** Run with the in-memory H2 database: `mvn spring-boot:run -Dspring-boot.run.profiles=h2`

### Default logins (demo data is seeded on first start)
| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Student | roll number, e.g. `CS2101` | same as roll number |

**Change the admin password before any real use.**

## Postman examples
Use Basic Auth `admin` / `admin123`.
- `GET  http://localhost:8080/api/stats`
- `GET  http://localhost:8080/api/rooms/available`
- `POST http://localhost:8080/api/allocations` with JSON `{"studentId":1,"roomId":2}`
- `POST http://localhost:8080/api/allocations/1/vacate`

## Project structure
```
src/main/java/com/hostel/
  config/      SecurityConfig, CustomUserDetailsService, DataSeeder
  controller/  MVC controllers + ApiController (REST)
  service/     business rules (allocation, fees, complaints, dashboard)
  repository/  Spring Data JPA repositories
  entity/      Admin, Student, Room, Allocation, Payment, Complaint, Staff
src/main/resources/templates/   Thymeleaf pages
database/schema.sql             MySQL schema
```

## Business rules worth mentioning in your viva
- A student can hold only one active room; a room can never exceed its capacity.
- Transfer = vacate + allocate in a single transaction (rolls back if the new room is unavailable).
- A student with allocation, payment or complaint history cannot be deleted (data integrity).
- Paid fee records cannot be deleted.
- CSV export neutralises spreadsheet formula injection.

## Ideas for further extension
Online payment gateway and email/SMS notifications (these need third-party accounts and keys).

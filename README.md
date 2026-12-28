# CargoTrace

**Global Shipment Visibility & Tracking Platform**  
*A web-based shipment management, order lifecycle, and tracking visibility platform*

[Live Application](https://cargotrace-saimah.infinityfreeapp.com/login) · [GitHub Repository](https://github.com/saimah14/cargotrace)

---

## Demo Login Accounts

Use the following accounts to explore **CargoTrace** according to each user role:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Administrator** | `admin@cargotrace.test` | `66c2c7852df9dab96192dfbd9a028a28` |
| **Logistics Operator** | `operator@cargotrace.test` | `password` |
| **Customer** | `customer@cargotrace.test` | `password` |

login website cargotrace
(https://cargotrace-saimah.infinityfreeapp.com/login)
> **Note:** These are the demo credentials prepared for project evaluation. Please verify that database seeding (`php artisan db:seed`) has been executed so the accounts are active. Do not use shared demo credentials for real or sensitive data.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problems and Objectives](#2-problems-and-objectives)
3. [Main Features](#3-main-features)
4. [User Roles](#4-user-roles)
5. [Shipment Lifecycle](#5-shipment-lifecycle)
6. [Technology Stack](#6-technology-stack)
7. [System Architecture](#7-system-architecture)
8. [Database Design](#8-database-design)
9. [Project Structure](#9-project-structure)
10. [Requirements](#10-requirements)
11. [Installation and Setup](#11-installation-and-setup)
12. [Environment Configuration](#12-environment-configuration)
13. [Database Migration and Seeding](#13-database-migration-and-seeding)
14. [Running the Application](#14-running-the-application)
15. [REST API Documentation](#15-rest-api-documentation)
16. [Testing](#16-testing)
17. [Security](#17-security)
18. [Live Application and Demo Accounts](#18-live-application-and-demo-accounts)
19. [Deployment Checklist](#19-deployment-checklist)
20. [Scope and Limitations](#20-scope-and-limitations)
21. [Project Documentation and Deliverables](#21-project-documentation-and-deliverables)
22. [Developer](#22-developer)

---

## 1. Project Overview

**CargoTrace** is a Laravel-based web application developed for the **Web Programming 2 (Pemrograman Web 2)** Final Project. It is designed to centralize shipment information, customer order handling, tracking records, operational exceptions, and shipment visibility in one platform.

CargoTrace supports three types of users: **Administrator**, **Logistics Operator**, and **Customer**. Each role has distinct responsibilities and strict server-side access permissions.

Beyond basic CRUD operations, CargoTrace demonstrates an integrated logistics workflow involving order approval, shipment status validation, chronological tracking history, exception management, operational analytics, and REST API communication.

---

## 2. Problems and Objectives

### Problems
- Shipment information is often spread across disconnected operational records.
- Customers need a clear, transparent way to check the progress of their shipments.
- Logistics operators need a structured workflow to review shipment updates and operational exceptions.
- Administrators need centralized visibility over users, carriers, locations, shipments, and activities.

### Objectives
- Centralize order and shipment information in one relational database.
- Organize shipment status updates through a validated lifecycle.
- Store tracking events and chronological shipment history.
- Provide shipment and location visibility through map-related features.
- Support operational monitoring through dashboard analytics and reporting endpoints.
- Enforce role-aware access for Administrators, Logistics Operators, and Customers.

---

## 3. Main Features

| Feature | Description |
| :--- | :--- |
| **Dashboard** | Provides operational summaries, shipment statistics, and visual analytics charts. |
| **Order Management** | Supports order listing, creation, viewing, updating, deletion, approval, cancellation, and rejection. |
| **Shipment Management** | Supports shipment listing, creation, updates, carrier assignment, and route scheduling. |
| **Shipment Tracking** | Provides chronological tracking history and the ability to add new tracking events. |
| **Exception Management** | Supports reporting and updating shipment exceptions (delays, holds, incidents) and exception history. |
| **Carrier Management** | Provides carrier listing and carrier registration. |
| **Location Management** | Supports listing, creation, updating, and deletion of transit hubs and location records. |
| **Notifications** | Provides notification listing, read status updates, bulk mark-as-read actions, and deletion. |
| **User Authentication** | Provides login, registration, logout, and authenticated current-user endpoints. |
| **User Profile** | Supports profile information and password updates. |
| **News** | Provides a logistics news and announcement feed. |
| **Audit Logs** | Provides system audit-log records for administrative oversight. |
| **User Management** | Provides user listing and role management for administrators. |

---

## 4. User Roles

| Role | Intended Responsibilities |
| :--- | :--- |
| **Administrator** | Oversees application data, manages users, carriers, locations, and monitors administrative audit logs. |
| **Logistics Operator** | Handles permitted logistics operations, approves orders, updates shipment tracking, and resolves exceptions. |
| **Customer** | Creates or accesses orders and monitors shipments and tracking timelines associated with their account. |

### Authorization Principles
- Authorization is enforced on the server, not merely by hiding frontend buttons.
- Customers can only access their own order and shipment records.
- Staff-only operations (order approval, tracking updates, exception handling) are restricted to **Administrator** and **Logistics Operator** roles.

---

## 5. Shipment Lifecycle

CargoTrace enforces the following sequential shipment lifecycle:

```text
CREATED
   │
   ▼
BOOKED
   │
   ▼
PICKED_UP
   │
   ▼
IN_TRANSIT
   │
   ▼
DELIVERED

 * Status Validation: The backend validates status transitions and preserves tracking history. Invalid transitions are rejected by business rules.
 * Tracking Information: Each tracking record stores the event description, status, timestamp, and associated location.
 * GPS Clarification: Map-based location displays visualize recorded tracking checkpoints and transit hubs rather than live GPS telemetry from physical devices.
6. Technology Stack
 * Backend: PHP 8.2+ & Laravel Framework
 * Database: MySQL / MariaDB (Eloquent ORM & Migrations)
 * Authentication & API: Laravel REST API & Laravel Sanctum
 * Frontend: Blade Templates, HTML5, CSS3, Vanilla JavaScript (Fetch API)
 * Visualization & Maps: Leaflet.js (OpenStreetMap) & Chart.js
 * Development Tools: Visual Studio Code, XAMPP (Apache, MySQL, phpMyAdmin), Composer, Node.js/npm
 * Version Control & Cloud: Git, GitHub, and Railway
7. System Architecture
The request flow follows a layered Laravel MVC & REST API architecture:
+-----------------------------+
|       Browser / Client      |
| (HTML, CSS, JS, Map, Chart) |
+-----------------------------+
              │
              ▼
+-----------------------------+
|     Routes & Middleware     |
| Authentication / Access     |
+-----------------------------+
              │
              ▼
+-----------------------------+
|         Controllers         |
| Auth, Orders, Shipments,    |
| Tracking, Exceptions, etc.  |
+-----------------------------+
              │
              ▼
+-----------------------------+
|       Business Logic        |
| Validation and workflows    |
+-----------------------------+
              │
              ▼
+-----------------------------+
|       Models / Eloquent     |
+-----------------------------+
              │
              ▼
+-----------------------------+
|       MySQL Database        |
+-----------------------------+

8. Database Design
Core entities are defined via Laravel migrations located in database/migrations/:
 * users — User accounts, credentials, and assigned roles (admin, operator, customer).
 * orders — Customer order requests, cargo information, and approval status.
 * shipments — Active shipments linked to orders, carriers, and locations.
 * tracking_events — Chronological status updates and location checkpoints.
 * shipment_exceptions — Operational issues, delays, and resolution logs.
 * carriers — Logistics carrier master records.
 * locations — Hubs, ports, and geographic coordinates for map display.
 * notifications — In-app user notifications and read states.
 * audit_logs — Administrative and system activity logs.
9. Project Structure
cargotrace/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   └── Models/
├── bootstrap/
├── config/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
│   ├── api.php
│   └── web.php
├── storage/
├── tests/
├── .env.example
├── artisan
├── composer.json
├── package.json
└── README.md

10. Requirements
 * PHP >= 8.2
 * Composer >= 2.x
 * MySQL or MariaDB (e.g., via XAMPP)
 * Node.js & npm (if compiling frontend assets)
 * Git
11. Installation and Setup
11.1 Clone the Repository
git clone [https://github.com/saimah14/cargotrace.git](https://github.com/saimah14/cargotrace.git)
cd cargotrace

11.2 Install PHP Dependencies
composer install

11.3 Create Environment File
cp .env.example .env

(Windows PowerShell: Copy-Item .env.example .env)
11.4 Generate Application Key
php artisan key:generate

11.5 Install & Build Frontend Assets
npm install
npm run build

12. Environment Configuration
Configure .env to match your local MySQL environment (e.g., XAMPP):
APP_NAME=CargoTrace
APP_ENV=local
APP_KEY=base64:YOUR_GENERATED_KEY
APP_DEBUG=true
APP_URL=[http://127.0.0.1:8000](http://127.0.0.1:8000)

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cargotrace
DB_USERNAME=root
DB_PASSWORD=

After updating .env, run:
php artisan config:clear

13. Database Migration and Seeding
 * Start Apache and MySQL in XAMPP Control Panel.
 * Create a database named cargotrace in phpMyAdmin (http://localhost/phpmyadmin).
 * Run migrations and seeders:
php artisan migrate --seed

14. Running the Application
Start the Laravel development server:
php artisan serve

Open the application in your browser:
 * Web Interface: http://127.0.0.1:8000 (or http://127.0.0.1:8000/app/index.html)
 * API Base URL: http://127.0.0.1:8000/api
15. REST API Documentation
Check all registered API routes locally using:
php artisan route:list --path=api

Authentication & User Endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/login | Authenticate a user |
| POST | /api/logout | End authenticated session/token |
| POST | /api/register | Register a customer account |
| GET | /api/user | Retrieve current authenticated user |
| GET | /api/users | Retrieve user list |
| PATCH | /api/profile | Update user profile |
| POST | /api/profile/password | Update password |
Dashboard & Audit Endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/dashboard | Retrieve dashboard summary data |
| GET | /api/audit-logs | Retrieve audit-log records |
| GET | /api/news | Retrieve news updates |
Order Endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/orders | List orders |
| POST | /api/orders | Create an order |
| GET | /api/orders/{order} | Retrieve order details |
| PUT/PATCH | /api/orders/{order} | Update an order |
| DELETE | /api/orders/{order} | Delete an order |
| POST | /api/orders/{order}/approve | Approve an order |
| POST | /api/orders/{order}/cancel | Cancel an order |
| POST | /api/orders/{order}/reject | Reject an order |
Shipment, Tracking & Exception Endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/shipments | List shipments |
| POST | /api/shipments | Create a shipment |
| GET | /api/shipments/{shipment} | Retrieve a shipment |
| PUT/PATCH | /api/shipments/{shipment} | Update a shipment |
| DELETE | /api/shipments/{shipment} | Delete a shipment |
| GET | /api/shipments/{shipment}/tracking | Retrieve shipment tracking history |
| POST | /api/shipments/{shipment}/tracking | Add a tracking event |
| GET | /api/shipments/{shipment}/exceptions | Retrieve shipment exceptions |
| POST | /api/shipments/{shipment}/exceptions | Create a shipment exception |
| GET | /api/exceptions | List all exceptions |
| PATCH | /api/exceptions/{exception} | Update an exception |
| GET | /api/exceptions/{exception}/history | Retrieve exception history |
Carrier, Location & Notification Endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/carriers | List carriers |
| POST | /api/carriers | Create a carrier |
| GET | /api/locations | List locations |
| POST | /api/locations | Create a location |
| PUT/PATCH | /api/locations/{location} | Update a location |
| DELETE | /api/locations/{location} | Delete a location |
| GET | /api/notifications | List notifications |
| POST | /api/notifications/read-all | Mark all notifications as read |
| PATCH | /api/notifications/{notification}/read | Mark a notification as read |
| DELETE | /api/notifications/{notification} | Delete a notification |
16. Testing
Run the automated test suite:
php artisan test

Tests cover authentication, protected endpoints, customer data isolation, shipment status validation, exception workflows, and order permissions.
17. Security
 * Password hashing via Laravel's hashing service.
 * Authentication middleware and server-side role authorization.
 * Backend request validation and customer data isolation.
 * CSRF protection and Blade output escaping against XSS.
 * Parameterized Eloquent queries to prevent SQL injection.
 * Environment variables protected via .gitignore.
18. Live Application and Demo Accounts
 * Live Application: https://cargotrace-production.up.railway.app/
 * Source Code: https://github.com/saimah14/cargotrace
 * Demo Accounts: See the Demo Login Accounts table above.
19. Deployment Checklist
 * Set APP_ENV=production and APP_DEBUG=false.
 * Configure APP_URL and production database credentials.
 * Run composer install --no-dev --optimize-autoloader.
 * Build frontend assets (npm run build).
 * Run database migrations (php artisan migrate --force).
 * Set document root to the Laravel public/ directory and ensure storage/ and bootstrap/cache/ are writable.
 * Run optimization commands:
   php artisan config:cache
php artisan route:cache
php artisan view:cache

20. Scope and Limitations
 * No direct integration with real ports, customs systems, or external carrier APIs.
 * No real financial payments or commercial transactions.
 * No live GPS tracking from physical IoT devices.
 * Demonstration data is synthetic for academic evaluation.
21. Project Documentation and Deliverables
 * GitHub Repository: https://github.com/saimah14/cargotrace
 * Database Schema & Seeders: database/migrations/ and database/seeders/
 * Project Documentation: README.md
 * Submission Deliverables: Report PDF, installation manual, and video demonstration.
22. Developer
 * Name: Saimah
 * Student ID (NIM): 250180017
 * Class: A1
 * Study Program: Information Systems (Sistem Informasi)
 * University: Universitas Malikussaleh (Unimal)
 * GitHub: https://github.com/saimah14

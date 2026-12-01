# OnlineOrder — Food Delivery Web App

A full-stack food ordering app in the style of DoorDash. Users can browse restaurants and menus, add dishes to a cart, and check out.

## Demo

<img src="docs/demo.gif" width="640" alt="Demo">

Register, log in, browse restaurant menus, and add dishes to the cart (2x speed). ▶ [Watch the full demo video](docs/demo.mp4)

## Features

- **Sign up and log in**: Spring Security with form login and password hashing.
- **Restaurants and menus**: list restaurants and their menu items.
- **Cart**: add items, view the cart with a running total, and check out.
- **Caching**: restaurant/menu and cart lookups are cached with **Caffeine** (60-second expiry) to reduce database reads.

## Architecture

```
React + Ant Design (dev server proxies API calls to :8080)
        ▼
Spring Boot 3 (Java 21)
   controller → service → repository (Spring Data JDBC)
        ▼
PostgreSQL 15 (Docker), schema in src/main/resources/database-init.sql
```

The production frontend build is bundled into `backend/src/main/resources/public`, so the Spring Boot app can serve the whole site on its own. A `Dockerfile` is included for container deployment.

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Ant Design |
| Backend | Java 21, Spring Boot 3.5 (Web, Security, Data JDBC, Cache), Caffeine |
| Database | PostgreSQL 15 |
| Testing | JUnit 5 (`CartServiceTests`) |
| DevOps | Docker, Docker Compose |

## Run Locally

**Prerequisites:** Java 21, Docker, Node.js 18+.

```bash
# 1. Start PostgreSQL
cd backend
docker compose up -d

# 2. Start the backend (creates tables and seed data on startup)
./gradlew bootRun          # http://localhost:8080

# 3. (Optional) Run the React dev server for frontend work
cd ../frontend
npm install
npm start                  # http://localhost:3000
```

Database settings can be overridden with the `DATABASE_URL`, `DATABASE_PORT`, `DATABASE_USERNAME`, and `DATABASE_PASSWORD` environment variables.

# Devices API

A REST API for persisting and managing device resources, built with Java 21 and Spring Boot 3.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Running Locally](#running-locally)
- [Running with Docker Compose](#running-with-docker-compose)
- [Environment Variables](#environment-variables)
- [API Overview](#api-overview)
- [Running Tests](#running-tests)

---

## Prerequisites

- Java 21+
- Maven 3.9+ (or use the included `./mvnw` wrapper)
- Docker & Docker Compose (for containerised run)
- PostgreSQL 16+ (for local run without Docker)

---

## Running Locally

1. Start a PostgreSQL instance and create a database (defaults: host `localhost`, port `5432`, db `devicesdb`, user `devices`, password `devices`).
2. Build and run:
   ```bash
   ./mvnw spring-boot:run
   ```
   The API will be available at `http://localhost:8080`.

---

## Running with Docker Compose

```bash
docker compose up --build
```

This starts both the PostgreSQL database and the API. The API will be available at `http://localhost:8080`.

To stop:
```bash
docker compose down
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_NAME` | `devicesdb` | Database name |
| `DB_USER` | `devices` | Database username |
| `DB_PASSWORD` | `devices` | Database password |
| `SERVER_PORT` | `8080` | Application port |

---

## API Overview

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/devices` | Create a new device |
| `GET` | `/api/v1/devices/{id}` | Fetch a single device |
| `GET` | `/api/v1/devices` | Fetch all devices (supports `?brand=` and `?state=` filters, paginated) |
| `PUT` | `/api/v1/devices/{id}` | Fully update a device |
| `PATCH` | `/api/v1/devices/{id}` | Partially update a device |
| `DELETE` | `/api/v1/devices/{id}` | Delete a device |

### Device States

| Value | Description |
|-------|-------------|
| `available` | Device is available for use |
| `in-use` | Device is currently in use |
| `inactive` | Device is inactive |

### Domain Rules

- `creationTime` is set automatically and cannot be updated.
- `name` and `brand` cannot be changed when the device is `in-use`.
- Devices in `in-use` state cannot be deleted.


## Running Tests

```bash
# Run all tests (requires Docker for Testcontainers integration tests)
./mvnw verify

# Run only unit tests (no Docker required)
./mvnw test -Dgroups=unit

# Generate JaCoCo coverage report (available at target/site/jacoco/index.html)
./mvnw verify
```can 



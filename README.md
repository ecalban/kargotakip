# Cargo Tracking System

<div align="center">

A Spring Boot application for creating, tracking, pricing, and managing cargo shipments through a REST API and a lightweight web interface.

[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.6-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Tests](https://img.shields.io/badge/Tests-17_Passing-brightgreen)](#testing)

</div>

## Overview

Cargo Tracking System is a layered Java application that demonstrates both practical shipment-management features and the use of common object-oriented design patterns.

The application supports three cargo types, generates unique order and tracking numbers, calculates shipping costs, manages shipment status changes, and presents role-based shipment lists for customers and sellers. It also includes seeded demonstration data, Swagger/OpenAPI documentation, validation, centralized error handling, and automated tests.

## Features

- Create `STANDARD`, `EXPRESS`, and `SPECIAL` cargo shipments.
- Generate unique order numbers such as `SIP-AB12CD34`.
- Generate unique tracking numbers such as `KRG-AB12CD34`.
- Track a shipment by order number or tracking number.
- Update the shipment status through its lifecycle.
- Calculate shipping costs according to cargo type and distance.
- Display customer-specific and seller-specific cargo dashboards.
- Decorate dashboard cards according to cargo type.
- Notify registered observers after a status update.
- Validate incoming requests and return consistent error responses.
- Explore and test endpoints through Swagger UI.
- Use the included responsive HTML interfaces without a separate frontend build.

## Technology Stack

| Area | Technology |
| --- | --- |
| Language | Java 17 |
| Application framework | Spring Boot 4.0.6 |
| Web layer | Spring Web MVC |
| Persistence | Spring Data JPA / Hibernate |
| Database | PostgreSQL |
| Validation | Jakarta Bean Validation |
| API documentation | Springdoc OpenAPI / Swagger UI |
| Boilerplate reduction | Lombok |
| Testing | JUnit, Mockito, Spring Boot Test |
| Build tool | Maven Wrapper |
| Frontend | HTML, CSS, and vanilla JavaScript |

## Architecture

The project follows a conventional layered architecture. Controllers receive HTTP requests, services coordinate business operations, repositories provide persistence, and entities represent the domain model.

```mermaid
flowchart LR
    UI["Web Interface"] --> API["REST Controllers"]
    Swagger["Swagger UI"] --> API
    API --> Service["Business Services"]
    Service --> Rules["Business Rules"]
    Service --> Patterns["Factories, Strategies, Observers"]
    Service --> Repository["Spring Data Repositories"]
    Repository --> DB[(PostgreSQL)]
    API --> Dashboard["Dashboard Facade"]
    Dashboard --> Proxy["Authorized Cargo View Proxy"]
    Proxy --> Repository
    Dashboard --> Decorators["Cargo Card Decorators"]
```

### Design Patterns

| Pattern | Purpose in this project |
| --- | --- |
| Factory | Creates the correct cargo entity for `STANDARD`, `EXPRESS`, or `SPECIAL` shipments. |
| Strategy | Selects the shipping-cost calculation associated with each cargo type. |
| Observer | Reacts to cargo status changes through logging, mail, and SMS observer implementations. |
| Proxy | Validates and normalizes dashboard access before loading role-authorized cargo records. |
| Facade | Builds a complete dashboard response, including cargo cards and summary statistics. |
| Decorator | Adds cargo-type-specific labels, colors, notes, and visual metadata to dashboard cards. |
| Repository | Encapsulates database access through Spring Data JPA interfaces. |

The mail and SMS observers currently simulate notifications by writing log messages. They are extension points for integrating real notification providers.

## Project Structure

```text
src/
|-- main/
|   |-- java/com/yusuf/kargotakip/
|   |   |-- business/
|   |   |   |-- abstracts/       Service contracts
|   |   |   |-- concretes/       Service implementations and proxy
|   |   |   |-- decorators/      Dashboard card decorators
|   |   |   |-- facade/          Dashboard response orchestration
|   |   |   |-- factory/         Cargo factories and resolver
|   |   |   |-- patterns/        Observer and strategy implementations
|   |   |   |-- requests/        API request models
|   |   |   |-- responses/       API response models
|   |   |   `-- rules/           Business-rule validation
|   |   |-- core/
|   |   |   |-- config/          Sample-data initialization
|   |   |   `-- exceptions/      Centralized exception handling
|   |   |-- dataAccess/          Spring Data repositories
|   |   |-- entities/            JPA entities and enums
|   |   `-- webApi/              REST and page controllers
|   `-- resources/
|       |-- static/              Browser interfaces
|       `-- application.properties
`-- test/                        Unit tests
```

## Prerequisites

Install the following tools before running the project:

- Java Development Kit 17 or newer
- PostgreSQL
- Git

Maven does not need to be installed globally because the repository includes the Maven Wrapper.

Verify Java:

```bash
java -version
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ecalban/kargotakip.git
cd kargotakip
```

### 2. Create the PostgreSQL database

Using `psql`:

```bash
psql -U postgres -c "CREATE DATABASE kargo_takip;"
```

You can also create a database named `kargo_takip` with pgAdmin or another PostgreSQL client.

### 3. Configure the database connection

Open `src/main/resources/application.properties` and set the connection values for your local PostgreSQL installation:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/kargo_takip
spring.datasource.username=postgres
spring.datasource.password=YOUR_POSTGRES_PASSWORD
```

The current development configuration uses:

```properties
spring.jpa.hibernate.ddl-auto=create
```

This setting recreates the database schema whenever the application starts. It is useful for demonstrations, but it will delete existing application data and should not be used in production.

### 4. Run the application

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
mvnw.cmd spring-boot:run
```

The application starts at [http://localhost:8080](http://localhost:8080).

## Application Pages

| Page | URL | Description |
| --- | --- | --- |
| Main interface | [http://localhost:8080/](http://localhost:8080/) | Create cargo, track orders, and update shipment status. |
| Cargo dashboard | [http://localhost:8080/cargo-panel.html](http://localhost:8080/cargo-panel.html) | View cargo lists as a customer or seller. |
| Swagger UI | [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) | Explore and execute the REST API. |
| OpenAPI document | [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs) | View the generated OpenAPI JSON document. |

## Seeded Demo Data

When the database is empty, the application creates six sample shipments automatically.

### Sample order numbers

- `SIP-AYSE1001`
- `SIP-AYSE1002`
- `SIP-AYSE1003`
- `SIP-MEHM1001`
- `SIP-MEHM1002`
- `SIP-ELIF1001`

### Dashboard identities

Use these values on the cargo dashboard:

| Role | Email | Expected records |
| --- | --- | ---: |
| `CUSTOMER` | `ayse@example.com` | 3 |
| `CUSTOMER` | `mehmet@example.com` | 2 |
| `CUSTOMER` | `elif@example.com` | 1 |
| `SELLER` | `mert@techmarket.com` | 2 |
| `SELLER` | `selin@mucevher.com` | 1 |
| `SELLER` | `deniz@kitap.com` | 1 |
| `SELLER` | `ece@hizlisepet.com` | 1 |
| `SELLER` | `levent@sanat.com` | 1 |

The role and email query parameters provide demonstration-level filtering, not production authentication or authorization.

## REST API

Base URL:

```text
http://localhost:8080
```

### Endpoint Summary

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/cargoes` | Create a cargo shipment. |
| `GET` | `/api/cargoes/{trackingNumber}` | Find a shipment by tracking number. |
| `GET` | `/api/cargoes/order/{orderNumber}` | Find a shipment by order number. |
| `PUT` | `/api/cargoes/{trackingNumber}/status` | Update a shipment status. |
| `GET` | `/api/cargoes/{trackingNumber}/shipping-cost` | Recalculate the shipping cost. |
| `GET` | `/api/cargo-panel?role={role}&username={email}` | Load the role-filtered cargo dashboard. |

### Create a Shipment

```bash
curl -X POST http://localhost:8080/api/cargoes \
  -H "Content-Type: application/json" \
  -d '{
    "storeName": "Northwind Store",
    "storeEmployeeFirstName": "Jordan",
    "storeEmployeeLastName": "Lee",
    "storeEmployeeEmail": "jordan@northwind.example",
    "customerFirstName": "Taylor",
    "customerLastName": "Morgan",
    "customerEmail": "taylor@example.com",
    "distanceKm": 240,
    "cargoType": "EXPRESS"
  }'
```

Example response:

```json
{
  "orderNumber": "SIP-AB12CD34",
  "trackingNumber": "KRG-EF56AB78",
  "status": "HAZIRLANIYOR",
  "customerFullName": "Taylor Morgan",
  "customerEmail": "taylor@example.com",
  "storeEmployeeFullName": "Jordan Lee",
  "storeEmployeeEmail": "jordan@northwind.example",
  "storeName": "Northwind Store",
  "distanceKm": 240,
  "cargoType": "EXPRESS",
  "shippingCost": 190,
  "priorityDelivery": true,
  "specialHandling": false,
  "description": "Hızlı teslimat - daha pahalı ve öncelikli taşıma",
  "notificationMessage": "Sipariş numarası müşteri e-posta adresine iletilmeye hazır."
}
```

Some response and validation messages in the current implementation are returned in Turkish.

### Track by Order Number

```bash
curl http://localhost:8080/api/cargoes/order/SIP-AYSE1001
```

### Track by Tracking Number

```bash
curl http://localhost:8080/api/cargoes/KRG-AB12CD34
```

### Update Cargo Status

```bash
curl -X PUT http://localhost:8080/api/cargoes/KRG-AB12CD34/status \
  -H "Content-Type: application/json" \
  -d '{"status":"DAGITIMDA"}'
```

Updating a status triggers every registered cargo observer.

### Calculate Shipping Cost

```bash
curl http://localhost:8080/api/cargoes/KRG-AB12CD34/shipping-cost
```

### Load the Cargo Dashboard

Customer view:

```bash
curl "http://localhost:8080/api/cargo-panel?role=CUSTOMER&username=ayse@example.com"
```

Seller view:

```bash
curl "http://localhost:8080/api/cargo-panel?role=SELLER&username=mert@techmarket.com"
```

## Domain Values

### Cargo Types

| Value | Behavior |
| --- | --- |
| `STANDARD` | Default economical shipment. |
| `EXPRESS` | Priority delivery shipment. |
| `SPECIAL` | Special handling for fragile or valuable goods. |

### Cargo Statuses

The API uses Turkish enum values:

| Value | Meaning |
| --- | --- |
| `HAZIRLANIYOR` | Preparing |
| `KARGOYA_VERILDI` | Handed over to the carrier |
| `DAGITIMDA` | Out for delivery |
| `TESLIM_EDILDI` | Delivered |

Typical lifecycle:

```text
HAZIRLANIYOR -> KARGOYA_VERILDI -> DAGITIMDA -> TESLIM_EDILDI
```

## Shipping-Cost Rules

Shipping cost is calculated with a strategy selected by cargo type. Distance blocks use integer division, so only complete 100 km blocks add an increment.

| Cargo type | Formula |
| --- | --- |
| `STANDARD` | `100 + floor(distanceKm / 100) * 10` |
| `EXPRESS` | `150 + floor(distanceKm / 100) * 20` |
| `SPECIAL` | `200 + floor(distanceKm / 100) * 15` |

For example, a 240 km express shipment costs `150 + (2 * 20) = 190`.

## Validation and Errors

Shipment creation validates required names, email formats, positive distance, and cargo type. Business-rule and validation failures return HTTP `400 Bad Request` with a consistent payload:

```json
{
  "message": "A descriptive validation or business-rule message"
}
```

## Testing

Run all tests:

```bash
./mvnw test
```

The test suite currently contains 17 tests covering:

- Cargo creation and business operations
- Shipping-cost strategy resolution
- Observer registration and notification
- Dashboard facade, proxy, and decorator behavior

Build the executable package:

```bash
./mvnw clean package
```

Run the packaged application:

```bash
java -jar target/cargo-tracking-system-0.0.1-SNAPSHOT.jar
```

## Development Notes

- JPA inheritance uses a single `cargoes` table with a discriminator column.
- Customer and store employee records are reused when an existing email address is found.
- The static interfaces call the API from the same Spring Boot application.
- Tracking and order numbers are generated from shortened UUID values.
- Logging is enabled for SQL statements in the development configuration.
- Seed data is inserted only when the cargo repository is empty.

## Production Considerations

Before using this project beyond local development:

- Replace query-parameter role selection with real authentication and authorization.
- Store database credentials in environment variables or a secrets manager.
- Replace `spring.jpa.hibernate.ddl-auto=create` with a migration tool such as Flyway or Liquibase.
- Connect the mail and SMS observers to real notification services.
- Add environment-specific configuration profiles.
- Review logging and disable verbose SQL output where appropriate.
- Add integration tests using a dedicated PostgreSQL test environment.

## Contributing

Contributions are welcome. Create a branch for your change, add or update tests, and open a pull request with a clear description of the behavior being introduced.

```bash
git checkout -b feature/your-feature
./mvnw test
git commit -m "Describe your change"
```

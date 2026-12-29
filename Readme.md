# 🛒 ECommerceLite

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=flat&logo=docker&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-Enabled-E10098?style=flat&logo=graphql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Integration-635BFF?style=flat&logo=stripe&logoColor=white)
![Mailjet](https://img.shields.io/badge/Mailjet-Email%20Service-FF6B35?style=flat&logo=maildotru&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat&logo=redis&logoColor=white)

**A microservices-based e-commerce backend built with .NET 10**, focused on maintainable architecture, secure APIs, and reliable distributed workflows.
> 💡 **Design Philosophy:** I deliberately prioritized simplicity in the business logic, keeping the domain focused on essential e-commerce requirements and avoiding unnecessary features and overengineering. The goal was to apply solid backend architecture and engineering principles without adding complexity where it wasn't needed.

## Migration History

![Originally .NET 8](https://img.shields.io/badge/Originally-.NET%208-6C757D?style=flat&logo=dotnet&logoColor=white)
![Upgraded to .NET 10](https://img.shields.io/badge/Upgraded%20to-.NET%2010-512BD4?style=flat&logo=dotnet&logoColor=white)

## 🏗️ Project Status


| Service | Status | Additions |
|---|---|---|
| 🔐 Identity Service | 🟢 **Completed** | — |
| 📦 Product Service | 🟢 **Completed** | ⚡ Redis 🟡 **Ongoing** |
| 🛒 Order Service | 🟢 **Completed** | [![OrderService Tests](https://github.com/MarwanMekkawy/ECommerceLiteProject-Backe-End-/actions/workflows/order-service-ci.yml/badge.svg?branch=main)](https://github.com/MarwanMekkawy/ECommerceLiteProject-Backe-End-/actions/workflows/order-service-ci.yml) |
| 💳 Payment Service | 🟢 **Completed** | — |
| 🔔 Notification Service | 🟢 **Completed** | — |
| 🌐 API Gateway | 🟢 **Completed** | — |
| 🐳 Dockerization | 🟢 **Completed** | — |
| 🔗 Service Integration | 🟢 **Completed** | — |
| 🐇 RabbitMQ | 🔵 **Planned** | — |
| ☸️ Kubernetes | 🔵 **Planned** | — |
| 🤖 Agentic AI | 🔵 **Planned** | — |
---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [Architecture](#%EF%B8%8F-architecture)
- [Services](#-services)
- [Technology Stack](#-technology-stack)
- [Business Workflows](#-important-business-workflows)
- [Getting Started](#-getting-started)
- [Testing](#-testing)
- [Upcoming](#%EF%B8%8F-upcoming)
- [Security](#-security--dependency-management)
  
## ✨ Key Features

- 🏛️ **Microservices Architecture** — Five services with clear responsibilities and separate databases.
- 🧅 **Clean / Onion Architecture** — Separation of domain logic, application use cases, infrastructure, and API layers.
- ⚡ **CQRS** — Command/query separation in `OrderService`.
- 🔗 **GraphQL Gateway** — Unified client-facing API built with Hot Chocolate.
- 🔐 **Authentication & Authorization** — JWT, refresh-token cookies, role-based access, and service-to-service authentication.
- 🛍️ **Order Management** — Cart operations, checkout validation, price snapshots, stock reservation, and order expiration.
- 💳 **Payment Processing** — Stripe integration, webhook handling, retries, and refunds.
- 📧 **Notification Processing** — Mailjet integration with persistent notifications and retry handling.
- 🐳 **Containerized Development** — Docker Compose for local orchestration.
- 🛡️ **Nginx Reverse Proxy** — Request routing and rate limiting.

## 🏛️ Architecture

### System Architecture

The application uses Nginx as its external entry point. Most client-facing business operations go through the GraphQL Gateway, while selected authentication, email, password, and provider-webhook endpoints remain REST-based.

```mermaid
flowchart TB
    Client["Client / API Consumer"]
    Nginx["Nginx Reverse <br/> Proxy"]
    Gateway["GraphQL Gateway"]

    subgraph Services["Microservices"]
        Identity["IdentityService"]
        Product["ProductService"]
        Order["OrderService"]
        Payment["PaymentService"]
        Notification["Notification<br/>Service"]
    end

    Client --> Nginx

    Nginx -->|"/graphql"| Gateway
    Nginx -->|"Auth, email and password REST"| Identity
    Nginx -->|"Stripe webhook"| Payment
    Nginx -->|"Mailjet webhook"| Notification

    Gateway --> Identity
    Gateway --> Product
    Gateway --> Order
    Gateway --> Payment

    Order -->|"Product and stock operations"| Product
    Order -->|"Payment operations"| Payment
    Payment -->|"Order status updates"| Order

    Identity --> Notification
    Order --> Notification
    Payment --> Notification

    classDef client fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A
    classDef proxy fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef gateway fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#4C1D95
    classDef service fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B

    class Client client
    class Nginx proxy
    class Gateway gateway
    class Identity,Product,Order,Payment,Notification service
```
**Communication and data ownership**

- Each microservice owns its business logic and database.
- Services communicate through explicit HTTP APIs.
- The Gateway provides a unified client-facing interface.
- Nginx routes selected REST endpoints directly to their owning services.
- Internal operations use dedicated service-to-service authentication where required.
- Cross-service workflows account for state transitions, duplicate events, retries, and recovery.

### Application Architecture

The services use Clean / Onion-style layering to separate business rules from infrastructure details.

```mermaid
flowchart TD
    API["API / Presentation"]
    Application["Application"]
    Domain["Domain"]
    Infrastructure["Infrastructure"]

    API --> Application
    API -. "Dependency injection setup" .-> Infrastructure
    Application --> Domain
    Infrastructure --> Application
    Infrastructure --> Domain
```

- **Domain** — Business entities and domain rules.
- **Application** — Use cases, application services, and abstractions.
- **Infrastructure** — Database access, external integrations, and implementations of application abstractions.
- **API** — HTTP endpoints, request handling, and dependency-injection composition.

The dependency direction keeps core business logic independent of infrastructure implementations.

### Architectural Patterns

| Pattern | Application |
|---|---|
| Clean / Onion Architecture | Separation of concerns and dependency direction |
| CQRS | Command/query handlers in `OrderService` |
| Repository Pattern | Data access abstraction |
| Unit of Work | Coordinated persistence |
| Dependency Injection | Composition and implementation registration |
| Background Workers | Order expiration and notification processing |
| Idempotent Processing | Handling duplicate payment events safely |

## 🧩 Services

| Component | Responsibility |
|---|---|
| **IdentityService** | User accounts, authentication, roles, email verification, and password recovery |
| **ProductService** | Products, categories, pricing, and stock |
| **OrderService** | Cart management, checkout, order lifecycle, and expiration |
| **PaymentService** | Stripe integration, payment status, retries, and refunds |
| **NotificationService** | Email delivery, persistence, and retry processing |
| **GraphQL Gateway** | Client-facing queries and mutations, downstream communication, and authorization |
| **Nginx** | Reverse proxy, routing, and rate limiting |

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Language & Framework | C#, .NET 10, ASP.NET Core |
| API | GraphQL, Hot Chocolate, REST |
| Architecture | Microservices, Clean / Onion Architecture, CQRS |
| Data Access | SQL Server, Entity Framework Core, Repository, Unit of Work |
| Validation & Mapping | FluentValidation, AutoMapper |
| Authentication | JWT, refresh tokens, role-based authorization |
| Payments | Stripe |
| Notifications | Mailjet |
| Infrastructure | Docker, Docker Compose, Nginx |
| Testing | xUnit v3, Moq |

## 🔄 Important Business Workflows

### 🛍️ Checkout & Order Lifecycle

- Validate current product prices and stock during checkout.
- Snapshot prices and totals for the order.
- Reserve stock and manage order state transitions.
- Handle expiration and stock restoration.

### 💳 Payment Processing

- Create and manage Stripe PaymentIntents.
- Process webhook events and update payment status.
- Support payment retries and refunds.
- Coordinate payment results with order state.

**An order being confirmed does not necessarily mean its payment has succeeded.**

### 🔐 Identity & Security

- Support registration, login, token refresh, email verification, and password recovery.
- Enforce role-based access and verified-email requirements where applicable.
- Protect customer resources with ownership checks.
- Authenticate internal service operations where required.

### 📧 Notification Processing

- Persist notifications for background processing.
- Retry failed email delivery.
- Process authenticated Mailjet webhook events.

## 🚀 Getting Started

### Docker Deployment

#### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)
- Git
- Environment configuration (`.env`)
- Nginx configuration
- Stripe and Mailjet credentials to test their integrations

#### Published Docker Images

All ECommerceLite services are published to [Docker Hub](https://hub.docker.com/u/marwanmekkawy).

| Service | Docker Hub Image |
| :--- | :--- |
| API Gateway | [ecommercelite-gateway](https://hub.docker.com/r/marwanmekkawy/ecommercelite-gateway) |
| Identity Service | [ecommercelite-identity](https://hub.docker.com/r/marwanmekkawy/ecommercelite-identity) |
| Product Service | [ecommercelite-product](https://hub.docker.com/r/marwanmekkawy/ecommercelite-product) |
| Order Service | [ecommercelite-order](https://hub.docker.com/r/marwanmekkawy/ecommercelite-order) |
| Payment Service | [ecommercelite-payment](https://hub.docker.com/r/marwanmekkawy/ecommercelite-payment) |
| Notification Service | [ecommercelite-notification](https://hub.docker.com/r/marwanmekkawy/ecommercelite-notification) |

#### Image Versions

| Tag | Framework |
| :--- | :--- |
| `1.0` | .NET 8 (legacy) |
| `2.0` | .NET 10 |
| `latest` | Currently points to `2.0` |

#### Deploy Using Published Images

The repository includes `EcommerceLite-Compose.yml`, a Docker Compose file configured to run the published Docker Hub images.

**1. Configure the environment**

Copy `.env.example` to `.env` and set the required environment variables. Make sure the Nginx configuration referenced by the Compose setup is also available.

**2. Pull the images and start the services**

```bash
docker compose -f EcommerceLite-Compose.yml --env-file .env up -d
```

The GraphQL endpoint is available at:

```text
http://localhost/graphql
```

## 🧪 Testing

The project [🛒 Order Service] uses **xUnit v3** and **Moq** for automated testing.

The current application workflows have been tested locally. Expanding automated integration tests and verifying the application in a production environment remain important quality goals.

## 🗺️ UPCOMING

- ⚡ Caching for improved performance.
- 🤖 Agentic AI integration.
- ☸️ Introduce Kubernetes orchestration.
- 📨 Evaluate RabbitMQ for asynchronous inter-service communication.
- ⚙️ Add automated CI/CD pipelines.
- 📊 Improve structured logging, monitoring, and observability.

---

## 🔒 Security & Dependency Management

- **Vulnerability:** Microsoft.Bcl.Cryptography 10.0.2
- **Severity:** 🔴 High
- **Advisory:** [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg)
- **Status:** 🟡 Identified — Remediation Deferred

> Identified during NuGet dependency auditing. Remediation has been deliberately deferred because the project is not yet deployed to production. The dependency will be updated before deployment.
---

**ECommerceLite** is a portfolio project demonstrating practical backend engineering through service boundaries, layered architecture, API design, authentication, and distributed business workflows.

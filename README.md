# RBAC Service

A production-oriented Role-Based Access Control (RBAC) service built with Go.

The project provides authentication, role management, permission-based authorization, refresh token handling, and audit logging through a reusable REST API designed for modern backend applications.

---

## Why This Project?

Many authentication examples stop after issuing a JWT.

This project goes beyond authentication by implementing a complete authorization service that focuses on security, maintainability, scalability, and production-ready backend engineering practices.

The objective is not only to build a working API, but also to demonstrate how a real-world authorization service can be designed, tested, documented, and deployed.

---

## Features

* User registration and authentication
* JWT access tokens
* Refresh token rotation
* Role-Based Access Control (RBAC)
* Permission-based authorization
* Role and permission management
* Audit logging
* Request validation
* Pagination
* Structured logging
* Database migrations
* Unit tests
* Integration tests
* OpenAPI documentation
* Continuous Integration

---

## Tech Stack

| Category            | Technology                  |
| ------------------- | --------------------------- |
| Language            | Go                          |
| HTTP Router         | Chi                         |
| Database            | PostgreSQL                  |
| Database Driver     | pgx                         |
| Query Generation    | sqlc                        |
| Database Migrations | golang-migrate              |
| Authentication      | JWT (`golang-jwt/jwt/v5`)   |
| Password Hashing    | Argon2id                    |
| Validation          | go-playground/validator     |
| Logging             | slog                        |
| Containerization    | Docker & Docker Compose     |
| Testing             | Go Testing + Testcontainers |
| CI                  | GitHub Actions              |
| API Documentation   | OpenAPI                     |

---

## Project Status

Current milestone:

**RBAC v0.1 – Project Foundation**

| Version                   | Status         |
| ------------------------- | -------------- |
| v0.1 Foundation           | 🟡 In Progress |
| v0.2 Authentication       | ⚪ Planned      |
| v0.3 Authorization        | ⚪ Planned      |
| v0.4 Production Readiness | ⚪ Planned      |
| v1.0 Stable Release       | ⚪ Planned      |

For the complete roadmap, see:

* 📍 [Development Roadmap](docs/roadmap.md)

---

## Project Structure

```text
.
├── cmd/
│   └── api/
│
├── internal/
│   ├── auth/
│   ├── user/
│   ├── role/
│   ├── permission/
│   ├── audit/
│   ├── config/
│   ├── database/
│   ├── middleware/
│   └── transport/
│
├── migrations/
├── queries/
├── docs/
├── tests/
├── Dockerfile
├── docker-compose.yml
├── Makefile
└── README.md
```

---

## Quick Start

Clone the repository.

```bash
git clone https://github.com/yenalyilmaz97/rbac-service.git
cd rbac-service
```

Create your environment file.

```bash
cp .env.example .env
```

Start PostgreSQL.

```bash
docker compose up -d postgres
```

Run database migrations.

```bash
make migrate-up
```

Generate database code.

```bash
make sqlc
```

Run the application.

```bash
make run
```

The API will be available at:

```text
http://localhost:8080
```

---

## Development

Common development commands:

```bash
make run
make test
make lint
make build
```

Additional commands are documented in the development guide.

---

## Documentation

Project documentation is maintained under the **docs** directory.

| Document                               | Description                                   |
| -------------------------------------- | --------------------------------------------- |
| [Project Scope](docs/project-scope.md) | Functional and technical project scope        |
| [Development Roadmap](docs/roadmap.md) | Development milestones and progress           |
| [Architecture](docs/architecture.md)   | Project architecture and package organization |
| [Database Design](docs/database.md)    | Database schema and relationships             |
| [Security](docs/security.md)           | Authentication and authorization design       |
| [API Design](docs/api.md)              | REST API specification                        |

---

## Development Principles

* Keep business logic independent from the HTTP layer.
* Prefer explicit SQL over hidden ORM abstractions.
* Follow secure-by-default practices.
* Write tests for critical business logic.
* Keep the architecture simple, modular, and maintainable.

---

## Future Goals

Planned improvements after **v1.0** include:

* Multi-tenant authorization
* OAuth2 / OpenID Connect
* Multi-factor authentication
* Redis caching
* OpenTelemetry
* Prometheus metrics
* Kubernetes deployment

These features are intentionally out of scope until the core RBAC service reaches its first stable release.

---

## License

This project is licensed under the MIT License.

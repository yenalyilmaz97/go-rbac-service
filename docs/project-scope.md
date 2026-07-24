# Project Scope

## Overview

RBAC Service is a standalone authorization service that provides authentication, role management, permission management, and permission-based authorization for backend applications.

The project is designed as a reusable REST API that can be integrated into different systems requiring centralized authentication and authorization.

Rather than focusing only on delivering a working API, the project emphasizes production-ready backend engineering practices including security, maintainability, testing, documentation, and deployment.

---

# Objectives

The primary objectives of this project are:

* Build a secure authentication service using JWT.
* Implement a flexible Role-Based Access Control (RBAC) model.
* Support permission-based authorization instead of hard-coded role checks.
* Provide refresh token rotation and revocation.
* Record security-sensitive operations through audit logs.
* Follow clean and maintainable software architecture.
* Produce a reusable backend service suitable for integration into different applications.

---

# Core Domain

The authorization model is built around the following entities.

| Entity         | Purpose                                                            |
| -------------- | ------------------------------------------------------------------ |
| User           | Represents an authenticated user.                                  |
| Role           | Represents a collection of permissions.                            |
| Permission     | Represents a single allowed action within the system.              |
| UserRole       | Associates users with roles.                                       |
| RolePermission | Associates roles with permissions.                                 |
| RefreshToken   | Stores refresh token lifecycle information.                        |
| AuditLog       | Records security-sensitive operations performed within the system. |

---

# Functional Requirements

The first stable release (v1.0) will include the following functionality.

## Authentication

* User registration
* User login
* Password hashing
* JWT access token generation
* JWT validation
* Refresh token generation
* Refresh token rotation
* Refresh token revocation
* User logout

---

## User Management

* Retrieve users
* Update users
* Disable users
* Delete users

---

## Role Management

* Create roles
* Update roles
* Delete roles
* List roles

---

## Permission Management

* Create permissions
* Update permissions
* Delete permissions
* List permissions

---

## Role Assignment

* Assign roles to users
* Remove roles from users
* Prevent duplicate assignments

---

## Permission Assignment

* Assign permissions to roles
* Remove permissions from roles
* Prevent duplicate assignments

---

## Authorization

The authorization system will be permission-based.

Protected endpoints will require specific permission codes rather than checking for hard-coded role names.

Example permission codes:

```text
users.read
users.create
users.update
users.delete

roles.read
roles.create
roles.assign

permissions.read
permissions.assign
```

---

## Audit Logging

The service will record important security-related operations, including:

* User authentication
* Failed authentication attempts
* Token refresh
* Logout
* Role assignments
* Permission assignments
* Authorization failures
* Administrative actions

Sensitive information such as passwords and raw tokens must never be stored in audit logs.

---

## API Features

The REST API will support:

* Pagination
* Filtering
* Sorting
* Validation
* Consistent error responses
* Health checks

---

# Non-Functional Requirements

The project should satisfy the following quality attributes.

## Security

* Passwords must never be stored in plain text.
* Passwords must be hashed using Argon2id.
* Refresh tokens must be stored as hashes.
* Access tokens must have short expiration times.
* Authorization decisions must rely on permissions.
* Secrets must be configurable through environment variables.

---

## Maintainability

* Clear package organization.
* Small and focused components.
* Explicit dependencies.
* Separation of concerns.
* Minimal framework coupling.

---

## Reliability

* Database transactions for critical operations.
* Consistent error handling.
* Graceful shutdown.
* Structured logging.

---

## Performance

* Efficient PostgreSQL queries.
* Indexed database relationships.
* Connection pooling.
* Minimal unnecessary allocations.

---

## Testability

Business logic should be independently testable.

The project will include:

* Unit tests
* Integration tests
* Race detection
* Automated CI validation

---

# Technical Scope

The project will be implemented using the following technologies.

| Category            | Technology                         |
| ------------------- | ---------------------------------- |
| Language            | Go                                 |
| HTTP Router         | Chi                                |
| Database            | PostgreSQL                         |
| Database Driver     | pgx                                |
| Query Generation    | sqlc                               |
| Database Migrations | golang-migrate                     |
| Authentication      | JWT                                |
| Password Hashing    | Argon2id                           |
| Validation          | go-playground/validator            |
| Logging             | slog                               |
| Testing             | Go testing package, Testcontainers |
| Documentation       | OpenAPI                            |
| Containerization    | Docker & Docker Compose            |
| CI/CD               | GitHub Actions                     |

---

# Out of Scope

The following features are intentionally excluded from the initial release.

* OAuth2
* OpenID Connect
* Social login
* Email verification
* Password reset
* Multi-factor authentication
* Multi-tenant authorization
* Redis caching
* Event-driven architecture
* Kubernetes deployment
* Distributed tracing
* Metrics collection
* GraphQL API

These features may be considered after the completion of version **1.0**.

---

# Success Criteria

The project will be considered complete when it satisfies the following conditions:

* All planned features are implemented.
* The API is fully documented.
* Database migrations are version-controlled.
* Automated unit and integration tests pass.
* CI pipeline validates every change.
* The application can be started using Docker Compose.
* The service can be used as a standalone authorization backend by another application.

---

# Guiding Principles

The project follows several engineering principles throughout development.

* Security before convenience.
* Explicit code over hidden behavior.
* Keep business logic independent from infrastructure.
* Prefer composition over unnecessary abstraction.
* Design for maintainability.
* Build production-quality software rather than tutorial-quality code.
* Complete the defined roadmap before expanding the project scope.

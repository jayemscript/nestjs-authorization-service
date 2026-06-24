# nestjs-authorization-service

A standalone, distributed authorization microservice built with NestJS that provides centralized
Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) management for multiple
applications. Designed to work alongside `nestjs-authentication-service`, where identity lives,
while this service exclusively owns **what a user is allowed to do**.

---

## Why a Separate Authorization Service?

In distributed systems, authentication (who you are) and authorization (what you can do) are
separate concerns. The `nestjs-authentication-service` handles identity, tokens, and sessions.
This service handles permissions, roles, resources, and access policies — independently, per
registered application.

This separation means:
- Authorization rules can change without touching the auth service
- Each application can define its own permission model
- A single user from the auth service can have completely different roles across different apps
- Audit trails are centralized in one place, not scattered across monoliths

---

## Key Features

### Application Registry
- Register multiple client applications under this service
- Each application gets its own isolated role/resource/permission space
- Per-application configuration including **STRICT** or **NON_STRICT** mode

### STRICT Mode
A lock-down model where roles are predefined with fixed permissions. No individual user can be
granted permissions outside what their role defines. Ideal for systems that must enforce rigid
access policies (e.g., school systems, healthcare platforms).

- Roles have a defined, immutable permission set per resource
- User overrides are **not allowed**
- Any access change requires a role reassignment
- Example: `Dean`, `Teacher`, `Student` with fixed access to modules

### NON_STRICT Mode
A flexible model where roles define a baseline but individual users can be extended with
additional permissions — either directly or through an approval workflow.

- Roles still define defaults
- Users can be granted extra permissions beyond their role
- Every override is recorded with **who granted it and why**
- Optional approval flow: requests can require admin sign-off before taking effect
- Example: A teacher requesting temporary access to finance reports

### Role Management
- Create and manage roles per application
- Assign multiple roles to a single user (multi-role support, unlike your monolith)
- Mark roles as system-level (undeletable) or default (auto-assigned on registration)
- Role inheritance is supported (a role can extend another)

### Resource Management
- Resources represent anything a user can act on: routes, modules, pages, API endpoints, features
- Define resources per application (e.g., `/reports`, `/disbursements`, `/users`)
- Resources are grouped for easier management

### Permission Actions
- Standard actions: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `IMPORT`
- Custom actions can be defined per application (e.g., `APPROVE`, `VOID`, `PRINT`)
- Permissions are always scoped to a Role → Resource pair

### User Permission Overrides (NON_STRICT only)
- Grant or revoke specific permissions for an individual user on specific resources
- Requires a reason to be recorded
- Tracks who performed the override (by user ID, resolved to email via auth service)
- Overrides can have expiration dates

### Approval Workflow (NON_STRICT + Approval Mode)
- Users or admins can submit permission requests
- Requests go through a review queue
- Reviewers can approve, reject, or modify the request
- Upon approval, the override is automatically applied and logged

### Audit Logging
- Every authorization change is logged: role assignments, overrides, approvals, rejections
- Logs capture actor identity (user ID + email snapshot from auth service)
- Logs are queryable per application, per user, or per resource
- Designed to answer: *"Why does this user have access to this?"*

### Authorization Token Generation
- Expose a signed JWT containing a user's resolved effective permissions for a given app
- Any API gateway or consumer service can validate these tokens offline (using public key)
- Tokens are short-lived; consumers can cache and re-fetch as needed
- Payload includes: `userId`, `appId`, `roles[]`, `effectivePermissions[]`

### Permission Evaluation Endpoint
- A single endpoint: `POST /evaluate` that accepts `userId`, `appId`, `resource`, `action`
- Returns: `{ allowed: true | false, reason: string }`
- Can be called by API gateways as middleware before routing requests

---

## Integration Model

```
┌─────────────────────────────────────────────────────────┐
│                   Client Applications                   │
│          (Web Apps, Mobile Apps, Other Services)        │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │     API Gateway      │  ← Validates Auth Token
              │                      │  ← Calls /evaluate for AuthZ
              └──────┬───────────────┘
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
┌─────────────────┐   ┌─────────────────────────┐
│  nestjs-authn   │   │  nestjs-authorization   │
│  -service       │   │  -service               │
│                 │   │                         │
│  - Users        │   │  - Roles                │
│  - Sessions     │   │  - Resources            │
│  - JWT tokens   │   │  - Permissions          │
│  - Passwords    │   │  - Overrides            │
└─────────────────┘   │  - Audit Logs           │
                      │  - AuthZ Tokens         │
                      └─────────────────────────┘
```

---

## Tech Stack

| Layer        | Technology              |
|--------------|-------------------------|
| Framework    | NestJS + TypeScript     |
| Database     | PostgreSQL              |
| ORM          | TypeORM                 |
| Auth         | JWT (RS256, asymmetric) |
| Transport    | REST + optional gRPC    |
| Validation   | class-validator         |
| Docs         | Swagger / OpenAPI       |

---

## Repository Structure (Planned)

```
nestjs-authorization-service/
├── src/
│   ├── apps/           # Application registry module
│   ├── roles/          # Role management module
│   ├── resources/      # Resource management module
│   ├── permissions/    # Permission definitions per role/resource
│   ├── users/          # User-role assignments (syncs with auth service)
│   ├── overrides/      # User permission overrides (NON_STRICT)
│   ├── approvals/      # Approval workflow module
│   ├── audit/          # Audit log module
│   ├── evaluate/       # Permission evaluation endpoint
│   ├── tokens/         # AuthZ JWT generation module
│   └── common/         # Guards, decorators, interceptors, pipes
├── PLANNING.md
├── ARCHITECTURE.md
└── README.md
```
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
- Every override is recorded with **who requested it, who approved it, and why**
- Optional approval flow: requests can require admin sign-off before taking effect
- Example: A teacher requesting temporary access to finance reports

### Role Management
- Create and manage roles per application
- Each user has exactly **one role per application** — simpler to audit, simpler to reason about
- Mark roles as system-level (undeletable) or default (auto-assigned on registration)
- Role inheritance is supported via a `parent_role_id` — a role extends one parent, inheriting
  all its permissions (e.g., Dean extends Teacher, getting Teacher's access plus its own)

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
- Always involves at least one responsible party: the admin who granted it directly, or both the
  user who requested it and the admin who approved it in the approval workflow
- Before any override is written, the latest identity of all involved parties is fetched from
  the auth service and stored as a snapshot
- Overrides can have expiration dates

### Approval Workflow (NON_STRICT + Approval Mode)
- Users or admins submit a permission request (`requestor`)
- Requests go through a review queue visible to admins
- An admin reviews and approves or rejects (`approver`)
- Upon approval, the override is automatically created and both parties are recorded
- Upon rejection, no override is created but the rejected request is still logged

### Audit Logging
- Every authorization mutation is logged before it is committed:
  role assignments, overrides, approvals, rejections, role changes
- For approval-based overrides, both the `requestor` and `approver` are captured separately
- Logs store email snapshots fetched from the auth service at the time of the action —
  if an email changes later, historical logs remain accurate
- Logs are queryable per application, per user, or per resource
- Designed to answer: *"Who requested this, who approved it, and why does this user have access?"*

### Authorization Token Generation
- Expose a signed JWT containing a user's resolved effective permissions for a given app
- Any API gateway or consumer service can validate these tokens offline (using public key)
- Tokens are short-lived; consumers can cache and re-fetch as needed
- Payload includes: `userId`, `appSlug`, `role`, `effectivePermissions`

### Permission Evaluation Endpoint
- A single endpoint: `POST /evaluate` that accepts `userId`, `appSlug`, `resource`, `action`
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
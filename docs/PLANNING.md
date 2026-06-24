# PLANNING.md — nestjs-authorization-service

Development is broken into phases. Each phase is independently deployable and testable.
A phase is only started when the previous one is stable and tested.

---

## Phase 0 — Project Bootstrap

**Goal:** Lay the foundation. Nothing functional yet, just structure and tooling.

- [ ] Initialize NestJS project with TypeScript strict mode
- [ ] Setup TypeORM with PostgreSQL connection
- [ ] Configure environment-based config (`@nestjs/config`)
- [ ] Setup Swagger/OpenAPI documentation module
- [ ] Setup global validation pipe (`class-validator`, `class-transformer`)
- [ ] Setup global exception filter (consistent error shape)
- [ ] Setup global response interceptor (consistent success shape)
- [ ] Setup health check endpoint (`/health`)
- [ ] Write base `BaseEntity` with `id (UUID)`, `createdAt`, `updatedAt`, `deletedAt`
- [ ] Setup Jest + test structure
- [ ] Setup ESLint + Prettier
- [ ] Setup Docker Compose for local Postgres

**Deliverable:** Running NestJS app with Postgres connection, Swagger UI, and base entity.

---

## Phase 1 — Application Registry

**Goal:** Allow client applications to register with this service and configure their mode.

### Entities
- `Application`

### Features
- `POST /apps` — Register a new application
- `GET /apps` — List all registered applications
- `GET /apps/:slug` — Get application details
- `PATCH /apps/:slug` — Update app config (name, mode, approval requirement)
- `DELETE /apps/:slug` — Soft delete an application
- App slug must be unique (used as identifier in all downstream modules)
- App generates an `appSecret` on registration (used by API gateways for inter-service auth)
- Mode: `STRICT` | `NON_STRICT`
- `requireApproval` boolean (only relevant in NON_STRICT)

**Deliverable:** Application registration CRUD with mode configuration.

---

## Phase 2 — Roles

**Goal:** Define roles per registered application.

### Entities
- `Role` (includes `parent_role_id` self-referencing FK for single-level inheritance)

### Features
- `POST /apps/:appSlug/roles` — Create a role for an app
- `GET /apps/:appSlug/roles` — List all roles for an app
- `GET /apps/:appSlug/roles/:roleId` — Get role details
- `PATCH /apps/:appSlug/roles/:roleId` — Update role
- `DELETE /apps/:appSlug/roles/:roleId` — Soft delete (only non-system roles)
- `PATCH /apps/:appSlug/roles/:roleId/parent/:parentRoleId` — Set parent role (inheritance)
- `DELETE /apps/:appSlug/roles/:roleId/parent` — Remove parent role
- Roles flagged as `isSystem = true` cannot be deleted
- Roles flagged as `isDefault = true` are auto-assigned to new users of that app

**Deliverable:** Full role CRUD per application, with system/default flags and inheritance.

---

## Phase 3 — Resources & Permissions

**Goal:** Define what can be accessed and what can be done to it.

### Entities
- `Resource`
- `PermissionAction` (ENUM or custom per app)
- `RoleResourcePermission` (junction: Role → Resource → Actions[])

### Features
- `POST /apps/:appSlug/resources` — Create a resource (e.g., `/reports`, `finance-module`)
- `GET /apps/:appSlug/resources` — List all resources
- `PATCH /apps/:appSlug/resources/:resourceId` — Update resource
- `DELETE /apps/:appSlug/resources/:resourceId` — Soft delete

- `POST /apps/:appSlug/roles/:roleId/resources/:resourceId/permissions` — Assign permissions
- `GET /apps/:appSlug/roles/:roleId/permissions` — View all role permissions (all resources)
- `PUT /apps/:appSlug/roles/:roleId/resources/:resourceId/permissions` — Update permissions
- `DELETE /apps/:appSlug/roles/:roleId/resources/:resourceId/permissions` — Revoke permissions

Permission actions stored as array of enum strings per role-resource pair:
`['CREATE', 'READ', 'UPDATE', 'DELETE', 'EXPORT', 'IMPORT']` + custom

**Deliverable:** Full resource CRUD and permission assignment to roles.

---

## Phase 4 — User-Role Assignment

**Goal:** Assign a single role per user per application (identified by UUID from the auth service).

### Entities
- `UserAppRole` (userId, appId, roleId — unique on `(user_id, app_id)`, one role per user per app)

### Features
- `POST /apps/:appSlug/users/:userId/role` — Assign a role to a user
- `GET /apps/:appSlug/users/:userId/role` — Get the user's current role in this app
- `PATCH /apps/:appSlug/users/:userId/role` — Change the user's role (logs old → new in audit)
- `DELETE /apps/:appSlug/users/:userId/role` — Remove the user's role
- `GET /apps/:appSlug/users/:userId/permissions` — Resolve and return effective permissions
  (walks role → parent role chain, applies overrides if NON_STRICT)

> **Note:** User identity (email, username) is NOT stored here. Only `userId` UUID from
> `nestjs-authentication-service`. Before any role assignment or change, the service fetches
> the latest identity snapshot of both the actor and the target from the auth service,
> then proceeds with the DB write and audit log.

**Deliverable:** User-role assignment (single role per app), effective permission resolution.

---

## Phase 5 — User Permission Overrides (NON_STRICT Mode)

**Goal:** Allow extending or restricting individual user permissions beyond their assigned role.

### Entities
- `UserPermissionOverride`

### Features
- `POST /apps/:appSlug/users/:userId/overrides` — Directly grant or revoke a permission override
  (requires: `resourceId`, `grantedActions[]`, `revokedActions[]`, `reason`, `expiresAt?`)
- `GET /apps/:appSlug/users/:userId/overrides` — List all active overrides for a user
- `DELETE /apps/:appSlug/users/:userId/overrides/:overrideId` — Remove an override

### Business Rules
- Blocked entirely if app mode is `STRICT` (returns 403 with reason)
- `grantedActions` and `revokedActions` can coexist
  (e.g., grant `EXPORT` but revoke `DELETE` even if the role has it)
- Overrides with `expiresAt` are auto-ignored after expiry (no cleanup needed, just filtered)
- Override resolution happens in the permission evaluation step
- Before writing the override, the service fetches identity snapshots of:
  - The **actor** (admin who is granting) — stored as `granted_by` + `granted_by_email`
  - The **target user** — stored in the linked audit log

**Deliverable:** Per-user permission override system, gated by app mode.

---

## Phase 6 — Approval Workflow (NON_STRICT + requireApproval)

**Goal:** Two-party request-review-approve flow for permission overrides.

### Entities
- `ApprovalRequest`

### Features
- `POST /apps/:appSlug/approvals` — Submit a permission request
  (requestor userId, resourceId, requestedActions[], reason)
- `GET /apps/:appSlug/approvals` — List all requests (filterable by status, userId)
- `GET /apps/:appSlug/approvals/:requestId` — Get request details
- `PATCH /apps/:appSlug/approvals/:requestId/approve` — Approve and auto-create override
- `PATCH /apps/:appSlug/approvals/:requestId/reject` — Reject with note

### Business Rules
- Only active in `NON_STRICT` mode with `requireApproval = true`
- Two parties are always involved and both are captured:
  - `requestor` — the user who submitted the approval request
  - `approver` — the admin who reviewed and approved or rejected it
- Flow order:
  1. Requestor submits → fetch requestor identity snapshot → save request record
  2. Approver reviews → fetch approver identity snapshot
  3. On approve: auto-create `UserPermissionOverride` with both party snapshots → audit log
  4. On reject: update request status + note → audit log (no override created)
- On approval, `UserPermissionOverride` is automatically created with `approval_id` linking back
- Reviewer identity is always captured regardless of approve or reject

**Deliverable:** Full two-party approval queue with approve/reject workflow.

---

## Phase 7 — Audit Logging

**Goal:** Immutable log of every authorization mutation, with full identity capture.

### Entities
- `AuditLog`

### Triggers (auto-logged via service hooks, always after identity fetch, before DB commit)
- User role assigned / changed / removed
- Permission override created / deleted
- Approval request submitted / approved / rejected
- Role permission updated
- App mode changed

### Features
- `GET /apps/:appSlug/audit-logs` — Query audit logs (filterable by actor, target user, action, date range)
- `GET /apps/:appSlug/users/:userId/audit-logs` — All logs related to a specific user

### Captured per entry
- `actorUserId` + `actorEmailSnapshot` — who performed the action (fetched from auth service)
- `targetUserId` + `targetEmailSnapshot` — who was affected (fetched from auth service)
- `action` (ENUM) — what happened
- `metadata` (JSONB) — old value, new value, requestor identity (for approval-based overrides)
- `createdAt`

> For approval-based overrides, the `metadata` JSONB also stores the requestor's userId and
> email snapshot so the full chain — requestor → approver → target — is traceable from one log entry.

**Deliverable:** Full audit trail with identity snapshots, read-only query endpoints.

---

## Phase 8 — Permission Evaluation & AuthZ Token

**Goal:** Give API gateways and consumers a way to check and receive authorization.

### Features

#### Evaluation Endpoint
- `POST /evaluate`
  - Body: `{ userId, appSlug, resource, action }`
  - Returns: `{ allowed: boolean, reason: string, resolvedRole: string }`
  - Resolves in order: User role → Role inheritance chain → Resource permissions → Overrides

#### AuthZ Token Generation
- `POST /tokens/generate`
  - Body: `{ userId, appSlug }`
  - Returns a signed JWT (RS256) containing:
    ```json
    {
      "sub": "<userId>",
      "appSlug": "<slug>",
      "role": "Teacher",
      "permissions": {
        "/reports": ["READ", "EXPORT"],
        "/students": ["READ", "UPDATE"]
      },
      "iat": "...",
      "exp": "..."
    }
    ```
  - Consumer services verify using the public key (exposed at `GET /tokens/public-key`)

**Deliverable:** Stateless permission checking and signed authorization tokens.

---

## Phase 9 — Hardening & Production Readiness

- [ ] Inter-service auth: validate `appSecret` header on all incoming requests
- [ ] Rate limiting per application (`@nestjs/throttler`)
- [ ] Request logging middleware
- [ ] Redis caching for resolved permissions (invalidated on role/override changes)
- [ ] Migration scripts (TypeORM migrations, not sync)
- [ ] API versioning (`/v1/...`)
- [ ] Full Swagger documentation with examples
- [ ] Docker image + docker-compose for full local stack (authn + authz + postgres + redis)
- [ ] Integration test suite (each module has E2E tests)
- [ ] Environment-specific configuration validation on startup

---

## Phase Summary Table

| Phase | Module                      | Depends On       | Status  |
|-------|-----------------------------|------------------|---------|
| 0     | Bootstrap & Structure       | —                | Planned |
| 1     | Application Registry        | 0                | Planned |
| 2     | Roles                       | 1                | Planned |
| 3     | Resources & Permissions     | 2                | Planned |
| 4     | User-Role Assignment        | 3                | Planned |
| 5     | User Permission Overrides   | 4                | Planned |
| 6     | Approval Workflow           | 5                | Planned |
| 7     | Audit Logging               | 4, 5, 6          | Planned |
| 8     | Evaluation & AuthZ Token    | 4, 5             | Planned |
| 9     | Hardening & Production      | All              | Planned |
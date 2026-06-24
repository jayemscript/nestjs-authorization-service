# ARCHITECTURE.md — nestjs-authorization-service

---

## 1. System Context

```
 ┌─────────────────────────────────────────────────────────────────────┐
 │                        DISTRIBUTED SYSTEM                           │
 │                                                                     │
 │  ┌─────────────┐     ┌─────────────┐     ┌──────────────────────┐  │
 │  │  Web App A  │     │  Web App B  │     │   Mobile / API App   │  │
 │  └──────┬──────┘     └──────┬──────┘     └──────────┬───────────┘  │
 │         │                  │                        │              │
 │         └──────────────────┼────────────────────────┘              │
 │                            │                                       │
 │                            ▼                                       │
 │                 ┌─────────────────────┐                            │
 │                 │     API Gateway     │                            │
 │                 │                     │                            │
 │                 │  1. Verify JWT      │ ◄── from authn-service     │
 │                 │  2. Call /evaluate  │ ◄── from authz-service     │
 │                 │  3. Route request   │                            │
 │                 └──────────┬──────────┘                            │
 │                            │                                       │
 │              ┌─────────────┴──────────────┐                        │
 │              │                            │                        │
 │              ▼                            ▼                        │
 │  ┌───────────────────────┐   ┌────────────────────────────────┐    │
 │  │  nestjs-authn-service │   │  nestjs-authorization-service  │    │
 │  │                       │   │                                │    │
 │  │  - User identity      │   │  - Roles per app               │    │
 │  │  - Login / Logout     │   │  - Resources & Permissions     │    │
 │  │  - JWT (AuthN)        │   │  - STRICT / NON_STRICT mode    │    │
 │  │  - Password mgmt      │   │  - Overrides & Approvals       │    │
 │  │  - Sessions           │   │  - Audit Logs                  │    │
 │  │                       │   │  - AuthZ Token (JWT RS256)     │    │
 │  └───────────┬───────────┘   └────────────────┬───────────────┘    │
 │              │                                │                    │
 │              ▼                                ▼                    │
 │        ┌──────────┐                    ┌──────────────┐            │
 │        │ Postgres │                    │   Postgres   │            │
 │        │ (AuthN)  │                    │   (AuthZ)    │            │
 │        └──────────┘                    └──────────────┘            │
 └─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Entity Relationship Diagram

### 2.1 Entity Overview

```
 applications
      │
      ├──► roles
      │       │
      │       ├──► role_inheritance (self-referencing)
      │       └──► role_resource_permissions
      │                    │
      ├──► resources ──────┘
      │
      ├──► user_app_roles
      │       │
      │       └── references userId from authn-service
      │
      ├──► user_permission_overrides
      │
      ├──► approval_requests
      │       │
      │       └──► (on approve) → creates user_permission_overrides
      │
      └──► audit_logs
```

---

### 2.2 Entity Tables

#### `applications`

| Column           | Type          | Constraints         | Description                             |
|------------------|---------------|---------------------|-----------------------------------------|
| id               | UUID          | PK, default uuid()  | Primary key                             |
| name             | VARCHAR(255)  | NOT NULL            | Display name                            |
| slug             | VARCHAR(100)  | UNIQUE, NOT NULL    | Machine-readable identifier             |
| mode             | ENUM          | NOT NULL            | `STRICT` \| `NON_STRICT`               |
| require_approval | BOOLEAN       | DEFAULT false       | NON_STRICT only: needs approval flow    |
| app_secret       | VARCHAR(500)  | NOT NULL            | Hashed secret for inter-service auth    |
| is_active        | BOOLEAN       | DEFAULT true        |                                         |
| created_at       | TIMESTAMP     | NOT NULL            |                                         |
| updated_at       | TIMESTAMP     | NOT NULL            |                                         |
| deleted_at       | TIMESTAMP     | NULLABLE            | Soft delete                             |

---

#### `roles`

| Column      | Type         | Constraints          | Description                              |
|-------------|--------------|----------------------|------------------------------------------|
| id          | UUID         | PK                   |                                          |
| app_id      | UUID         | FK → applications    |                                          |
| name        | VARCHAR(100) | NOT NULL             | e.g., "Admin", "Teacher", "Dean"         |
| description | TEXT         | NULLABLE             |                                          |
| is_system   | BOOLEAN      | DEFAULT false        | Cannot be deleted if true                |
| is_default  | BOOLEAN      | DEFAULT false        | Auto-assigned to new users in this app   |
| created_at  | TIMESTAMP    | NOT NULL             |                                          |
| updated_at  | TIMESTAMP    | NOT NULL             |                                          |
| deleted_at  | TIMESTAMP    | NULLABLE             |                                          |

Unique constraint: `(app_id, name)`

---

#### `role_inheritance`

| Column         | Type | Constraints     | Description                           |
|----------------|------|-----------------|---------------------------------------|
| child_role_id  | UUID | FK → roles      | The role that inherits                |
| parent_role_id | UUID | FK → roles      | The role being inherited from         |

PK: `(child_role_id, parent_role_id)`
> Dean extends Teacher → Dean inherits Teacher's permissions automatically

---

#### `resources`

| Column      | Type         | Constraints         | Description                            |
|-------------|--------------|---------------------|----------------------------------------|
| id          | UUID         | PK                  |                                        |
| app_id      | UUID         | FK → applications   |                                        |
| name        | VARCHAR(100) | NOT NULL            | e.g., "Finance Reports"                |
| slug        | VARCHAR(200) | NOT NULL            | e.g., "/reports/finance"               |
| description | TEXT         | NULLABLE            |                                        |
| created_at  | TIMESTAMP    | NOT NULL            |                                        |
| updated_at  | TIMESTAMP    | NOT NULL            |                                        |
| deleted_at  | TIMESTAMP    | NULLABLE            |                                        |

Unique constraint: `(app_id, slug)`

---

#### `role_resource_permissions`

| Column      | Type           | Constraints       | Description                                      |
|-------------|----------------|-------------------|--------------------------------------------------|
| id          | UUID           | PK                |                                                  |
| role_id     | UUID           | FK → roles        |                                                  |
| resource_id | UUID           | FK → resources    |                                                  |
| actions     | VARCHAR[]      | NOT NULL          | e.g., `{READ, EXPORT}` stored as PG array        |
| created_at  | TIMESTAMP      | NOT NULL          |                                                  |
| updated_at  | TIMESTAMP      | NOT NULL          |                                                  |

Unique constraint: `(role_id, resource_id)`

Valid action values: `CREATE | READ | UPDATE | DELETE | EXPORT | IMPORT` + custom per app

---

#### `user_app_roles`

| Column      | Type      | Constraints         | Description                                   |
|-------------|-----------|---------------------|-----------------------------------------------|
| id          | UUID      | PK                  |                                               |
| user_id     | UUID      | NOT NULL            | References userId from authn-service          |
| app_id      | UUID      | FK → applications   |                                               |
| role_id     | UUID      | FK → roles          |                                               |
| assigned_by | UUID      | NULLABLE            | userId of who assigned this (admin action)    |
| assigned_at | TIMESTAMP | NOT NULL            |                                               |
| revoked_at  | TIMESTAMP | NULLABLE            | Soft revoke                                   |

Unique constraint: `(user_id, app_id, role_id)` (a user can't have the same role twice)

---

#### `user_permission_overrides`

| Column            | Type         | Constraints        | Description                                  |
|-------------------|--------------|--------------------|----------------------------------------------|
| id                | UUID         | PK                 |                                              |
| user_id           | UUID         | NOT NULL           | Target user from authn-service               |
| app_id            | UUID         | FK → applications  |                                              |
| resource_id       | UUID         | FK → resources     |                                              |
| granted_actions   | VARCHAR[]    | NULLABLE           | Actions explicitly granted beyond role       |
| revoked_actions   | VARCHAR[]    | NULLABLE           | Actions explicitly removed from role         |
| reason            | TEXT         | NOT NULL           | Why was this override created                |
| granted_by        | UUID         | NOT NULL           | userId who created this override             |
| granted_by_email  | VARCHAR(255) | NOT NULL           | Email snapshot at time of grant              |
| approved_by       | UUID         | NULLABLE           | If approval flow was used                    |
| approved_by_email | VARCHAR(255) | NULLABLE           | Email snapshot at approval time              |
| approval_id       | UUID         | FK → approval_requests, NULLABLE |                             |
| expires_at        | TIMESTAMP    | NULLABLE           | Auto-expires if set                          |
| status            | ENUM         | NOT NULL           | `ACTIVE` \| `EXPIRED` \| `REVOKED`          |
| created_at        | TIMESTAMP    | NOT NULL           |                                              |
| updated_at        | TIMESTAMP    | NOT NULL           |                                              |

> Only active in NON_STRICT mode. Service blocks creation if app is STRICT.

---

#### `approval_requests`

| Column              | Type         | Constraints        | Description                              |
|---------------------|--------------|--------------------|------------------------------------------|
| id                  | UUID         | PK                 |                                          |
| app_id              | UUID         | FK → applications  |                                          |
| requester_user_id   | UUID         | NOT NULL           | Who is requesting                        |
| target_user_id      | UUID         | NOT NULL           | Who the permission is for (often same)   |
| resource_id         | UUID         | FK → resources     |                                          |
| requested_actions   | VARCHAR[]    | NOT NULL           | What actions are being requested         |
| request_reason      | TEXT         | NOT NULL           |                                          |
| status              | ENUM         | NOT NULL           | `PENDING` \| `APPROVED` \| `REJECTED`   |
| reviewed_by         | UUID         | NULLABLE           | Admin who reviewed                       |
| reviewed_by_email   | VARCHAR(255) | NULLABLE           | Email snapshot                           |
| review_note         | TEXT         | NULLABLE           | Rejection reason or approval note        |
| reviewed_at         | TIMESTAMP    | NULLABLE           |                                          |
| created_at          | TIMESTAMP    | NOT NULL           |                                          |
| updated_at          | TIMESTAMP    | NOT NULL           |                                          |

---

#### `audit_logs`

| Column              | Type         | Constraints        | Description                                 |
|---------------------|--------------|--------------------|---------------------------------------------|
| id                  | UUID         | PK                 |                                             |
| app_id              | UUID         | FK → applications  |                                             |
| actor_user_id       | UUID         | NOT NULL           | Who performed the action                    |
| actor_email         | VARCHAR(255) | NOT NULL           | Email snapshot at log time                  |
| target_user_id      | UUID         | NULLABLE           | Affected user (if applicable)               |
| target_email        | VARCHAR(255) | NULLABLE           | Email snapshot                              |
| action              | ENUM         | NOT NULL           | See action types below                      |
| entity_type         | VARCHAR(100) | NOT NULL           | e.g., `role`, `override`, `approval`        |
| entity_id           | UUID         | NULLABLE           | ID of the affected entity                   |
| metadata            | JSONB        | NULLABLE           | Old value, new value, contextual details    |
| ip_address          | VARCHAR(50)  | NULLABLE           |                                             |
| created_at          | TIMESTAMP    | NOT NULL           |                                             |

Audit action ENUM values:
```
ROLE_CREATED          ROLE_UPDATED          ROLE_DELETED
ROLE_ASSIGNED         ROLE_REVOKED
PERMISSION_SET        PERMISSION_UPDATED    PERMISSION_REMOVED
OVERRIDE_CREATED      OVERRIDE_REVOKED
APPROVAL_REQUESTED    APPROVAL_APPROVED     APPROVAL_REJECTED
APP_MODE_CHANGED
```

---

## 3. Permission Resolution Algorithm

When `GET /apps/:appSlug/users/:userId/permissions` or `POST /evaluate` is called:

```
Step 1: Fetch all active roles for (userId, appId)
        SELECT * FROM user_app_roles
        WHERE user_id = ? AND app_id = ? AND revoked_at IS NULL

Step 2: For each role, fetch role_resource_permissions
        Include inherited parent roles recursively (role_inheritance)

Step 3: Merge all permissions by resource (union of actions)
        /reports  → [READ, EXPORT]          (from Teacher role)
        /students → [READ, UPDATE, CREATE]   (from Teacher role)
        /finance  → [READ]                   (inherited from Dean → Teacher)

Step 4: If app mode = NON_STRICT, apply user_permission_overrides
        - granted_actions are ADDED on top
        - revoked_actions are REMOVED even if role grants them
        - Skip overrides where expires_at < NOW()

Step 5: Return resolved effective permission map
        {
          "/reports":  ["READ", "EXPORT", "IMPORT"],  ← IMPORT added by override
          "/students": ["READ", "UPDATE"],             ← CREATE revoked by override
          "/finance":  ["READ"]
        }

Step 6: If called via /evaluate with a specific resource + action:
        Return { allowed: true | false, reason: "role:Teacher" | "override:granted" | "no-access" }
```

---

## 4. STRICT vs NON_STRICT Flow

### STRICT Mode Flow

```
 User Request
      │
      ▼
 API Gateway → POST /evaluate
      │         { userId, appSlug, resource, action }
      │
      ▼
 Fetch user roles (user_app_roles)
      │
      ▼
 Fetch role permissions (role_resource_permissions)
      │
      ▼
 Check if action is in role's permission set
      │
      ├── YES → { allowed: true, reason: "role:RoleName" }
      │
      └── NO  → { allowed: false, reason: "role:RoleName has no access" }

 NOTE: No overrides are checked in STRICT mode.
       If permission is not in the role, it's denied. Period.
```

### NON_STRICT Mode Flow (No Approval Required)

```
 Admin Panel → POST /apps/:appSlug/users/:userId/overrides
      │         { resourceId, grantedActions, revokedActions, reason }
      │
      ▼
 Validate app is NON_STRICT (403 if STRICT)
      │
      ▼
 Create user_permission_overrides record
      │
      ▼
 Write audit_log:
      OVERRIDE_CREATED
      actorUserId, actorEmail (fetched from authn-service)
      targetUserId, targetEmail
      metadata: { resource, grantedActions, revokedActions, reason }
      │
      ▼
 Next /evaluate call will include override in resolution
```

### NON_STRICT Mode Flow (With Approval Required)

```
 User / Admin → POST /apps/:appSlug/approvals
      │          { targetUserId, resourceId, requestedActions, reason }
      │
      ▼
 Validate app is NON_STRICT + requireApproval = true
      │
      ▼
 Create approval_requests record  [status = PENDING]
      │
      ▼
 Write audit_log: APPROVAL_REQUESTED
      │
      ▼
 Reviewer → GET /apps/:appSlug/approvals   (see pending queue)
      │
      ├── APPROVE: PATCH /apps/:appSlug/approvals/:id/approve
      │      │
      │      ▼
      │   Auto-create user_permission_overrides (status = ACTIVE)
      │   Update approval_requests (status = APPROVED, reviewed_by, reviewed_at)
      │   Write audit_log: APPROVAL_APPROVED
      │
      └── REJECT: PATCH /apps/:appSlug/approvals/:id/reject  { note }
             │
             ▼
          Update approval_requests (status = REJECTED, review_note)
          Write audit_log: APPROVAL_REJECTED
          No override created
```

---

## 5. AuthZ Token Generation Flow

```
 Consumer Service / API Gateway
      │
      │  POST /tokens/generate
      │  Headers: { X-App-Secret: <hashed-secret> }
      │  Body:    { userId: "uuid", appSlug: "school-app" }
      │
      ▼
 authz-service validates X-App-Secret against applications.app_secret
      │
      ▼
 Run permission resolution algorithm (Steps 1–5 above)
      │
      ▼
 Sign JWT using RS256 private key:

 Header:  { alg: "RS256", typ: "JWT" }
 Payload: {
             sub:  "user-uuid",
             appSlug: "school-app",
             roles: ["Teacher", "Adviser"],
             permissions: {
               "/reports":   ["READ", "EXPORT"],
               "/students":  ["READ", "UPDATE"],
               "/finance":   ["READ"]
             },
             iat: <now>,
             exp: <now + 15min>
           }

      │
      ▼
 Return: { token: "eyJ...", expiresAt: "..." }

      │
      ▼
 Consumer caches token and attaches it to downstream requests.
 Any service can verify signature offline using:

      GET /tokens/public-key  → returns RSA public key (PEM format)
```

---

## 6. Inter-Service Communication

```
 nestjs-authorization-service communicates with nestjs-authentication-service
 only to fetch user identity snapshots for audit logs and override records.

 Internal call (server-to-server):
      GET <authn-service>/internal/users/:userId
      Headers: { X-Internal-Secret: <shared-secret> }

      Response: { id, email, username, displayName }

 This email is captured at the time of the action and stored as a snapshot.
 If the user later changes their email, the audit log still reflects what it was.
```

---

## 7. Module Dependency Graph

```
 ┌────────────┐
 │  AppModule │
 └─────┬──────┘
       │
       ├─► ApplicationsModule  (Phase 1)
       │
       ├─► RolesModule ──────────────────► ApplicationsModule
       │
       ├─► ResourcesModule ──────────────► ApplicationsModule
       │
       ├─► PermissionsModule ────────────► RolesModule + ResourcesModule
       │
       ├─► UserRolesModule ──────────────► RolesModule + ApplicationsModule
       │
       ├─► OverridesModule ──────────────► UserRolesModule + ResourcesModule
       │        └─ gated: NON_STRICT only
       │
       ├─► ApprovalsModule ──────────────► OverridesModule
       │        └─ gated: NON_STRICT + requireApproval only
       │
       ├─► AuditModule ──────────────────► (subscribed to all above via events)
       │
       ├─► EvaluateModule ───────────────► UserRolesModule + OverridesModule
       │
       └─► TokensModule ─────────────────► EvaluateModule
```

---

## 8. API Endpoint Summary

```
APPLICATIONS
  POST   /v1/apps
  GET    /v1/apps
  GET    /v1/apps/:slug
  PATCH  /v1/apps/:slug
  DELETE /v1/apps/:slug

ROLES
  POST   /v1/apps/:slug/roles
  GET    /v1/apps/:slug/roles
  GET    /v1/apps/:slug/roles/:roleId
  PATCH  /v1/apps/:slug/roles/:roleId
  DELETE /v1/apps/:slug/roles/:roleId
  POST   /v1/apps/:slug/roles/:roleId/extend/:parentRoleId
  DELETE /v1/apps/:slug/roles/:roleId/parent/:parentRoleId

RESOURCES
  POST   /v1/apps/:slug/resources
  GET    /v1/apps/:slug/resources
  PATCH  /v1/apps/:slug/resources/:resourceId
  DELETE /v1/apps/:slug/resources/:resourceId

ROLE PERMISSIONS
  POST   /v1/apps/:slug/roles/:roleId/resources/:resourceId/permissions
  GET    /v1/apps/:slug/roles/:roleId/permissions
  PUT    /v1/apps/:slug/roles/:roleId/resources/:resourceId/permissions
  DELETE /v1/apps/:slug/roles/:roleId/resources/:resourceId/permissions

USER ROLES
  POST   /v1/apps/:slug/users/:userId/roles
  GET    /v1/apps/:slug/users/:userId/roles
  DELETE /v1/apps/:slug/users/:userId/roles/:roleId
  GET    /v1/apps/:slug/users/:userId/permissions   ← resolved effective permissions

OVERRIDES (NON_STRICT only)
  POST   /v1/apps/:slug/users/:userId/overrides
  GET    /v1/apps/:slug/users/:userId/overrides
  DELETE /v1/apps/:slug/users/:userId/overrides/:overrideId

APPROVALS (NON_STRICT + requireApproval only)
  POST   /v1/apps/:slug/approvals
  GET    /v1/apps/:slug/approvals
  GET    /v1/apps/:slug/approvals/:approvalId
  PATCH  /v1/apps/:slug/approvals/:approvalId/approve
  PATCH  /v1/apps/:slug/approvals/:approvalId/reject

AUDIT LOGS
  GET    /v1/apps/:slug/audit-logs
  GET    /v1/apps/:slug/users/:userId/audit-logs

EVALUATE
  POST   /v1/evaluate

TOKENS
  POST   /v1/tokens/generate
  GET    /v1/tokens/public-key
```

---

## 9. Security Model

| Concern              | Strategy                                                          |
|----------------------|-------------------------------------------------------------------|
| Inter-service auth   | `X-App-Secret` header (hashed with bcrypt, per app)              |
| AuthZ token signing  | RS256 asymmetric JWT (private key signs, public key verifies)     |
| Token expiry         | Short-lived (15 min), consumer must refresh                       |
| Audit immutability   | `audit_logs` table has no UPDATE or DELETE allowed via API        |
| STRICT enforcement   | Override and approval endpoints return 403 if app.mode = STRICT   |
| Soft deletes only    | All entity deletes use `deleted_at` (TypeORM soft-remove)         |
| Email snapshot       | Auth service email captured at action time, not joined at query   |
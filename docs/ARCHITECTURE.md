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
      ├──► roles (parent_role_id → self-referencing for inheritance)
      │       │
      │       └──► role_resource_permissions
      │                    │
      ├──► resources ──────┘
      │
      ├──► user_app_role
      │       │
      │       └── references userId from authn-service
      │
      ├──► user_permission_overrides
      │       │
      │       └── approval_id (optional) → approval_requests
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

| Column         | Type         | Constraints          | Description                                      |
|----------------|--------------|----------------------|--------------------------------------------------|
| id             | UUID         | PK                   |                                                  |
| app_id         | UUID         | FK → applications    |                                                  |
| name           | VARCHAR(100) | NOT NULL             | e.g., "Admin", "Teacher", "Dean"                 |
| description    | TEXT         | NULLABLE             |                                                  |
| parent_role_id | UUID         | FK → roles, NULLABLE | Inherits all permissions from this role          |
| is_system      | BOOLEAN      | DEFAULT false        | Cannot be deleted if true                        |
| is_default     | BOOLEAN      | DEFAULT false        | Auto-assigned to new users in this app           |
| created_at     | TIMESTAMP    | NOT NULL             |                                                  |
| updated_at     | TIMESTAMP    | NOT NULL             |                                                  |
| deleted_at     | TIMESTAMP    | NULLABLE             |                                                  |

Unique constraint: `(app_id, name)`

> Dean.parent_role_id → Teacher: Dean inherits Teacher's permissions automatically.
> Only one level of parent is stored per role; resolution walks the full chain at query time.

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

#### `user_app_role`

| Column      | Type      | Constraints         | Description                                       |
|-------------|-----------|---------------------|---------------------------------------------------|
| id          | UUID      | PK                  |                                                   |
| user_id     | UUID      | NOT NULL            | References userId from authn-service              |
| app_id      | UUID      | FK → applications   |                                                   |
| role_id     | UUID      | FK → roles          |                                                   |
| assigned_by | UUID      | NULLABLE            | userId of who assigned/changed this role          |
| assigned_at | TIMESTAMP | NOT NULL            |                                                   |

Unique constraint: `(user_id, app_id)` — one role per user per app, enforced at DB level.

> To change a user's role: UPDATE role_id in place (not insert a new row).
> The old role is captured in the audit log before the update is committed.

---

#### `user_permission_overrides`

| Column            | Type         | Constraints                      | Description                                  |
|-------------------|--------------|----------------------------------|----------------------------------------------|
| id                | UUID         | PK                               |                                              |
| user_id           | UUID         | NOT NULL                         | Target user from authn-service               |
| app_id            | UUID         | FK → applications                |                                              |
| resource_id       | UUID         | FK → resources                   |                                              |
| granted_actions   | VARCHAR[]    | NULLABLE                         | Actions explicitly granted beyond role       |
| revoked_actions   | VARCHAR[]    | NULLABLE                         | Actions explicitly removed from role         |
| reason            | TEXT         | NOT NULL                         | Why was this override created                |
| granted_by        | UUID         | NOT NULL                         | userId who created this override             |
| granted_by_email  | VARCHAR(255) | NOT NULL                         | Email snapshot at time of grant              |
| approved_by       | UUID         | NULLABLE                         | userId of approver (if approval flow used)   |
| approved_by_email | VARCHAR(255) | NULLABLE                         | Email snapshot of approver                   |
| approval_id       | UUID         | FK → approval_requests, NULLABLE | Links back to the originating request        |
| expires_at        | TIMESTAMP    | NULLABLE                         | Auto-expires if set                          |
| status            | ENUM         | NOT NULL                         | `ACTIVE` \| `EXPIRED` \| `REVOKED`          |
| created_at        | TIMESTAMP    | NOT NULL                         |                                              |
| updated_at        | TIMESTAMP    | NOT NULL                         |                                              |

> Only active in NON_STRICT mode. Service returns 403 if app is STRICT.
> For direct grants (no approval): `granted_by` = admin, `approved_by` = null.
> For approval-based grants: `granted_by` = approver, `approved_by` = approver, `approval_id` set.

---

#### `approval_requests`

| Column              | Type         | Constraints        | Description                              |
|---------------------|--------------|--------------------|------------------------------------------|
| id                  | UUID         | PK                 |                                          |
| app_id              | UUID         | FK → applications  |                                          |
| requester_user_id   | UUID         | NOT NULL           | Who submitted the request                |
| requester_email     | VARCHAR(255) | NOT NULL           | Email snapshot at time of submission     |
| target_user_id      | UUID         | NOT NULL           | Who the permission is for (often same)   |
| target_email        | VARCHAR(255) | NOT NULL           | Email snapshot at time of submission     |
| resource_id         | UUID         | FK → resources     |                                          |
| requested_actions   | VARCHAR[]    | NOT NULL           | What actions are being requested         |
| request_reason      | TEXT         | NOT NULL           |                                          |
| status              | ENUM         | NOT NULL           | `PENDING` \| `APPROVED` \| `REJECTED`   |
| reviewed_by         | UUID         | NULLABLE           | userId of admin who reviewed             |
| reviewed_by_email   | VARCHAR(255) | NULLABLE           | Email snapshot at time of review         |
| review_note         | TEXT         | NULLABLE           | Rejection reason or approval note        |
| reviewed_at         | TIMESTAMP    | NULLABLE           |                                          |
| created_at          | TIMESTAMP    | NOT NULL           |                                          |
| updated_at          | TIMESTAMP    | NOT NULL           |                                          |

> `requester_email` and `target_email` are fetched from authn-service at submission time.
> `reviewed_by_email` is fetched from authn-service at review time.

---

#### `audit_logs`

| Column              | Type         | Constraints        | Description                                 |
|---------------------|--------------|--------------------|---------------------------------------------|
| id                  | UUID         | PK                 |                                             |
| app_id              | UUID         | FK → applications  |                                             |
| actor_user_id       | UUID         | NOT NULL           | Who performed the action                    |
| actor_email         | VARCHAR(255) | NOT NULL           | Email snapshot fetched before write         |
| target_user_id      | UUID         | NULLABLE           | Affected user (if applicable)               |
| target_email        | VARCHAR(255) | NULLABLE           | Email snapshot fetched before write         |
| action              | ENUM         | NOT NULL           | See action types below                      |
| entity_type         | VARCHAR(100) | NOT NULL           | e.g., `role`, `override`, `approval`        |
| entity_id           | UUID         | NULLABLE           | ID of the affected entity                   |
| metadata            | JSONB        | NULLABLE           | Old value, new value, requestor info, etc.  |
| ip_address          | VARCHAR(50)  | NULLABLE           |                                             |
| created_at          | TIMESTAMP    | NOT NULL           |                                             |

> For approval-based overrides, `metadata` includes the requestor's userId and email snapshot
> so the full chain (requestor → approver → target) is readable from a single log entry.

Audit action ENUM values:
```
ROLE_CREATED          ROLE_UPDATED          ROLE_DELETED
ROLE_ASSIGNED         ROLE_CHANGED          ROLE_REMOVED
PERMISSION_SET        PERMISSION_UPDATED    PERMISSION_REMOVED
OVERRIDE_CREATED      OVERRIDE_REVOKED
APPROVAL_REQUESTED    APPROVAL_APPROVED     APPROVAL_REJECTED
APP_MODE_CHANGED
```

---

## 3. Permission Resolution Algorithm

When `GET /apps/:appSlug/users/:userId/permissions` or `POST /evaluate` is called:

```
Step 1: Fetch the user's single assigned role for (userId, appId)
        SELECT * FROM user_app_role
        WHERE user_id = ? AND app_id = ?

Step 2: Walk the role's parent chain via parent_role_id until null
        e.g., Dean → Teacher → null
        Collect role_resource_permissions for each role in the chain

Step 3: Merge permissions by resource (child role wins on conflict)
        /reports  → [READ, EXPORT]          (from Teacher, inherited by Dean)
        /students → [READ, UPDATE, CREATE]   (from Teacher, inherited by Dean)
        /finance  → [READ, EXPORT]           (Dean's own permissions on this resource)

Step 4: If app mode = NON_STRICT, apply user_permission_overrides
        - granted_actions are ADDED on top of the merged role permissions
        - revoked_actions are REMOVED even if the role chain grants them
        - Skip overrides where expires_at < NOW() or status != ACTIVE

Step 5: Return resolved effective permission map
        {
          "/reports":  ["READ", "EXPORT", "IMPORT"],  ← IMPORT added by override
          "/students": ["READ", "UPDATE"],             ← CREATE revoked by override
          "/finance":  ["READ", "EXPORT"]              ← unchanged from role chain
        }

Step 6: If called via /evaluate with a specific resource + action:
        Return { allowed: true | false, reason: "role:Teacher" | "override:granted" | "no-access" }
```

---

## 4. Fetch-Before-Mutate Pattern

Every operation that writes to the database and involves a user identity must follow this order:

```
 Incoming request (assign role / create override / approve / reject)
      │
      ▼
 Validate request payload and app mode
      │
      ▼
 Fetch identity snapshot(s) from authn-service
      │   GET <authn-service>/internal/users/:userId
      │   Headers: { X-Internal-Secret: <shared-secret> }
      │
      │   For role assignment:   fetch actor + target
      │   For direct override:   fetch actor (granter) + target user
      │   For approval submit:   fetch requestor + target user
      │   For approval review:   fetch approver (reviewer)
      │
      ▼
 Write to database (override / approval / role record)
      │
      ▼
 Write audit_log with all captured email snapshots
      │
      ▼
 Return response
```

> Identity snapshots are stored as plain text columns (e.g., `actor_email`, `granted_by_email`).
> They are never foreign keys back to the auth service. If a user changes their email later,
> all historical records remain accurate — they reflect what the email was at the time of the action.

---

## 5. STRICT vs NON_STRICT Flow

### STRICT Mode Flow

```
 User Request
      │
      ▼
 API Gateway → POST /evaluate
      │         { userId, appSlug, resource, action }
      │
      ▼
 Fetch user's assigned role (user_app_role)
      │
      ▼
 Walk role inheritance chain, collect permissions
      │
      ▼
 Check if action is in resolved permission set
      │
      ├── YES → { allowed: true, reason: "role:RoleName" }
      │
      └── NO  → { allowed: false, reason: "role:RoleName has no access" }

 NOTE: No overrides are checked in STRICT mode.
       If permission is not in the role chain, it is denied. Period.
```

### NON_STRICT Mode Flow — Direct Grant (No Approval)

```
 Admin → POST /apps/:appSlug/users/:userId/overrides
      │   { resourceId, grantedActions, revokedActions, reason }
      │
      ▼
 Validate app is NON_STRICT (403 if STRICT)
      │
      ▼
 Fetch identity snapshots:
      actor (admin granting) → granted_by + granted_by_email
      target (user receiving) → stored in audit log
      │
      ▼
 Create user_permission_overrides record
      │
      ▼
 Write audit_log:
      action:      OVERRIDE_CREATED
      actor:       admin userId + email snapshot
      target:      target userId + email snapshot
      metadata:    { resource, grantedActions, revokedActions, reason }
      │
      ▼
 Next /evaluate call includes override in resolution
```

### NON_STRICT Mode Flow — With Approval Required

```
 Requestor → POST /apps/:appSlug/approvals
      │        { targetUserId, resourceId, requestedActions, reason }
      │
      ▼
 Validate app is NON_STRICT + requireApproval = true
      │
      ▼
 Fetch identity snapshots:
      requestor → requester_user_id + requester_email
      target    → target_user_id + target_email
      │
      ▼
 Create approval_requests record  [status = PENDING]
      │
      ▼
 Write audit_log: APPROVAL_REQUESTED
      actor: requestor, target: target user
      │
      ▼
 Approver → GET /apps/:appSlug/approvals   (review pending queue)
      │
      ├── APPROVE: PATCH /apps/:appSlug/approvals/:id/approve
      │      │
      │      ▼
      │   Fetch approver identity snapshot → reviewed_by + reviewed_by_email
      │      │
      │      ▼
      │   Auto-create user_permission_overrides:
      │       granted_by       = approver userId
      │       granted_by_email = approver email snapshot
      │       approved_by      = approver userId
      │       approval_id      = this approval_requests.id
      │      │
      │      ▼
      │   Update approval_requests (status = APPROVED, reviewed_by, reviewed_at)
      │   Write audit_log: APPROVAL_APPROVED
      │       actor:    approver userId + email
      │       target:   target userId + email
      │       metadata: { requestorUserId, requestorEmail, resource, grantedActions }
      │
      └── REJECT: PATCH /apps/:appSlug/approvals/:id/reject  { note }
             │
             ▼
          Fetch approver identity snapshot
             │
             ▼
          Update approval_requests (status = REJECTED, review_note, reviewed_by)
          Write audit_log: APPROVAL_REJECTED
              actor:    approver userId + email
              target:   target userId + email
              metadata: { requestorUserId, requestorEmail, review_note }
          No override created
```

---

## 6. AuthZ Token Generation Flow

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
 Run permission resolution algorithm (Steps 1–5 from Section 3)
      │
      ▼
 Sign JWT using RS256 private key:

 Header:  { alg: "RS256", typ: "JWT" }
 Payload: {
             sub:     "user-uuid",
             appSlug: "school-app",
             role:    "Teacher",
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
 Any service can verify the signature offline using:

      GET /tokens/public-key  → returns RSA public key (PEM format)
```

---

## 7. Inter-Service Communication

```
 nestjs-authorization-service calls nestjs-authentication-service
 ONLY to fetch user identity snapshots before writing any mutation.

 It never calls the auth service for reads (evaluation, token generation)
 — only for writes (assignments, overrides, approvals, audit logs).

 Internal call pattern:
      GET <authn-service>/internal/users/:userId
      Headers: { X-Internal-Secret: <shared-secret> }

      Response: { id, email, username, displayName }

 The X-Internal-Secret is a shared env variable between both services.
 The /internal/* routes on the auth service reject any request without it.

 Snapshots captured:
      actor_email         → who performed the action
      target_email        → who was affected
      requester_email     → who submitted an approval request
      reviewed_by_email   → who reviewed an approval
      granted_by_email    → who granted a direct override

 All snapshots are plain text stored at write time.
 If a user changes their email later, historical records remain accurate.
```

---

## 8. Module Dependency Graph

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
       ├─► UserRoleModule ───────────────► RolesModule + ApplicationsModule
       │
       ├─► OverridesModule ──────────────► UserRoleModule + ResourcesModule
       │        └─ gated: NON_STRICT only
       │
       ├─► ApprovalsModule ──────────────► OverridesModule
       │        └─ gated: NON_STRICT + requireApproval only
       │
       ├─► AuditModule ──────────────────► (subscribed to all above via events)
       │
       ├─► EvaluateModule ───────────────► UserRoleModule + OverridesModule
       │
       └─► TokensModule ─────────────────► EvaluateModule
```

---

## 9. API Endpoint Summary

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
  PATCH  /v1/apps/:slug/roles/:roleId/parent/:parentRoleId  ← set parent (inheritance)
  DELETE /v1/apps/:slug/roles/:roleId/parent               ← remove parent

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

USER ROLE
  POST   /v1/apps/:slug/users/:userId/role          ← assign role
  GET    /v1/apps/:slug/users/:userId/role          ← get current role
  PATCH  /v1/apps/:slug/users/:userId/role          ← change role (audit logged)
  DELETE /v1/apps/:slug/users/:userId/role          ← remove role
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

## 10. Security Model

| Concern              | Strategy                                                          |
|----------------------|-------------------------------------------------------------------|
| Inter-service auth   | `X-App-Secret` header (hashed with bcrypt, per app)              |
| Internal routes      | `X-Internal-Secret` header on authn-service `/internal/*` routes |
| AuthZ token signing  | RS256 asymmetric JWT (private key signs, public key verifies)     |
| Token expiry         | Short-lived (15 min), consumer must refresh                       |
| Audit immutability   | `audit_logs` table has no UPDATE or DELETE allowed via API        |
| STRICT enforcement   | Override and approval endpoints return 403 if app.mode = STRICT   |
| Soft deletes only    | All entity deletes use `deleted_at` (TypeORM soft-remove)         |
| Email snapshot       | Fetched from auth service before every write, never joined later  |
| Fetch-before-mutate  | No write proceeds without first resolving involved user identities|
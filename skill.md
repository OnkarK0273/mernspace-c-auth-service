---
name: production-backend-builder
description: >
  Build secure, maintainable TypeScript backend services using this repository's
  Express, PostgreSQL, TypeORM, layered architecture, and testing patterns as a
  reference. Use when creating a backend or extending an API with authentication,
  authorization, persistence, validation, migrations, tests, or deployment.
---

# Production Backend Builder

Use this skill to create or extend a production-oriented backend. This repository
is a reference for a layered TypeScript/Express/PostgreSQL auth service. Reuse its
clear separation of routes, controllers, services, entities, middleware, and
validators, but do not assume the current repository is a complete security
baseline. Apply the safeguards and corrections below to every new system.

## Core principles

- Start by understanding the existing project, conventions, deployment target,
  identity requirements, data sensitivity, and operational constraints. Ask
  before making consequential decisions that are not established by the code or
  request.
- Prefer the smallest design that meets the requirements. Keep HTTP concerns,
  business rules, persistence, and infrastructure concerns separately testable.
- Validate all untrusted input at the boundary, enforce authorization on every
  protected resource, and return explicit, stable API responses.
- Use database constraints and transactions to preserve invariants under
  concurrent requests; application checks alone are not sufficient.
- Treat credentials, tokens, personal data, and signing keys as sensitive.
  Never log secrets or include them in errors, fixtures, example configuration,
  or responses.
- Do not describe a system as production-ready solely because it builds or has
  passing happy-path tests. Verify security, failure paths, migrations,
  deployment configuration, observability, and recovery.

## Reference project at a glance

The reference service is Node.js + TypeScript + Express, PostgreSQL through
TypeORM, with an authentication service and tenant-aware user management.

| Concern | Reference location | Responsibility |
| --- | --- | --- |
| App composition | `src/app.ts` | Middleware, CORS, static assets, route mounting, final error handler |
| Process startup | `src/server.ts` | Initialize database before accepting requests |
| Runtime configuration | `src/config/index.ts` | Load environment-specific variables |
| Database connection | `src/config/data-source.ts` | TypeORM PostgreSQL DataSource, entities, migrations |
| Routes | `src/routes/` | Map HTTP method/path to middleware and controller |
| Controllers | `src/controllers/` | Translate HTTP input into service operations and responses |
| Domain/persistence services | `src/services/` | User, tenant, credential, and token operations |
| Entities and schema history | `src/entity/`, `src/migration/` | TypeORM models and versioned schema changes |
| Request validation | `src/validators/` | Express Validator rules for bodies and query parameters |
| Authentication/authorization | `src/middlewares/` | JWT validation, refresh-token checks, role access |
| Shared types/constants | `src/types/`, `src/constants/` | Request payloads, query shapes, role names |
| Integration tests | `tests/` | Supertest requests against the Express app and a test database |
| Container/CI | `docker/`, `.github/workflows/` | Image build and workflow configuration |

Current routes include registration, login, refresh, logout, and self-profile
under `/auth`; user CRUD under `/users`; and tenant CRUD under `/tenants`.
Authentication uses an RS256 access token validated against a JWKS endpoint, and
an HS256 refresh token whose token identifier is checked against persisted
refresh-token records.

## Architecture and request flow

Keep the dependency direction explicit:

1. `app.ts` configures framework middleware and mounts routers. It should not
   contain domain logic.
2. A route declares the HTTP contract and middleware order. Authenticate first,
   authorize next, validate input, then invoke a controller.
3. Middleware performs reusable cross-cutting work (authentication,
   authorization, request validation, request IDs, rate limits).
4. A controller extracts validated input, calls a service, and owns status codes
   and response serialization. It should not contain ORM query construction or
   business policy.
5. Services enforce domain rules and coordinate repositories, transactions,
   cryptographic operations, and external services. Make dependencies explicit
   and injectable where practical.
6. Entities model persistence and relations; migrations define the production
   schema evolution. Keep secrets and sensitive columns excluded from normal
   queries and response DTOs.
7. A single final error middleware maps known errors to safe API responses and
   logs unexpected errors with a correlation ID.

Avoid importing and instantiating repositories at route-module import time if it
prevents tests from constructing the app before database initialization. Prefer
an explicit composition/bootstrap layer that creates repositories and services
after configuration validation and injects them into route/controller factories.
Keep an app factory separate from the process entry point so tests can import the
app without opening a listening socket.

## Implementation workflow

For each new backend or feature:

1. **Inspect first.** Read package scripts, runtime versions, folder layout,
   existing route/service patterns, configuration, migrations, tests, and
   deployment files. Check the worktree and preserve unrelated user changes.
2. **State the contract.** Define actors, resources, authorization rules, input
   shape, status codes, response shape, pagination behavior, and error cases.
   For multi-tenant data, explicitly define tenant selection and isolation.
3. **Design the data model.** Add database-level uniqueness, foreign keys,
   nullability, indexes, and delete behavior. Decide transaction boundaries.
4. **Implement boundary-to-storage.** Add typed validation, route middleware,
   controller, service, repository/entity changes, and migration. Ensure each
   layer has one responsibility and errors reach the centralized handler.
5. **Add focused tests.** Cover success, malformed input, unauthenticated and
   unauthorized access, missing records, conflicts, tenant isolation, and
   relevant persistence invariants.
6. **Verify the exact change.** Run the smallest relevant tests, then the
   project's type-check/build and lint/format checks when available. Run
   migration validation and inspect the produced deployment artifact when
   deployment files change.
7. **Review production behavior.** Confirm startup fails clearly on invalid
   configuration, no secrets enter logs or responses, shutdown drains cleanly,
   and health/readiness behavior matches the platform.

Do not silently replace a failed operation with success-shaped output. Preserve
the original error as a cause where supported, log it safely, and return a
client-safe error.

## Configuration and process lifecycle

- Parse and validate environment variables once at startup with a schema.
  Required values must fail fast with a clear variable name, not a later
  `undefined`, non-null assertion, or malformed database connection.
- Keep secrets out of source control and container images. Supply them through a
  secret manager or deployment platform; commit only placeholders in `.env.example`.
- Separate development, test, and production configuration deliberately.
  Avoid loading a file based on implicit assumptions about the working
  directory or `NODE_ENV`.
- Configure bounded request body sizes, trusted proxy behavior, allowed CORS
  origins, security headers, and request timeouts explicitly.
- Initialize dependencies (database, caches, key clients) before listening.
  Handle startup failure by exiting non-zero; support `SIGTERM`/`SIGINT` graceful
  shutdown, stop accepting requests, close resources, and set a bounded shutdown
  timeout.
- Expose liveness and readiness endpoints separately. Readiness should reflect
  whether required dependencies are usable; do not make a liveness probe depend
  on every downstream service.
- Use structured logs to stdout/stderr in container deployments. Include a
  request/correlation ID, service name, route, outcome, and duration. Redact
  authorization headers, cookies, passwords, reset tokens, and sensitive PII.

## HTTP API and validation

- Validate path params, query params, headers, and request bodies before business
  logic. Reject unknown or disallowed fields where appropriate; do not mass
  assign raw `req.body` to an entity.
- Validate and normalize fields intentionally: email canonicalization,
  enumerated roles, bounded pagination, string lengths, numeric IDs, and
  password rules. A sanitizer must not turn invalid values into permissive
  defaults without an explicit API contract.
- Use a consistent API error envelope and correct HTTP semantics: 400 for
  malformed input, 401 for missing/invalid authentication, 403 for authenticated
  but forbidden requests, 404 for absent resources, 409 for uniqueness/state
  conflicts, 429 for rate limits, and 5xx for server failures.
- Keep response DTOs explicit. Never serialize ORM entities directly for
  sensitive resources; allowlist fields and relations. Return a consistent
  pagination contract and stable ordering.
- Use parameterized query-builder/repository APIs. For search, bound input
  length and escape wildcard semantics when literal matching is intended. Apply
  per-request limits to pagination and query cost.
- Configure CORS with exact trusted origins and credentials only where needed.
  CORS is not an authorization control. If cookie authentication is used, also
  design CSRF defenses for the actual browser deployment.

## Authentication and authorization

### Passwords

- Use a maintained password-hashing function intended for passwords (Argon2id
  is a strong default where available; bcrypt can be appropriate with a
  calibrated work factor). Never encrypt passwords or store plaintext.
- Enforce policy at registration and password-change boundaries. Do not trim or
  otherwise silently alter password values unless the contract explicitly
  requires it. Use a generic login failure message for unknown user and wrong
  password; rate-limit login and registration as appropriate.
- Keep password hashes out of default entity selections and every response/log.
  When explicitly selected for credential verification, ensure the query path is
  narrowly scoped.
- Consider timing behavior, breached-password screening, credential-stuffing
  defenses, password reset, and account recovery as part of a complete identity
  system.

### Access tokens

- Verify signature, permitted algorithm, issuer, audience, expiry, and key
  identity. Never accept an algorithm from an untrusted token without an
  explicit allowlist. Keep signing keys in a secret/key-management system and
  rotate them with a JWKS `kid` strategy.
- Use short-lived access tokens (commonly minutes, adjusted to product needs),
  minimal claims, and avoid embedding sensitive or frequently changing
  authorization data. A signed token is not encrypted.
- Decide whether authorization should use token claims or current database
  state. Revocation, role changes, tenant membership changes, and account
  disablement need a defined freshness strategy.
- For browser cookies, use `HttpOnly`, `Secure` in production, an intentional
  `SameSite` policy, narrow `Path`/`Domain`, and matching attributes when
  clearing cookies. Cookie-based authentication requires a CSRF strategy;
  SameSite alone may not cover every deployment flow.

### Refresh tokens

- Prefer opaque, cryptographically random refresh tokens, store only a
  one-way hash server-side, and make each token/session revocable and
  attributable to a device/session.
- Rotate refresh tokens atomically: verify the current token, mark it consumed,
  issue the replacement, and commit in one transaction. Detect reuse of a
  rotated token and revoke the affected token family/session.
- Store expiry and revocation/consumption state, clean up expired records, and
  bound the maximum session lifetime. Logout should revoke the relevant session
  and clear the client cookie with the same attributes used to set it.
- If JWT refresh tokens are used, validate signature, issuer, audience, expiry,
  token ID, user/session binding, and server-side revocation. Treat database
  lookup failures as authentication failures, but surface operational errors in
  logs/metrics rather than disguising them as ordinary revocation.

### Authorization and tenant boundaries

- Authentication answers who the caller is; authorization decides what that
  principal can do to this specific resource. Apply both consistently.
- Use centralized policy checks or scoped queries rather than relying only on
  role strings. Check resource ownership and tenant membership on every
  read/write, including list, detail, update, and delete endpoints.
- Derive tenant scope from trusted authenticated context or a validated
  membership selection, never solely from a caller-controlled body/query value.
  Include tenant scope in repository predicates and unique constraints where
  the data model requires it.
- Test cross-tenant access explicitly. One tenant must never be able to infer,
  list, mutate, or delete another tenant's records.
- Use typed role/permission definitions and deny by default. Keep privileged
  user creation and role changes behind a carefully reviewed administrative
  policy; do not trust a submitted role during public registration.

## Persistence and migrations

- Keep TypeORM `synchronize` disabled outside isolated throwaway tests. Production
  schemas are changed only through reviewed, versioned migrations.
- Make migrations safe and deterministic. Consider expand/migrate/contract for
  zero-downtime changes; backfill in bounded batches; avoid destructive rollback
  assumptions for data-changing migrations.
- Add database uniqueness for identities and idempotency keys; foreign keys for
  relations; indexes for high-volume filters, joins, and ordering. Treat
  pre-checks (such as checking whether an email exists) as helpful UX only:
  handle the database uniqueness race and map it to a conflict response.
- Use transactions when multiple writes form one invariant, including
  registration plus initial session creation and refresh-token rotation.
- Define deletion semantics intentionally (`CASCADE`, `RESTRICT`, soft delete,
  retention). Test the behavior against a real PostgreSQL instance where
  practical, rather than relying exclusively on mocks or SQLite.
- Do not return broad ORM results from service methods without considering
  selected columns, relation loading, query count, pagination, and serialization.

## Error handling and observability

- Pass asynchronous route failures to Express error middleware (or use a
  consistent async wrapper supported by the framework version).
- Normalize known validation, authentication, authorization, not-found, and
  conflict errors to safe public messages. Unexpected errors return a generic
  500 response; do not expose stack traces or SQL errors in production.
- Log unexpected errors with stack and correlation ID, but never tokens,
  passwords, authorization headers, raw cookies, or full sensitive request
  bodies. Ensure errors from external services retain enough context for
  diagnosis without leaking secrets.
- Add metrics for request latency/status, auth failures, throttling, database
  pool saturation, refresh reuse, and dependency health. Alert on actionable
  signals; avoid high-cardinality labels such as user IDs or raw URLs.

## Testing strategy

The reference uses Jest, ts-jest, and Supertest with a TypeORM `DataSource` and
test database. Preserve the useful integration-test style while making test
state isolated and safe.

- Unit-test domain rules and policy logic independently from Express and the
  database.
- Integration-test validation, middleware ordering, authentication, permissions,
  persistence constraints, migrations, and transaction behavior.
- Test both cookie and bearer-token paths if both are supported.
- Include negative and adversarial cases: expired/invalid/wrong-issuer tokens,
  missing refresh-token records, refresh replay, duplicate concurrent creates,
  invalid pagination, role escalation attempts, and cross-tenant IDs.
- Never point destructive test setup at a production database. Use an isolated
  database/schema per run or a disposable test instance, and clean it up safely.
- Avoid relying on `dropDatabase()`/`synchronize()` as a substitute for testing
  production migrations. Test migration up/down or deployment-relevant upgrade
  paths separately.
- Use mocks for external identity/JWKS services when appropriate, but retain
  at least one integration test against the actual verification configuration.
- Make CI run install (`npm ci`), lint, type-check/build, tests, and migration
  checks. A workflow with these jobs commented out is not meaningful CI.
- Assert behavior and data invariants, not implementation details such as
  private helper calls or token string formatting.

## Deployment and operations

- Build a minimal multi-stage image, run as a non-root user, pin supported
  runtime versions, and copy only required runtime artifacts. Verify the
  production entry point, runtime config, certificates/JWKS assets, migrations,
  and static files are actually present where the process expects them.
- Do not bake credentials or private keys into an image. Use read-only
  filesystem and drop capabilities where feasible; scan dependencies and
  images; generate an SBOM and pin deployment artifacts by immutable digest.
- Ensure database migrations run as a controlled release step with appropriate
  permissions, not opportunistically from every application replica.
- Configure connection pooling, request limits/timeouts, graceful shutdown,
  health/readiness probes, backups, restore drills, and rollback/forward-fix
  procedures.
- Maintain dependency updates, vulnerability scanning, audit logs for
  privileged actions, incident procedures, and retention policies appropriate
  to the data classification.

## Concrete issues to correct before copying this reference

These are observations about the current code, not features to reproduce:

1. Access JWTs and cookies currently last one day and refresh JWTs/cookies one
   year. Choose substantially shorter, risk-appropriate lifetimes and implement
   robust refresh rotation/reuse detection.
2. Cookie options do not set `Secure`, and clearing cookies does not visibly
   reuse the original `Domain`/`SameSite`/`Path` options. Make cookie policy
   explicit and deployment-aware, with CSRF protection.
3. Environment configuration is copied from `process.env` without schema
   validation, while critical secrets and the JWKS URI rely on non-null
   assertions. Fail fast with validated typed configuration.
4. Authorization middleware checks only token role. Tenant-scoped queries and
   resource-level membership checks are not consistently enforced; several
   tenant endpoints need particular review before exposure.
5. `UserService.create` checks uniqueness before insert but should also handle
   PostgreSQL unique-constraint races. Its catch replaces the original database
   cause with a generic error, making diagnosis harder.
6. Some handlers log raw request bodies; user creation/update payloads can
   contain credentials or personal data. Use structured allowlisted fields and
   redaction.
7. Some controllers return ORM entities directly, and input/output typing uses
   broad string fields and casts. Use strict schemas, typed domain values, and
   explicit response DTOs.
8. The tenant list route appears to omit authentication/authorization and
   reuses the user-list validator; `TenantController.getAll` sends two
   responses. Verify and correct route protection and response handling.
9. Refresh-token persistence/rotation spans multiple operations without a
   transaction. A partial failure can leave inconsistent token/session state.
10. The CI workflow's lint/build/test job is commented out. Make quality gates
    required before publishing an image.
11. The production Dockerfile and scripts need validation as a complete artifact:
    check runtime entry point, configuration, migration assets, and expected
    key/JWKS/static files. The package `start` script references
    `src/index.ts`, while the visible server entry point is `src/server.ts`.
12. Integration tests use database-wide drop/synchronize behavior. Isolate the
    test database and add migration-path and tenant-isolation coverage.

Resolve these issues in the source project before treating it as production
ready. For a new system, use this section as a checklist of failure modes, not
as an assertion that the reference service has been fixed.

## Definition of done

Before calling a backend change production-ready, confirm:

- [ ] Requirements and authorization rules are explicit, including tenant scope.
- [ ] Runtime configuration is validated; secrets and keys are managed safely.
- [ ] Input is validated and bounded; responses use allowlisted DTOs.
- [ ] Authentication checks algorithm, issuer, audience, expiry, and key rotation.
- [ ] Authorization is deny-by-default and checks resource/tenant ownership.
- [ ] Passwords and tokens use appropriate hashing, expiration, rotation, and
  revocation policies.
- [ ] Cookie CSRF defenses, CORS, security headers, rate limits, and request
  limits match the threat model.
- [ ] Database constraints, transactions, indexes, and reviewed migrations
  preserve invariants under concurrency.
- [ ] Error responses are safe; logs are structured, redacted, and actionable.
- [ ] Tests cover failure/security paths and tenant isolation; CI runs all gates.
- [ ] The actual production image starts correctly, runs non-root, and contains
  no secrets.
- [ ] Health checks, graceful shutdown, backups, monitoring, and recovery have
  been considered for the deployment environment.

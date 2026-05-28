# Clinical Trial Management System — Development Plan

> Project: 105-clinical-trial-management-system
> Created: 2026-05-25
> Status: Approved for development

---

## Table of Contents

1. [Technology Decisions](#technology-decisions)
2. [Project Structure](#project-structure)
3. [Phase Dependency Graph](#phase-dependency-graph)
4. [Phase 1 — Foundation Platform](#phase-1--foundation-platform)
5. [Phase 2 — Study and Protocol Management](#phase-2--study-and-protocol-management)
6. [Phase 3 — Site Management and Activation](#phase-3--site-management-and-activation)
7. [Phase 4 — Subject Enrollment and Visit Tracking](#phase-4--subject-enrollment-and-visit-tracking)
8. [Phase 5 — Safety, Deviations, and Monitoring](#phase-5--safety-deviations-and-monitoring)
9. [Phase 6 — Document Management (eTMF)](#phase-6--document-management-etmf)
10. [Phase 7 — Financial Management](#phase-7--financial-management)
11. [Phase 8 — CDISC Export and Regulatory Compliance](#phase-8--cdisc-export-and-regulatory-compliance)
12. [Phase 9 — AI-Assisted Analytics](#phase-9--ai-assisted-analytics)
13. [Phase 10 — Decentralised Trial Support](#phase-10--decentralised-trial-support)
14. [Phase 11 — AI-Native Advanced Features](#phase-11--ai-native-advanced-features)
15. [Phase 12 — Production Hardening and Launch](#phase-12--production-hardening-and-launch)
16. [Definition of Done](#definition-of-done)

---

## Technology Decisions

### Database: PostgreSQL 16+ with Hybrid Relational + JSONB (Data Model Suggestion 3)

**Rationale:** Data Model Suggestion 3 (Hybrid Relational + JSONB) is selected as the primary data model. It provides the fastest path to a working MVP while preserving the ability to handle complex multi-jurisdiction, multi-region trials. The core CDASH clinical fields (ae_term, severity, onset_date) remain in typed relational columns with proper indexes for fast, reliable queries. Variable fields — jurisdiction-specific regulatory metadata, protocol definitions, consent histories, and E2B safety details — live in JSONB columns with GIN indexes, eliminating the need for ALTER TABLE when adding a new country or study configuration.

Key factors in this decision:
- **21 tables vs. 36 (Model 1) or 14 (Model 2/4)** — a pragmatic balance between schema discipline and development speed.
- **Audit trail remains fully relational** — no JSONB shortcuts on compliance-critical data; 21 CFR Part 11 validation is straightforward.
- **CDISC USDM v4 protocol definitions stored as JSONB** — enables AI parsing of eligibility criteria and automated visit schedule configuration without a rigid schema.
- **JSONB GIN indexes** — PostgreSQL's containment (`@>`) and key-existence (`?`) operators keep query performance acceptable on flexible fields.
- **Row-Level Security** for multi-tenant data isolation enforced at the database level.
- Event sourcing (Model 2) is deferred to a future phase if temporal query demand justifies the engineering overhead. The graph layer (Model 4) is similarly deferred; it can be added non-destructively alongside the relational schema when cross-trial portfolio analytics require it.

### Backend: Node.js 22 LTS + TypeScript 5.x + Fastify

**Rationale:**
- Fastify provides a high-performance HTTP framework with built-in JSON Schema validation for request/response payloads, directly supporting the need to validate JSONB structures at the API layer.
- TypeScript enforces type safety across the full stack, reducing the class of bugs that 21 CFR Part 11 validation audits specifically look for (incorrect data types, missing fields).
- Node.js 22 LTS offers long-term support aligned with the regulatory requirement for stable, supportable software baselines.

### ORM / Query Builder: Drizzle ORM

**Rationale:**
- Drizzle provides a TypeScript-first, SQL-like query builder with full PostgreSQL JSONB support, native migration management, and zero runtime overhead.
- Unlike Prisma, Drizzle does not abstract away SQL; developers can write raw SQL for complex queries (RBM scoring, enrollment analytics) while using the type-safe builder for standard CRUD operations.
- Drizzle's schema-as-code approach means the database schema is version-controlled TypeScript, simplifying the validated system lifecycle documentation required by 21 CFR Part 11.

### Frontend: Next.js 15 (App Router) + React 19 + Tailwind CSS + shadcn/ui

**Rationale:**
- Next.js App Router provides server components for data-heavy dashboard views (enrollment charts, site listings, TMF completeness) while keeping interactive components (forms, modals, deviation workflows) client-rendered.
- shadcn/ui provides accessible, unstyled component primitives that can be customised to meet the clinical operations workflow patterns observed across Medidata, Veeva, and Castor (role-based dashboards, task queues, calendar-based scheduling).
- Tailwind CSS eliminates CSS architecture debates and ensures consistent styling across a multi-role UI (sponsor, CRO, site coordinator, monitor, investigator views).

### Authentication: NextAuth.js v5 + OAuth 2.0 / OpenID Connect

**Rationale:**
- OAuth 2.0 and OpenID Connect are the authentication standards used by all major clinical trial platforms (Castor, Medidata, Veeva, REDCap).
- Federated identity is essential: sponsors, CROs, and sites each have their own identity providers. SAML/OIDC federation via NextAuth.js supports this without custom auth code.
- 21 CFR Part 11 requires that electronic signatures include the signer's printed name, date/time, and meaning of signing. NextAuth.js sessions carry user identity; the e-signature workflow is a separate, layered verification step.

### File Storage: S3-compatible object storage (AWS S3 / MinIO for self-hosted)

**Rationale:**
- eTMF document management requires versioned, checksummed file storage with retention policies. S3's versioning and lifecycle rules satisfy this.
- MinIO provides an S3-compatible API for self-hosted deployments, meeting the data-residency requirements of sponsors who cannot use public cloud.
- SHA-256 checksums are computed at upload and stored in the `documents` table for integrity verification per 21 CFR Part 11.

### AI / ML: Python microservices + Claude API / OpenAI API

**Rationale:**
- AI features (eligibility screening, enrollment forecasting, TMF document drafting, RBM scoring) are computationally distinct from the CRUD application and benefit from Python's ML ecosystem (scikit-learn, pandas, transformers).
- LLM-powered features (protocol parsing, document generation, natural language assistant) use the Claude API or OpenAI API via a dedicated Python service, keeping the AI boundary clean and auditable.
- AI predictions are stored in the `ai_predictions` table with `model_version`, `model_input_hash`, and `explanation` JSONB fields for the transparent AI audit trail that regulators require.

### Testing: Vitest (unit/integration) + Playwright (E2E) + k6 (load)

**Rationale:**
- Vitest provides fast, TypeScript-native unit and integration testing with native ESM support.
- Playwright provides cross-browser E2E testing for the multi-role UI workflows that constitute GCP compliance validation.
- k6 provides load testing to validate performance under concurrent multi-site trial operations.

### CI/CD: GitHub Actions

**Rationale:**
- GitHub Actions provides the audit trail of build, test, and deployment activities that validated system documentation requires. Every deployment is traceable to a commit, a test run, and an approval.

### Containerisation: Docker + Docker Compose (dev) / Kubernetes (prod)

**Rationale:**
- Docker Compose provides a reproducible local development environment (PostgreSQL, MinIO, API server, AI service, frontend).
- Kubernetes supports the self-hosted, cloud, and hybrid deployment models described in the README.

---

## Project Structure

```
ctms/
  apps/
    web/                        # Next.js 15 frontend (App Router)
      src/
        app/
          (auth)/               # Login, registration, password reset
          (dashboard)/          # Authenticated layouts
            studies/            # Study management views
            sites/              # Site management views
            subjects/           # Subject enrollment views
            monitoring/         # Monitoring visit views
            safety/             # Adverse events, deviations
            documents/          # eTMF views
            financials/         # Budget and payment views
            analytics/          # Dashboards, enrollment forecasting
            admin/              # User, role, org management
        components/
          ui/                   # shadcn/ui components
          forms/                # Clinical data forms (deviation, AE, consent)
          tables/               # Data tables with filtering/sorting
          charts/               # Enrollment, safety, RBM charts
        lib/
          api-client.ts         # Typed API client
          auth.ts               # NextAuth.js configuration
          validators.ts         # Zod schemas mirroring API contracts
    api/                        # Fastify API server
      src/
        routes/
          auth/                 # Authentication endpoints
          studies/              # Study CRUD + protocol versions
          sites/                # Site management + IRB tracking
          subjects/             # Subject enrollment + visits
          monitoring/           # Monitoring visits + findings
          safety/               # Adverse events + safety reports
          deviations/           # Protocol deviations + CAPA
          documents/            # eTMF upload/download/classify
          financials/           # Budgets, payments, invoices
          export/               # CDISC ODM, CDASH, SDTM export
          admin/                # User, role, org management
          ai/                   # AI prediction endpoints (proxy to ML service)
        middleware/
          auth.ts               # JWT/session verification
          audit.ts              # Automatic audit trail logging
          rbac.ts               # Role-based access control enforcement
          tenant.ts             # Multi-tenant context injection
        services/
          audit.service.ts      # Audit trail write operations
          esignature.service.ts # Electronic signature workflow
          export.service.ts     # CDISC ODM/CDASH/SDTM generation
          notification.service.ts # Email/in-app notification dispatch
        db/
          schema/               # Drizzle schema definitions (TypeScript)
          migrations/           # Drizzle migration files
          seed/                 # Reference data (TMF zones, MedDRA, countries)
        plugins/
          audit-trail.ts        # Fastify plugin for automatic audit logging
          rate-limit.ts         # Rate limiting for API endpoints
  services/
    ai/                         # Python AI/ML microservice
      src/
        eligibility/            # Protocol parsing + patient matching
        enrollment/             # Enrollment forecasting models
        rbm/                    # Risk-based monitoring scoring
        document/               # TMF document drafting (LLM)
        assistant/              # Natural language query interface
      api/
        main.py                 # FastAPI server
        routes/                 # AI endpoint definitions
      models/                   # Trained model artifacts
      tests/
  packages/
    shared/                     # Shared TypeScript types and utilities
      src/
        types/                  # Domain types (Study, Site, Subject, etc.)
        constants/              # Enum values, status codes
        validators/             # Zod schemas shared between API and frontend
    cdisc/                      # CDISC ODM/CDASH/SDTM utilities
      src/
        odm/                    # ODM XML/JSON generation
        cdash/                  # CDASH domain mapping
        sdtm/                   # SDTM dataset generation
  infrastructure/
    docker/
      docker-compose.yml        # Local dev environment
      Dockerfile.api            # API server container
      Dockerfile.web            # Frontend container
      Dockerfile.ai             # AI service container
    k8s/                        # Kubernetes manifests
    terraform/                  # Infrastructure as code (optional)
  docs/
    architecture/               # Architecture decision records (ADRs)
    api/                        # OpenAPI specification
    validation/                 # 21 CFR Part 11 validation documents
    runbooks/                   # Operational procedures
  .github/
    workflows/
      ci.yml                    # Build, lint, test pipeline
      deploy.yml                # Deployment pipeline
```

---

## Phase Dependency Graph

```
Phase 1: Foundation Platform
    |
    v
Phase 2: Study & Protocol Management
    |
    v
Phase 3: Site Management & Activation ----+
    |                                      |
    v                                      v
Phase 4: Subject Enrollment        Phase 6: eTMF Document Mgmt
    |                                      |
    v                                      |
Phase 5: Safety & Monitoring               |
    |                                      |
    +------+------+------------------------+
           |      |
           v      v
    Phase 7: Financial Mgmt    Phase 8: CDISC Export
           |                       |
           +-----------+-----------+
                       |
                       v
              Phase 9: AI Analytics
                       |
                       v
             Phase 10: Decentralised Trials
                       |
                       v
             Phase 11: AI-Native Advanced
                       |
                       v
             Phase 12: Production Hardening
```

**Critical path:** Phases 1 > 2 > 3 > 4 > 5 > 8 > 12

**Parallel tracks:**
- Phase 6 (eTMF) can begin alongside Phase 4 once Phase 3 is complete.
- Phase 7 (Financial) can begin once Phase 5 is complete.
- Phase 9 (AI Analytics) can begin once Phases 7 and 8 are complete.
- Phases 10 and 11 are enhancement phases that build on the core platform.

---

## Phase 1 — Foundation Platform

**Goal:** Establish the core infrastructure, authentication, multi-tenancy, RBAC, and audit trail — the compliance backbone that every subsequent phase depends on.

**Duration estimate:** 4-5 weeks

### Task 1.1: Project Scaffolding and DevOps

**What:** Initialize the monorepo with apps/web (Next.js 15), apps/api (Fastify), services/ai (Python/FastAPI), and packages/shared. Configure TypeScript, ESLint, Prettier, Vitest, Playwright, and GitHub Actions CI pipeline. Create Docker Compose for local dev with PostgreSQL 16 and MinIO.

**Design:**

```typescript
// apps/api/src/server.ts
import Fastify from 'fastify';
import cors from '@fastify/cors';
import helmet from '@fastify/helmet';
import rateLimit from '@fastify/rate-limit';
import { auditTrailPlugin } from './plugins/audit-trail';
import { tenantPlugin } from './plugins/tenant';

const app = Fastify({
  logger: {
    level: process.env.LOG_LEVEL || 'info',
    transport: { target: 'pino-pretty' },
  },
  genReqId: () => crypto.randomUUID(),
});

await app.register(cors, { origin: process.env.CORS_ORIGIN });
await app.register(helmet);
await app.register(rateLimit, { max: 100, timeWindow: '1 minute' });
await app.register(auditTrailPlugin);
await app.register(tenantPlugin);

// Route registration...
await app.listen({ port: 3001, host: '0.0.0.0' });
```

```yaml
# infrastructure/docker/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ctms
      POSTGRES_USER: ctms
      POSTGRES_PASSWORD: ctms_dev
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    ports: ["9000:9000", "9001:9001"]
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin

  api:
    build: { context: ../.., dockerfile: infrastructure/docker/Dockerfile.api }
    depends_on: [postgres, minio]
    ports: ["3001:3001"]
    environment:
      DATABASE_URL: postgres://ctms:ctms_dev@postgres:5432/ctms

  web:
    build: { context: ../.., dockerfile: infrastructure/docker/Dockerfile.web }
    depends_on: [api]
    ports: ["3000:3000"]

volumes:
  pgdata:
```

**Testing:**
- Verify `docker compose up` brings all services to healthy state within 60 seconds.
- Verify `pnpm build` succeeds for all packages with zero TypeScript errors.
- Verify GitHub Actions CI pipeline runs lint, typecheck, and test stages.
- Verify API server responds to `GET /health` with `200 OK` and database connectivity check.

---

### Task 1.2: Database Schema — Core Platform Tables

**What:** Implement the organizations, users, roles, user_study_roles, audit_trail, and electronic_signatures tables using Drizzle ORM schema definitions. Create initial migration. Seed reference data (TMF zones, ISO 3166 countries, MedDRA terms placeholder).

**Design:**

```typescript
// apps/api/src/db/schema/organizations.ts
import { pgTable, uuid, varchar, boolean, jsonb, timestamp, char, index } from 'drizzle-orm/pg-core';

export const organizations = pgTable('organizations', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 500 }).notNull(),
  orgType: varchar('org_type', { length: 50 }).notNull(),
  parentOrgId: uuid('parent_org_id').references(() => organizations.id),
  countryCode: char('country_code', { length: 2 }).notNull(),
  contactInfo: jsonb('contact_info').default('{}'),
  settings: jsonb('settings').default('{}'),
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  typeIdx: index('idx_organizations_type').on(table.orgType),
  parentIdx: index('idx_organizations_parent').on(table.parentOrgId),
}));

// apps/api/src/db/schema/audit-trail.ts
export const auditTrail = pgTable('audit_trail', {
  id: uuid('id').primaryKey().defaultRandom(),
  tableName: varchar('table_name', { length: 100 }).notNull(),
  recordId: uuid('record_id').notNull(),
  action: varchar('action', { length: 20 }).notNull(), // CREATE, UPDATE, DELETE, SIGN, LOCK
  fieldName: varchar('field_name', { length: 200 }),
  oldValue: jsonb('old_value'),
  newValue: jsonb('new_value'),
  reason: text('reason'),
  userId: uuid('user_id').notNull().references(() => users.id),
  userFullName: varchar('user_full_name', { length: 500 }).notNull(),
  ipAddress: varchar('ip_address', { length: 45 }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  recordIdx: index('idx_audit_record').on(table.tableName, table.recordId),
  timeIdx: index('idx_audit_time').on(table.createdAt),
  userIdx: index('idx_audit_user').on(table.userId),
}));
```

**Testing:**
- Run migration on a fresh database; verify all 6 tables created with correct columns, types, and indexes.
- Insert an organization, user, role, and user_study_role; verify foreign key constraints are enforced.
- Attempt to INSERT an audit_trail record with an invalid action value; verify CHECK constraint rejects it.
- Verify that deleting a user who is referenced in audit_trail is prevented by FK constraint.
- Run `drizzle-kit generate` and verify migration files are deterministic (same schema produces same migration).

---

### Task 1.3: Authentication and Session Management

**What:** Implement NextAuth.js v5 with credential-based login (initial) and OIDC provider support (Google, Azure AD as examples). Create login, registration, and password reset pages. Implement JWT session tokens with user ID, organization ID, and role claims.

**Design:**

```typescript
// apps/web/src/lib/auth.ts
import NextAuth from 'next-auth';
import Credentials from 'next-auth/providers/credentials';
import { DrizzleAdapter } from '@auth/drizzle-adapter';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: DrizzleAdapter(db),
  session: { strategy: 'jwt', maxAge: 8 * 60 * 60 }, // 8-hour session per GCP
  providers: [
    Credentials({
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      authorize: async (credentials) => {
        const user = await findUserByEmail(credentials.email);
        if (!user || !await verifyPassword(credentials.password, user.credentialHash)) {
          return null;
        }
        return { id: user.id, email: user.email, name: user.fullName, orgId: user.organizationId };
      },
    }),
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) {
        token.orgId = user.orgId;
        token.userId = user.id;
      }
      return token;
    },
    session({ session, token }) {
      session.user.orgId = token.orgId;
      session.user.userId = token.userId;
      return session;
    },
  },
});
```

**Testing:**
- Register a new user; verify credential_hash is stored (never plaintext password).
- Login with correct credentials; verify JWT contains userId, orgId, and expiry.
- Login with incorrect password; verify 401 response and failed login is audit-logged.
- Verify session expires after 8 hours (configurable per ICH GCP requirement for auto-logout).
- Verify CSRF protection is active on all POST/PUT/DELETE routes.
- Attempt to access an authenticated endpoint without a token; verify 401.

---

### Task 1.4: Role-Based Access Control (RBAC) Middleware

**What:** Implement RBAC middleware for Fastify that checks user permissions against the user_study_roles table. Support global roles (system_admin), study-scoped roles (sponsor_admin, cra), and site-scoped roles (site_coordinator, investigator). Create the authorization check function that subsequent phases use.

**Design:**

```typescript
// apps/api/src/middleware/rbac.ts
import { FastifyRequest, FastifyReply } from 'fastify';

type Permission = 'study.create' | 'study.read' | 'study.update' |
  'site.activate' | 'site.read' | 'subject.enroll' | 'subject.read' |
  'deviation.report' | 'deviation.approve' | 'monitoring.schedule' |
  'document.upload' | 'document.approve' | 'payment.approve' | 'admin.manage';

export function requirePermission(...permissions: Permission[]) {
  return async (request: FastifyRequest, reply: FastifyReply) => {
    const { userId, orgId } = request.user;
    const studyId = (request.params as any).studyId || (request.body as any)?.studyId;
    const siteId = (request.params as any).siteId || (request.body as any)?.siteId;

    const userPermissions = await getUserPermissions(userId, orgId, studyId, siteId);

    const hasPermission = permissions.some(p => userPermissions.includes(p));
    if (!hasPermission) {
      await logAccessDenied(request, permissions);
      return reply.status(403).send({
        error: 'Forbidden',
        message: 'Insufficient permissions for this operation',
        required: permissions,
      });
    }
  };
}

async function getUserPermissions(
  userId: string, orgId: string, studyId?: string, siteId?: string
): Promise<Permission[]> {
  const roles = await db.select()
    .from(userStudyRoles)
    .innerJoin(rolesTable, eq(userStudyRoles.roleId, rolesTable.id))
    .where(
      and(
        eq(userStudyRoles.userId, userId),
        isNull(userStudyRoles.revokedAt),
        or(
          isNull(userStudyRoles.studyId),                    // Global role
          eq(userStudyRoles.studyId, studyId),               // Study-scoped
        ),
        or(
          isNull(userStudyRoles.siteId),                     // All sites
          eq(userStudyRoles.siteId, siteId),                 // Site-scoped
        ),
      )
    );

  return roles.flatMap(r => r.roles.permissions as Permission[]);
}
```

**Testing:**
- Create a user with role `cra` scoped to Study A, Site 1. Verify they can access Site 1 data in Study A.
- Verify the same user cannot access Site 2 data in Study A (site-scoped restriction).
- Verify the same user cannot access any data in Study B (study-scoped restriction).
- Create a user with global role `system_admin`. Verify they can access all studies and sites.
- Verify that revoking a role (setting `revoked_at`) immediately removes access.
- Verify access denial is audit-logged with the attempted resource and required permissions.

---

### Task 1.5: Audit Trail Middleware (Automatic)

**What:** Implement a Fastify plugin that automatically logs all CREATE, UPDATE, and DELETE operations to the audit_trail table. The middleware intercepts responses, compares old vs. new values, and writes immutable audit records. For JSONB field changes, the diff is stored as JSON.

**Design:**

```typescript
// apps/api/src/plugins/audit-trail.ts
import { FastifyPluginCallback } from 'fastify';

export const auditTrailPlugin: FastifyPluginCallback = (fastify, opts, done) => {
  fastify.addHook('onResponse', async (request, reply) => {
    if (request.method === 'GET' || reply.statusCode >= 400) return;

    const auditContext = request.auditContext;
    if (!auditContext) return;

    for (const entry of auditContext.entries) {
      await db.insert(auditTrail).values({
        tableName: entry.tableName,
        recordId: entry.recordId,
        action: entry.action,
        fieldName: entry.fieldName,
        oldValue: entry.oldValue ? JSON.stringify(entry.oldValue) : null,
        newValue: entry.newValue ? JSON.stringify(entry.newValue) : null,
        reason: request.headers['x-change-reason'] || entry.reason,
        userId: request.user.userId,
        userFullName: request.user.name,
        ipAddress: request.ip,
      });
    }
  });
  done();
};
```

**Testing:**
- Create a study; verify an audit_trail record with action=CREATE is written with all field values in new_value.
- Update a study title; verify an audit_trail record with action=UPDATE captures old_value and new_value.
- Update a JSONB field (study_config); verify the JSONB diff is captured correctly.
- Verify audit_trail records contain the correct userId, userFullName (denormalized), and IP address.
- Verify no audit records are written for GET requests.
- Verify no audit records are written for failed operations (4xx/5xx responses).
- Attempt to UPDATE or DELETE an audit_trail record via SQL; verify it is rejected (immutability constraint).

---

### Task 1.6: Multi-Tenant Context and Row-Level Security

**What:** Implement PostgreSQL Row-Level Security (RLS) policies on tenant-scoped tables. Create a Fastify plugin that sets the `app.current_org_id` session variable on each request based on the authenticated user's organization. Verify data isolation between tenants.

**Design:**

```typescript
// apps/api/src/plugins/tenant.ts
import { FastifyPluginCallback } from 'fastify';

export const tenantPlugin: FastifyPluginCallback = (fastify, opts, done) => {
  fastify.addHook('preHandler', async (request, reply) => {
    if (!request.user?.orgId) return;

    // Set PostgreSQL session variable for RLS policies
    await db.execute(
      sql`SET LOCAL app.current_org_id = ${request.user.orgId}`
    );
  });
  done();
};
```

```sql
-- RLS policies (applied via migration)
ALTER TABLE studies ENABLE ROW LEVEL SECURITY;

CREATE POLICY study_isolation ON studies
  USING (
    sponsor_org_id = current_setting('app.current_org_id')::UUID
    OR id IN (
      SELECT s.study_id FROM sites s
      JOIN organizations o ON s.organization_id = o.id
      WHERE o.id = current_setting('app.current_org_id')::UUID
    )
  );
```

**Testing:**
- Create two organizations (Org A, Org B) with one study each. Login as Org A user; verify only Org A's study is visible.
- Login as Org B user; verify only Org B's study is visible.
- Attempt to access Org A's study by ID while logged in as Org B; verify 404 (not 403 — no information leakage).
- Create a site for Org A's study operated by Org B; verify Org B can see that study (CRO access pattern).
- Verify RLS policies work when querying via Drizzle ORM (not just raw SQL).

---

## Phase 2 — Study and Protocol Management

**Goal:** Implement the core study lifecycle: creating studies, managing protocol versions and amendments, defining study arms, visit schedules, and eligibility criteria.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 1 (all tasks)

### Task 2.1: Study CRUD API and UI

**What:** Implement create, read, update, and list endpoints for studies. Build the study list page with filtering (status, phase, therapeutic area) and the study detail page. Include all fields from the `studies` table including registry_ids and study_config JSONB.

**Design:**

```typescript
// apps/api/src/routes/studies/index.ts
import { Type } from '@sinclair/typebox';

const CreateStudySchema = Type.Object({
  protocolNumber: Type.String({ minLength: 1, maxLength: 100 }),
  protocolTitle: Type.String({ minLength: 1 }),
  shortTitle: Type.Optional(Type.String({ maxLength: 500 })),
  phase: Type.Enum({ 'Phase I': 'Phase I', 'Phase I/II': 'Phase I/II', 'Phase II': 'Phase II',
    'Phase II/III': 'Phase II/III', 'Phase III': 'Phase III', 'Phase IV': 'Phase IV',
    'Not Applicable': 'Not Applicable' }),
  studyType: Type.Enum({ interventional: 'interventional', observational: 'observational',
    expanded_access: 'expanded_access', device: 'device' }),
  targetEnrollment: Type.Optional(Type.Integer({ minimum: 1 })),
  plannedStartDate: Type.Optional(Type.String({ format: 'date' })),
  plannedEndDate: Type.Optional(Type.String({ format: 'date' })),
  registryIds: Type.Optional(Type.Object({}, { additionalProperties: Type.String() })),
  studyConfig: Type.Optional(Type.Object({}, { additionalProperties: true })),
});

fastify.post('/studies', {
  schema: { body: CreateStudySchema },
  preHandler: [requirePermission('study.create')],
}, async (request, reply) => {
  const study = await db.insert(studies).values({
    ...request.body,
    sponsorOrgId: request.user.orgId,
    status: 'draft',
  }).returning();

  request.auditContext.add('studies', study[0].id, 'CREATE', study[0]);
  return reply.status(201).send(study[0]);
});
```

**Testing:**
- Create a study with all required fields; verify 201 response with generated UUID.
- Create a study with registry_ids containing NCT, EudraCT, and IND numbers; verify JSONB stored correctly.
- List studies filtered by status='active'; verify pagination and filter behaviour.
- Attempt to create a study with a duplicate protocol_number; verify 409 Conflict.
- Verify audit trail records the full study creation with all field values.
- Verify RLS: User from Org A cannot see studies created by Org B.

---

### Task 2.2: Protocol Version and Amendment Management

**What:** Implement CRUD for protocol versions linked to studies. Support the amendment workflow: draft > under_review > approved > superseded. When a new protocol version is approved, the previous version is automatically marked as superseded. Store machine-readable protocol definitions (CDISC USDM v4 compatible) in the protocol_definition JSONB column.

**Design:**

```typescript
// apps/api/src/routes/studies/protocol-versions.ts
fastify.post('/studies/:studyId/protocol-versions', {
  schema: { body: CreateProtocolVersionSchema },
  preHandler: [requirePermission('study.update')],
}, async (request, reply) => {
  const { studyId } = request.params;

  return await db.transaction(async (tx) => {
    // Supersede current approved version
    await tx.update(protocolVersions)
      .set({ status: 'superseded', updatedAt: new Date() })
      .where(and(
        eq(protocolVersions.studyId, studyId),
        eq(protocolVersions.status, 'approved')
      ));

    // Create new version
    const newVersion = await tx.insert(protocolVersions).values({
      studyId,
      ...request.body,
      status: 'draft',
    }).returning();

    request.auditContext.add('protocol_versions', newVersion[0].id, 'CREATE', newVersion[0]);
    return reply.status(201).send(newVersion[0]);
  });
});
```

**Testing:**
- Create protocol version 1.0 for a study; approve it; create version 2.0 (Amendment 1). Verify version 1.0 is automatically marked 'superseded'.
- Store a USDM-compatible protocol_definition with eligibility criteria; verify JSONB is queryable.
- Attempt to create a version with a duplicate version_number for the same study; verify uniqueness constraint.
- Verify the full version history is returned in chronological order for a study.
- Verify audit trail captures the supersession of the previous version.

---

### Task 2.3: Study Arms and Visit Schedule

**What:** Implement CRUD for study arms (experimental, comparator, placebo) and study visit schedules. Visits have day offsets, visit windows (days before/after), and required/optional flags. The visit schedule drives subject visit tracking in Phase 4.

**Design:**

```typescript
// apps/api/src/db/schema/study-visits.ts
export const studyVisits = pgTable('study_visits', {
  id: uuid('id').primaryKey().defaultRandom(),
  studyId: uuid('study_id').notNull().references(() => studies.id),
  visitName: varchar('visit_name', { length: 200 }).notNull(),
  visitNumber: decimal('visit_number', { precision: 5, scale: 1 }).notNull(),
  visitType: varchar('visit_type', { length: 30 }).notNull(),
  dayOffset: integer('day_offset'),
  windowBefore: integer('window_before').default(0),
  windowAfter: integer('window_after').default(0),
  isRequired: boolean('is_required').notNull().default(true),
  sortOrder: integer('sort_order').notNull().default(0),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing:**
- Create a study with 3 arms (experimental, placebo, active comparator); verify all created with correct arm_type.
- Create a visit schedule with Screening (Day -14), Baseline (Day 0), Week 4 (Day 28, window +/-3 days), End of Treatment (Day 84). Verify day offsets and windows are stored.
- Verify visit_number uniqueness within a study.
- Retrieve the full visit schedule sorted by sort_order; verify ordering.
- Attempt to delete a study arm that has randomised subjects (Phase 4 integration); verify rejection.

---

### Task 2.4: Study Dashboard UI

**What:** Build the study dashboard showing study summary (status, phase, enrollment progress), protocol version history, arms, and visit schedule in a tabbed interface. Include the enrollment progress bar (actual vs. target) and study status transition controls.

**Design:**

```tsx
// apps/web/src/app/(dashboard)/studies/[studyId]/page.tsx
export default async function StudyDetailPage({ params }: { params: { studyId: string } }) {
  const study = await api.studies.get(params.studyId);
  const protocolVersions = await api.studies.getProtocolVersions(params.studyId);
  const arms = await api.studies.getArms(params.studyId);
  const visits = await api.studies.getVisits(params.studyId);

  return (
    <div className="space-y-6">
      <StudyHeader study={study} />
      <EnrollmentProgressBar actual={study.actualEnrollment} target={study.targetEnrollment} />
      <Tabs defaultValue="overview">
        <TabsList>
          <TabsTrigger value="overview">Overview</TabsTrigger>
          <TabsTrigger value="protocol">Protocol</TabsTrigger>
          <TabsTrigger value="arms">Arms</TabsTrigger>
          <TabsTrigger value="schedule">Visit Schedule</TabsTrigger>
        </TabsList>
        <TabsContent value="overview"><StudyOverview study={study} /></TabsContent>
        <TabsContent value="protocol"><ProtocolVersionList versions={protocolVersions} /></TabsContent>
        <TabsContent value="arms"><StudyArmList arms={arms} /></TabsContent>
        <TabsContent value="schedule"><VisitScheduleTable visits={visits} /></TabsContent>
      </Tabs>
    </div>
  );
}
```

**Testing:**
- Verify the study dashboard renders all tabs with correct data for a study with arms and visits.
- Verify the enrollment progress bar shows 0% for a new study and updates correctly.
- Verify study status can be transitioned (draft > in_review > approved > active) via UI controls.
- Verify that only users with 'study.update' permission see the edit/transition controls.
- Verify the page is responsive on tablet and desktop breakpoints.

---

## Phase 3 — Site Management and Activation

**Goal:** Implement the site lifecycle from identification through activation, including IRB/EC tracking, site staff delegation, and the site activation workflow.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 2 (Tasks 2.1, 2.3)

### Task 3.1: Site CRUD and Activation Workflow API

**What:** Implement CRUD for sites within a study. Sites follow the status progression: identified > feasibility > selected > regulatory_submitted > irb_approved > activated > enrolling > enrollment_complete > closed. Activation requires IRB approval and PI delegation log. Store jurisdiction-specific regulatory info in the regulatory_info JSONB column.

**Design:**

```typescript
// apps/api/src/routes/sites/index.ts
const SiteStatusTransitions: Record<string, string[]> = {
  identified: ['feasibility'],
  feasibility: ['selected', 'identified'],
  selected: ['regulatory_submitted'],
  regulatory_submitted: ['irb_approved'],
  irb_approved: ['activated'],
  activated: ['enrolling'],
  enrolling: ['enrollment_complete'],
  enrollment_complete: ['closed'],
};

fastify.patch('/studies/:studyId/sites/:siteId/status', {
  preHandler: [requirePermission('site.activate')],
}, async (request, reply) => {
  const { studyId, siteId } = request.params;
  const { newStatus, reason } = request.body;
  const site = await getSiteById(siteId, studyId);

  const allowed = SiteStatusTransitions[site.status];
  if (!allowed?.includes(newStatus)) {
    return reply.status(422).send({
      error: 'Invalid status transition',
      currentStatus: site.status,
      allowedTransitions: allowed,
    });
  }

  // Activation gate: require IRB approval and PI on delegation log
  if (newStatus === 'activated') {
    const hasIrbApproval = site.regulatoryInfo?.irb_approval_date != null;
    const hasPI = await hasPrincipalInvestigator(siteId);
    if (!hasIrbApproval || !hasPI) {
      return reply.status(422).send({
        error: 'Activation requirements not met',
        requirements: { irbApproval: hasIrbApproval, principalInvestigator: hasPI },
      });
    }
  }

  const updated = await updateSiteStatus(siteId, newStatus);
  request.auditContext.add('sites', siteId, 'UPDATE',
    { field: 'status', oldValue: site.status, newValue: newStatus });
  return reply.send(updated);
});
```

**Testing:**
- Create a site and transition through the full status chain; verify each transition is allowed.
- Attempt an invalid transition (identified > activated); verify 422 with allowed transitions listed.
- Attempt to activate a site without IRB approval; verify 422 with missing requirement.
- Attempt to activate a site without a PI on the delegation log; verify 422.
- Set regulatory_info for a US site with IRB details and for a Japan site with PMDA details; verify both store correctly.
- Verify audit trail records each status transition with old and new status.

---

### Task 3.2: Site Staff and Delegation Log

**What:** Implement site staff management with role assignment (PI, sub-investigator, coordinator, pharmacist), training tracking, and delegation log entries. The delegation JSONB field stores delegated tasks, training records, and credential verification.

**Design:**

```typescript
// apps/api/src/routes/sites/staff.ts
fastify.post('/studies/:studyId/sites/:siteId/staff', {
  preHandler: [requirePermission('site.activate')],
}, async (request, reply) => {
  const { siteId } = request.params;
  const { userId, roleAtSite, startDate, delegation } = request.body;

  // Validate: only one PI per site
  if (roleAtSite === 'principal_investigator') {
    const existingPI = await getActivePIForSite(siteId);
    if (existingPI) {
      return reply.status(409).send({
        error: 'Site already has an active Principal Investigator',
        existingPI: existingPI.userId,
      });
    }
  }

  const staff = await db.insert(siteStaff).values({
    siteId, userId, roleAtSite, startDate, delegation,
  }).returning();

  return reply.status(201).send(staff[0]);
});
```

**Testing:**
- Add a PI, two sub-investigators, and a coordinator to a site; verify all records created.
- Attempt to add a second PI to the same site; verify 409 error.
- Update delegation log to mark training as complete; verify JSONB update and audit trail.
- End-date a staff member; verify they no longer appear in active staff queries.
- Verify the delegation log includes delegated tasks, training dates, and CV-on-file status.

---

### Task 3.3: Site List and Detail UI

**What:** Build the site list page within a study (filterable by status, country, enrollment progress) and the site detail page with activation workflow stepper, staff/delegation tab, regulatory info tab, and enrollment metrics.

**Design:**

```tsx
// apps/web/src/app/(dashboard)/studies/[studyId]/sites/[siteId]/page.tsx
export default async function SiteDetailPage({ params }) {
  const site = await api.sites.get(params.studyId, params.siteId);
  const staff = await api.sites.getStaff(params.siteId);

  return (
    <div className="space-y-6">
      <SiteHeader site={site} />
      <ActivationStepper currentStatus={site.status} />
      <Tabs defaultValue="overview">
        <TabsList>
          <TabsTrigger value="overview">Overview</TabsTrigger>
          <TabsTrigger value="staff">Staff & Delegation</TabsTrigger>
          <TabsTrigger value="regulatory">Regulatory</TabsTrigger>
          <TabsTrigger value="enrollment">Enrollment</TabsTrigger>
        </TabsList>
        <TabsContent value="overview"><SiteOverview site={site} /></TabsContent>
        <TabsContent value="staff"><SiteStaffTable staff={staff} /></TabsContent>
        <TabsContent value="regulatory"><RegulatoryInfoPanel regulatoryInfo={site.regulatoryInfo} /></TabsContent>
        <TabsContent value="enrollment"><SiteEnrollmentChart site={site} /></TabsContent>
      </Tabs>
    </div>
  );
}
```

**Testing:**
- Verify the site list shows all sites with correct status badges and enrollment progress.
- Verify filtering by country and status works correctly.
- Verify the activation stepper visually indicates the current status and completed steps.
- Verify the delegation log table renders delegated tasks and training status for each staff member.
- Verify the regulatory info panel renders jurisdiction-appropriate fields (IRB for US, EC for EU, CRB for Japan).

---

## Phase 4 — Subject Enrollment and Visit Tracking

**Goal:** Implement subject screening, enrollment, randomisation tracking, visit scheduling, and informed consent management.

**Duration estimate:** 4-5 weeks

**Dependencies:** Phase 3 (Tasks 3.1, 3.2)

### Task 4.1: Subject Enrollment API

**What:** Implement the subject lifecycle: prescreened > screening > screen_failed/enrolled > randomized > on_treatment > completed/early_terminated/withdrawn/lost_to_followup. Include screening log, randomisation tracking, and consent management. Demographics stored in JSONB; core CDASH DM fields (sex, birth_year) in relational columns.

**Design:**

```typescript
// apps/api/src/routes/subjects/index.ts
fastify.post('/studies/:studyId/sites/:siteId/subjects', {
  preHandler: [requirePermission('subject.enroll')],
}, async (request, reply) => {
  const { studyId, siteId } = request.params;

  // Verify site is in 'enrolling' status
  const site = await getSiteById(siteId, studyId);
  if (site.status !== 'enrolling' && site.status !== 'activated') {
    return reply.status(422).send({ error: 'Site is not accepting enrollment' });
  }

  // Auto-generate subject number: site_number + sequence
  const subjectNumber = await generateSubjectNumber(studyId, siteId);

  const subject = await db.insert(subjects).values({
    studyId,
    siteId,
    subjectNumber,
    status: 'screening',
    consentDate: request.body.consentDate,
    birthYear: request.body.birthYear,
    sex: request.body.sex,
    demographics: request.body.demographics || {},
    consentInfo: request.body.consentInfo || {},
  }).returning();

  // Increment site enrollment counter
  await db.update(sites)
    .set({ actualEnrollment: sql`actual_enrollment + 1` })
    .where(eq(sites.id, siteId));

  // Increment study enrollment counter
  await db.update(studies)
    .set({ actualEnrollment: sql`actual_enrollment + 1` })
    .where(eq(studies.id, studyId));

  return reply.status(201).send(subject[0]);
});
```

**Testing:**
- Enroll a subject at an active site; verify subject_number auto-generated, status='screening'.
- Attempt to enroll at a site with status='identified'; verify 422 rejection.
- Transition subject from screening > enrolled > randomized > on_treatment > completed; verify all transitions.
- Mark a subject as screen_failed; verify counter adjustments.
- Store demographics JSONB with biomarker status, ECOG score; verify queryable via GIN index.
- Store consent_info with version history and optional sub-study consents; verify JSONB structure.
- Verify study and site enrollment counters are incremented atomically.

---

### Task 4.2: Subject Visit Tracking

**What:** When a subject is enrolled, auto-generate subject_visits records from the study's visit schedule with calculated scheduled_dates based on enrollment_date + day_offset. Support visit completion, missed visit tracking, and visit window compliance checking.

**Design:**

```typescript
// apps/api/src/services/visit-generation.service.ts
export async function generateSubjectVisits(subjectId: string, studyId: string, enrollmentDate: Date) {
  const schedule = await db.select()
    .from(studyVisits)
    .where(eq(studyVisits.studyId, studyId))
    .orderBy(studyVisits.sortOrder);

  const visits = schedule.map(sv => ({
    subjectId,
    visitName: sv.visitName,
    visitNumber: sv.visitNumber,
    scheduledDate: sv.dayOffset != null
      ? addDays(enrollmentDate, sv.dayOffset)
      : null,
    visitStatus: 'scheduled',
    clinicalData: {},
  }));

  return await db.insert(subjectVisits).values(visits).returning();
}

// Visit completion with window compliance check
fastify.patch('/subjects/:subjectId/visits/:visitId/complete', {
  preHandler: [requirePermission('subject.enroll')],
}, async (request, reply) => {
  const visit = await getSubjectVisit(request.params.visitId);
  const studyVisit = await getStudyVisitByName(visit.visitName);

  const actualDate = new Date(request.body.actualDate);
  const isInWindow = isDateInWindow(
    actualDate, visit.scheduledDate,
    studyVisit.windowBefore, studyVisit.windowAfter
  );

  const updated = await db.update(subjectVisits).set({
    actualDate: request.body.actualDate,
    visitStatus: 'completed',
    isInWindow,
    clinicalData: request.body.clinicalData || {},
    completedBy: request.user.userId,
  }).where(eq(subjectVisits.id, request.params.visitId)).returning();

  return reply.send(updated[0]);
});
```

**Testing:**
- Enroll a subject; verify subject_visits auto-generated for all scheduled visits with correct dates.
- Complete a visit within the window; verify is_in_window=true.
- Complete a visit 5 days outside the window; verify is_in_window=false.
- Mark a visit as missed; verify status transition.
- Store clinical_data JSONB with vitals, labs, and imaging results; verify queryable.
- Verify subject visit list is returned in visit_number order.

---

### Task 4.3: Informed Consent Management

**What:** Track informed consent versions, re-consent events triggered by protocol amendments, optional sub-study consents, and eConsent records. Consent events are stored in the consent_info JSONB on the subjects table.

**Design:**

```typescript
// apps/api/src/routes/subjects/consent.ts
fastify.post('/subjects/:subjectId/consent', {
  preHandler: [requirePermission('subject.enroll')],
}, async (request, reply) => {
  const { subjectId } = request.params;
  const { version, type, date, optionalConsents, isEconsent } = request.body;

  const subject = await getSubjectById(subjectId);
  const currentConsentInfo = subject.consentInfo || { consent_history: [], optional_consents: {} };

  // Append to consent history
  currentConsentInfo.consent_history.push({ version, date, type });
  currentConsentInfo.current_version = version;
  currentConsentInfo.is_econsent = isEconsent;
  if (optionalConsents) {
    currentConsentInfo.optional_consents = { ...currentConsentInfo.optional_consents, ...optionalConsents };
  }

  const updated = await db.update(subjects).set({
    consentInfo: currentConsentInfo,
    consentDate: type === 'main' ? date : subject.consentDate,
  }).where(eq(subjects.id, subjectId)).returning();

  return reply.send(updated[0]);
});
```

**Testing:**
- Record initial consent (version 1.0, type=main); verify consent_date set and consent_history has one entry.
- Record re-consent (version 2.0, type=reconsent after amendment); verify history has two entries.
- Record optional sub-study consent; verify optional_consents JSONB updated.
- Verify audit trail captures each consent event with version and date.
- Query all subjects who have NOT re-consented to the latest version; verify correct results.

---

### Task 4.4: Subject List and Visit UI

**What:** Build the subject screening log view, subject detail page with visit timeline, and the consent history panel. Include subject status filters, randomisation assignment display, and visit window compliance indicators.

**Design:**

```tsx
// Subject visit timeline component
function VisitTimeline({ visits }: { visits: SubjectVisit[] }) {
  return (
    <div className="relative">
      {visits.map((visit) => (
        <div key={visit.id} className="flex items-center gap-4 py-3 border-b">
          <VisitStatusBadge status={visit.visitStatus} />
          <div className="flex-1">
            <p className="font-medium">{visit.visitName}</p>
            <p className="text-sm text-muted-foreground">
              Scheduled: {formatDate(visit.scheduledDate)}
              {visit.actualDate && ` | Actual: ${formatDate(visit.actualDate)}`}
            </p>
          </div>
          {visit.isInWindow === false && (
            <Badge variant="destructive">Out of Window</Badge>
          )}
          {visit.visitStatus === 'scheduled' && (
            <Button size="sm" variant="outline">Complete Visit</Button>
          )}
        </div>
      ))}
    </div>
  );
}
```

**Testing:**
- Verify screening log shows all subjects with status, consent date, and screening/randomisation numbers.
- Verify visit timeline displays scheduled, completed, and missed visits with correct badges.
- Verify out-of-window visits are visually flagged with destructive badge.
- Verify consent history panel shows version progression with dates and types.
- Verify filtering by subject status works correctly.

---

## Phase 5 — Safety, Deviations, and Monitoring

**Goal:** Implement adverse event reporting, protocol deviation management with CAPA, monitoring visit scheduling and findings capture, and risk-based monitoring scoring.

**Duration estimate:** 4-5 weeks

**Dependencies:** Phase 4 (Tasks 4.1, 4.2)

### Task 5.1: Adverse Event Reporting API

**What:** Implement CRUD for adverse events with CDASH AE domain fields (ae_term, ae_decode, severity, causality, outcome) as relational columns. Extended safety data (seriousness criteria, E2B fields, concomitant medications) stored in safety_details JSONB. Support SAE flagging and initial safety report creation.

**Design:**

```typescript
// apps/api/src/routes/safety/adverse-events.ts
fastify.post('/subjects/:subjectId/adverse-events', {
  preHandler: [requirePermission('deviation.report')],
}, async (request, reply) => {
  const { subjectId } = request.params;
  const subject = await getSubjectById(subjectId);

  const ae = await db.insert(adverseEvents).values({
    subjectId,
    studyId: subject.studyId,
    siteId: subject.siteId,
    aeTerm: request.body.aeTerm,
    aeDecode: request.body.aeDecode,
    aeSoc: request.body.aeSoc,
    onsetDate: request.body.onsetDate,
    severity: request.body.severity,
    isSerious: request.body.isSerious,
    causality: request.body.causality,
    outcome: request.body.outcome,
    safetyDetails: request.body.safetyDetails || {},
    reportedBy: request.user.userId,
    reportedDate: new Date().toISOString().split('T')[0],
  }).returning();

  // If SAE, trigger notification workflow
  if (request.body.isSerious) {
    await notificationService.sendSAEAlert(ae[0], subject, request.user);
  }

  return reply.status(201).send(ae[0]);
});
```

**Testing:**
- Report a non-serious AE; verify all CDASH fields stored correctly.
- Report an SAE; verify is_serious=true and notification is triggered.
- Store safety_details with seriousness criteria, hospitalization dates, dose modification; verify JSONB.
- Query all SAEs for a study; verify filtering by is_serious works.
- Query AEs by MedDRA preferred term (ae_decode); verify index performance.
- Verify audit trail captures AE creation and all subsequent updates.

---

### Task 5.2: Protocol Deviation and CAPA Management

**What:** Implement protocol deviation reporting with ICH E6 categorisation (eligibility, informed_consent, protocol_procedure, ip_management, safety_reporting, other), severity classification (minor, major, critical), and CAPA workflow (open > under_review > capa_required > capa_in_progress > resolved > closed). CAPA details stored in capa_details JSONB.

**Design:**

```typescript
// apps/api/src/routes/deviations/index.ts
const DeviationStatusTransitions: Record<string, string[]> = {
  open: ['under_review'],
  under_review: ['capa_required', 'resolved'],
  capa_required: ['capa_in_progress'],
  capa_in_progress: ['resolved'],
  resolved: ['closed'],
};

fastify.post('/studies/:studyId/sites/:siteId/deviations', {
  preHandler: [requirePermission('deviation.report')],
}, async (request, reply) => {
  const deviationNumber = await generateDeviationNumber(request.params.studyId, request.params.siteId);

  const deviation = await db.insert(protocolDeviations).values({
    studyId: request.params.studyId,
    siteId: request.params.siteId,
    subjectId: request.body.subjectId,
    deviationNumber,
    deviationDate: request.body.deviationDate,
    category: request.body.category,
    severity: request.body.severity,
    description: request.body.description,
    status: 'open',
    reportedBy: request.user.userId,
    reportedDate: new Date().toISOString().split('T')[0],
  }).returning();

  return reply.status(201).send(deviation[0]);
});

// CAPA update
fastify.patch('/deviations/:deviationId/capa', {
  preHandler: [requirePermission('deviation.approve')],
}, async (request, reply) => {
  const deviation = await getDeviationById(request.params.deviationId);

  const updated = await db.update(protocolDeviations).set({
    capaDetails: request.body.capaDetails,
    status: request.body.status,
    resolutionDate: request.body.status === 'resolved' ? new Date().toISOString().split('T')[0] : null,
  }).where(eq(protocolDeviations.id, request.params.deviationId)).returning();

  return reply.send(updated[0]);
});
```

**Testing:**
- Report a deviation with category='protocol_procedure', severity='major'; verify deviation_number auto-generated.
- Transition deviation through full CAPA workflow; verify each transition is valid.
- Attempt invalid transition (open > capa_in_progress); verify 422.
- Store CAPA details with root cause, corrective/preventive actions, and due date; verify JSONB.
- Query all open deviations for a site; verify filtering.
- Query deviation counts by category and severity for a study; verify aggregation.

---

### Task 5.3: Monitoring Visit Management

**What:** Implement monitoring visit scheduling (pre_study, site_initiation, interim, close_out, for_cause, remote), findings capture with severity classification, follow-up tracking, and monitoring report data in JSONB.

**Design:**

```typescript
// apps/api/src/routes/monitoring/visits.ts
fastify.post('/studies/:studyId/sites/:siteId/monitoring-visits', {
  preHandler: [requirePermission('monitoring.schedule')],
}, async (request, reply) => {
  const visit = await db.insert(monitoringVisits).values({
    studyId: request.params.studyId,
    siteId: request.params.siteId,
    monitorId: request.body.monitorId || request.user.userId,
    visitType: request.body.visitType,
    plannedDate: request.body.plannedDate,
    status: 'planned',
  }).returning();

  return reply.status(201).send(visit[0]);
});

// Add finding to monitoring visit
fastify.post('/monitoring-visits/:visitId/findings', {
  preHandler: [requirePermission('monitoring.schedule')],
}, async (request, reply) => {
  const finding = await db.insert(monitoringFindings).values({
    monitoringVisitId: request.params.visitId,
    findingType: request.body.findingType,
    category: request.body.category,
    description: request.body.description,
    subjectId: request.body.subjectId,
    actionRequired: request.body.actionRequired,
    dueDate: request.body.dueDate,
    status: 'open',
  }).returning();

  return reply.status(201).send(finding[0]);
});
```

**Testing:**
- Schedule a monitoring visit; verify status='planned' with correct planned_date.
- Complete a monitoring visit with report_data JSONB (subjects reviewed, SDV count, queries); verify.
- Add 3 findings (critical, major, minor); verify all linked to the visit.
- Respond to a finding and verify it transitions to 'responded'.
- Query overdue findings (due_date < today, status='open'); verify results.
- Verify only users with 'monitoring.schedule' permission can create visits and findings.

---

### Task 5.4: Risk-Based Monitoring (RBM) Scoring

**What:** Implement a periodic RBM scoring job that computes risk scores per site based on enrollment rate, deviation rate, data quality (query rate), and safety signal frequency. Store scores in a dedicated table or as part of site analytics. Trigger automated review alerts when scores exceed thresholds.

**Design:**

```typescript
// apps/api/src/services/rbm.service.ts
interface RBMScore {
  enrollmentRisk: number;    // 0-100: how far behind target enrollment?
  dataQualityRisk: number;   // 0-100: query rate, missing data percentage
  complianceRisk: number;    // 0-100: deviation rate, open findings count
  safetyRisk: number;        // 0-100: SAE rate relative to study average
  overallRiskScore: number;  // weighted composite
}

export async function computeRBMScore(studyId: string, siteId: string): Promise<RBMScore> {
  const site = await getSiteWithMetrics(siteId);
  const studyAvg = await getStudyAverageMetrics(studyId);

  const enrollmentRisk = computeEnrollmentRisk(site, studyAvg);
  const dataQualityRisk = computeDataQualityRisk(site, studyAvg);
  const complianceRisk = computeComplianceRisk(site, studyAvg);
  const safetyRisk = computeSafetyRisk(site, studyAvg);

  const overallRiskScore =
    enrollmentRisk * 0.25 +
    dataQualityRisk * 0.25 +
    complianceRisk * 0.30 +
    safetyRisk * 0.20;

  return { enrollmentRisk, dataQualityRisk, complianceRisk, safetyRisk, overallRiskScore };
}
```

**Testing:**
- Compute RBM for a site with 50% enrollment shortfall; verify enrollmentRisk > 50.
- Compute RBM for a site with 0 deviations; verify complianceRisk near 0.
- Verify that a site with overallRiskScore > 70 triggers a review alert.
- Verify scores are persisted and can be queried historically (trend over time).
- Verify all component scores sum correctly to the weighted overall score.

---

### Task 5.5: Safety and Monitoring UI

**What:** Build the adverse event list/detail views, deviation list with CAPA workflow controls, monitoring visit calendar, findings tracker, and RBM dashboard with risk heatmap by site.

**Testing:**
- Verify AE list shows all events with severity colour coding and SAE flag.
- Verify deviation list shows open/closed counts and CAPA status progression.
- Verify monitoring visit calendar displays planned, completed, and overdue visits.
- Verify findings tracker shows open items grouped by site with due date countdown.
- Verify RBM heatmap renders all sites with colour-coded risk scores.

---

## Phase 6 — Document Management (eTMF)

**Goal:** Implement electronic Trial Master File management with document upload, versioning, TMF Reference Model classification, and expiration tracking.

**Duration estimate:** 3 weeks

**Dependencies:** Phase 3 (Task 3.1)

### Task 6.1: Document Upload and Storage

**What:** Implement document upload to S3-compatible storage with SHA-256 checksum verification, versioning, and mime type validation. Store metadata in the documents table with tmf_metadata JSONB for TMF classification.

**Design:**

```typescript
// apps/api/src/routes/documents/index.ts
import { PutObjectCommand, GetObjectCommand } from '@aws-sdk/client-s3';
import { createHash } from 'crypto';

fastify.post('/studies/:studyId/documents', {
  preHandler: [requirePermission('document.upload')],
}, async (request, reply) => {
  const file = await request.file();
  const buffer = await file.toBuffer();
  const checksum = createHash('sha256').update(buffer).digest('hex');

  const key = `${request.params.studyId}/${crypto.randomUUID()}/${file.filename}`;
  await s3Client.send(new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    Body: buffer,
    ContentType: file.mimetype,
    Metadata: { checksum },
  }));

  const doc = await db.insert(documents).values({
    studyId: request.params.studyId,
    siteId: request.body.siteId,
    title: request.body.title,
    documentType: request.body.documentType,
    version: request.body.version,
    fileName: file.filename,
    filePath: key,
    fileSizeBytes: buffer.length,
    mimeType: file.mimetype,
    checksumSha256: checksum,
    status: 'draft',
    uploadedBy: request.user.userId,
    tmfMetadata: request.body.tmfMetadata || {},
    effectiveDate: request.body.effectiveDate,
    expirationDate: request.body.expirationDate,
  }).returning();

  return reply.status(201).send(doc[0]);
});
```

**Testing:**
- Upload a PDF document; verify S3 storage, checksum, and metadata record created.
- Download the same document; verify checksum matches (integrity verification).
- Upload a document with TMF classification (zone 3, section 3.1, artifact 3.1.1); verify tmf_metadata JSONB.
- Attempt to upload a file exceeding size limit; verify rejection.
- Verify document version management: upload v2 of a document; verify v1 can still be retrieved.
- Verify only users with 'document.upload' permission can upload.

---

### Task 6.2: TMF Completeness Reporting

**What:** Implement TMF completeness dashboard that compares uploaded documents against the ICH TMF Reference Model's required artifacts. Show completeness by zone, section, and site. Alert on missing core artifacts.

**Design:**

```typescript
// apps/api/src/routes/documents/tmf-completeness.ts
fastify.get('/studies/:studyId/tmf-completeness', {
  preHandler: [requirePermission('document.upload')],
}, async (request, reply) => {
  const { studyId } = request.params;

  const completeness = await db.execute(sql`
    SELECT
      d.tmf_metadata->>'zone_name' AS zone,
      d.tmf_metadata->>'section_name' AS section,
      d.tmf_metadata->>'artifact_name' AS artifact,
      (d.tmf_metadata->>'is_core')::boolean AS is_core,
      COUNT(*) AS document_count,
      COUNT(*) FILTER (WHERE d.status = 'approved') AS approved_count,
      COUNT(*) FILTER (WHERE d.status = 'draft') AS draft_count
    FROM documents d
    WHERE d.study_id = ${studyId}
      AND d.tmf_metadata ? 'zone'
    GROUP BY zone, section, artifact, is_core
    ORDER BY zone, section, artifact
  `);

  return reply.send(completeness);
});
```

**Testing:**
- Upload documents for zones 1-3 of a study; verify completeness report shows 3 zones with document counts.
- Verify core artifacts missing from the study are flagged in the report.
- Verify per-site TMF completeness (filter by site_id).
- Verify expired documents (expiration_date < today) are flagged.

---

### Task 6.3: Document Management UI

**What:** Build the eTMF document browser with TMF zone/section navigation, document upload form with TMF classification selectors, document approval workflow controls, and expiration alert list.

**Testing:**
- Verify TMF browser shows zone tree with document counts per section.
- Verify document upload form includes TMF zone/section/artifact dropdowns.
- Verify document approval workflow (draft > under_review > approved) works from UI.
- Verify expiration alerts show documents expiring within 30 days.

---

## Phase 7 — Financial Management

**Goal:** Implement site contracts, budget management, milestone payment tracking, and invoice reconciliation.

**Duration estimate:** 2-3 weeks

**Dependencies:** Phase 5 (Task 5.3 for monitoring visit milestones)

### Task 7.1: Site Contract and Budget API

**What:** Implement CRUD for site contracts with budget breakdown in budget_details JSONB. Support line item types: startup, per_subject, per_visit, screen_fail, closeout. Track total budget, accrued amount, and paid amount.

**Design:**

```typescript
// apps/api/src/routes/financials/contracts.ts
fastify.post('/studies/:studyId/sites/:siteId/contracts', {
  preHandler: [requirePermission('payment.approve')],
}, async (request, reply) => {
  const contract = await db.insert(siteContracts).values({
    studyId: request.params.studyId,
    siteId: request.params.siteId,
    currencyCode: request.body.currencyCode || 'USD',
    totalBudget: request.body.totalBudget,
    status: 'draft',
    budgetDetails: request.body.budgetDetails,
  }).returning();

  return reply.status(201).send(contract[0]);
});
```

**Testing:**
- Create a contract with budget breakdown (startup fee, per-subject, per-visit); verify total_budget computed.
- Execute a contract; verify status transition draft > negotiation > executed.
- Attempt to create payments against a draft contract; verify rejection (must be executed).
- Verify budget_details JSONB stores line items with type, unit_cost, quantity, and total.

---

### Task 7.2: Payment Tracking

**What:** Implement payment creation, approval workflow, and invoice management. Payments are linked to contracts and can be type-specific (milestone, per_subject, per_visit, screen_fail). Payment_details JSONB stores subjects/visits covered and adjustments.

**Testing:**
- Create a per-subject payment for 3 enrolled subjects; verify amount calculation.
- Transition payment through pending > invoiced > approved > paid; verify each transition.
- Verify payment_details JSONB stores subjects_covered and period.
- Generate a payment summary for a site: total budget, total paid, total outstanding.

---

### Task 7.3: Financial Dashboard UI

**What:** Build the financial overview page showing budget vs. actuals by site, payment status tracker, and invoice list with approval controls.

**Testing:**
- Verify budget vs. actuals chart renders correctly for each site.
- Verify payment status table shows all payments grouped by status.
- Verify only users with 'payment.approve' permission see approval controls.

---

## Phase 8 — CDISC Export and Regulatory Compliance

**Goal:** Implement CDISC ODM XML/JSON export, CDASH domain mapping, and the electronic signature workflow for regulatory-grade data.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 5 (Tasks 5.1, 5.2 for safety data), Phase 4 (Task 4.2 for visit data)

### Task 8.1: CDISC ODM Export

**What:** Implement ODM v1.3.2 XML export and ODM v2.0 JSON export for study metadata (visit schedules, form definitions), clinical data (subject visits, AEs, demographics), and administrative data (users, sites). This is the primary data portability format.

**Design:**

```typescript
// packages/cdisc/src/odm/export.ts
export function generateODMXml(study: Study, subjects: Subject[], visits: SubjectVisit[]): string {
  const builder = new XMLBuilder({
    format: true,
    ignoreAttributes: false,
    attributeNamePrefix: '@_',
  });

  const odm = {
    ODM: {
      '@_FileType': 'Snapshot',
      '@_FileOID': `CTMS-${study.protocolNumber}-${new Date().toISOString()}`,
      '@_CreationDateTime': new Date().toISOString(),
      '@_ODMVersion': '1.3.2',
      Study: {
        '@_OID': study.id,
        GlobalVariables: {
          StudyName: study.protocolTitle,
          StudyDescription: study.shortTitle,
          ProtocolName: study.protocolNumber,
        },
        MetaDataVersion: buildMetaDataVersion(study),
      },
      ClinicalData: {
        '@_StudyOID': study.id,
        SubjectData: subjects.map(s => buildSubjectData(s, visits)),
      },
    },
  };

  return builder.build(odm);
}
```

**Testing:**
- Export a study with 3 subjects and 5 visits each; verify valid ODM 1.3.2 XML against the CDISC ODM XSD schema.
- Verify ODM XML contains GlobalVariables, MetaDataVersion, and ClinicalData sections.
- Verify subject demographics are mapped to CDASH DM domain variable names.
- Verify adverse events are mapped to CDASH AE domain variable names.
- Export ODM v2.0 JSON; verify valid JSON structure matching ODM v2.0 specification.
- Verify export includes AuditRecord elements with user, timestamp, and action.

---

### Task 8.2: Electronic Signature Workflow

**What:** Implement the 21 CFR Part 11 compliant electronic signature workflow. Users must re-authenticate (provide password) to sign a record. The signature captures signer name, meaning (Approval/Review/Authorship), timestamp, and a cryptographic hash binding the signature to the record's current state.

**Design:**

```typescript
// apps/api/src/services/esignature.service.ts
export async function signRecord(
  tableName: string, recordId: string,
  signerId: string, password: string,
  signatureMeaning: string,
): Promise<ElectronicSignature> {
  // Re-authenticate the signer (21 CFR Part 11 requirement)
  const user = await getUserById(signerId);
  const isAuthenticated = await verifyPassword(password, user.credentialHash);
  if (!isAuthenticated) {
    throw new AuthenticationError('Signature authentication failed');
  }

  // Compute hash of the record's current state
  const record = await getRecordByTableAndId(tableName, recordId);
  const recordHash = createHash('sha256')
    .update(JSON.stringify(record))
    .digest('hex');

  const signature = await db.insert(electronicSignatures).values({
    tableName,
    recordId,
    signerId,
    signerName: user.fullName,
    signatureMeaning,
    signatureHash: recordHash,
    isValid: true,
  }).returning();

  // Audit log the signature event
  await addAuditEntry(tableName, recordId, 'SIGN', {
    signerName: user.fullName,
    signatureMeaning,
    signatureHash: recordHash,
  }, signerId);

  return signature[0];
}
```

**Testing:**
- Sign a study record with correct password; verify signature created with signer name, meaning, and hash.
- Attempt to sign with incorrect password; verify authentication failure (no signature created).
- Modify the signed record and verify the old signature's hash no longer matches (integrity check).
- Verify signature includes ISO 8601 timestamp and printed name per 21 CFR Part 11.
- Verify the audit trail records the SIGN event with full details.
- Verify a user cannot sign a record they do not have permission to access.

---

### Task 8.3: ICH E2B(R3) Safety Report Export

**What:** Implement export of serious adverse event data in ICH E2B(R3) compatible format for regulatory submission. Generate Individual Case Safety Reports (ICSRs) from adverse event and safety report data.

**Testing:**
- Export an SAE as an E2B(R3) compatible XML; verify structure matches E2B schema.
- Verify all required E2B fields are populated: case ID, reporter, patient demographics, reaction, suspect drug.
- Verify the export includes case narrative generated from structured AE data.
- Export a follow-up report referencing the initial report; verify case ID linking.

---

## Phase 9 — AI-Assisted Analytics

**Goal:** Implement the AI analytics layer: enrollment forecasting, risk-based monitoring scoring via ML, and the AI predictions storage and audit framework.

**Duration estimate:** 4-5 weeks

**Dependencies:** Phase 8 (Task 8.1), Phase 7 (Task 7.1), Phase 5 (Tasks 5.1, 5.4)

### Task 9.1: AI Service Infrastructure

**What:** Set up the Python FastAPI AI microservice with health checks, model registry, and prediction storage integration. Implement the `/predict` endpoint framework that all AI features use. Store predictions in the ai_predictions table with model version, input hash, and explanation JSONB.

**Design:**

```python
# services/ai/api/main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import hashlib, json

app = FastAPI(title="CTMS AI Service", version="1.0.0")

class PredictionRequest(BaseModel):
    study_id: str
    prediction_type: str  # enrollment_forecast, site_risk, dropout_risk, safety_signal
    target_id: str | None = None
    target_type: str | None = None  # site, subject, study
    input_data: dict

class PredictionResponse(BaseModel):
    prediction: dict
    model_version: str
    confidence: float
    explanation: dict
    input_hash: str

@app.post("/predict", response_model=PredictionResponse)
async def predict(req: PredictionRequest):
    input_hash = hashlib.sha256(json.dumps(req.input_data, sort_keys=True).encode()).hexdigest()

    if req.prediction_type == "enrollment_forecast":
        result = await enrollment_model.predict(req.input_data)
    elif req.prediction_type == "site_risk":
        result = await site_risk_model.predict(req.input_data)
    else:
        raise HTTPException(400, f"Unknown prediction type: {req.prediction_type}")

    return PredictionResponse(
        prediction=result.prediction,
        model_version=result.model_version,
        confidence=result.confidence,
        explanation=result.explanation,
        input_hash=input_hash,
    )
```

**Testing:**
- Call `/predict` with prediction_type='enrollment_forecast'; verify response contains prediction, confidence, and explanation.
- Verify input_hash is deterministic (same input produces same hash).
- Verify model_version is returned in every prediction response.
- Verify `/health` endpoint reports model readiness status.
- Verify AI service handles invalid prediction types with 400 error.

---

### Task 9.2: Enrollment Forecasting Model

**What:** Implement an enrollment forecasting model that predicts when a study will reach its target enrollment based on current enrollment rates, site activation timeline, and historical patterns. Output predicted enrollment date, confidence interval, and recommendations.

**Design:**

```python
# services/ai/src/enrollment/forecast.py
import pandas as pd
from sklearn.linear_model import LinearRegression
from datetime import timedelta

class EnrollmentForecaster:
    def __init__(self):
        self.model_version = "enrollment-v1.0.0"

    async def predict(self, input_data: dict) -> PredictionResult:
        enrollment_history = pd.DataFrame(input_data["enrollment_history"])
        target = input_data["target_enrollment"]
        active_sites = input_data["active_site_count"]

        # Fit linear trend on cumulative enrollment
        X = enrollment_history["day_number"].values.reshape(-1, 1)
        y = enrollment_history["cumulative_enrolled"].values
        model = LinearRegression().fit(X, y)

        current_rate = model.coef_[0]  # subjects per day
        remaining = target - y[-1]

        if current_rate <= 0:
            days_to_target = float('inf')
        else:
            days_to_target = remaining / current_rate

        predicted_date = pd.Timestamp.now() + timedelta(days=days_to_target)

        return PredictionResult(
            prediction={
                "predicted_enrollment_date": predicted_date.isoformat(),
                "current_rate_per_month": round(current_rate * 30, 1),
                "needed_rate_per_month": round(remaining / max(1, days_to_target) * 30, 1),
                "days_to_target": round(days_to_target),
            },
            model_version=self.model_version,
            confidence=0.75,
            explanation={
                "method": "linear_regression",
                "data_points": len(enrollment_history),
                "r_squared": round(model.score(X, y), 3),
            },
        )
```

**Testing:**
- Provide enrollment history with steady rate; verify predicted date is reasonable.
- Provide enrollment history with zero rate; verify model handles gracefully (no division by zero).
- Provide enrollment history with accelerating rate; verify prediction accounts for trend.
- Verify confidence interval widens with fewer data points.
- Verify prediction is stored in ai_predictions table with model_input_hash.

---

### Task 9.3: Enrollment Forecasting and AI Dashboard UI

**What:** Build the enrollment analytics dashboard showing actual vs. predicted enrollment curves, site-level enrollment heatmap, AI prediction history, and model explanation panels. Include the AI audit log showing all predictions with their inputs, outputs, and model versions.

**Testing:**
- Verify enrollment chart shows actual (solid line) and predicted (dashed line) curves.
- Verify site heatmap shows enrollment rate by site with colour coding.
- Verify AI prediction history table shows all predictions with model version and confidence.
- Verify clicking a prediction shows the full explanation JSONB (feature importance, data points used).

---

## Phase 10 — Decentralised Trial Support

**Goal:** Implement eConsent workflows, telehealth visit capture, remote data ingestion via HL7 FHIR R4, and wearable device integration for decentralised/hybrid trials.

**Duration estimate:** 4-5 weeks

**Dependencies:** Phase 9 (Task 9.1), Phase 4 (Tasks 4.2, 4.3)

### Task 10.1: eConsent Workflow

**What:** Implement electronic consent for remote participants. Build a patient-facing consent form renderer that presents the ICF document, collects acknowledgment of each section, records the electronic signature (distinct from the staff e-signature in Phase 8), and stores the consent event in the subject's consent_info JSONB.

**Design:**

```typescript
// apps/api/src/routes/econsent/index.ts
fastify.post('/econsent/:studyId/consent', {
  // Note: this endpoint uses a patient-facing auth token, not staff auth
  preHandler: [requirePatientToken],
}, async (request, reply) => {
  const { subjectId, consentVersion, sectionAcknowledgments, signatureData } = request.body;

  // Verify all required sections acknowledged
  const requiredSections = await getConsentSections(request.params.studyId, consentVersion);
  const allAcknowledged = requiredSections.every(s =>
    sectionAcknowledgments.includes(s.sectionId)
  );

  if (!allAcknowledged) {
    return reply.status(422).send({ error: 'All sections must be acknowledged' });
  }

  // Record eConsent
  const consent = await recordEConsent(subjectId, {
    version: consentVersion,
    type: 'econsent',
    date: new Date().toISOString().split('T')[0],
    sectionAcknowledgments,
    signatureData,
    ipAddress: request.ip,
    userAgent: request.headers['user-agent'],
  });

  return reply.status(201).send(consent);
});
```

**Testing:**
- Complete eConsent with all sections acknowledged; verify consent recorded with signature data.
- Attempt eConsent without acknowledging all sections; verify 422.
- Verify eConsent records IP address and user agent for audit purposes.
- Verify consent_info JSONB updated with is_econsent=true.
- Verify audit trail captures the full eConsent event.

---

### Task 10.2: HL7 FHIR R4 Integration

**What:** Implement FHIR R4 client for ingesting patient data from EHR systems. Support the ResearchStudy and ResearchSubject resources for study registration. Implement FHIR Patient resource mapping to subject demographics for eligibility screening support.

**Design:**

```typescript
// apps/api/src/services/fhir.service.ts
import { FhirClient } from 'fhir-kit-client';

export class FHIRService {
  private client: FhirClient;

  async searchEligiblePatients(studyId: string, fhirServerUrl: string): Promise<FHIRPatient[]> {
    this.client = new FhirClient({ baseUrl: fhirServerUrl });

    const study = await getStudyById(studyId);
    const criteria = await getEligibilityCriteria(studyId);

    // Build FHIR search parameters from structured eligibility criteria
    const searchParams = buildFHIRSearchFromCriteria(criteria);

    const bundle = await this.client.search({
      resourceType: 'Patient',
      searchParams,
    });

    return bundle.entry?.map(e => mapFHIRPatientToLocal(e.resource)) || [];
  }

  async publishResearchStudy(study: Study): Promise<void> {
    const fhirStudy = mapStudyToFHIRResearchStudy(study);
    await this.client.create({ resourceType: 'ResearchStudy', body: fhirStudy });
  }
}
```

**Testing:**
- Connect to a FHIR test server; retrieve Patient resources; verify mapping to subject demographics.
- Publish a study as a FHIR ResearchStudy resource; verify structure matches FHIR R4 spec.
- Search patients by age and gender criteria; verify FHIR search parameters are correct.
- Handle FHIR server connection failure gracefully; verify error logging and retry logic.

---

### Task 10.3: Remote Monitoring Data Ingestion

**What:** Implement endpoints for ingesting data from wearable devices and remote monitoring platforms. Store ingested data in subject visit clinical_data JSONB. Support ePRO (electronic patient-reported outcomes) questionnaire submission.

**Testing:**
- Submit wearable data (heart rate, step count) for a subject; verify stored in clinical_data JSONB.
- Submit ePRO questionnaire responses; verify stored and linked to the correct visit.
- Verify data ingestion timestamps are recorded for audit purposes.
- Handle duplicate submissions idempotently.

---

## Phase 11 — AI-Native Advanced Features

**Goal:** Implement the differentiating AI features: protocol eligibility parsing with LLMs, TMF document drafting, natural language assistant for clinical operations, and predictive protocol feasibility.

**Duration estimate:** 5-6 weeks

**Dependencies:** Phase 10 (Task 10.2), Phase 9 (Tasks 9.1, 9.2), Phase 6 (Task 6.1)

### Task 11.1: AI Protocol Eligibility Parsing

**What:** Use LLMs (Claude API) to parse protocol inclusion/exclusion criteria from uploaded protocol documents (PDF/DOCX). Extract structured criteria (field, operator, value) and store in the protocol_definition JSONB. These structured criteria drive the FHIR-based patient matching from Phase 10.

**Design:**

```python
# services/ai/src/eligibility/parser.py
from anthropic import Anthropic

class EligibilityParser:
    def __init__(self):
        self.client = Anthropic()
        self.model_version = "eligibility-parser-v1.0.0"

    async def parse_criteria(self, protocol_text: str) -> list[dict]:
        response = self.client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=4096,
            system="You are a clinical trial protocol analyst. Extract inclusion and exclusion criteria as structured JSON.",
            messages=[{
                "role": "user",
                "content": f"""Parse the following protocol eligibility section into structured criteria.
                For each criterion, extract:
                - id: sequential identifier (IE01, IE02, EX01, etc.)
                - type: "inclusion" or "exclusion"
                - text: original criterion text
                - parsed: structured form with field, operator, value where possible

                Protocol text:
                {protocol_text}"""
            }],
        )

        criteria = json.loads(response.content[0].text)
        return criteria
```

**Testing:**
- Parse a sample protocol eligibility section; verify structured criteria extracted with correct types.
- Verify age criteria parsed as `{"field": "age", "operator": ">=", "value": 18}`.
- Verify diagnosis criteria parsed with appropriate text and type classification.
- Store parsed criteria in protocol_definition JSONB; verify queryable.
- Verify model version and input hash are logged for audit trail.

---

### Task 11.2: TMF Document Drafting with Generative AI

**What:** Implement LLM-powered drafting of TMF documents (monitoring visit reports, informed consent form templates, regulatory submission letters) from structured trial data. Generate drafts that reference actual trial data (site names, subject counts, deviation summaries) and present them for human review before filing.

**Testing:**
- Generate a monitoring visit report draft from visit data and findings; verify it includes site name, visit date, subjects reviewed, and findings summary.
- Generate an ICF template from protocol eligibility criteria and study arms; verify sections are appropriate.
- Verify all generated documents are marked as 'draft' status (never auto-approved).
- Verify the AI generation event is logged with model version and input data hash.

---

### Task 11.3: Natural Language Assistant

**What:** Implement a conversational assistant for clinical operations staff that can answer questions about enrollment status, site performance, visit schedules, and supply levels using natural language. The assistant queries the CTMS database and presents formatted answers.

**Design:**

```python
# services/ai/src/assistant/query_agent.py
class CTMSAssistant:
    async def answer(self, question: str, study_id: str, user_context: dict) -> str:
        # Step 1: Classify the question type
        intent = await self.classify_intent(question)

        # Step 2: Generate appropriate database query
        if intent == "enrollment_status":
            data = await self.query_enrollment(study_id)
        elif intent == "site_performance":
            data = await self.query_site_metrics(study_id)
        elif intent == "visit_schedule":
            data = await self.query_upcoming_visits(study_id)
        elif intent == "safety_summary":
            data = await self.query_safety_data(study_id)
        else:
            return "I can help with enrollment status, site performance, visit schedules, and safety summaries."

        # Step 3: Format response using LLM
        response = await self.format_response(question, data)
        return response
```

**Testing:**
- Ask "How is enrollment going for this study?" — verify response includes actual vs. target counts.
- Ask "Which sites are behind on enrollment?" — verify response lists underperforming sites.
- Ask "How many SAEs have been reported this month?" — verify accurate count.
- Ask an out-of-scope question; verify graceful fallback response.
- Verify all assistant interactions are logged with question, response, and data sources.
- Verify the assistant respects RBAC: it only queries data the user has permission to access.

---

### Task 11.4: Predictive Protocol Feasibility

**What:** Implement a feasibility analysis tool that takes a draft protocol (or structured criteria) and predicts enrollment rates, site performance, and dropout risk by specialty and region. Uses historical trial data and published benchmarks.

**Testing:**
- Submit a draft Phase III oncology protocol; verify prediction includes estimated enrollment timeline, dropout rate, and recommended site count.
- Compare predictions against different protocol designs (relaxed vs. strict eligibility); verify more restrictive criteria predict slower enrollment.
- Verify prediction confidence increases with more historical data available.
- Verify feasibility report includes actionable recommendations (e.g., "Consider adding sites in US Southeast").

---

## Phase 12 — Production Hardening and Launch

**Goal:** Prepare the system for production deployment with security hardening, performance optimisation, load testing, monitoring, and validation documentation.

**Duration estimate:** 4-5 weeks

**Dependencies:** All previous phases

### Task 12.1: Security Hardening

**What:** Implement OWASP Top 10:2025 mitigations, HIPAA-compliant data encryption (at rest and in transit), GDPR data subject rights endpoints (export, deletion), penetration testing, and security audit. Implement rate limiting, brute force protection, and session management hardening.

**Design:**

```typescript
// Security hardening checklist implementation
// 1. Data at rest encryption: PostgreSQL TDE or application-level encryption for PII
// 2. TLS 1.3 for all connections (API, database, S3)
// 3. Content Security Policy headers
// 4. SQL injection prevention (parameterised queries via Drizzle - already handled)
// 5. CORS restricted to known origins
// 6. Rate limiting per IP and per user
// 7. Brute force protection: account lockout after 5 failed login attempts
// 8. Session fixation prevention
// 9. GDPR Article 17 (right to erasure) endpoint for subject data pseudonymisation
// 10. Audit log tamper detection (hash chain)

// Audit log hash chain for tamper detection
export async function appendAuditWithHashChain(entry: AuditEntry): Promise<void> {
  const previousEntry = await getLastAuditEntry();
  const previousHash = previousEntry?.chainHash || '0'.repeat(64);
  const chainHash = createHash('sha256')
    .update(previousHash + JSON.stringify(entry))
    .digest('hex');

  await db.insert(auditTrail).values({ ...entry, chainHash });
}
```

**Testing:**
- Run OWASP ZAP scan against the API; verify zero high/critical findings.
- Verify TLS 1.3 is enforced for all connections.
- Verify account lockout after 5 failed login attempts; verify unlock after cooldown period.
- Verify GDPR data export endpoint returns all subject data in machine-readable format.
- Verify GDPR data deletion pseudonymises PII but retains safety data per regulatory obligation.
- Verify audit log hash chain detects tampering (modify an entry, verify chain breaks).
- Verify Content-Security-Policy, X-Frame-Options, and HSTS headers are set.

---

### Task 12.2: Performance Optimisation and Load Testing

**What:** Optimise database queries, implement caching (Redis), configure connection pooling, and run load tests simulating a 100-site, 3000-subject Phase III trial with concurrent sponsor, CRO, and site users.

**Design:**

```javascript
// k6 load test script
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 50 },   // Ramp to 50 concurrent users
    { duration: '5m', target: 100 },   // Sustain 100 users
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95) < 500'],  // 95th percentile < 500ms
    http_req_failed: ['rate < 0.01'],    // < 1% error rate
  },
};

export default function () {
  // Simulate typical CRA workflow
  const studies = http.get(`${BASE_URL}/studies`);
  check(studies, { 'studies 200': (r) => r.status === 200 });

  const sites = http.get(`${BASE_URL}/studies/${STUDY_ID}/sites`);
  check(sites, { 'sites 200': (r) => r.status === 200 });

  const subjects = http.get(`${BASE_URL}/studies/${STUDY_ID}/sites/${SITE_ID}/subjects`);
  check(subjects, { 'subjects 200': (r) => r.status === 200 });

  sleep(1);
}
```

**Testing:**
- Run k6 load test with 100 concurrent users; verify p95 response time < 500ms.
- Verify database connection pooling handles 100 concurrent connections.
- Verify enrollment dashboard query performs well with 3000 subjects across 100 sites.
- Verify JSONB queries with GIN indexes perform within acceptable latency.
- Identify and optimise any N+1 query patterns.

---

### Task 12.3: Monitoring, Alerting, and Observability

**What:** Implement application monitoring (Prometheus metrics, Grafana dashboards), structured logging (Pino), distributed tracing (OpenTelemetry), and alerting for critical events (audit trail anomalies, SAE notifications, system errors).

**Testing:**
- Verify Prometheus metrics endpoint exposes request count, latency, and error rate.
- Verify Grafana dashboard shows API response times, database query latency, and active users.
- Verify structured logs include correlation IDs for request tracing.
- Verify alerts fire when error rate exceeds threshold.

---

### Task 12.4: Validation Documentation (21 CFR Part 11)

**What:** Generate the validated system documentation package required for 21 CFR Part 11 compliance: Installation Qualification (IQ), Operational Qualification (OQ), Performance Qualification (PQ) protocols. Document all audit trail mechanisms, electronic signature procedures, and access control configurations.

**Testing:**
- Verify IQ document references the exact software versions, configurations, and infrastructure deployed.
- Verify OQ document maps each 21 CFR Part 11 requirement to a specific test case with pass/fail result.
- Verify PQ document confirms the system performs as intended under realistic operating conditions.
- Verify all test results are traceable to the validation protocol.

---

### Task 12.5: Deployment Automation

**What:** Create Kubernetes manifests and Helm charts for production deployment. Implement blue-green deployment strategy, database migration automation, and rollback procedures. Create operational runbooks.

**Testing:**
- Deploy to a staging environment using Helm; verify all services start and pass health checks.
- Run database migration on staging; verify schema matches expected state.
- Simulate a failed deployment; verify rollback restores the previous version.
- Verify secrets management (database credentials, API keys, S3 credentials) uses Kubernetes secrets or Vault.

---

## Definition of Done

A phase is considered **done** when all of the following criteria are met:

### Code Quality
- [ ] All tasks in the phase have merged PRs with code review approval.
- [ ] TypeScript strict mode compiles with zero errors across all packages.
- [ ] ESLint passes with zero warnings on all source files.
- [ ] No TODO/FIXME comments remain in shipped code (convert to tracked issues).

### Testing
- [ ] Unit test coverage >= 80% for all new services and utilities.
- [ ] Integration tests pass for all API endpoints introduced in the phase.
- [ ] E2E tests (Playwright) cover the primary user workflow for each new UI feature.
- [ ] All tests pass in CI (GitHub Actions) on the main branch.

### Compliance
- [ ] Audit trail correctly logs all CREATE, UPDATE, DELETE, and SIGN operations for new entities.
- [ ] RBAC enforced on all new endpoints; unauthorised access returns 403.
- [ ] No PII appears in application logs (structured logging with field redaction).
- [ ] New database tables have RLS policies if they contain tenant-scoped data.

### Documentation
- [ ] OpenAPI specification updated for all new API endpoints.
- [ ] Architecture Decision Records (ADRs) created for significant design choices.
- [ ] Database migration is reversible (down migration exists and is tested).

### Deployment
- [ ] Docker image builds and runs successfully.
- [ ] Docker Compose local dev environment includes all new services.
- [ ] No hardcoded secrets or environment-specific values in source code.
- [ ] Database migrations run cleanly on an empty database and on the current production schema.

### Review
- [ ] Product owner has accepted the feature against the original specification.
- [ ] At least one domain expert (clinical operations, regulatory, or data management) has reviewed the workflow logic.

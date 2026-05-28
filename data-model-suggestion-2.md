# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Clinical Trial Management System · Created: 2026-05-19

## Philosophy

The event-sourced model treats every state change in the clinical trial lifecycle as an immutable event appended to a central event store. The current state of any entity (study, site, subject, visit) is derived by replaying its event stream. Separate read-optimized projections (materialized views) serve the dashboards, reports, and API queries that clinical operations staff use daily. This is the CQRS (Command Query Responsibility Segregation) pattern applied to regulated clinical data.

This architecture is a natural fit for clinical trials because 21 CFR Part 11 and ICH GCP already demand exactly what event sourcing provides: a complete, immutable, computer-generated audit trail of every creation, modification, and deletion with timestamps, operator identity, old values, new values, and the reason for the change. In a traditional relational model, the audit trail is a secondary concern bolted onto mutable tables via triggers. In an event-sourced model, the audit trail *is* the source of truth — compliance is architectural rather than procedural.

The temporal query capability is particularly valuable: regulators and monitors frequently need to answer questions like "What was the enrollment status of Site 042 on March 15?" or "Show me the protocol deviation history before and after Amendment 3." Event replay makes these queries straightforward without maintaining separate temporal tables.

**Best for:** Organizations where regulatory audit defensibility, temporal querying, and complete traceability are the highest priorities, and where the engineering team has experience with event-driven architectures.

**Trade-offs:**
- (+) Audit trail is inherent — not a bolted-on afterthought; simplifies 21 CFR Part 11 validation
- (+) Full temporal query support: reconstruct any entity's state at any point in time
- (+) Event streams power real-time AI monitoring agents and anomaly detection
- (+) Adding new event types does not require schema migration of existing data
- (-) Higher engineering complexity; requires expertise in event sourcing and projection management
- (-) Read model (projections) must be rebuilt if projection logic changes; can be slow for large event streams
- (-) Eventual consistency between event store and read models adds UI complexity
- (-) Storage grows faster than a mutable model (all history retained, not just current state)
- (-) Complex ad-hoc queries require well-designed projections; cannot just "join tables"

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| 21 CFR Part 11 | The event store *is* the audit trail — every event includes operator, timestamp, old state, new state, and reason. No separate audit mechanism needed |
| EU Annex 11 | Immutable event log satisfies computerized system data integrity requirements |
| ICH E6(R3) GCP | Risk-based monitoring events, protocol deviation events, and safety signal events are first-class event types |
| CDISC ODM v2.0 | ODM-JSON export is generated from read projections; event metadata maps to ODM AuditRecord elements |
| ICH E2B(R3) | Safety report events generate E2B-compliant case safety reports via a dedicated projection |
| HL7 FHIR R5 | FHIR ResearchStudy and ResearchSubject resources are read projections rebuilt from study and subject event streams |
| ICH TMF Reference Model | Document lifecycle events (upload, review, approve, supersede) map to TMF artifact state transitions |
| ISO 8601 | All event timestamps use TIMESTAMPTZ with ISO 8601 formatting |

---

## Event Store (Write Side)

### Core Event Tables

```sql
-- The single source of truth for the entire system
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                 -- aggregate root ID (e.g., study ID, subject ID)
    stream_type     VARCHAR(100) NOT NULL,          -- e.g., 'Study', 'Site', 'Subject', 'MonitoringVisit'
    event_type      VARCHAR(200) NOT NULL,          -- e.g., 'SubjectEnrolled', 'DeviationReported', 'SiteActivated'
    event_version   INTEGER NOT NULL,               -- monotonically increasing per stream
    payload         JSONB NOT NULL,                 -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',    -- correlation_id, causation_id, ip_address, session_id
    -- 21 CFR Part 11 fields (embedded, not separate)
    actor_id        UUID NOT NULL,                  -- who performed the action
    actor_name      VARCHAR(500) NOT NULL,           -- denormalized for immutability
    actor_org_id    UUID NOT NULL,
    reason          TEXT,                            -- 21 CFR Part 11: reason for change
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, event_version)                -- optimistic concurrency control
);

-- Append-only: no UPDATE or DELETE allowed (enforced by application and DB triggers)
CREATE INDEX idx_events_stream ON events(stream_id, event_version);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_actor ON events(actor_id);
CREATE INDEX idx_events_time ON events(created_at);
CREATE INDEX idx_events_stream_type ON events(stream_type);

-- GIN index for JSONB payload queries
CREATE INDEX idx_events_payload ON events USING GIN (payload);
```

```sql
-- Prevent any mutation of events (defense in depth)
CREATE OR REPLACE FUNCTION prevent_event_mutation() RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Events are immutable. UPDATE and DELETE operations are prohibited on the events table.';
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_no_event_update BEFORE UPDATE ON events FOR EACH ROW EXECUTE FUNCTION prevent_event_mutation();
CREATE TRIGGER trg_no_event_delete BEFORE DELETE ON events FOR EACH ROW EXECUTE FUNCTION prevent_event_mutation();
```

### Electronic Signatures (Stored as Events)

```sql
-- E-signatures are a special event type, not a separate table
-- Example event payload for an electronic signature:
-- {
--   "event_type": "RecordSigned",
--   "payload": {
--     "target_stream_id": "abc-123",
--     "target_stream_type": "Subject",
--     "target_event_version": 15,
--     "signature_meaning": "Approval",
--     "signer_name": "Dr. Jane Smith",
--     "signer_credentials_verified": true,
--     "signature_hash": "sha256:abc123def456..."
--   }
-- }
```

### Event Type Registry

```sql
CREATE TABLE event_type_registry (
    event_type      VARCHAR(200) PRIMARY KEY,
    stream_type     VARCHAR(100) NOT NULL,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,                 -- JSON Schema defining the payload structure
    version         INTEGER NOT NULL DEFAULT 1,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example registrations:
-- ('StudyCreated', 'Study', 'A new clinical study is registered', {...}, 1)
-- ('SiteActivated', 'Site', 'A site is activated for enrollment', {...}, 1)
-- ('SubjectEnrolled', 'Subject', 'A subject is enrolled in the study', {...}, 1)
-- ('DeviationReported', 'Deviation', 'A protocol deviation is reported', {...}, 1)
-- ('AdverseEventRecorded', 'Subject', 'An adverse event is recorded for a subject', {...}, 1)
-- ('MonitoringVisitCompleted', 'MonitoringVisit', 'A monitoring visit is marked complete', {...}, 1)
-- ('DocumentUploaded', 'Document', 'A document is uploaded to the eTMF', {...}, 1)
-- ('PaymentApproved', 'Payment', 'A site payment is approved', {...}, 1)
```

### Snapshot Table (Performance Optimization)

```sql
-- Periodic snapshots to avoid replaying full event history
CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,
    event_version   INTEGER NOT NULL,              -- version at which snapshot was taken
    state           JSONB NOT NULL,                 -- full aggregate state at this version
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, event_version)
);
```

---

## Example Event Payloads

### Study Lifecycle Events

```json
// StudyCreated
{
  "protocol_number": "ONCO-2026-001",
  "protocol_title": "A Phase III Randomized Trial of...",
  "phase": "Phase III",
  "study_type": "interventional",
  "therapeutic_area": "Oncology",
  "sponsor_org_id": "org-uuid-123",
  "target_enrollment": 450,
  "ind_number": "IND-123456",
  "nct_number": "NCT06123456"
}

// ProtocolAmended
{
  "amendment_number": "Amendment 2",
  "version_number": "3.0",
  "effective_date": "2026-08-01",
  "summary_of_changes": "Updated eligibility criteria for biomarker subgroup",
  "previous_version": "2.0"
}

// StudyStatusChanged
{
  "previous_status": "active",
  "new_status": "enrollment_complete",
  "effective_date": "2026-11-15"
}
```

### Subject Lifecycle Events

```json
// SubjectScreened
{
  "subject_number": "001-042",
  "screening_number": "SCR-042-001",
  "site_id": "site-uuid-456",
  "consent_date": "2026-06-15",
  "demographics": {
    "birth_year": 1985,
    "sex": "F",
    "race": "Asian",
    "ethnicity": "Not Hispanic or Latino"
  }
}

// SubjectRandomized
{
  "randomization_number": "RND-042-001",
  "arm_id": "arm-uuid-789",
  "arm_name": "Experimental",
  "randomization_date": "2026-06-22",
  "stratification_factors": {
    "biomarker_status": "positive",
    "ecog_score": 1
  }
}

// AdverseEventRecorded
{
  "ae_term": "Nausea",
  "ae_decode": "Nausea",
  "ae_soc": "Gastrointestinal disorders",
  "onset_date": "2026-07-10",
  "severity": "moderate",
  "is_serious": false,
  "causality": "possible",
  "action_taken": "dose_reduced"
}

// SubjectDiscontinued
{
  "discontinuation_date": "2026-09-01",
  "reason": "adverse_event",
  "details": "Persistent Grade 3 nausea despite dose reduction"
}
```

### Site and Monitoring Events

```json
// SiteActivated
{
  "site_number": "042",
  "site_name": "University Hospital Research Center",
  "country_code": "US",
  "organization_id": "org-uuid-789",
  "irb_approval_date": "2026-04-20",
  "target_enrollment": 30,
  "principal_investigator": "Dr. John Chen"
}

// MonitoringFindingRecorded
{
  "monitoring_visit_id": "mv-uuid-101",
  "finding_type": "major",
  "category": "source_data_verification",
  "description": "3 subjects missing source documentation for Visit 4 vitals",
  "action_required": "Site to provide source documents within 10 business days",
  "due_date": "2026-08-15"
}

// DeviationReported
{
  "deviation_number": "DEV-042-003",
  "subject_id": "subj-uuid-202",
  "category": "protocol_procedure",
  "severity": "major",
  "description": "Visit 6 blood draw performed 3 days outside protocol window",
  "root_cause": "Patient scheduling conflict"
}
```

---

## Read Side (Projections / Materialized Views)

### Study Dashboard Projection

```sql
CREATE TABLE proj_studies (
    study_id            UUID PRIMARY KEY,
    protocol_number     VARCHAR(100) NOT NULL,
    protocol_title      TEXT,
    phase               VARCHAR(20),
    status              VARCHAR(50),
    sponsor_org_id      UUID,
    target_enrollment   INTEGER,
    actual_enrollment   INTEGER DEFAULT 0,
    total_sites         INTEGER DEFAULT 0,
    active_sites        INTEGER DEFAULT 0,
    planned_start_date  DATE,
    actual_start_date   DATE,
    current_protocol_version VARCHAR(50),
    last_event_version  INTEGER NOT NULL,          -- track which event this projection is up to
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_studies_status ON proj_studies(status);
CREATE INDEX idx_proj_studies_sponsor ON proj_studies(sponsor_org_id);
```

### Site Performance Projection

```sql
CREATE TABLE proj_sites (
    site_id             UUID PRIMARY KEY,
    study_id            UUID NOT NULL,
    site_number         VARCHAR(50),
    site_name           VARCHAR(500),
    country_code        CHAR(2),
    status              VARCHAR(50),
    target_enrollment   INTEGER,
    actual_enrollment   INTEGER DEFAULT 0,
    screen_fail_count   INTEGER DEFAULT 0,
    total_deviations    INTEGER DEFAULT 0,
    open_findings       INTEGER DEFAULT 0,
    last_monitoring_visit DATE,
    next_monitoring_visit DATE,
    rbm_risk_score      DECIMAL(5,2),
    activation_date     DATE,
    last_event_version  INTEGER NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_sites_study ON proj_sites(study_id);
CREATE INDEX idx_proj_sites_status ON proj_sites(status);
```

### Subject Listing Projection

```sql
CREATE TABLE proj_subjects (
    subject_id          UUID PRIMARY KEY,
    study_id            UUID NOT NULL,
    site_id             UUID NOT NULL,
    subject_number      VARCHAR(50),
    screening_number    VARCHAR(50),
    randomization_number VARCHAR(50),
    arm_name            VARCHAR(200),
    status              VARCHAR(50),
    consent_date        DATE,
    enrollment_date     DATE,
    last_visit_date     DATE,
    next_visit_date     DATE,
    total_aes           INTEGER DEFAULT 0,
    total_saes          INTEGER DEFAULT 0,
    last_event_version  INTEGER NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_subjects_study ON proj_subjects(study_id);
CREATE INDEX idx_proj_subjects_site ON proj_subjects(site_id);
CREATE INDEX idx_proj_subjects_status ON proj_subjects(status);
```

### Enrollment Analytics Projection

```sql
CREATE TABLE proj_enrollment_daily (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL,
    site_id         UUID,                          -- NULL = study-level aggregate
    event_date      DATE NOT NULL,
    cumulative_screened     INTEGER NOT NULL DEFAULT 0,
    cumulative_enrolled     INTEGER NOT NULL DEFAULT 0,
    cumulative_randomized   INTEGER NOT NULL DEFAULT 0,
    cumulative_completed    INTEGER NOT NULL DEFAULT 0,
    cumulative_discontinued INTEGER NOT NULL DEFAULT 0,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, COALESCE(site_id, '00000000-0000-0000-0000-000000000000'), event_date)
);

CREATE INDEX idx_proj_enrollment_study ON proj_enrollment_daily(study_id);
CREATE INDEX idx_proj_enrollment_date ON proj_enrollment_daily(event_date);
```

### Safety Signal Projection

```sql
CREATE TABLE proj_safety_summary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL,
    ae_decode       VARCHAR(500) NOT NULL,         -- MedDRA preferred term
    ae_soc          VARCHAR(500),
    total_events    INTEGER NOT NULL DEFAULT 0,
    serious_events  INTEGER NOT NULL DEFAULT 0,
    by_arm          JSONB,                          -- {"Experimental": 12, "Placebo": 3}
    by_severity     JSONB,                          -- {"mild": 5, "moderate": 8, "severe": 2}
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, ae_decode)
);

CREATE INDEX idx_proj_safety_study ON proj_safety_summary(study_id);
```

### RBAC Projection

```sql
CREATE TABLE proj_users (
    user_id         UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    email           VARCHAR(320),
    full_name       VARCHAR(500),
    is_active       BOOLEAN,
    roles           JSONB,                          -- [{"role": "cra", "study_id": "...", "site_id": "..."}]
    last_event_version INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_users_org ON proj_users(organization_id);
CREATE INDEX idx_proj_users_email ON proj_users(email);
```

---

## Temporal Query Examples

### Reconstruct Site State at a Point in Time

```sql
-- "What was the enrollment status of Site 042 on March 15, 2026?"
SELECT payload, created_at
FROM events
WHERE stream_id = (SELECT site_id FROM proj_sites WHERE site_number = '042' AND study_id = :study_id)
  AND stream_type = 'Site'
  AND created_at <= '2026-03-15T23:59:59Z'
ORDER BY event_version ASC;

-- Application code replays these events to reconstruct the Site aggregate state
```

### Audit Trail for a Specific Subject

```sql
-- "Show me everything that happened to subject 001-042"
SELECT
    event_type,
    payload,
    actor_name,
    reason,
    created_at
FROM events
WHERE stream_id = :subject_id
  AND stream_type = 'Subject'
ORDER BY event_version ASC;
```

### Cross-Stream Correlation (Deviations After Protocol Amendment)

```sql
-- "Show all deviations reported within 30 days of Amendment 2"
WITH amendment AS (
    SELECT created_at AS amendment_date
    FROM events
    WHERE stream_type = 'Study'
      AND event_type = 'ProtocolAmended'
      AND payload->>'amendment_number' = 'Amendment 2'
      AND stream_id = :study_id
)
SELECT e.payload, e.actor_name, e.created_at
FROM events e, amendment a
WHERE e.event_type = 'DeviationReported'
  AND e.created_at BETWEEN a.amendment_date AND a.amendment_date + INTERVAL '30 days'
  AND e.payload->>'study_id' = :study_id::text
ORDER BY e.created_at;
```

---

## Projection Rebuilder

```sql
-- Projection checkpoint table: tracks which events have been projected
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    rebuilt_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Rebuild a projection from scratch:
-- 1. TRUNCATE proj_studies;
-- 2. SELECT * FROM events WHERE stream_type = 'Study' ORDER BY stream_id, event_version;
-- 3. For each stream, replay events to rebuild aggregate state
-- 4. INSERT into proj_studies
-- 5. UPDATE projection_checkpoints SET last_event_id = ..., rebuilt_at = now()
```

---

## Supporting Tables (Shared Between Write and Read Sides)

```sql
-- Reference data tables (not event-sourced; these are static lookups)
CREATE TABLE ref_countries (
    code        CHAR(2) PRIMARY KEY,               -- ISO 3166-1 alpha-2
    name        VARCHAR(200) NOT NULL,
    region      VARCHAR(100)
);

CREATE TABLE ref_meddra_terms (
    pt_code     VARCHAR(20) PRIMARY KEY,            -- MedDRA Preferred Term code
    pt_name     VARCHAR(500) NOT NULL,
    soc_code    VARCHAR(20),
    soc_name    VARCHAR(500),
    version     VARCHAR(10) NOT NULL
);

CREATE TABLE ref_tmf_artifacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_number     INTEGER NOT NULL,
    zone_name       VARCHAR(200) NOT NULL,
    section_number  VARCHAR(20) NOT NULL,
    section_name    VARCHAR(300) NOT NULL,
    artifact_number VARCHAR(20) NOT NULL,
    artifact_name   VARCHAR(300) NOT NULL,
    is_core         BOOLEAN NOT NULL DEFAULT false
);

-- Organizations and users are event-sourced streams themselves,
-- with projections (proj_users) for read queries
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (write side) | 4 | events, event_type_registry, snapshots, projection_checkpoints |
| Compliance (built into events) | 0 | Audit trail and e-signatures are event types, not separate tables |
| Read Projections | 7 | proj_studies, proj_sites, proj_subjects, proj_enrollment_daily, proj_safety_summary, proj_users, proj_organizations (implied) |
| Reference Data | 3 | ref_countries, ref_meddra_terms, ref_tmf_artifacts |
| **Total** | **14** | Plus additional projections as needed |

---

## Key Design Decisions

1. **Single `events` table** — all domain events across all aggregate types live in one table, partitioned by `stream_type` and indexed by `stream_id`. This simplifies backup, replication, and cross-aggregate queries. For very large deployments, the table can be partitioned by month using PostgreSQL declarative partitioning.

2. **Audit trail is the data, not metadata** — in traditional CTMS, audit trails are a separate concern generated by triggers. Here, the event stream *is* the regulatory audit trail. Every event carries `actor_id`, `actor_name`, `reason`, and `created_at`, satisfying 21 CFR Part 11 requirements by construction.

3. **Immutability enforced at database level** — triggers prevent UPDATE and DELETE on the events table. Even a database administrator cannot silently alter historical events without disabling triggers, which itself would be logged.

4. **Projections are disposable** — read models can be dropped and rebuilt from the event store at any time. This means schema evolution on the read side is cheap: add a new column to `proj_sites`, rebuild, done. The write side schema (events table) rarely changes.

5. **JSONB payloads with registered schemas** — event payloads are JSONB for flexibility, but each event type has a registered JSON Schema in `event_type_registry`. This provides validation without rigid table schemas.

6. **Snapshots for performance** — replaying thousands of events per aggregate would be slow. Periodic snapshots capture the full state, so replay only needs to process events since the last snapshot.

7. **Real-time event streaming** — the event store naturally feeds into real-time consumers: AI monitoring agents can subscribe to new events via PostgreSQL LISTEN/NOTIFY or a change data capture (CDC) pipeline to Kafka. This enables the "autonomous continuous monitoring" feature identified as an underserved area.

8. **Temporal queries without bi-temporal tables** — reconstructing past state is just "replay events up to timestamp T." No need for `valid_from`/`valid_to` columns on every table.

9. **Event versioning with schema evolution** — when an event type's payload structure changes, the version in `event_type_registry` is incremented. Projection builders handle both old and new payload formats (upcasting).

10. **Cross-stream correlation via metadata** — the `metadata` JSONB field carries `correlation_id` (which user action triggered this event?) and `causation_id` (which preceding event caused this one?), enabling full causal tracing across aggregates.

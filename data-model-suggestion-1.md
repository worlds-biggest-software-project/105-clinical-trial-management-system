# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Clinical Trial Management System · Created: 2026-05-19

## Philosophy

The entity-centric normalized relational model assigns a dedicated table to every distinct domain concept in the clinical trial lifecycle. Every study, site, subject, visit, deviation, document, and financial record occupies its own table with explicit foreign keys, enforced referential integrity, and standard junction tables for many-to-many relationships. This approach mirrors how regulatory bodies conceptualize trial data: discrete, well-defined entities with auditable relationships.

This pattern is the backbone of enterprise CTMS platforms like Medidata Rave, Veeva Vault, and Oracle Siebel CTMS, all of which rely on heavily normalized schemas to support complex cross-entity queries (e.g., "show all deviations at sites that are behind enrollment targets in Phase III oncology trials"). It aligns directly with CDISC's entity hierarchy (Study > StudyEvent > Form > ItemGroup > Item) and with the ICH TMF Reference Model's zone/section/artifact taxonomy.

The primary advantage is query flexibility and regulatory transparency: any auditor or regulator can trace a data point from its source through every relationship in the system using standard SQL joins. The schema is self-documenting through its structure.

**Best for:** Organizations prioritizing regulatory audit readiness, complex cross-trial analytics, and long-term data integrity over development speed.

**Trade-offs:**
- (+) Maximum referential integrity; database enforces business rules
- (+) Complex ad-hoc queries are straightforward with standard SQL joins
- (+) Maps directly to CDISC ODM entity hierarchy and CDASH domains
- (+) Easiest model to validate for 21 CFR Part 11 / EU Annex 11 compliance
- (-) High table count increases migration complexity and schema evolution friction
- (-) Adding jurisdiction-specific fields requires ALTER TABLE or new junction tables
- (-) Query performance degrades on deeply joined queries without careful indexing
- (-) Slower MVP development due to upfront schema design investment

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CDISC ODM v1.3.2 / v2.0 | Study > StudyEvent > Form > ItemGroup > Item hierarchy maps directly to `studies`, `study_events`, `forms`, `item_groups`, `items` tables |
| CDISC CDASH v2.1 | Demographics (DM), Adverse Events (AE), Concomitant Medications (CM) domain field names used as column names in clinical data tables |
| ICH E6(R3) GCP | Protocol deviation categories, monitoring visit requirements, and audit trail mandates drive table structure |
| 21 CFR Part 11 | `audit_trail` table with computer-generated timestamps, operator ID, old/new values, and action meaning |
| ICH E2B(R3) | Safety report entity structure aligns with `safety_reports` and `adverse_events` tables |
| ICH TMF Reference Model | 11 zones / 48 sections / 250 artifacts modeled as `tmf_zones`, `tmf_sections`, `tmf_artifacts` lookup tables |
| HL7 FHIR R5 | `ResearchStudy` and `ResearchSubject` resource fields inform `studies` and `subjects` table columns |
| ISO 3166-1/2 | Country and subdivision codes for jurisdiction modeling in `countries` and `regulatory_authorities` |
| ISO 8601 | All date/time columns use TIMESTAMPTZ with ISO 8601 formatting |

---

## Core Platform Tables

### Tenant and Organization

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(500) NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('sponsor', 'cro', 'smo', 'site', 'regulatory_authority')),
    parent_org_id   UUID REFERENCES organizations(id),
    country_code    CHAR(2) NOT NULL,          -- ISO 3166-1 alpha-2
    address_json    JSONB,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organizations_type ON organizations(org_type);
CREATE INDEX idx_organizations_parent ON organizations(parent_org_id);
```

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(500) NOT NULL,
    credential_hash TEXT,                      -- for 21 CFR Part 11 e-signature
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, email)
);

CREATE INDEX idx_users_org ON users(organization_id);
CREATE INDEX idx_users_email ON users(email);
```

```sql
CREATE TABLE roles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL UNIQUE,  -- e.g., 'sponsor_admin', 'cra', 'site_coordinator', 'investigator', 'monitor'
    description TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE permissions (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(200) NOT NULL UNIQUE,  -- e.g., 'study.create', 'subject.enroll', 'deviation.approve'
    resource    VARCHAR(100) NOT NULL,
    action      VARCHAR(50) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE role_permissions (
    role_id       UUID NOT NULL REFERENCES roles(id),
    permission_id UUID NOT NULL REFERENCES permissions(id),
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id     UUID NOT NULL REFERENCES users(id),
    role_id     UUID NOT NULL REFERENCES roles(id),
    study_id    UUID REFERENCES studies(id),   -- NULL = global role; non-NULL = study-scoped
    site_id     UUID REFERENCES sites(id),     -- NULL = all sites; non-NULL = site-scoped
    granted_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by  UUID NOT NULL REFERENCES users(id),
    revoked_at  TIMESTAMPTZ,
    PRIMARY KEY (user_id, role_id, COALESCE(study_id, '00000000-0000-0000-0000-000000000000'), COALESCE(site_id, '00000000-0000-0000-0000-000000000000'))
);
```

### Audit Trail (21 CFR Part 11)

```sql
CREATE TABLE audit_trail (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name      VARCHAR(100) NOT NULL,
    record_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL CHECK (action IN ('CREATE', 'UPDATE', 'DELETE', 'SIGN', 'LOCK', 'UNLOCK')),
    field_name      VARCHAR(200),
    old_value       TEXT,
    new_value       TEXT,
    reason          TEXT,                      -- 21 CFR Part 11: meaning/reason for change
    user_id         UUID NOT NULL REFERENCES users(id),
    user_full_name  VARCHAR(500) NOT NULL,     -- captured at time of action (denormalized for audit immutability)
    session_id      UUID,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Immutable: no UPDATE or DELETE triggers allowed on this table
CREATE INDEX idx_audit_trail_record ON audit_trail(table_name, record_id);
CREATE INDEX idx_audit_trail_user ON audit_trail(user_id);
CREATE INDEX idx_audit_trail_time ON audit_trail(created_at);
```

### Electronic Signatures (21 CFR Part 11)

```sql
CREATE TABLE electronic_signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name      VARCHAR(100) NOT NULL,
    record_id       UUID NOT NULL,
    signer_id       UUID NOT NULL REFERENCES users(id),
    signer_name     VARCHAR(500) NOT NULL,     -- printed name at time of signing
    signature_meaning VARCHAR(200) NOT NULL,   -- e.g., 'Approval', 'Review', 'Authorship'
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    signature_hash  TEXT NOT NULL,             -- cryptographic hash binding signature to record state
    is_valid        BOOLEAN NOT NULL DEFAULT true,
    invalidated_at  TIMESTAMPTZ,
    invalidated_by  UUID REFERENCES users(id),
    invalidation_reason TEXT
);

CREATE INDEX idx_esig_record ON electronic_signatures(table_name, record_id);
CREATE INDEX idx_esig_signer ON electronic_signatures(signer_id);
```

---

## Study Management Tables

```sql
CREATE TABLE therapeutic_areas (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(200) NOT NULL UNIQUE,  -- e.g., 'Oncology', 'Cardiology', 'Neurology'
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE studies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sponsor_org_id      UUID NOT NULL REFERENCES organizations(id),
    protocol_number     VARCHAR(100) NOT NULL UNIQUE,
    protocol_title      TEXT NOT NULL,
    short_title         VARCHAR(500),
    phase               VARCHAR(20) NOT NULL CHECK (phase IN ('Phase I', 'Phase I/II', 'Phase II', 'Phase II/III', 'Phase III', 'Phase IV', 'Not Applicable')),
    study_type          VARCHAR(50) NOT NULL CHECK (study_type IN ('interventional', 'observational', 'expanded_access', 'device')),
    therapeutic_area_id UUID REFERENCES therapeutic_areas(id),
    status              VARCHAR(50) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'in_review', 'approved', 'active', 'enrollment_complete', 'closed', 'terminated', 'suspended')),
    target_enrollment   INTEGER,
    actual_enrollment   INTEGER DEFAULT 0,
    planned_start_date  DATE,
    actual_start_date   DATE,
    planned_end_date    DATE,
    actual_end_date     DATE,
    ind_number          VARCHAR(50),           -- FDA IND number (21 CFR Part 312)
    eudract_number      VARCHAR(50),           -- EU Clinical Trials Register
    nct_number          VARCHAR(50),           -- ClinicalTrials.gov identifier
    is_decentralized    BOOLEAN NOT NULL DEFAULT false,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_studies_sponsor ON studies(sponsor_org_id);
CREATE INDEX idx_studies_status ON studies(status);
CREATE INDEX idx_studies_phase ON studies(phase);
CREATE INDEX idx_studies_nct ON studies(nct_number);
```

```sql
CREATE TABLE study_arms (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id    UUID NOT NULL REFERENCES studies(id),
    name        VARCHAR(200) NOT NULL,
    arm_type    VARCHAR(50) NOT NULL CHECK (arm_type IN ('experimental', 'active_comparator', 'placebo_comparator', 'sham_comparator', 'no_intervention', 'other')),
    description TEXT,
    sort_order  INTEGER NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, name)
);
```

```sql
CREATE TABLE protocol_versions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    version_number      VARCHAR(50) NOT NULL,
    amendment_number    VARCHAR(50),
    effective_date      DATE NOT NULL,
    approval_date       DATE,
    document_id         UUID REFERENCES documents(id),
    status              VARCHAR(30) NOT NULL CHECK (status IN ('draft', 'under_review', 'approved', 'superseded', 'withdrawn')),
    summary_of_changes  TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, version_number)
);

CREATE INDEX idx_protocol_versions_study ON protocol_versions(study_id);
```

```sql
CREATE TABLE eligibility_criteria (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    protocol_version_id UUID NOT NULL REFERENCES protocol_versions(id),
    criterion_type  VARCHAR(20) NOT NULL CHECK (criterion_type IN ('inclusion', 'exclusion')),
    criterion_text  TEXT NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_eligibility_study ON eligibility_criteria(study_id);
```

```sql
CREATE TABLE study_visits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    visit_name      VARCHAR(200) NOT NULL,        -- e.g., 'Screening', 'Baseline', 'Week 4', 'End of Treatment'
    visit_number    DECIMAL(5,1) NOT NULL,         -- allows 1.5 for unscheduled
    visit_type      VARCHAR(30) NOT NULL CHECK (visit_type IN ('scheduled', 'unscheduled', 'early_termination', 'follow_up')),
    day_offset      INTEGER,                       -- protocol day relative to enrollment
    window_before   INTEGER DEFAULT 0,             -- visit window in days (before)
    window_after    INTEGER DEFAULT 0,             -- visit window in days (after)
    is_required     BOOLEAN NOT NULL DEFAULT true,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, visit_number)
);

CREATE INDEX idx_study_visits_study ON study_visits(study_id);
```

---

## Site Management Tables

```sql
CREATE TABLE sites (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    site_number         VARCHAR(50) NOT NULL,
    site_name           VARCHAR(500) NOT NULL,
    country_code        CHAR(2) NOT NULL,           -- ISO 3166-1
    region              VARCHAR(100),
    status              VARCHAR(50) NOT NULL DEFAULT 'identified' CHECK (status IN ('identified', 'feasibility', 'selected', 'regulatory_submitted', 'irb_approved', 'activated', 'enrolling', 'enrollment_complete', 'closed', 'terminated')),
    target_enrollment   INTEGER,
    actual_enrollment   INTEGER DEFAULT 0,
    activation_date     DATE,
    first_subject_in    DATE,
    last_subject_in     DATE,
    close_date          DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, site_number)
);

CREATE INDEX idx_sites_study ON sites(study_id);
CREATE INDEX idx_sites_org ON sites(organization_id);
CREATE INDEX idx_sites_status ON sites(status);
CREATE INDEX idx_sites_country ON sites(country_code);
```

```sql
CREATE TABLE site_staff (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id             UUID NOT NULL REFERENCES sites(id),
    user_id             UUID NOT NULL REFERENCES users(id),
    role_at_site        VARCHAR(100) NOT NULL,      -- e.g., 'principal_investigator', 'sub_investigator', 'coordinator', 'pharmacist'
    delegation_log_ref  VARCHAR(100),               -- reference to delegation log entry
    training_complete   BOOLEAN NOT NULL DEFAULT false,
    start_date          DATE NOT NULL,
    end_date            DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_site_staff_site ON site_staff(site_id);
CREATE INDEX idx_site_staff_user ON site_staff(user_id);
```

```sql
CREATE TABLE irb_submissions (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id                 UUID NOT NULL REFERENCES sites(id),
    irb_name                VARCHAR(500) NOT NULL,
    submission_type         VARCHAR(50) NOT NULL CHECK (submission_type IN ('initial', 'amendment', 'continuing_review', 'safety_report', 'deviation_report', 'closure')),
    submission_date         DATE NOT NULL,
    approval_date           DATE,
    expiration_date         DATE,
    irb_reference_number    VARCHAR(100),
    status                  VARCHAR(50) NOT NULL DEFAULT 'submitted' CHECK (status IN ('submitted', 'under_review', 'approved', 'approved_with_conditions', 'deferred', 'not_approved', 'expired', 'withdrawn')),
    document_id             UUID REFERENCES documents(id),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_irb_site ON irb_submissions(site_id);
CREATE INDEX idx_irb_expiration ON irb_submissions(expiration_date);
```

---

## Subject Management Tables

```sql
CREATE TABLE subjects (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id             UUID NOT NULL REFERENCES sites(id),
    study_id            UUID NOT NULL REFERENCES studies(id),
    subject_number      VARCHAR(50) NOT NULL,       -- unique within study
    screening_number    VARCHAR(50),
    randomization_number VARCHAR(50),
    arm_id              UUID REFERENCES study_arms(id),
    status              VARCHAR(50) NOT NULL DEFAULT 'prescreened' CHECK (status IN ('prescreened', 'screening', 'screen_failed', 'enrolled', 'randomized', 'on_treatment', 'completed', 'early_terminated', 'withdrawn', 'lost_to_followup')),
    -- CDASH DM domain fields
    birth_year          INTEGER,                    -- year only for privacy
    sex                 CHAR(1) CHECK (sex IN ('M', 'F', 'U')),
    race                VARCHAR(100),               -- CDASH RACE variable
    ethnicity           VARCHAR(100),               -- CDASH ETHNIC variable
    consent_date        DATE,
    enrollment_date     DATE,
    randomization_date  DATE,
    completion_date     DATE,
    discontinuation_date DATE,
    discontinuation_reason TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, subject_number)
);

CREATE INDEX idx_subjects_site ON subjects(site_id);
CREATE INDEX idx_subjects_study ON subjects(study_id);
CREATE INDEX idx_subjects_status ON subjects(status);
```

```sql
CREATE TABLE subject_visits (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id          UUID NOT NULL REFERENCES subjects(id),
    study_visit_id      UUID NOT NULL REFERENCES study_visits(id),
    scheduled_date      DATE,
    actual_date         DATE,
    visit_status        VARCHAR(30) NOT NULL DEFAULT 'scheduled' CHECK (visit_status IN ('scheduled', 'completed', 'missed', 'partially_completed', 'cancelled')),
    is_in_window        BOOLEAN,                    -- computed: was the visit within the protocol window?
    notes               TEXT,
    completed_by        UUID REFERENCES users(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subject_visits_subject ON subject_visits(subject_id);
CREATE INDEX idx_subject_visits_date ON subject_visits(actual_date);
```

```sql
CREATE TABLE informed_consents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id          UUID NOT NULL REFERENCES subjects(id),
    consent_version     VARCHAR(50) NOT NULL,
    consent_type        VARCHAR(50) NOT NULL CHECK (consent_type IN ('main', 'reconsent', 'amendment', 'optional_substudy', 'withdrawal')),
    consent_date        DATE NOT NULL,
    consented_by_name   VARCHAR(500),               -- subject or LAR name
    witness_name        VARCHAR(500),
    document_id         UUID REFERENCES documents(id),
    esignature_id       UUID REFERENCES electronic_signatures(id),
    is_econsent         BOOLEAN NOT NULL DEFAULT false,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consents_subject ON informed_consents(subject_id);
```

---

## Protocol Deviation and Safety Tables

```sql
CREATE TABLE protocol_deviations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    site_id             UUID NOT NULL REFERENCES sites(id),
    subject_id          UUID REFERENCES subjects(id),
    deviation_number    VARCHAR(50) NOT NULL,
    deviation_date      DATE NOT NULL,
    category            VARCHAR(100) NOT NULL,      -- ICH E6 categories: 'eligibility', 'informed_consent', 'protocol_procedure', 'ip_management', 'safety_reporting', 'other'
    severity            VARCHAR(20) NOT NULL CHECK (severity IN ('minor', 'major', 'critical')),
    description         TEXT NOT NULL,
    root_cause          TEXT,
    impact_assessment   TEXT,
    reported_by         UUID NOT NULL REFERENCES users(id),
    reported_date       DATE NOT NULL,
    status              VARCHAR(30) NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'under_review', 'capa_required', 'capa_in_progress', 'resolved', 'closed')),
    resolution_date     DATE,
    resolution_notes    TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deviations_study ON protocol_deviations(study_id);
CREATE INDEX idx_deviations_site ON protocol_deviations(site_id);
CREATE INDEX idx_deviations_subject ON protocol_deviations(subject_id);
CREATE INDEX idx_deviations_category ON protocol_deviations(category);
```

```sql
CREATE TABLE adverse_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id          UUID NOT NULL REFERENCES subjects(id),
    study_id            UUID NOT NULL REFERENCES studies(id),
    site_id             UUID NOT NULL REFERENCES sites(id),
    -- CDASH AE domain fields
    ae_term             VARCHAR(500) NOT NULL,       -- AETERM: verbatim term
    ae_decode           VARCHAR(500),                -- AEDECOD: MedDRA preferred term
    ae_soc              VARCHAR(500),                -- System Organ Class (MedDRA)
    onset_date          DATE NOT NULL,               -- AESTDTC
    resolution_date     DATE,                        -- AEENDTC
    severity            VARCHAR(20) NOT NULL CHECK (severity IN ('mild', 'moderate', 'severe')),
    is_serious          BOOLEAN NOT NULL DEFAULT false,
    seriousness_criteria VARCHAR(200),               -- death, life-threatening, hospitalization, disability, etc.
    causality           VARCHAR(50) CHECK (causality IN ('not_related', 'unlikely', 'possible', 'probable', 'definite')),
    action_taken        VARCHAR(100),                -- AEACN: drug withdrawn, dose reduced, etc.
    outcome             VARCHAR(50) CHECK (outcome IN ('recovered', 'recovering', 'not_recovered', 'recovered_with_sequelae', 'fatal', 'unknown')),
    reported_by         UUID NOT NULL REFERENCES users(id),
    reported_date       DATE NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ae_subject ON adverse_events(subject_id);
CREATE INDEX idx_ae_study ON adverse_events(study_id);
CREATE INDEX idx_ae_serious ON adverse_events(is_serious);
CREATE INDEX idx_ae_term ON adverse_events(ae_decode);
```

```sql
CREATE TABLE safety_reports (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    adverse_event_id    UUID NOT NULL REFERENCES adverse_events(id),
    report_type         VARCHAR(50) NOT NULL CHECK (report_type IN ('initial', 'follow_up', 'final')),
    e2b_case_id         VARCHAR(100),               -- ICH E2B(R3) case safety report identifier
    report_date         DATE NOT NULL,
    submitted_to        VARCHAR(200),               -- e.g., 'FDA', 'EMA', 'IRB'
    submission_date     DATE,
    narrative           TEXT,
    status              VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'pending_review', 'submitted', 'acknowledged')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_safety_reports_study ON safety_reports(study_id);
CREATE INDEX idx_safety_reports_ae ON safety_reports(adverse_event_id);
```

---

## Monitoring Tables

```sql
CREATE TABLE monitoring_visits (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    site_id             UUID NOT NULL REFERENCES sites(id),
    monitor_id          UUID NOT NULL REFERENCES users(id),
    visit_type          VARCHAR(50) NOT NULL CHECK (visit_type IN ('pre_study', 'site_initiation', 'interim', 'close_out', 'for_cause', 'remote')),
    planned_date        DATE,
    actual_start_date   DATE,
    actual_end_date     DATE,
    status              VARCHAR(30) NOT NULL DEFAULT 'planned' CHECK (status IN ('planned', 'confirmed', 'in_progress', 'completed', 'cancelled', 'report_pending', 'report_finalized')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mon_visits_site ON monitoring_visits(site_id);
CREATE INDEX idx_mon_visits_monitor ON monitoring_visits(monitor_id);
CREATE INDEX idx_mon_visits_date ON monitoring_visits(planned_date);
```

```sql
CREATE TABLE monitoring_findings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    monitoring_visit_id UUID NOT NULL REFERENCES monitoring_visits(id),
    finding_type        VARCHAR(50) NOT NULL CHECK (finding_type IN ('critical', 'major', 'minor', 'observation', 'recommendation')),
    category            VARCHAR(100) NOT NULL,      -- e.g., 'source_data_verification', 'regulatory_documents', 'ip_accountability', 'icf_review'
    description         TEXT NOT NULL,
    subject_id          UUID REFERENCES subjects(id),
    action_required     TEXT,
    due_date            DATE,
    response            TEXT,
    response_date       DATE,
    status              VARCHAR(30) NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'responded', 'verified', 'closed')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mon_findings_visit ON monitoring_findings(monitoring_visit_id);
CREATE INDEX idx_mon_findings_status ON monitoring_findings(status);
```

```sql
CREATE TABLE rbm_scores (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    site_id             UUID NOT NULL REFERENCES sites(id),
    assessment_date     DATE NOT NULL,
    overall_risk_score  DECIMAL(5,2) NOT NULL,
    enrollment_risk     DECIMAL(5,2),
    data_quality_risk   DECIMAL(5,2),
    compliance_risk     DECIMAL(5,2),
    safety_risk         DECIMAL(5,2),
    trigger_review      BOOLEAN NOT NULL DEFAULT false,
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rbm_site ON rbm_scores(site_id);
CREATE INDEX idx_rbm_date ON rbm_scores(assessment_date);
```

---

## Document Management (eTMF)

```sql
CREATE TABLE tmf_zones (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_number INTEGER NOT NULL UNIQUE,        -- 1-11 per TMF Reference Model
    name        VARCHAR(200) NOT NULL
);

CREATE TABLE tmf_sections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_id         UUID NOT NULL REFERENCES tmf_zones(id),
    section_number  VARCHAR(20) NOT NULL,
    name            VARCHAR(300) NOT NULL,
    UNIQUE(zone_id, section_number)
);

CREATE TABLE tmf_artifacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id      UUID NOT NULL REFERENCES tmf_sections(id),
    artifact_number VARCHAR(20) NOT NULL,
    name            VARCHAR(300) NOT NULL,
    is_core         BOOLEAN NOT NULL DEFAULT false,  -- core vs recommended per TMF Reference Model
    UNIQUE(section_id, artifact_number)
);

CREATE TABLE documents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    site_id             UUID REFERENCES sites(id),          -- NULL = study-level document
    tmf_artifact_id     UUID REFERENCES tmf_artifacts(id),  -- TMF classification
    title               VARCHAR(500) NOT NULL,
    document_type       VARCHAR(100) NOT NULL,              -- e.g., 'protocol', 'icf', 'irb_approval', 'monitoring_report', 'delegation_log'
    version             VARCHAR(50),
    file_name           VARCHAR(500) NOT NULL,
    file_path           TEXT NOT NULL,
    file_size_bytes     BIGINT,
    mime_type           VARCHAR(100),
    checksum_sha256     CHAR(64),
    status              VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'under_review', 'approved', 'final', 'superseded', 'archived')),
    uploaded_by         UUID NOT NULL REFERENCES users(id),
    approved_by         UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,
    effective_date      DATE,
    expiration_date     DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_study ON documents(study_id);
CREATE INDEX idx_documents_site ON documents(site_id);
CREATE INDEX idx_documents_type ON documents(document_type);
CREATE INDEX idx_documents_tmf ON documents(tmf_artifact_id);
CREATE INDEX idx_documents_expiration ON documents(expiration_date);
```

---

## Financial Management Tables

```sql
CREATE TABLE site_budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id),
    study_id        UUID NOT NULL REFERENCES studies(id),
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',    -- ISO 4217
    total_budget    DECIMAL(14,2) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'negotiation', 'executed', 'amended', 'closed')),
    contract_date   DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE budget_line_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    budget_id       UUID NOT NULL REFERENCES site_budgets(id),
    item_type       VARCHAR(50) NOT NULL,              -- e.g., 'per_subject', 'per_visit', 'startup', 'closeout', 'screen_fail'
    description     VARCHAR(500) NOT NULL,
    unit_cost       DECIMAL(10,2) NOT NULL,
    estimated_units INTEGER,
    total_amount    DECIMAL(14,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id),
    budget_id       UUID NOT NULL REFERENCES site_budgets(id),
    payment_type    VARCHAR(50) NOT NULL CHECK (payment_type IN ('milestone', 'per_subject', 'per_visit', 'screen_fail', 'startup', 'closeout', 'other')),
    amount          DECIMAL(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    invoice_number  VARCHAR(100),
    invoice_date    DATE,
    payment_date    DATE,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'invoiced', 'approved', 'paid', 'disputed', 'cancelled')),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_site ON payments(site_id);
CREATE INDEX idx_payments_status ON payments(status);
```

---

## Investigational Product (IP) Tables

```sql
CREATE TABLE investigational_products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    product_name    VARCHAR(300) NOT NULL,
    product_code    VARCHAR(100),
    dosage_form     VARCHAR(100),                      -- tablet, injection, infusion, etc.
    strength        VARCHAR(100),
    manufacturer    VARCHAR(300),
    storage_conditions TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ip_shipments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES investigational_products(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    shipment_date   DATE NOT NULL,
    received_date   DATE,
    lot_number      VARCHAR(100) NOT NULL,
    quantity        INTEGER NOT NULL,
    expiration_date DATE,
    temperature_log TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'shipped' CHECK (status IN ('shipped', 'in_transit', 'received', 'quarantined', 'returned', 'destroyed')),
    received_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ip_shipments_site ON ip_shipments(site_id);
CREATE INDEX idx_ip_shipments_lot ON ip_shipments(lot_number);

CREATE TABLE ip_dispensing (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    shipment_id     UUID NOT NULL REFERENCES ip_shipments(id),
    subject_id      UUID NOT NULL REFERENCES subjects(id),
    dispensing_date  DATE NOT NULL,
    quantity        INTEGER NOT NULL,
    lot_number      VARCHAR(100) NOT NULL,
    dispensed_by    UUID NOT NULL REFERENCES users(id),
    returned_quantity INTEGER DEFAULT 0,
    return_date     DATE,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ip_dispensing_subject ON ip_dispensing(subject_id);
```

---

## Row-Level Security (Multi-Tenant)

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE studies ENABLE ROW LEVEL SECURITY;
ALTER TABLE sites ENABLE ROW LEVEL SECURITY;
ALTER TABLE subjects ENABLE ROW LEVEL SECURITY;

-- Example policy: users see only studies belonging to their organization
CREATE POLICY study_tenant_isolation ON studies
    USING (sponsor_org_id = current_setting('app.current_org_id')::UUID
           OR id IN (
               SELECT s.study_id FROM sites s
               JOIN organizations o ON s.organization_id = o.id
               WHERE o.id = current_setting('app.current_org_id')::UUID
           ));
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Platform (org, users, RBAC) | 6 | organizations, users, roles, permissions, role_permissions, user_roles |
| Compliance (audit, e-sig) | 2 | audit_trail, electronic_signatures |
| Study Management | 6 | therapeutic_areas, studies, study_arms, protocol_versions, eligibility_criteria, study_visits |
| Site Management | 4 | sites, site_staff, irb_submissions, rbm_scores |
| Subject Management | 3 | subjects, subject_visits, informed_consents |
| Safety & Deviations | 3 | protocol_deviations, adverse_events, safety_reports |
| Monitoring | 2 | monitoring_visits, monitoring_findings |
| Document Management (eTMF) | 4 | tmf_zones, tmf_sections, tmf_artifacts, documents |
| Financial Management | 3 | site_budgets, budget_line_items, payments |
| Investigational Product | 3 | investigational_products, ip_shipments, ip_dispensing |
| **Total** | **36** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — supports distributed deployment, avoids sequential ID leakage, and simplifies data merging across environments (dev/staging/prod).

2. **Denormalized user name in audit_trail** — 21 CFR Part 11 requires the audit trail to be self-contained. If a user's name changes, historical audit entries must still show the name at the time of the action.

3. **CDASH field names in clinical data tables** — `subjects` table uses CDASH DM domain variable names (sex, race, ethnicity); `adverse_events` uses AE domain variables (ae_term, ae_decode, ae_soc). This minimizes mapping effort for SDTM/ODM export.

4. **TMF Reference Model as lookup tables** — the 11-zone / 48-section / 250-artifact taxonomy is stored as reference data, not hardcoded. Documents link to `tmf_artifact_id` for classification, enabling TMF completeness reporting.

5. **Study-scoped RBAC** — `user_roles` can be scoped to a specific study and/or site, supporting the common pattern where a CRA monitors some sites but not others within a multi-site trial.

6. **Separate `protocol_versions` table** — protocol amendments are a first-class entity because they trigger cascading workflows (IRB resubmission, site notification, re-consent). Tracking them as a version history rather than overwriting the study record is essential.

7. **Row-Level Security for multi-tenancy** — PostgreSQL RLS policies enforce data isolation at the database level, preventing cross-tenant data leakage even if application code has a bug.

8. **ISO standards for reference data** — ISO 3166 for countries, ISO 4217 for currencies, ISO 8601 for timestamps. No custom encodings for data that has international standards.

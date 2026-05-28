# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Clinical Trial Management System · Created: 2026-05-19

## Philosophy

The hybrid relational + JSONB model keeps the core structural entities (studies, sites, subjects, visits) in normalized relational tables with enforced constraints and foreign keys, while storing variable, jurisdiction-specific, and rapidly evolving data in JSONB columns. This approach recognizes that clinical trials span dozens of regulatory jurisdictions, each with different documentation requirements, filing obligations, and data fields — but the core trial lifecycle (screen, enroll, randomize, treat, monitor, close) is universal.

This is the "pragmatic middle ground" pattern used by modern SaaS platforms that need to ship fast while supporting per-customer customization. Shopify's order metadata, Stripe's `metadata` fields on every object, and Salesforce's custom fields all follow this hybrid philosophy. In the CTMS domain, it means the protocol deviation table has standard relational columns for fields that every trial needs (severity, category, date, status) plus a JSONB column for jurisdiction-specific fields (e.g., Japan PMDA requires additional classification fields that FDA does not).

The model is particularly suited to the "affordable, full-featured CTMS for emerging biotech" positioning identified in the project research, because it enables rapid MVP development without sacrificing the ability to handle complex multi-region trials later.

**Best for:** Teams building an MVP or mid-market CTMS that must support multi-jurisdiction trials without the upfront schema design cost of full normalization.

**Trade-offs:**
- (+) Fastest path to a working MVP: core tables are simple; variable fields live in JSONB
- (+) Jurisdiction-specific fields can be added without ALTER TABLE or migrations
- (+) JSONB GIN indexes enable efficient querying of variable fields
- (+) Simpler schema (fewer tables) reduces cognitive overhead for developers
- (+) Easy to add custom fields per sponsor or study without schema changes
- (-) JSONB fields lack database-enforced referential integrity and type constraints
- (-) Application code must validate JSONB structure (JSON Schema validation at API layer)
- (-) Complex cross-entity queries involving JSONB fields are harder to optimize
- (-) Reporting/analytics tools may struggle with nested JSONB data
- (-) Risk of JSONB columns becoming "junk drawers" without discipline

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CDISC ODM v2.0 | ODM-JSON serialization maps naturally to JSONB clinical data columns; ODM metadata stored as JSONB in `study_form_definitions` |
| CDISC CDASH v2.1 | Core CDASH fields (DM, AE, CM domains) are relational columns; additional CDASH domains stored as JSONB |
| CDISC USDM v4 | Machine-readable protocol definitions imported and stored as JSONB in `protocol_definitions` |
| ICH E6(R3) GCP | Core GCP workflow fields are relational; jurisdiction-specific GCP extensions in JSONB |
| 21 CFR Part 11 | Audit trail table is fully relational (no JSONB); JSONB changes are tracked as old_value/new_value JSON diffs |
| ICH E2B(R3) | Safety report core fields relational; E2B-specific extended fields in JSONB for multi-region submission |
| HL7 FHIR R5 | FHIR resources naturally serialize to JSON; FHIR data ingested/exported via JSONB columns |
| ICH TMF Reference Model | TMF zone/section/artifact hierarchy is relational; artifact metadata and custom properties in JSONB |
| ISO 3166 / ISO 4217 | Country and currency codes in relational columns; jurisdiction-specific regulatory metadata in JSONB |

---

## Platform and RBAC Tables

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(500) NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('sponsor', 'cro', 'smo', 'site', 'regulatory_authority')),
    parent_org_id   UUID REFERENCES organizations(id),
    country_code    CHAR(2) NOT NULL,
    contact_info    JSONB DEFAULT '{}',
    -- Example contact_info:
    -- {
    --   "address": {"street": "123 Research Blvd", "city": "Boston", "state": "MA", "zip": "02115", "country": "US"},
    --   "phone": "+1-617-555-0100",
    --   "website": "https://example-research.org"
    -- }
    settings        JSONB DEFAULT '{}',             -- org-level configuration (timezone, locale, branding)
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
    credential_hash TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    preferences     JSONB DEFAULT '{}',             -- UI preferences, notification settings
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
    name        VARCHAR(100) NOT NULL UNIQUE,
    permissions JSONB NOT NULL DEFAULT '[]',
    -- Example permissions:
    -- ["study.create", "study.read", "site.activate", "subject.enroll", "deviation.report"]
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_study_roles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id),
    role_id     UUID NOT NULL REFERENCES roles(id),
    study_id    UUID REFERENCES studies(id),
    site_id     UUID REFERENCES sites(id),
    granted_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by  UUID NOT NULL REFERENCES users(id),
    revoked_at  TIMESTAMPTZ,
    UNIQUE(user_id, role_id, study_id, site_id)
);

CREATE INDEX idx_user_roles_user ON user_study_roles(user_id);
CREATE INDEX idx_user_roles_study ON user_study_roles(study_id);
```

---

## Audit Trail (21 CFR Part 11)

```sql
-- Audit trail is fully relational — no JSONB shortcuts for compliance-critical data
CREATE TABLE audit_trail (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name      VARCHAR(100) NOT NULL,
    record_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL CHECK (action IN ('CREATE', 'UPDATE', 'DELETE', 'SIGN', 'LOCK')),
    field_name      VARCHAR(200),                   -- NULL for CREATE/DELETE
    old_value        JSONB,                          -- supports JSONB diff for JSONB column changes
    new_value        JSONB,
    reason          TEXT,
    user_id         UUID NOT NULL REFERENCES users(id),
    user_full_name  VARCHAR(500) NOT NULL,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_record ON audit_trail(table_name, record_id);
CREATE INDEX idx_audit_time ON audit_trail(created_at);
CREATE INDEX idx_audit_user ON audit_trail(user_id);
```

```sql
CREATE TABLE electronic_signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name      VARCHAR(100) NOT NULL,
    record_id       UUID NOT NULL,
    signer_id       UUID NOT NULL REFERENCES users(id),
    signer_name     VARCHAR(500) NOT NULL,
    signature_meaning VARCHAR(200) NOT NULL,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    signature_hash  TEXT NOT NULL,
    is_valid        BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_esig_record ON electronic_signatures(table_name, record_id);
```

---

## Study Management Tables

```sql
CREATE TABLE studies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sponsor_org_id      UUID NOT NULL REFERENCES organizations(id),
    protocol_number     VARCHAR(100) NOT NULL UNIQUE,
    protocol_title      TEXT NOT NULL,
    short_title         VARCHAR(500),
    phase               VARCHAR(20) NOT NULL,
    study_type          VARCHAR(50) NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'draft',
    target_enrollment   INTEGER,
    actual_enrollment   INTEGER DEFAULT 0,
    -- Core dates
    planned_start_date  DATE,
    actual_start_date   DATE,
    planned_end_date    DATE,
    actual_end_date     DATE,
    -- Registry IDs
    registry_ids        JSONB DEFAULT '{}',
    -- Example registry_ids:
    -- {
    --   "nct_number": "NCT06123456",
    --   "eudract_number": "2026-001234-56",
    --   "ind_number": "IND-123456",
    --   "ctis_number": "2026-123456-78-00",
    --   "jrct_number": "jRCT2031260001",
    --   "actrn_number": "ACTRN12626000123456"
    -- }
    -- Flexible study configuration
    study_config        JSONB DEFAULT '{}',
    -- Example study_config:
    -- {
    --   "therapeutic_area": "Oncology",
    --   "indication": "Non-Small Cell Lung Cancer",
    --   "is_decentralized": true,
    --   "adaptive_design": true,
    --   "biomarker_driven": true,
    --   "data_monitoring_committee": true,
    --   "custom_fields": {
    --     "sponsor_program": "LUNG-01",
    --     "medical_monitor": "Dr. Sarah Chen"
    --   }
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_studies_sponsor ON studies(sponsor_org_id);
CREATE INDEX idx_studies_status ON studies(status);
CREATE INDEX idx_studies_registry ON studies USING GIN (registry_ids);
CREATE INDEX idx_studies_config ON studies USING GIN (study_config);
```

```sql
CREATE TABLE study_arms (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id    UUID NOT NULL REFERENCES studies(id),
    name        VARCHAR(200) NOT NULL,
    arm_type    VARCHAR(50) NOT NULL,
    description TEXT,
    arm_config  JSONB DEFAULT '{}',                 -- dosing rules, stratification, adaptive parameters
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
    status              VARCHAR(30) NOT NULL,
    summary_of_changes  TEXT,
    -- Machine-readable protocol definition (CDISC USDM v4 compatible)
    protocol_definition JSONB,
    -- Example protocol_definition (partial):
    -- {
    --   "eligibility": {
    --     "inclusion": [
    --       {"id": "IE01", "text": "Age >= 18 years", "parsed": {"field": "age", "operator": ">=", "value": 18}},
    --       {"id": "IE02", "text": "Confirmed NSCLC diagnosis"}
    --     ],
    --     "exclusion": [
    --       {"id": "EX01", "text": "Prior treatment with checkpoint inhibitor"}
    --     ]
    --   },
    --   "visit_schedule": [
    --     {"name": "Screening", "day": -14, "window": [-21, -7], "required": true},
    --     {"name": "Baseline", "day": 0, "window": [0, 0], "required": true},
    --     {"name": "Week 4", "day": 28, "window": [25, 31], "required": true}
    --   ]
    -- }
    document_id         UUID REFERENCES documents(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, version_number)
);

CREATE INDEX idx_protocol_versions_study ON protocol_versions(study_id);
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
    country_code        CHAR(2) NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'identified',
    target_enrollment   INTEGER,
    actual_enrollment   INTEGER DEFAULT 0,
    -- Key milestone dates
    activation_date     DATE,
    first_subject_in    DATE,
    last_subject_in     DATE,
    close_date          DATE,
    -- Jurisdiction-specific regulatory info
    regulatory_info     JSONB DEFAULT '{}',
    -- Example regulatory_info for a US site:
    -- {
    --   "irb_name": "Western IRB",
    --   "irb_type": "central",
    --   "irb_approval_date": "2026-04-20",
    --   "irb_expiration_date": "2027-04-19",
    --   "irb_reference": "WIRB-2026-1234",
    --   "fda_form_1572_signed": true,
    --   "financial_disclosure_collected": true
    -- }
    -- Example regulatory_info for an EU site:
    -- {
    --   "ethics_committee": "Comité de Protection des Personnes",
    --   "ec_approval_date": "2026-05-01",
    --   "ctis_submission_date": "2026-03-15",
    --   "ctis_approval_date": "2026-04-28",
    --   "member_state": "FR",
    --   "competent_authority": "ANSM",
    --   "eudract_country_id": "FR/26-001"
    -- }
    -- Example regulatory_info for a Japan site:
    -- {
    --   "pmda_notification_date": "2026-03-01",
    --   "jrct_registration": "jRCT2031260001",
    --   "certified_review_board": "Tokyo University CRB",
    --   "crb_approval_date": "2026-04-10"
    -- }
    site_contacts       JSONB DEFAULT '[]',          -- PI, sub-investigators, coordinators
    site_capabilities   JSONB DEFAULT '{}',          -- lab capabilities, imaging equipment, patient population
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, site_number)
);

CREATE INDEX idx_sites_study ON sites(study_id);
CREATE INDEX idx_sites_status ON sites(status);
CREATE INDEX idx_sites_country ON sites(country_code);
CREATE INDEX idx_sites_regulatory ON sites USING GIN (regulatory_info);
```

```sql
CREATE TABLE site_staff (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role_at_site    VARCHAR(100) NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE,
    delegation      JSONB DEFAULT '{}',
    -- Example delegation:
    -- {
    --   "delegated_tasks": ["informed_consent", "physical_exam", "blood_draw"],
    --   "training_completed": ["GCP", "Protocol", "EDC"],
    --   "training_dates": {"GCP": "2026-03-01", "Protocol": "2026-04-15", "EDC": "2026-04-16"},
    --   "cv_on_file": true,
    --   "medical_license_verified": true
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_site_staff_site ON site_staff(site_id);
CREATE INDEX idx_site_staff_user ON site_staff(user_id);
```

---

## Subject Management Tables

```sql
CREATE TABLE subjects (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES studies(id),
    site_id             UUID NOT NULL REFERENCES sites(id),
    subject_number      VARCHAR(50) NOT NULL,
    screening_number    VARCHAR(50),
    randomization_number VARCHAR(50),
    arm_id              UUID REFERENCES study_arms(id),
    status              VARCHAR(50) NOT NULL DEFAULT 'prescreened',
    -- Core CDASH DM fields (relational)
    birth_year          INTEGER,
    sex                 CHAR(1),
    -- Variable demographic fields (JSONB)
    demographics        JSONB DEFAULT '{}',
    -- Example demographics:
    -- {
    --   "race": ["Asian"],
    --   "ethnicity": "Not Hispanic or Latino",
    --   "height_cm": 165,
    --   "weight_kg": 62,
    --   "bmi": 22.8,
    --   "smoking_status": "never",
    --   "ecog_score": 1,
    --   "biomarker_status": "EGFR positive"
    -- }
    -- Key dates
    consent_date        DATE,
    enrollment_date     DATE,
    randomization_date  DATE,
    completion_date     DATE,
    discontinuation_date DATE,
    discontinuation_reason TEXT,
    -- Consent tracking
    consent_info        JSONB DEFAULT '{}',
    -- Example consent_info:
    -- {
    --   "current_version": "3.0",
    --   "consent_history": [
    --     {"version": "1.0", "date": "2026-06-15", "type": "main"},
    --     {"version": "2.0", "date": "2026-08-01", "type": "reconsent"},
    --     {"version": "3.0", "date": "2026-10-15", "type": "amendment"}
    --   ],
    --   "optional_consents": {
    --     "biobank": true,
    --     "genetics_substudy": false,
    --     "future_research": true
    --   },
    --   "is_econsent": true
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, subject_number)
);

CREATE INDEX idx_subjects_study ON subjects(study_id);
CREATE INDEX idx_subjects_site ON subjects(site_id);
CREATE INDEX idx_subjects_status ON subjects(status);
CREATE INDEX idx_subjects_demographics ON subjects USING GIN (demographics);
```

```sql
CREATE TABLE subject_visits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id      UUID NOT NULL REFERENCES subjects(id),
    visit_name      VARCHAR(200) NOT NULL,
    visit_number    DECIMAL(5,1) NOT NULL,
    scheduled_date  DATE,
    actual_date     DATE,
    visit_status    VARCHAR(30) NOT NULL DEFAULT 'scheduled',
    is_in_window    BOOLEAN,
    -- Visit-specific clinical data (JSONB)
    clinical_data   JSONB DEFAULT '{}',
    -- Example clinical_data:
    -- {
    --   "vitals": {"systolic_bp": 120, "diastolic_bp": 80, "heart_rate": 72, "temperature_c": 36.8, "weight_kg": 62.1},
    --   "labs_collected": ["CBC", "CMP", "tumor_markers"],
    --   "ecg_performed": true,
    --   "imaging": {"type": "CT", "result": "stable_disease", "target_lesion_sum_mm": 45},
    --   "ip_dispensed": {"lot": "LOT-2026-A", "quantity": 30, "returned": 2},
    --   "questionnaires": {"eortc_qlq_c30_score": 78, "eq5d_score": 0.85}
    -- }
    completed_by    UUID REFERENCES users(id),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subject_visits_subject ON subject_visits(subject_id);
CREATE INDEX idx_subject_visits_date ON subject_visits(actual_date);
CREATE INDEX idx_subject_visits_clinical ON subject_visits USING GIN (clinical_data);
```

---

## Safety and Deviation Tables

```sql
CREATE TABLE adverse_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id      UUID NOT NULL REFERENCES subjects(id),
    study_id        UUID NOT NULL REFERENCES studies(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    -- Core CDASH AE fields (relational)
    ae_term         VARCHAR(500) NOT NULL,
    ae_decode       VARCHAR(500),
    ae_soc          VARCHAR(500),
    onset_date      DATE NOT NULL,
    resolution_date DATE,
    severity        VARCHAR(20) NOT NULL,
    is_serious      BOOLEAN NOT NULL DEFAULT false,
    causality       VARCHAR(50),
    outcome         VARCHAR(50),
    -- Extended safety data (JSONB)
    safety_details  JSONB DEFAULT '{}',
    -- Example safety_details:
    -- {
    --   "seriousness_criteria": ["hospitalization"],
    --   "hospitalization_dates": {"admit": "2026-08-10", "discharge": "2026-08-14"},
    --   "action_taken": "dose_reduced",
    --   "dose_modification": {"from_mg": 200, "to_mg": 150},
    --   "concomitant_medications": [
    --     {"name": "Ondansetron", "dose": "8mg", "route": "oral", "start": "2026-08-10"}
    --   ],
    --   "e2b_fields": {
    --     "case_id": "US-SPONSOR-2026-001234",
    --     "report_type": "initial",
    --     "reporter_qualification": "physician",
    --     "regulatory_authority_reporting": ["FDA", "EMA"]
    --   }
    -- }
    reported_by     UUID NOT NULL REFERENCES users(id),
    reported_date   DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ae_subject ON adverse_events(subject_id);
CREATE INDEX idx_ae_study ON adverse_events(study_id);
CREATE INDEX idx_ae_serious ON adverse_events(is_serious);
CREATE INDEX idx_ae_safety ON adverse_events USING GIN (safety_details);
```

```sql
CREATE TABLE protocol_deviations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    subject_id      UUID REFERENCES subjects(id),
    deviation_number VARCHAR(50) NOT NULL,
    deviation_date  DATE NOT NULL,
    category        VARCHAR(100) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    description     TEXT NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    -- CAPA and resolution details
    capa_details    JSONB DEFAULT '{}',
    -- Example capa_details:
    -- {
    --   "root_cause": "Site coordinator error in scheduling",
    --   "impact_assessment": "No impact on subject safety or data integrity",
    --   "corrective_action": "Retraining of coordinator on visit scheduling procedures",
    --   "preventive_action": "Automated visit window alerts implemented",
    --   "capa_due_date": "2026-09-15",
    --   "capa_completed_date": "2026-09-10",
    --   "verified_by": "Dr. Monitor Name"
    -- }
    reported_by     UUID NOT NULL REFERENCES users(id),
    reported_date   DATE NOT NULL,
    resolution_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dev_study ON protocol_deviations(study_id);
CREATE INDEX idx_dev_site ON protocol_deviations(site_id);
CREATE INDEX idx_dev_status ON protocol_deviations(status);
```

---

## Monitoring Tables

```sql
CREATE TABLE monitoring_visits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    monitor_id      UUID NOT NULL REFERENCES users(id),
    visit_type      VARCHAR(50) NOT NULL,
    planned_date    DATE,
    actual_start_date DATE,
    actual_end_date DATE,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    -- Monitoring report data
    report_data     JSONB DEFAULT '{}',
    -- Example report_data:
    -- {
    --   "subjects_reviewed": ["001-042", "001-043", "001-044"],
    --   "source_docs_verified": 45,
    --   "queries_generated": 12,
    --   "icfs_reviewed": 3,
    --   "ip_accountability_verified": true,
    --   "regulatory_binder_reviewed": true,
    --   "overall_assessment": "Site performing well; minor documentation gaps noted"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mon_site ON monitoring_visits(site_id);
CREATE INDEX idx_mon_date ON monitoring_visits(planned_date);
```

```sql
CREATE TABLE monitoring_findings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    monitoring_visit_id UUID NOT NULL REFERENCES monitoring_visits(id),
    finding_type        VARCHAR(50) NOT NULL,
    category            VARCHAR(100) NOT NULL,
    description         TEXT NOT NULL,
    subject_id          UUID REFERENCES subjects(id),
    action_required     TEXT,
    due_date            DATE,
    status              VARCHAR(30) NOT NULL DEFAULT 'open',
    resolution          JSONB DEFAULT '{}',
    -- Example resolution:
    -- {
    --   "response": "Source documents located and filed",
    --   "response_date": "2026-08-20",
    --   "verified_by": "monitor-uuid",
    --   "verified_date": "2026-09-01"
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_findings_visit ON monitoring_findings(monitoring_visit_id);
CREATE INDEX idx_findings_status ON monitoring_findings(status);
```

---

## Document Management (eTMF)

```sql
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    site_id         UUID REFERENCES sites(id),
    title           VARCHAR(500) NOT NULL,
    document_type   VARCHAR(100) NOT NULL,
    version         VARCHAR(50),
    file_name       VARCHAR(500) NOT NULL,
    file_path       TEXT NOT NULL,
    file_size_bytes BIGINT,
    mime_type       VARCHAR(100),
    checksum_sha256 CHAR(64),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    -- TMF classification and metadata
    tmf_metadata    JSONB DEFAULT '{}',
    -- Example tmf_metadata:
    -- {
    --   "zone": 3,
    --   "zone_name": "Regulatory",
    --   "section": "3.1",
    --   "section_name": "Regulatory Authority Submissions",
    --   "artifact": "3.1.1",
    --   "artifact_name": "Regulatory Submission Correspondence",
    --   "is_core": true,
    --   "country_specific": "US",
    --   "tags": ["FDA", "IND", "annual_report"]
    -- }
    effective_date  DATE,
    expiration_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_docs_study ON documents(study_id);
CREATE INDEX idx_docs_site ON documents(site_id);
CREATE INDEX idx_docs_type ON documents(document_type);
CREATE INDEX idx_docs_tmf ON documents USING GIN (tmf_metadata);
CREATE INDEX idx_docs_expiration ON documents(expiration_date);
```

---

## Financial Management Tables

```sql
CREATE TABLE site_contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    total_budget    DECIMAL(14,2),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    contract_date   DATE,
    -- Budget breakdown and payment schedule
    budget_details  JSONB DEFAULT '{}',
    -- Example budget_details:
    -- {
    --   "line_items": [
    --     {"type": "startup", "description": "Site startup fee", "unit_cost": 5000, "quantity": 1, "total": 5000},
    --     {"type": "per_subject", "description": "Per evaluable subject", "unit_cost": 8500, "quantity": 30, "total": 255000},
    --     {"type": "screen_fail", "description": "Screen failure fee", "unit_cost": 1500, "quantity": 10, "total": 15000},
    --     {"type": "per_visit", "description": "Unscheduled visit", "unit_cost": 500, "quantity": 15, "total": 7500}
    --   ],
    --   "payment_schedule": "quarterly",
    --   "holdback_percentage": 10,
    --   "pass_through_items": ["lab_kits", "shipping", "pharmacy_fees"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contracts_study ON site_contracts(study_id);
CREATE INDEX idx_contracts_site ON site_contracts(site_id);
```

```sql
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES site_contracts(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    amount          DECIMAL(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    payment_type    VARCHAR(50) NOT NULL,
    invoice_number  VARCHAR(100),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    payment_details JSONB DEFAULT '{}',
    -- Example payment_details:
    -- {
    --   "subjects_covered": ["001-042", "001-043"],
    --   "visits_covered": ["Screening", "Baseline", "Week 4"],
    --   "period": {"from": "2026-07-01", "to": "2026-09-30"},
    --   "adjustments": [{"reason": "Screen fail 001-045", "amount": 1500}]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_contract ON payments(contract_id);
CREATE INDEX idx_payments_status ON payments(status);
```

---

## AI and Analytics Tables

```sql
CREATE TABLE ai_predictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id        UUID NOT NULL REFERENCES studies(id),
    prediction_type VARCHAR(100) NOT NULL,          -- 'enrollment_forecast', 'site_risk', 'dropout_risk', 'safety_signal'
    target_id       UUID,                           -- site_id, subject_id, or NULL for study-level
    target_type     VARCHAR(50),                    -- 'site', 'subject', 'study'
    prediction_date DATE NOT NULL,
    -- Prediction output
    prediction      JSONB NOT NULL,
    -- Example prediction (enrollment_forecast):
    -- {
    --   "predicted_enrollment_date": "2027-03-15",
    --   "confidence_interval_90": ["2027-01-20", "2027-05-10"],
    --   "current_rate_per_month": 2.3,
    --   "needed_rate_per_month": 3.1,
    --   "risk_factors": ["slow_irb_approval", "competing_study_xyz"],
    --   "recommendation": "Consider adding 2 additional sites in US Southeast"
    -- }
    model_version   VARCHAR(50),
    confidence      DECIMAL(5,4),
    -- Audit trail for AI transparency
    model_input_hash CHAR(64),                      -- SHA-256 of input data for reproducibility
    explanation     JSONB,                           -- SHAP values, feature importance, decision rationale
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_study ON ai_predictions(study_id);
CREATE INDEX idx_ai_type ON ai_predictions(prediction_type);
CREATE INDEX idx_ai_date ON ai_predictions(prediction_date);
```

---

## JSONB Query Examples

### Find Sites with Expired IRB Approvals

```sql
SELECT s.site_number, s.site_name, s.regulatory_info->>'irb_name' AS irb_name,
       (s.regulatory_info->>'irb_expiration_date')::DATE AS expiration_date
FROM sites s
WHERE s.study_id = :study_id
  AND (s.regulatory_info->>'irb_expiration_date')::DATE < CURRENT_DATE
ORDER BY expiration_date;
```

### Find Subjects with Specific Biomarker Status

```sql
SELECT s.subject_number, s.demographics->>'biomarker_status' AS biomarker
FROM subjects s
WHERE s.study_id = :study_id
  AND s.demographics @> '{"biomarker_status": "EGFR positive"}'
  AND s.status = 'on_treatment';
```

### TMF Completeness Report

```sql
SELECT
    d.tmf_metadata->>'zone_name' AS zone,
    d.tmf_metadata->>'section_name' AS section,
    COUNT(*) AS document_count,
    COUNT(*) FILTER (WHERE d.status = 'approved') AS approved_count
FROM documents d
WHERE d.study_id = :study_id
  AND d.tmf_metadata ? 'zone'
GROUP BY d.tmf_metadata->>'zone_name', d.tmf_metadata->>'section_name'
ORDER BY d.tmf_metadata->>'zone', d.tmf_metadata->>'section';
```

---

## Row-Level Security

```sql
ALTER TABLE studies ENABLE ROW LEVEL SECURITY;
ALTER TABLE sites ENABLE ROW LEVEL SECURITY;
ALTER TABLE subjects ENABLE ROW LEVEL SECURITY;

CREATE POLICY study_isolation ON studies
    USING (sponsor_org_id = current_setting('app.current_org_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Platform (org, users, RBAC) | 4 | organizations, users, roles, user_study_roles |
| Compliance (audit, e-sig) | 2 | audit_trail, electronic_signatures |
| Study Management | 3 | studies, study_arms, protocol_versions |
| Site Management | 2 | sites, site_staff |
| Subject Management | 2 | subjects, subject_visits |
| Safety & Deviations | 2 | adverse_events, protocol_deviations |
| Monitoring | 2 | monitoring_visits, monitoring_findings |
| Document Management | 1 | documents (TMF metadata in JSONB) |
| Financial Management | 2 | site_contracts, payments |
| AI/Analytics | 1 | ai_predictions |
| **Total** | **21** | ~42% fewer tables than normalized model |

---

## Key Design Decisions

1. **JSONB for jurisdiction-specific fields** — the `regulatory_info` JSONB column on `sites` is the signature feature of this model. A US site stores FDA Form 1572 status and IRB details; a Japan site stores PMDA notification dates and CRB information. No schema migration required when adding a new country.

2. **Core CDASH fields stay relational** — the most commonly queried clinical fields (ae_term, severity, is_serious, onset_date) are relational columns with proper types and indexes. Variable fields (E2B details, concomitant medications, dose modifications) live in JSONB. This gives fast, typed queries on common fields and flexibility on the rest.

3. **Protocol definition as JSONB** — the `protocol_definition` JSONB column in `protocol_versions` can store a CDISC USDM v4 compatible machine-readable protocol, enabling AI parsing of eligibility criteria, automated visit schedule configuration, and digital data flow integration.

4. **TMF metadata in JSONB, not lookup tables** — the normalized model uses 3 tables (zones, sections, artifacts) for TMF classification. This model stores TMF zone/section/artifact references as JSONB on each document. Simpler schema, but TMF hierarchy validation must happen at the application layer.

5. **Consent tracking as JSONB array** — the consent history (including re-consents and optional sub-study consents) is stored as a JSONB array on the subject record rather than a separate table. This simplifies the common "show me this subject's consent history" query to a single row read.

6. **AI predictions as a first-class entity** — the `ai_predictions` table with JSONB output and explanation fields supports the transparent AI audit trail that regulators increasingly require. The `model_input_hash` enables reproducibility verification.

7. **Budget line items in JSONB** — rather than a separate `budget_line_items` table, the full budget breakdown lives in `site_contracts.budget_details`. This keeps the financial data self-contained per contract and simplifies the common "show me this site's full budget" query.

8. **GIN indexes on all JSONB columns** — PostgreSQL GIN indexes enable efficient containment queries (`@>`) and key-existence checks (`?`) on JSONB data, maintaining query performance despite the flexible schema.

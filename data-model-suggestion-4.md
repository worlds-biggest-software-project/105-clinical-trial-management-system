# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Clinical Trial Management System · Created: 2026-05-19

## Philosophy

The graph-relational hybrid model uses conventional PostgreSQL tables for transactional CRUD operations (enrollment, visits, payments, documents) while adding a property graph layer for relationship-intensive queries. Clinical trials are inherently relationship-rich: sponsors delegate to CROs who manage sites staffed by investigators who treat subjects enrolled across multiple arms, all overseen by monitors and reviewed by IRBs across jurisdictions. These multi-hop relationship queries — "Which investigators at CRO-managed sites have open protocol deviations in trials where the sponsor also has an ongoing FDA audit?" — are natural graph traversals but painful multi-join SQL.

The graph layer is implemented using PostgreSQL `graph_nodes` and `graph_edges` tables with JSONB property storage, making it deployable on standard PostgreSQL without requiring a separate graph database like Neo4j. For organizations that want a dedicated graph database, the same edge/node schema maps directly to a labeled property graph in Neo4j or Amazon Neptune. Apache AGE (a PostgreSQL extension providing openCypher query support) can also be used for native graph queries within PostgreSQL.

This model is particularly valuable for the "conflict of interest" and "oversight network" analysis that regulatory agencies increasingly expect sponsors to perform, and for the AI-powered site selection and investigator network analysis identified in the project research as a key differentiating feature.

**Best for:** Organizations managing large trial portfolios with complex sponsor-CRO-site relationships, cross-trial investigator analysis, or AI-driven site/investigator selection.

**Trade-offs:**
- (+) Multi-hop relationship queries (site networks, investigator overlap, CRO chains) are natural and fast
- (+) Graph visualization of trial oversight networks for regulatory presentations
- (+) AI-powered investigator and site scoring uses graph features (centrality, clustering) directly
- (+) Cross-trial analysis (which investigator has the best enrollment across all trials?) is a simple traversal
- (+) Conflict of interest detection (does this investigator have financial ties to the sponsor?) uses graph paths
- (-) Graph layer adds conceptual complexity; team must understand two query paradigms (SQL + graph)
- (-) Graph edges must be kept in sync with relational tables (dual-write consistency challenge)
- (-) Fewer off-the-shelf reporting tools support graph queries natively
- (-) Graph layer adds storage overhead for edges that duplicate relational foreign keys
- (-) Not necessary if the organization runs only a few trials with simple hierarchies

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ICH E6(R3) GCP | Oversight hierarchy (sponsor > CRO > site > investigator > subject) modeled as directed graph edges |
| 21 CFR Part 11 | Audit trail on relational tables; graph edges carry timestamps for temporal relationship queries |
| CDISC ODM v2.0 | Clinical data entities in relational tables; ODM Study > StudyEvent hierarchy in graph edges |
| ICH E2B(R3) | Safety report routing paths (site > sponsor > regulatory authority) modeled as graph edges |
| HL7 FHIR R5 | FHIR ResearchStudy/ResearchSubject/Organization references map to graph edges |
| ICH TMF Reference Model | TMF artifact ownership chains (study > site > document) in graph layer |
| ISO 3166 | Geographic hierarchy (country > region > site) modeled as graph edges for geographic rollup queries |

---

## Graph Layer Tables

### Node and Edge Tables

```sql
-- Generic graph node table (every domain entity gets a node)
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type       VARCHAR(100) NOT NULL,          -- 'Organization', 'User', 'Study', 'Site', 'Subject', 'InvestigationalProduct', 'Document', 'RegulatoryAuthority'
    entity_id       UUID NOT NULL,                  -- FK to the relational table (not enforced; polymorphic)
    label           VARCHAR(500),                    -- human-readable label for display
    properties      JSONB DEFAULT '{}',             -- denormalized key properties for graph queries without joins
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(node_type, entity_id)
);

CREATE INDEX idx_graph_nodes_type ON graph_nodes(node_type);
CREATE INDEX idx_graph_nodes_entity ON graph_nodes(entity_id);
CREATE INDEX idx_graph_nodes_props ON graph_nodes USING GIN (properties);
```

```sql
-- Directed edges between nodes
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id),
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id),
    edge_type       VARCHAR(100) NOT NULL,          -- relationship type (see edge type catalog below)
    properties      JSONB DEFAULT '{}',             -- edge-specific data (role, dates, weight)
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,                    -- NULL = currently active
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(source_node_id, target_node_id, edge_type, valid_from)
);

CREATE INDEX idx_graph_edges_source ON graph_edges(source_node_id);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_node_id);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_validity ON graph_edges(valid_from, valid_to);
CREATE INDEX idx_graph_edges_props ON graph_edges USING GIN (properties);
```

### Edge Type Catalog

```sql
CREATE TABLE edge_type_catalog (
    edge_type           VARCHAR(100) PRIMARY KEY,
    source_node_type    VARCHAR(100) NOT NULL,
    target_node_type    VARCHAR(100) NOT NULL,
    description         TEXT NOT NULL,
    is_directed         BOOLEAN NOT NULL DEFAULT true,
    cardinality         VARCHAR(20) NOT NULL DEFAULT 'many_to_many',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Core edge types for clinical trial relationships:
INSERT INTO edge_type_catalog (edge_type, source_node_type, target_node_type, description, cardinality) VALUES
-- Organizational hierarchy
('PARENT_OF',            'Organization', 'Organization', 'Parent org contains subsidiary',                     'one_to_many'),
('EMPLOYS',              'Organization', 'User',         'Organization employs user',                           'one_to_many'),
-- Study relationships
('SPONSORS',             'Organization', 'Study',        'Organization sponsors the trial',                     'one_to_many'),
('MANAGES',              'Organization', 'Study',        'CRO manages the trial on behalf of sponsor',          'many_to_many'),
('PARTICIPATES_IN',      'Organization', 'Study',        'Site organization participates in the trial',         'many_to_many'),
-- Site relationships
('OPERATES_SITE',        'Organization', 'Site',         'Organization operates this research site',            'one_to_many'),
('ASSIGNED_TO_SITE',     'User',         'Site',         'User has a role at this site',                        'many_to_many'),
('INVESTIGATES_AT',      'User',         'Site',         'Investigator role at this site',                      'many_to_many'),
('MONITORS',             'User',         'Site',         'CRA monitors this site',                              'many_to_many'),
-- Subject relationships
('ENROLLED_AT',          'Subject',      'Site',         'Subject enrolled at this site',                       'many_to_one'),
('RANDOMIZED_TO',        'Subject',      'StudyArm',     'Subject randomized to this arm',                      'many_to_one'),
('CONSENTED_FOR',        'Subject',      'Study',        'Subject consented for this study',                    'many_to_many'),
-- Safety relationships
('EXPERIENCED',          'Subject',      'AdverseEvent', 'Subject experienced this adverse event',              'one_to_many'),
('REPORTED_BY',          'AdverseEvent', 'User',         'AE reported by this user',                            'many_to_one'),
('REPORTED_TO',          'SafetyReport', 'RegulatoryAuthority', 'Safety report submitted to authority',         'many_to_many'),
-- Document relationships
('BELONGS_TO_STUDY',     'Document',     'Study',        'Document belongs to this study',                      'many_to_one'),
('BELONGS_TO_SITE',      'Document',     'Site',         'Document is site-specific',                           'many_to_one'),
('AUTHORED_BY',          'Document',     'User',         'Document authored by this user',                      'many_to_one'),
('APPROVED_BY',          'Document',     'User',         'Document approved by this user',                      'many_to_one'),
-- Regulatory relationships
('APPROVED_BY_IRB',      'Site',         'Organization', 'Site approved by this IRB/Ethics Committee',          'many_to_one'),
('REGULATED_BY',         'Study',        'RegulatoryAuthority', 'Study regulated by this authority',            'many_to_many'),
-- IP relationships
('SUPPLIED_TO',          'InvestigationalProduct', 'Site', 'IP shipped to this site',                           'many_to_many'),
('DISPENSED_TO',         'InvestigationalProduct', 'Subject', 'IP dispensed to this subject',                   'many_to_many'),
-- Cross-trial relationships
('ALSO_INVESTIGATES',    'User',         'Study',        'Investigator also works on this other study',         'many_to_many'),
('HAS_FINANCIAL_INTEREST','User',        'Organization', 'Investigator has financial interest in organization', 'many_to_many');
```

---

## Relational Tables (Operational CRUD)

### Core Study Tables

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
    planned_start_date  DATE,
    actual_start_date   DATE,
    planned_end_date    DATE,
    actual_end_date     DATE,
    nct_number          VARCHAR(50),
    eudract_number      VARCHAR(50),
    ind_number          VARCHAR(50),
    metadata            JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_studies_sponsor ON studies(sponsor_org_id);
CREATE INDEX idx_studies_status ON studies(status);
```

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(500) NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('sponsor', 'cro', 'smo', 'site', 'regulatory_authority', 'irb')),
    parent_org_id   UUID REFERENCES organizations(id),
    country_code    CHAR(2) NOT NULL,
    contact_info    JSONB DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(500) NOT NULL,
    credential_hash TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, email)
);
```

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
    activation_date     DATE,
    regulatory_info     JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, site_number)
);

CREATE INDEX idx_sites_study ON sites(study_id);
CREATE INDEX idx_sites_status ON sites(status);
```

```sql
CREATE TABLE subjects (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id                UUID NOT NULL REFERENCES studies(id),
    site_id                 UUID NOT NULL REFERENCES sites(id),
    subject_number          VARCHAR(50) NOT NULL,
    screening_number        VARCHAR(50),
    randomization_number    VARCHAR(50),
    status                  VARCHAR(50) NOT NULL DEFAULT 'prescreened',
    birth_year              INTEGER,
    sex                     CHAR(1),
    demographics            JSONB DEFAULT '{}',
    consent_date            DATE,
    enrollment_date         DATE,
    randomization_date      DATE,
    completion_date         DATE,
    discontinuation_date    DATE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(study_id, subject_number)
);

CREATE INDEX idx_subjects_study ON subjects(study_id);
CREATE INDEX idx_subjects_site ON subjects(site_id);
CREATE INDEX idx_subjects_status ON subjects(status);
```

```sql
CREATE TABLE adverse_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id      UUID NOT NULL REFERENCES subjects(id),
    study_id        UUID NOT NULL REFERENCES studies(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    ae_term         VARCHAR(500) NOT NULL,
    ae_decode       VARCHAR(500),
    ae_soc          VARCHAR(500),
    onset_date      DATE NOT NULL,
    resolution_date DATE,
    severity        VARCHAR(20) NOT NULL,
    is_serious      BOOLEAN NOT NULL DEFAULT false,
    causality       VARCHAR(50),
    outcome         VARCHAR(50),
    reported_by     UUID NOT NULL REFERENCES users(id),
    reported_date   DATE NOT NULL,
    safety_details  JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ae_subject ON adverse_events(subject_id);
CREATE INDEX idx_ae_study ON adverse_events(study_id);
CREATE INDEX idx_ae_serious ON adverse_events(is_serious);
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
    reported_by     UUID NOT NULL REFERENCES users(id),
    reported_date   DATE NOT NULL,
    capa_details    JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dev_study ON protocol_deviations(study_id);
CREATE INDEX idx_dev_site ON protocol_deviations(site_id);
```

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
    report_data     JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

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
    tmf_metadata    JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Audit Trail and Electronic Signatures

```sql
CREATE TABLE audit_trail (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name      VARCHAR(100) NOT NULL,
    record_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,
    field_name      VARCHAR(200),
    old_value       TEXT,
    new_value       TEXT,
    reason          TEXT,
    user_id         UUID NOT NULL REFERENCES users(id),
    user_full_name  VARCHAR(500) NOT NULL,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_record ON audit_trail(table_name, record_id);
CREATE INDEX idx_audit_time ON audit_trail(created_at);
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
```

---

## Graph Query Examples

### Find All Investigators Working Across Multiple Sponsor Trials (Conflict of Interest Check)

```sql
-- Using recursive CTE to traverse the graph
WITH investigator_studies AS (
    SELECT DISTINCT
        u_node.entity_id AS user_id,
        u_node.label AS investigator_name,
        s_node.entity_id AS study_id,
        s_node.label AS study_title,
        sp_node.entity_id AS sponsor_org_id,
        sp_node.label AS sponsor_name
    FROM graph_edges e_inv
    JOIN graph_nodes u_node ON e_inv.source_node_id = u_node.id AND u_node.node_type = 'User'
    JOIN graph_nodes site_node ON e_inv.target_node_id = site_node.id AND site_node.node_type = 'Site'
    JOIN graph_edges e_site ON site_node.id = e_site.target_node_id AND e_site.edge_type = 'PARTICIPATES_IN'
    JOIN graph_nodes study_node ON e_site.source_node_id = study_node.id AND study_node.node_type = 'Study'  -- actually we want study as source
    JOIN graph_edges e_sponsor ON study_node.id = e_sponsor.target_node_id AND e_sponsor.edge_type = 'SPONSORS'
    JOIN graph_nodes sp_node ON e_sponsor.source_node_id = sp_node.id AND sp_node.node_type = 'Organization'
    -- Alternative simpler approach using edge types directly:
    JOIN graph_nodes s_node ON site_node.entity_id = (SELECT study_id FROM sites WHERE id = site_node.entity_id)
    WHERE e_inv.edge_type = 'INVESTIGATES_AT'
      AND e_inv.valid_to IS NULL
)
SELECT investigator_name, COUNT(DISTINCT sponsor_org_id) AS sponsor_count,
       array_agg(DISTINCT sponsor_name) AS sponsors
FROM investigator_studies
GROUP BY user_id, investigator_name
HAVING COUNT(DISTINCT sponsor_org_id) > 1
ORDER BY sponsor_count DESC;
```

### Simplified: Find Investigator's Full Network (2-Hop Traversal)

```sql
-- All entities within 2 hops of a specific investigator
WITH RECURSIVE network AS (
    -- Start from the investigator node
    SELECT
        gn.id AS node_id,
        gn.node_type,
        gn.label,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    WHERE gn.entity_id = :investigator_user_id
      AND gn.node_type = 'User'

    UNION ALL

    -- Traverse outgoing edges
    SELECT
        target.id AS node_id,
        target.node_type,
        target.label,
        n.depth + 1 AS depth,
        n.path || target.id
    FROM network n
    JOIN graph_edges ge ON ge.source_node_id = n.node_id
    JOIN graph_nodes target ON ge.target_node_id = target.id
    WHERE n.depth < 2
      AND NOT target.id = ANY(n.path)  -- prevent cycles
      AND ge.valid_to IS NULL          -- only active relationships

    UNION ALL

    -- Traverse incoming edges
    SELECT
        source.id AS node_id,
        source.node_type,
        source.label,
        n.depth + 1 AS depth,
        n.path || source.id
    FROM network n
    JOIN graph_edges ge ON ge.target_node_id = n.node_id
    JOIN graph_nodes source ON ge.source_node_id = source.id
    WHERE n.depth < 2
      AND NOT source.id = ANY(n.path)
      AND ge.valid_to IS NULL
)
SELECT DISTINCT node_type, label, depth
FROM network
ORDER BY depth, node_type, label;
```

### Safety Report Routing Path

```sql
-- Trace the full path from AE to regulatory authority submission
SELECT
    ae_node.label AS adverse_event,
    subj_node.label AS subject,
    site_node.label AS site,
    study_node.label AS study,
    sponsor_node.label AS sponsor,
    reg_node.label AS regulatory_authority,
    sr_edge.properties->>'submission_date' AS submission_date
FROM graph_nodes ae_node
JOIN graph_edges subj_edge ON ae_node.id = subj_edge.target_node_id AND subj_edge.edge_type = 'EXPERIENCED'
JOIN graph_nodes subj_node ON subj_edge.source_node_id = subj_node.id
JOIN graph_edges site_edge ON subj_node.id = site_edge.source_node_id AND site_edge.edge_type = 'ENROLLED_AT'
JOIN graph_nodes site_node ON site_edge.target_node_id = site_node.id
JOIN graph_edges study_edge ON site_node.id = study_edge.target_node_id AND study_edge.edge_type = 'PARTICIPATES_IN'
JOIN graph_nodes study_node ON study_edge.source_node_id = study_node.id
JOIN graph_edges sponsor_edge ON study_node.id = sponsor_edge.target_node_id AND sponsor_edge.edge_type = 'SPONSORS'
JOIN graph_nodes sponsor_node ON sponsor_edge.source_node_id = sponsor_node.id
LEFT JOIN graph_edges sr_edge ON ae_node.id = sr_edge.source_node_id AND sr_edge.edge_type = 'REPORTED_TO'
LEFT JOIN graph_nodes reg_node ON sr_edge.target_node_id = reg_node.id
WHERE ae_node.entity_id = :adverse_event_id;
```

### Site Selection Scoring (Graph Centrality)

```sql
-- Score sites by connectivity: sites with more active investigator connections
-- across successful trials are likely higher performers
WITH site_scores AS (
    SELECT
        site_node.entity_id AS site_id,
        site_node.label AS site_name,
        COUNT(DISTINCT inv_edge.source_node_id) AS investigator_count,
        COUNT(DISTINCT study_edge.source_node_id) AS study_count,
        AVG((inv_edge.properties->>'enrollment_rate')::DECIMAL) AS avg_enrollment_rate
    FROM graph_nodes site_node
    LEFT JOIN graph_edges inv_edge ON site_node.id = inv_edge.target_node_id
        AND inv_edge.edge_type = 'INVESTIGATES_AT'
        AND inv_edge.valid_to IS NULL
    LEFT JOIN graph_edges study_edge ON site_node.id = study_edge.target_node_id
        AND study_edge.edge_type = 'PARTICIPATES_IN'
        AND study_edge.valid_to IS NULL
    WHERE site_node.node_type = 'Site'
    GROUP BY site_node.entity_id, site_node.label
)
SELECT site_id, site_name, investigator_count, study_count, avg_enrollment_rate,
       (investigator_count * 0.3 + study_count * 0.3 + COALESCE(avg_enrollment_rate, 0) * 0.4) AS composite_score
FROM site_scores
ORDER BY composite_score DESC;
```

---

## Graph Synchronization

```sql
-- Trigger to automatically create/update graph nodes when relational entities change
CREATE OR REPLACE FUNCTION sync_graph_node() RETURNS TRIGGER AS $$
DECLARE
    v_node_type VARCHAR(100);
    v_label VARCHAR(500);
    v_properties JSONB;
BEGIN
    -- Determine node type and label from the source table
    v_node_type := TG_ARGV[0];

    CASE TG_TABLE_NAME
        WHEN 'studies' THEN
            v_label := NEW.protocol_number || ': ' || NEW.short_title;
            v_properties := jsonb_build_object('status', NEW.status, 'phase', NEW.phase, 'enrollment', NEW.actual_enrollment);
        WHEN 'sites' THEN
            v_label := NEW.site_number || ' - ' || NEW.site_name;
            v_properties := jsonb_build_object('status', NEW.status, 'country', NEW.country_code, 'enrollment', NEW.actual_enrollment);
        WHEN 'subjects' THEN
            v_label := NEW.subject_number;
            v_properties := jsonb_build_object('status', NEW.status, 'site_id', NEW.site_id);
        WHEN 'organizations' THEN
            v_label := NEW.name;
            v_properties := jsonb_build_object('org_type', NEW.org_type, 'country', NEW.country_code);
        WHEN 'users' THEN
            v_label := NEW.full_name;
            v_properties := jsonb_build_object('email', NEW.email, 'org_id', NEW.organization_id);
        ELSE
            v_label := NEW.id::TEXT;
            v_properties := '{}';
    END CASE;

    INSERT INTO graph_nodes (node_type, entity_id, label, properties, updated_at)
    VALUES (v_node_type, NEW.id, v_label, v_properties, now())
    ON CONFLICT (node_type, entity_id)
    DO UPDATE SET label = EXCLUDED.label, properties = EXCLUDED.properties, updated_at = now();

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create triggers for each relational table
CREATE TRIGGER trg_sync_study_node AFTER INSERT OR UPDATE ON studies
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('Study');
CREATE TRIGGER trg_sync_site_node AFTER INSERT OR UPDATE ON sites
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('Site');
CREATE TRIGGER trg_sync_subject_node AFTER INSERT OR UPDATE ON subjects
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('Subject');
CREATE TRIGGER trg_sync_org_node AFTER INSERT OR UPDATE ON organizations
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('Organization');
CREATE TRIGGER trg_sync_user_node AFTER INSERT OR UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('User');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 3 | graph_nodes, graph_edges, edge_type_catalog |
| Platform (org, users) | 2 | organizations, users |
| Compliance (audit, e-sig) | 2 | audit_trail, electronic_signatures |
| Study Management | 1 | studies (arms, visits in JSONB or additional tables as needed) |
| Site Management | 1 | sites |
| Subject Management | 1 | subjects |
| Safety & Deviations | 2 | adverse_events, protocol_deviations |
| Monitoring | 1 | monitoring_visits |
| Document Management | 1 | documents |
| **Total** | **14** | Relational tables are lean; relationship complexity lives in the graph |

---

## Key Design Decisions

1. **PostgreSQL-native graph layer** — using `graph_nodes` and `graph_edges` tables rather than a separate graph database (Neo4j, Neptune) keeps the deployment stack simple: one database, one backup strategy, one set of credentials. For organizations needing more advanced graph features, the data maps directly to a labeled property graph.

2. **Dual-write synchronization via triggers** — relational table changes automatically propagate to graph nodes via PostgreSQL triggers. This keeps the graph layer in sync without requiring application-level dual-write logic, which is error-prone.

3. **Temporal edges with `valid_from`/`valid_to`** — relationships in clinical trials change over time (a CRA is reassigned, an investigator leaves a site, a CRO contract ends). Temporal edges enable queries like "Who was monitoring Site 042 in Q2 2026?" without needing event sourcing.

4. **Edge properties for enrichment** — graph edges carry JSONB properties (enrollment_rate, role, submission_date) that enrich traversals without requiring joins back to relational tables. This makes graph queries self-contained.

5. **Lean relational layer** — the relational tables are deliberately simpler than Model 1 because relationship management (which generates many junction tables in a normalized model) is handled by the graph layer. The relational tables focus on entity attributes and transactional data.

6. **Conflict of interest as a first-class graph query** — the `HAS_FINANCIAL_INTEREST` and `ALSO_INVESTIGATES` edge types enable the conflict-of-interest analysis that regulators increasingly expect. In a normalized model, this would require complex multi-table joins across studies, sites, investigators, and financial disclosures.

7. **Graph-powered AI features** — site selection scoring, investigator network analysis, and safety signal routing all benefit from graph centrality metrics (degree centrality, betweenness centrality, PageRank) that are natural to compute on the graph layer but awkward in relational SQL.

8. **Edge type catalog as documentation** — the `edge_type_catalog` table serves as a living data dictionary for the graph schema, documenting which node types can be connected by which edge types. This is the graph equivalent of a foreign key constraint.

9. **No separate RBAC junction tables** — user-role-study-site assignments are modeled as graph edges (`ASSIGNED_TO_SITE`, `MONITORS`, `INVESTIGATES_AT`) with properties for role and permissions. The graph query "What can this user access?" is a traversal from the user node.

10. **Cross-trial portfolio analysis** — the graph layer makes it trivial to query across trials ("Show me all sites that participated in both ONCO-2025-001 and ONCO-2026-002") without the complex multi-study joins that plague normalized schemas.

# Clinical Trial Management System — Feature & Functionality Survey

> Candidate #105 · Researched: 2026-05-01

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Medidata Rave CTMS | Commercial SaaS | Proprietary (Dassault Systèmes subsidiary) | medidata.com |
| Veeva Vault CTMS | Commercial SaaS | Proprietary | veeva.com |
| Oracle Clinical One / Siebel CTMS | Commercial SaaS / On-premise | Proprietary | oracle.com/health |
| IQVIA Nextrials / Engage | Commercial SaaS | Proprietary | iqvia.com |
| OpenClinica Enterprise | Commercial SaaS | Community edition LGPL-2.1; Enterprise proprietary | openclinica.com |
| REDCap | Academic / Non-commercial | Vanderbilt consortium licence — non-commercial use only; cannot be embedded commercially | project-redcap.org |
| Castor EDC | Commercial SaaS | Proprietary | castoredc.com |
| Jeeva Clinical Trials | Commercial SaaS (AI-native) | Proprietary | jeevatrials.com |
| Suvoda (Sofia AI) | Commercial SaaS | Proprietary | suvoda.com |
| RealTime CTMS | Commercial SaaS | Proprietary | realtimectms.com |

## Feature Analysis by Solution

### Medidata Rave CTMS

**Core features**
- Full trial lifecycle management: site activation, monitoring visits, payments, deviations
- Integrated with Rave EDC for single-data-model approach; no re-keying between systems
- Customisable dashboards for sponsor, CRO, and site coordinators
- Protocol deviation tracking with root cause categorisation
- Site performance analytics and enrollment forecasting
- eReg binders and investigator site file (ISF) management
- Centralised monitoring support with risk-based monitoring (RBM) tools

**Differentiating features**
- Market-leading data volume (7,000+ trials, 4M+ patients); benchmarking against industry norms
- Medidata AI layer for site selection scoring and protocol complexity analysis
- Deep integration across Dassault 3DEXPERIENCE platform for end-to-end clinical operations
- Global regulatory submission support (FDA, EMA, PMDA)

**UX patterns**
- Role-based dashboards; CRA, site coordinator, and sponsor views differ
- Mobile-accessible for monitoring visit entry
- Configurable workflow builder for protocol-specific deviation workflows

**Integration points**
- Native Rave EDC, eTMF, RTSM, eConsent
- HL7 FHIR R4 for EHR data ingestion (decentralised trials)
- CDISC ODM/CDASH export for regulatory submissions
- Third-party labs, ePRO, wearables via API

**Known gaps**
- High implementation complexity and cost; typically requires 6–18 months to deploy
- Limited flexibility for decentralised / hybrid trial models compared to newer entrants
- Change control process slows configuration updates mid-trial

**Licence / IP notes**
- Fully proprietary; all source code and data models owned by Dassault Systèmes
- No open-source components at the platform level; commercial embedding requires enterprise licence

---

### Veeva Vault CTMS

**Core features**
- Unified Vault platform spanning CTMS, eTMF, EDC (Vault EDC), ePRO, and regulatory content
- Protocol amendment tracking linked to site notification workflows
- Enrollment dashboards with real-time site performance metrics
- Protocol deviation management with CAPA integration
- Site contract and budget management (Vault Payments)
- Inspection readiness tools: audit trail, TMF reference model compliance

**Differentiating features**
- Single content object model across all Vault applications eliminates document fragmentation
- Fastest-growing CTMS vendor by new sponsor adoptions 2023–2025
- Pre-built connections to 1,000+ labs, CRO partners, and data providers via Veeva Network
- Vault Clinical Data Analytics for cross-trial performance benchmarking

**UX patterns**
- Consistent UI across all Vault applications reduces training overhead
- Site portal embedded within Vault (no separate credentials for sites)
- Drag-and-drop TMF filing with auto-classification suggestion

**Integration points**
- Veeva CRM for investigator relationship management
- HL7 FHIR for EHR data (decentralised trials)
- CDISC ODM export; direct eCTD submission packaging
- Safety data exchange via ICH E2B(R3)

**Known gaps**
- Premium pricing creates barrier for emerging biotech and academic sponsors
- Limited support for complex adaptive trial designs natively; requires custom configuration
- IRT (randomisation/supply) requires third-party or Vault RTSM add-on

**Licence / IP notes**
- Fully proprietary; Veeva Systems public company (NYSE: VEEV)
- No open-source components; embedding or redistribution not permitted without agreement

---

### Oracle Clinical One / Siebel CTMS

**Core features**
- Complex global trial hierarchy management (sponsor → CRO → site → subject)
- Oracle InForm EDC integration for unified data collection
- Site coordinator and CRA portal with role-based task management
- Regulatory document management and submission workflow
- Investigational product (IP) accountability tracking
- Financial milestone tracking and CRO invoice reconciliation

**Differentiating features**
- Handles largest multinational trials with 1,000+ sites across 50+ countries
- Clinical One Study Designer allows no-code protocol configuration for EDC and CTMS concurrently
- Oracle Health Sciences Data Management Workbench (DMW) integration for data aggregation

**UX patterns**
- Traditional enterprise UI; more configurable than intuitive
- Heavy use of worklists and task queues for monitoring staff
- Portal-based site access with offline capability for low-connectivity regions

**Integration points**
- Oracle InForm EDC, Oracle Argus Safety (pharmacovigilance)
- EHR integration via HL7 v2/v3 and limited FHIR
- CDISC CDASH, SEND, ADaM for submission-ready datasets

**Known gaps**
- Oracle Siebel CTMS is legacy; Oracle Clinical One is the successor but migration complexity is high
- Slower product innovation cycle compared to cloud-native competitors
- UI is dated and requires significant customisation investment

**Licence / IP notes**
- Fully proprietary; Oracle Corporation
- On-premise deployments require Oracle Database licences, adding significant cost

---

### IQVIA Nextrials / Engage

**Core features**
- Site and patient engagement platform layered on IQVIA's data assets
- Site activation management with feasibility questionnaire workflows
- Patient recruitment pipeline with IQVIA's OneKey global site/investigator database
- Monitoring visit scheduling and report capture
- CTMS data feeds into IQVIA's broader analytics ecosystem

**Differentiating features**
- Access to IQVIA's IQVIA CORE global data (EHR, claims, lab, prescription) for site selection and feasibility
- Pre-built CRO service integration: technology platform sold with or without IQVIA CRO services
- Real-world data linking for post-market surveillance continuation

**UX patterns**
- Dashboard-centric with configurable KPI widgets
- Integrated with IQVIA Orchestrated Clinical Trials (OCT) for decentralised components

**Integration points**
- IQVIA data lake and OneKey investigator database
- CDISC standards for data export
- Safety reporting integration via ICH E2B(R3)

**Known gaps**
- Platform differentiation is weaker when purchased without IQVIA CRO service bundle
- EDC capabilities are not as deep as Medidata or Veeva
- Less transparency in AI model decision-making for site selection scoring

**Licence / IP notes**
- Fully proprietary; IQVIA Holdings (NYSE: IQV)

---

### OpenClinica Enterprise

**Core features**
- Electronic data capture and study management
- Protocol deviation and query management
- Role-based access control with 21 CFR Part 11 audit trail
- Subject scheduling and visit tracking
- CRF designer and library
- Multi-study management

**Differentiating features**
- Community (open-source) edition available under LGPL-2.1 for non-commercial and research use
- FDA 21 CFR Part 11 and EU Annex 11 compliant; widely validated in academic settings
- Extensively used by NIH-funded trials and academic medical centres
- Lower total cost of ownership for investigator-initiated trials

**UX patterns**
- Traditional web forms-based interface; functional but not modern
- Community edition actively maintained on GitHub
- Enterprise edition adds workflow automation and advanced monitoring tools

**Integration points**
- CDISC ODM import/export (native)
- HL7 FHIR (limited; primarily via connectors)
- RESTful API for third-party integration

**Known gaps**
- No native IRT/RTSM module
- Limited AI or predictive analytics features
- Enterprise support requires commercial licence from OpenClinica LLC

**Licence / IP notes**
- Community Edition: LGPL-2.1. This is a weak copyleft licence — LGPL-2.1 permits linking from proprietary software without triggering copyleft, provided the LGPL library remains dynamically linkable and is not modified. Forking and embedding the Community Edition in a proprietary commercial product requires careful legal review but is generally feasible under LGPL-2.1.
- Enterprise Edition: Proprietary commercial licence; no open-source rights

---

### REDCap

**Core features**
- Survey and data capture tool for research
- Longitudinal data collection and branching logic
- Audit trail and e-signature support
- Multi-site study coordination
- Randomisation module
- Data export to SAS, SPSS, R, Stata, CSV

**Differentiating features**
- Free to accredited academic and non-profit research institutions via consortium membership
- Extremely rapid deployment for investigator-initiated studies (hours, not months)
- Widely familiar to academic clinical researchers globally (>60,000 projects)

**UX patterns**
- Browser-based with intuitive form builder
- Mobile-responsive data collection
- REDCap Mobile App for offline data entry

**Integration points**
- HL7 FHIR R4 (REDCap on FHIR project)
- Basic API for programmatic data access
- Limited native EHR integration

**Known gaps**
- Not designed for sponsor-grade GCP-compliant CTMS workflows (no TMF, no site payments, no IP accountability)
- No native AI or predictive analytics
- No commercial redistribution permitted

**Licence / IP notes**
- REDCap is licensed under a Vanderbilt University consortium agreement. It is NOT open-source and cannot be used commercially, redistributed, or embedded in a commercial product. It is explicitly non-commercial. Use in a commercial CTMS product would constitute a licence violation.

---

### Castor EDC

**Core features**
- Electronic data capture with survey, eCRF, and ePRO modules
- Multi-site study management with site-level access controls
- Audit trail compliant with 21 CFR Part 11 and EU Annex 11
- Query management and data validation rules
- CDISC ODM and CSV export
- Patient-reported outcomes (ePRO) with app delivery

**Differentiating features**
- Strong in academic and hybrid studies; growing presence in sponsor-initiated trials
- Decentralised trial support: patient-facing app, eConsent, remote monitoring
- FHIR-based EHR data import for decentralised trial enrichment
- Rapid study setup (days to weeks versus months for enterprise CTMS)

**UX patterns**
- Clean, modern interface; strongly rated for usability by sites
- Drag-and-drop form builder
- Patient app (Castor App) for ePRO and eConsent

**Integration points**
- HL7 FHIR R4 (EHR data ingestion)
- CDISC ODM import/export
- RESTful API
- Surescripts and lab connectors

**Known gaps**
- CTMS capabilities are EDC-adjacent rather than full-featured CTMS (no site payments, limited financial management)
- No IRT/RTSM
- Less suited to large multinational Phase III trials

**Licence / IP notes**
- Fully proprietary; Castor is a private company (Netherlands-based)

---

### Jeeva Clinical Trials

**Core features**
- AI-driven patient recruitment and retention for decentralised and hybrid trials
- Pre-screening questionnaires integrated with EHR-based eligibility matching
- Site activation and monitoring visit management
- eConsent and patient engagement workflows
- Sponsor and CRO partnership programme (launched March 2025)
- Telehealth visit scheduling integration

**Differentiating features**
- Purpose-built for decentralised clinical trials (DCTs) and hybrid models
- AI-powered site and patient matching using NLP against protocol eligibility criteria
- Real-time patient engagement analytics (drop-off, visit completion rates)
- CRO Partnership Programme enables white-labelling for CRO clients

**UX patterns**
- Patient-centric mobile-first design for trial participants
- Sponsor/CRO dashboard for enrollment pipeline visibility
- Configurable pre-screening flows without code

**Integration points**
- EHR FHIR R4 integration for eligibility screening
- Wearable and remote monitoring device integration
- Telehealth platform connectors (Zoom Health, Teladoc)

**Known gaps**
- Full CTMS depth (TMF, site contracts, regulatory binders) is less mature than legacy platforms
- Limited global regulatory submission tooling
- Newer company with shorter track record in large Phase III trials

**Licence / IP notes**
- Fully proprietary; Jeeva Inc. is a private company (Series B funded)

---

### Suvoda (Sofia AI)

**Core features**
- Interactive Response Technology (IRT) and RTSM for randomisation and drug supply management
- Subject randomisation, stratification, and treatment assignment
- Drug supply forecasting and depot management
- Patient and site portals
- Sofia AI assistant (launched March 2025): natural language queries for drug supply decisions

**Differentiating features**
- Sofia AI is among the first production AI assistants embedded in a regulated clinical trial IRT system
- Deep expertise in complex adaptive randomisation designs (Bayesian adaptive, response-adaptive)
- Multi-country drug supply chain optimisation with real-time alerts

**UX patterns**
- Role-specific portals for sites, pharmacists, and depot managers
- Natural language interface (Sofia AI) for supply queries without dashboard navigation
- Real-time supply chain visualisation

**Integration points**
- CTMS connectors (Medidata, Veeva, Oracle)
- EDC integration for interim data feeds into adaptive algorithms
- Cold-chain logistics partner integrations

**Known gaps**
- Primarily an IRT/RTSM platform; CTMS capabilities are supplementary, not primary
- Sofia AI is still new (March 2025); production validation data limited

**Licence / IP notes**
- Fully proprietary; Suvoda LLC (private company)

---

### RealTime CTMS

**Core features**
- Patient scheduling and visit tracking
- Regulatory binder management (eRegulatory)
- Study budget and payment tracking
- IRB submission tracking and expiration alerts
- Staff training and delegation logs
- Monitoring visit report management

**Differentiating features**
- Purpose-built for clinical research sites and academic medical centres (site-centric, not sponsor-centric)
- Subscription per site pricing makes it accessible to independent research sites and SMOs
- Strong IRB and regulatory document management workflow for site operations

**UX patterns**
- Straightforward, task-oriented UI designed for coordinators rather than analysts
- Calendar-based scheduling with conflict detection
- Automated alert emails for expiring documents

**Integration points**
- Limited native EHR integration; relies on manual data entry or HL7 v2 ADT feeds
- Export to standard formats (PDF, Excel)

**Known gaps**
- Not suitable for large sponsor or CRO operations (no portfolio-level analytics, limited multi-study aggregation)
- No AI or predictive analytics
- Basic reporting compared to enterprise platforms

**Licence / IP notes**
- Fully proprietary; RealTime Software Corporation (private)

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- 21 CFR Part 11 / EU Annex 11 compliant audit trails and electronic signatures
- Role-based access control (sponsor, CRO, site coordinator, monitor, investigator)
- Protocol deviation capture, classification, and CAPA tracking
- Site activation management (feasibility, contracts, IRB tracking)
- Enrollment dashboard with actual vs. target subject counts by site and visit
- Monitoring visit scheduling, report capture, and finding management
- TMF/eTMF document management linked to trial activities
- CDISC ODM data export for regulatory submissions
- Subject visit scheduling and protocol visit window management
- ICH GCP E6(R3) workflow compliance

### Differentiating Features
- AI-powered patient recruitment via EHR eligibility screening (Jeeva, Medidata AI)
- Natural language AI assistant for clinical operations queries (Suvoda Sofia AI)
- Integrated IRT/RTSM for randomisation and drug supply in a single platform (Suvoda, Medidata)
- Cross-trial benchmarking using aggregated industry data (Medidata, IQVIA)
- Decentralised/hybrid trial model support: eConsent, telehealth, wearable integration (Jeeva, Castor)
- Adaptive trial design orchestration with Bayesian randomisation algorithms (Suvoda)
- Single content object model eliminating document silos (Veeva Vault)

### Underserved Areas / Opportunities
- Autonomous continuous monitoring (current tools require manual scheduling of monitoring visits)
- Real-time protocol feasibility prediction from draft protocol text using LLMs
- Automated regulatory document drafting (TMF documents, ICF generation from protocol)
- Predictive site performance scoring before site activation (not just post-hoc analytics)
- Transparent AI decision audit trails for regulatory-defensible AI recommendations
- Affordable, full-featured CTMS for emerging biotech and investigator-initiated trials (the market is bifurcated between expensive enterprise and lightweight site tools)
- Cross-trial safety signal aggregation using AI pharmacovigilance

### AI-Augmentation Candidates
- Protocol eligibility criteria parsing and patient matching against EHR data
- Predictive dropout and enrollment rate modelling per site and region
- Autonomous monitoring deviation detection on continuous data streams
- Generative AI for TMF document drafting and regulatory submission preparation
- Adaptive trial orchestration: AI-recommended arm allocation and dose adjustments from interim data
- Natural language query interfaces for clinical operations staff (site status, supply levels, enrollment)

## Legal & IP Summary

| Tool | Licence Type | Embedding Risk |
|------|-------------|----------------|
| Medidata Rave CTMS | Proprietary (Dassault) | Cannot embed; commercial licence required |
| Veeva Vault CTMS | Proprietary (Veeva Systems) | Cannot embed; commercial licence required |
| Oracle Clinical One | Proprietary (Oracle) | Cannot embed; commercial licence required |
| IQVIA Nextrials | Proprietary (IQVIA) | Cannot embed; commercial licence required |
| OpenClinica Community | LGPL-2.1 | Low embedding risk under LGPL-2.1 if dynamically linked and unmodified; legal review advised for commercial use |
| REDCap | Non-commercial consortium licence | **HIGH RISK — commercial use prohibited; do not embed** |
| Castor EDC | Proprietary | Cannot embed; commercial licence required |
| Jeeva Clinical Trials | Proprietary | Cannot embed; commercial licence required |
| Suvoda | Proprietary | Cannot embed; commercial licence required |
| RealTime CTMS | Proprietary | Cannot embed; commercial licence required |

REDCap is the most significant IP risk in this space: it is used extensively in academic trials but is strictly non-commercial and cannot serve as a codebase reference or embedded component in a commercial product. OpenClinica Community Edition (LGPL-2.1) is the only practical open-source option; its EDC codebase is a legitimate reference but the LGPL licence terms must be respected.

## Recommended Feature Scope

**Must-have (MVP)**:
- 21 CFR Part 11 / EU Annex 11 compliant audit trail and electronic signatures for all trial records
- Site management: activation workflow, IRB/EC tracking, investigator delegation logs, regulatory binder
- Subject enrollment management: screening logs, randomisation tracking, visit scheduling, dropout capture
- Protocol deviation management: logging, classification (ICH E6 categories), CAPA initiation
- Monitoring visit management: scheduling, findings capture, report generation, follow-up tracking
- Role-based access control with sponsor, CRO, site, and monitor permission tiers
- CDISC ODM data export for portability and regulatory submission support

**Should-have (v1.1)**:
- AI-assisted patient eligibility screening from uploaded protocol inclusion/exclusion criteria
- eTMF document management with ICH TMF Reference Model milestone mapping
- Site financial management: budget templates, milestone payment tracking, invoice reconciliation
- Enrollment forecasting dashboard with predicted vs. actual trajectories by site and region
- Decentralised trial support: eConsent workflow, telehealth visit capture, remote data ingestion via FHIR
- Risk-based monitoring (RBM) scoring per site with automated review trigger alerts

**Nice-to-have (backlog)**:
- Generative AI for automatic TMF document drafting from structured trial data
- Predictive protocol feasibility analysis from draft protocol text using LLM parsing
- Adaptive trial orchestration: AI-recommended arm reallocation based on interim data
- Cross-trial portfolio analytics with performance benchmarking across sponsor's trial history
- Natural language assistant for operational queries (enrollment status, supply levels, visit windows)

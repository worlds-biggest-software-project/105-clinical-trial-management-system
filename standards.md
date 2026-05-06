# Standards & API Reference

> Project: Clinical Trial Management System · Generated: 2026-05-06

## Industry Standards & Specifications

### Regulatory & GCP Standards

**ICH E6(R3) — Good Clinical Practice (GCP)**
- Official URL: https://database.ich.org/sites/default/files/ICH_E6(R3)_Step4_FinalGuideline_2025_0106.pdf
- Finalized January 2025; adopted by FDA September 2025. The primary international framework governing the design, conduct, monitoring, auditing, recording, analysis, and reporting of clinical trials. E6(R3) introduces strengthened requirements for risk-based quality management, decentralized trial designs, digital health technologies, and data integrity — all of which directly shape CTMS functional requirements for audit trails, access controls, electronic signatures, and site oversight workflows.

**21 CFR Part 11 — Electronic Records; Electronic Signatures (FDA)**
- Official URL: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application
- U.S. federal regulation that establishes criteria under which electronic records and electronic signatures are considered trustworthy and reliable equivalents to paper records and handwritten signatures. Every CTMS operating in FDA-regulated trials must comply: audit trails must be computer-generated and time-stamped; access controls must limit system access to authorized individuals; electronic signatures must include the signer's printed name, date/time, and meaning of signing.

**EU Clinical Trials Regulation No 536/2014 & CTIS**
- Official URL: https://eur-lex.europa.eu/eli/reg/2014/536/oj/eng
- Effective 31 January 2022; replaced Clinical Trials Directive 2001/20/EC. All clinical trials in EU member states must now be submitted and managed through the Clinical Trials Information System (CTIS), the single entry point for applications, approvals, and public disclosure. CTMSs must integrate with CTIS workflows, including multi-member-state approval routing and structured protocol submissions.

**EMA Guideline on Computerised Systems and Electronic Data in Clinical Trials**
- Official URL: https://www.ema.europa.eu/en/documents/regulatory-procedural-guideline/guideline-computerised-systems-and-electronic-data-clinical-trials_en.pdf
- EU counterpart to 21 CFR Part 11; specifies GxP requirements for computerised systems used in clinical trials, including validation, audit trails, data integrity, and Annex 11 alignment.

**ICH E2B(R3) — Electronic Transmission of Individual Case Safety Reports**
- Official URL: https://www.ich.org/page/e2b-electronic-transmission-individual-case-safety-reports-standards
- Defines the structure and content for electronic submission of adverse event/safety reports. CTMS safety modules that generate or route Suspected Unexpected Serious Adverse Reactions (SUSARs) must conform to this standard.

**21 CFR Part 312 — Investigational New Drug Application (IND)**
- Official URL: https://www.ecfr.gov/current/title-21/chapter-I/subchapter-D/part-312
- FDA regulations governing the IND process, including protocol management and regulatory submission requirements. CTMS systems must support the workflows and documentation obligations mandated by Part 312 for sponsors conducting IND trials.

**ISO 14155:2020 (updated 2026) — Clinical Investigation of Medical Devices — GCP**
- Official URL: https://www.iso.org/standard/71690.html (2020); https://www.iso.org/standard/83968.html (2026 revision)
- Specifies GCP for the design, conduct, recording, and reporting of clinical investigations of medical devices in human subjects. Applicable when a CTMS manages device trials. The 2020/2026 editions align with EU MDR 2017/745, ICH E6(R2)/(R3), and FDA guidance.

---

### Data Model & Interchange Standards

**CDISC Operational Data Model (ODM / ODM-XML)**
- Official URL: https://www.cdisc.org/standards/data-exchange/odm
- ODM v1.3.2 is the current production standard; ODM v2.0 also supports JSON serialization. A vendor-neutral, platform-independent format for interchange and archiving of clinical study data, including metadata (eCRF structure, visit schedules), administrative data (users, sites), and clinical data values. ODM is the de facto lingua franca for moving study definitions and collected data between CTMS, EDC, and data warehousing systems.

**CDISC Study Data Tabulation Model (SDTM)**
- Official URL: https://www.cdisc.org/standards/foundational/sdtm
- Required by FDA (since December 2016) for NDA, ANDA, and certain BLA electronic submissions. Defines standardized domains and variable names for organizing clinical trial data for regulatory submission. CTMS systems that manage final data handoffs must support SDTM-compliant output or integrate with downstream conversion tools.

**CDISC Clinical Data Acquisition Standards Harmonization (CDASH)**
- Official URL: https://www.cdisc.org/standards/foundational/cdash
- Defines standard field names and structures for collecting raw data at clinical sites in 16 core domains (demographics, adverse events, concomitant medications, etc.). CTMS forms and eCRF builders should align collection fields with CDASH to minimize downstream SDTM mapping effort.

**CDISC Analysis Data Model (ADaM)**
- Official URL: https://www.cdisc.org/standards/foundational/adam
- Defines analysis-ready datasets derived from SDTM. Relevant to CTMS reporting modules and statistical analysis plan integration.

**CDISC Unified Study Definitions Model (USDM)**
- Official URL: https://www.cdisc.org/standards/foundational/usdm
- Machine-readable format (JSON-based) for capturing complete clinical trial protocol information; v4 provides a foundation for automation, interoperability, and digital protocol workflows. The basis for the TransCelerate Digital Data Flow initiative and study definitions repository.

**TransCelerate Digital Data Flow (DDF) / Study Definitions Repository**
- Official URL: https://www.transceleratebiopharmainc.com/initiatives/digital-data-flow/
- Open-source, vendor-agnostic solution developed by TransCelerate BioPharma (with CDISC, Microsoft, and Accenture) to enable automated study asset creation and system configuration from machine-readable protocol definitions. Built on USDM. CTMS systems integrating with DDF can auto-configure study setup from a single protocol source.

**HL7 FHIR R5 — ResearchStudy Resource**
- Official URL: https://hl7.org/fhir/researchstudy.html
- The HL7 Fast Healthcare Interoperability Resources (FHIR) standard defines the ResearchStudy resource for representing clinical investigations, including objectives, phases, sponsors, sites, and enrolled cohorts. ClinicalTrials.gov exposes a FHIR endpoint (https://clinicaltrials.gov/data-api/fhir). CTMS integration with EHR systems increasingly uses FHIR APIs for patient record retrieval and site data access.

---

### Security & Authentication Standards

**OWASP Application Security Verification Standard (ASVS)**
- Official URL: https://owasp.org/www-project-application-security-verification-standard/
- Provides a framework for testing web application security controls. The highest level (ASVS Level 3) is applicable to healthcare systems handling sensitive clinical data. Referenced by FDA and regulatory bodies when evaluating software used in regulated clinical trials.

**OWASP Top 10:2025**
- Official URL: https://owasp.org/Top10/2025/
- The 2025 edition introduces two new risk categories and provides the baseline security checklist for CTMS web application and API development, particularly relevant for systems exposed to sponsor/site/regulator portals and external integrations.

**OAuth 2.0 (RFC 6749) & OpenID Connect**
- OAuth 2.0: https://datatracker.ietf.org/doc/html/rfc6749
- OpenID Connect: https://openid.net/specs/openid-connect-core-1_0.html
- Industry-standard authorization and authentication protocols. All major clinical trial platforms (Castor, Medidata, Veeva, REDCap) use OAuth 2.0 for API authentication. OpenID Connect is used for federated identity across sponsor, CRO, and site organizations.

**HIPAA Security Rule & HITECH Act**
- HIPAA Security Rule: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- HITECH: https://www.hipaajournal.com/what-is-the-hitech-act/
- U.S. legislation requiring administrative, physical, and technical safeguards for protected health information (PHI). CTMS systems processing identifiable participant data from U.S. sites must implement HIPAA-compliant access controls, encryption, and breach notification procedures. HITECH strengthened enforcement and extended obligations to business associates and subcontractors.

**GDPR (Regulation EU 2016/679)**
- Official URL: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- European data protection regulation governing the processing of personal data of EU residents. Clinical trial participant data handled by CTMS must be anonymized or pseudonymized where transferred internationally. The CTIS system's public disclosure requirements must balance GDPR compliance with transparency obligations.

---

### API & Interoperability Specifications

**OpenAPI Specification 3.x**
- Official URL: https://spec.openapis.org/oas/latest.html
- The de facto standard for describing REST APIs in clinical trial technology. ClinicalTrials.gov API v2.0 is documented using OpenAPI 3.0. Castor EDC provides a Swagger (OpenAPI) API specification. CTMS systems should expose OpenAPI-documented REST endpoints to enable integration with EDC, eTMF, safety, and EHR systems.

**ISO 8601 — Date and Time Format**
- Official URL: https://www.iso.org/iso-8601-date-and-time-format.html
- Universal standard for date/time representation used throughout clinical trial data models and APIs (ClinicalTrials.gov API explicitly uses ISO 8601).

---

## Similar Products — Developer Documentation & APIs

### ClinicalTrials.gov API v2

- **Description:** The U.S. National Library of Medicine's public registry and results database for clinical studies. Provides programmatic access to study metadata, status, eligibility criteria, and results for all registered trials.
- **API Documentation:** https://clinicaltrials.gov/data-api/api
- **FHIR Endpoint:** https://clinicaltrials.gov/data-api/fhir
- **SDKs/Libraries:** No official SDK; community libraries available (Python wrappers on PyPI)
- **Developer Guide:** https://clinicaltrials.gov/data-api/about-api/api-migration (migration guide from v1)
- **Standards:** REST/JSON; OpenAPI 3.0; ISO 8601 for dates; CommonMark for rich text; FHIR R5 ResearchStudy resource
- **Authentication:** None required (public read API); write access (registration) via authenticated CTIS integration

### Medidata Rave Web Services (RWS)

- **Description:** REST API for Medidata's Rave EDC/CTMS platform, enabling integration with site systems, data warehouses, and third-party vendors. Widely used in enterprise pharmaceutical trials.
- **API Documentation:** https://www.medidata.com/en/clinical-trial-services/developer-central/
- **SDKs/Libraries:** rwslib (Python): https://rwslib.readthedocs.io; Medidata.RWS.NET (.NET): https://medidatarwsnet.readthedocs.io
- **Developer Guide:** https://techblog.mdsol.com/2014/11/21/rwslib-a-rave-web-service-library.html
- **Standards:** REST; CDISC ODM-XML for data payloads
- **Authentication:** Basic Authentication over HTTPS; MAuth (HMAC-based, similar to Amazon Signature) for long-term integrations

### Veeva Vault CTMS / CDMS API

- **Description:** REST API for Veeva Vault, the cloud platform underpinning Veeva CTMS, eTMF, EDC (CDMS), and regulatory products. Used by large pharma sponsors and CROs for end-to-end trial management.
- **API Documentation:** https://developer.veevavault.com/api/
- **CDMS-Specific Docs:** https://developer-cdms.veevavault.com/api/20.1/
- **SDKs/Libraries:** VAPIL (Java): https://github.com/veeva/vault-api-library; Postman Collection available via developer portal
- **Developer Guide:** https://developer.veevavault.com/docs/
- **Standards:** REST/JSON; VQL (Vault Query Language for data retrieval)
- **Authentication:** Username/Password → Session ID (Bearer token); OAuth 2.0 / OpenID Connect (Salesforce delegation)

### Castor EDC API

- **Description:** REST API for Castor's electronic data capture and CDMS platform, used in academic and biotech trials. Supports study management, record collection, survey delivery, and data export.
- **API Documentation:** https://data.castoredc.com/api
- **Swagger/OpenAPI Spec:** https://data.castoredc.com/api/swagger
- **SDKs/Libraries:** castoredc R package (https://helpdesk.castoredc.com/hc/en-us/articles/27149597804317); ExCastorEDC Elixir library
- **Developer Guide:** https://helpdesk.castoredc.com/hc/en-us/articles/27149233860509-Castor-EDC-CDMS-Application-Programming-Interface-API
- **Standards:** REST/JSON; OpenAPI/Swagger; 21 CFR Part 11 compliance
- **Authentication:** OAuth 2.0 Client Credentials flow; Client ID + Secret → Bearer token

### OpenClinica REST API

- **Description:** Open-source EDC/CTMS platform with a REST API enabling integration with CTMS, data warehouses, and laboratory systems. Widely used in academic research settings.
- **API Documentation:** https://docs.openclinica.com/3-1-technical-documents/rest-api-specifications/
- **SDKs/Libraries:** Java-based (open-source core); community integrations on GitHub: https://github.com/OpenClinica/OpenClinica
- **Developer Guide:** https://docs.openclinica.com/oc4/how-and-when-to-use-apis/cdisc-odm-xml/ (CDISC ODM integration)
- **Standards:** REST; CDISC ODM-XML for data exchange
- **Authentication:** OAuth 2.0

### REDCap API

- **Description:** Research Electronic Data Capture — widely deployed in academic medical centres for clinical and translational research data collection. Supports surveys, longitudinal projects, and multi-site studies.
- **API Documentation:** https://projectredcap.org/software/ (consortium members access full docs)
- **CDIS (FHIR Integration):** https://projectredcap.org/software/cdis/
- **SDKs/Libraries:** redcapAPI (R), PyCap (Python), various community libraries
- **Developer Guide:** https://www.redcapcloud.com/ (REDCap Cloud variant)
- **Standards:** REST; HL7 FHIR (CDIS module for EHR data retrieval); JSON/XML responses
- **Authentication:** API token (per-project, per-user; passed as POST parameter)

### Oracle Siebel Clinical / Clinical One API

- **Description:** Enterprise CTMS and EDC from Oracle Health Sciences. Siebel CTMS handles complex global trial hierarchies; Clinical One is the cloud EDC that integrates bidirectionally with Siebel CTMS.
- **API Documentation:** https://docs.oracle.com/en/industries/health-sciences/siebel-clinical/index.html
- **Clinical One Integration:** https://docs.oracle.com/en/industries/life-sciences/clinical-one/digitalgateway-guide/oracles-siebel-ctms.html
- **SDKs/Libraries:** Siebel REST API (built-in to platform); EAI integration framework
- **Developer Guide:** https://docs.oracle.com/en/industries/health-sciences/siebel-cloud-clinical/24.12/
- **Standards:** Siebel REST API; EAI XML/SOAP; integrations via Oracle Integration Cloud
- **Authentication:** Session-based authentication; Oracle Identity and Access Management

### Florence Healthcare SiteLink API

- **Description:** Site-facing regulatory document and eISF management platform. Open API enables inbound/outbound document exchange, role/permission management, and document status reporting between sponsor systems and sites.
- **API Documentation:** https://www.florencehc.com/press-release/florence-healthcare-opens-its-sitelink-platform-to-integrate-with-any-vendor-to-further-mission-of-creating-a-link-between-every-clinical-research-site-and-sponsor-in-the-world/
- **Standards:** REST; open API
- **Authentication:** OAuth-based (details available to integration partners)

---

## Notes

**Evolving Standards:**

- CDISC USDM and the TransCelerate Digital Data Flow initiative are rapidly maturing (USDM v4 released 2025). AI-native CTMS systems should treat structured, machine-readable protocol definitions as a first-class input format rather than importing from Word/PDF documents.

- The convergence of HL7 FHIR and CDISC standards (particularly through CDISC's FHIR mapping projects and the CDIS module in REDCap) is creating new pathways for direct EHR-to-CTMS data flow, reducing manual transcription at sites.

- ICH E6(R3) explicitly validates decentralized clinical trial (DCT) methods. This is reshaping CTMS requirements: remote monitoring workflows, digital source document verification, and wearable/ePRO data ingestion are becoming standard rather than optional.

- The EUCT CTIS system (EU portal) lacks a mature public REST API for external CTMS integration as of 2026; sponsors currently interact via the CTIS web portal, with API integration pathways still being defined by EMA.

**Gaps:**
- No universal, adopted standard for CTMS-to-CTMS data portability (sponsor-to-CRO handoffs remain largely manual or custom).
- Safety system integration (CTMS to pharmacovigilance) remains fragmented; ICH E2B(R3) covers the safety report format but not the workflow integration layer.

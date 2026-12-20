## Alerta Clinical Workflow

*Remote Therapeutic Monitoring & Clinical Workflow Management*

<p align="left">
    <img src="https://img.shields.io/badge/Healthcare%20Technology-183153?style=for-the-badge" alt="Healthcare Technology" height="28">
    <img src="https://img.shields.io/badge/Remote%20Therapeutic%20Monitoring-475569?style=for-the-badge" alt="Remote Therapeutic Monitoring" height="28">
    <img src="https://img.shields.io/badge/Clinical%20Workflows-475569?style=for-the-badge" alt="Clinical Workflows" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Architecture-183153?style=for-the-badge" alt="Software Architecture" height="28">
    <img src="https://img.shields.io/badge/Domain%20Modeling-475569?style=for-the-badge" alt="Domain Modeling" height="28">
    <img src="https://img.shields.io/badge/Ports%20%26%20Adapters-475569?style=for-the-badge" alt="Ports &amp; Adapters" height="28">
    <img src="https://img.shields.io/badge/Layered%20Architecture-475569?style=for-the-badge" alt="Layered Architecture" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge" alt="Software Engineering" height="28">
    <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge" alt="Python" height="28">
    <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge" alt="Streamlit" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Cloud%20Infrastructure-183153?style=for-the-badge" alt="Cloud Infrastructure" height="28">
    <img src="https://img.shields.io/badge/Firebase-475569?style=for-the-badge" alt="Firebase" height="28">
    <img src="https://img.shields.io/badge/Google%20Sheets-475569?style=for-the-badge" alt="Google Sheets" height="28">
    <img src="https://img.shields.io/badge/AWS%20AppSync-475569?style=for-the-badge" alt="AWS AppSync" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Evidence%20Management-183153?style=for-the-badge" alt="Evidence Management" height="28">
    <img src="https://img.shields.io/badge/Lifecycle%20Modeling-475569?style=for-the-badge" alt="Lifecycle Modeling" height="28">
    <img src="https://img.shields.io/badge/Authorization-475569?style=for-the-badge" alt="Authorization" height="28">
    <img src="https://img.shields.io/badge/Traceability-475569?style=for-the-badge" alt="Traceability" height="28">
</p>

*Project status: Active development — December 2026 engineering baseline.*

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

Alerta Clinical Workflow is a healthcare enterprise application designed to support clinical and administrative workflows associated with Remote Therapeutic Monitoring (RTM) and ambient IoT sensing.

The application models resident and provider administration, treatment planning, monitoring targets, observations, treatment review, communication, activity time, and billing-support evidence. It provides a foundation for connecting sensor-derived information with human clinical review and structured operational records.

The implementation uses Python and Streamlit, with layered, port-based software architecture and external persistence adapters. Individual workflow slices are at different stages of development. A complete validated clinical process, production deployment, and regulatory compliance have not been established.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

The principal engineering objectives include:

- Translate clinical and administrative requirements into explicit software workflows and domain models.
- Represent treatment plans, therapeutic goals, interventions, monitoring targets, baselines and evaluations.
- Separate sensor observations from clinical interpretation and human review.
- Enforce scoped access and model provider authority independently of user identity.
- Support traceable communication and Activity Time evidence, including corrections and voids.
- Reconcile effective evidence across local calendar periods and time zones.
- Support preliminary review artifacts and billing evidence evaluation without automating clinical approval or claim submission.
- Separate workflow logic from presentation and external persistence through application-owned ports.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area | Technology |
| --- | --- |
| Programming language | Python 3.12+ (declared) |
| Presentation | Streamlit |
| Software architecture | Layered architecture, application ports and adapters |
| Domain modeling | Entities, value objects, enums, domain services |
| Application workflows | Use cases, DTOs, policies, controllers and presenters |
| Authentication | Firebase Authentication |
| Sensing data | Firebase Realtime Database |
| Remote persistence | Google Sheets |
| Device connectivity boundary | AWS AppSync |
| Local persistence | Memory adapters, SQLite for selected artifacts |
| Verification | Automated test definitions; historical bounded offline acceptance |
| Architecture documentation | UML, PlantUML, SVG, Markdown |

External services and dependency installation were not verified during the documentation audit.

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Clinical domain modeling.** Treatment plans, goals, interventions, monitoring targets, baselines, observations and reviews are represented as distinct concepts. Resident and patient models overlap; a unified lifecycle is not yet established.

**Identity and provider authority.** Authentication establishes user identity, while application policies evaluate permissions, tenant and resource scope, and applicable provider relationships. A role label alone does not establish clinical authority.

**Evidence lifecycle and traceability.** Normalized RTM evidence uses append-only correction and void records. Effective state is derived from record history, preserving original evidence and ancestry. The current development path includes performer attribution and monthly Activity Time reconciliation.

**Temporal reconciliation.** Monthly summaries consider effective entries and local calendar/time-zone boundaries. A summary is evidence output, not a claim or payer determination.

**Preliminary artifact integrity.** The billing-support successor workflow revalidates source evidence and predecessor lineage before creating a new preliminary artifact pair. Historical offline acceptance was limited to that workflow; it does not establish provider approval.

**Conditional composition and persistence.** Feature configuration, permissions, workflow context and storage capabilities influence availability. Memory, Sheets and other adapters have different persistence semantics; atomic multi-row writes and cross-process compare-and-swap are not established for Sheets.

**Architecture evolution.** Application ports and domain types separate selected workflows from infrastructure. Broad composition roots and GUI-to-composition dependencies remain maintenance concerns. Full Clean Architecture or DDD conformance is not claimed.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

**Identity and Access Administration**

- Authentication, membership resolution, tenant and resource scopes, session management and authorization policies.

**Resident, Provider and Payer Administration**

- Resident and provider profiles, identity associations, payer mappings and administrative workflows.

**Treatment Management**

- Treatment plans, diagnoses, purpose confirmation, therapeutic goals, interventions, monitoring targets and baselines.

**Sensing, Monitoring and Review**

- Device and observation repositories, monitoring queries, metric evaluations, review records and evidence citations.

**RTM Evidence Management**

- Communication and Activity Time recording, performer context, correction/void lineage and effective evidence projection.
- Monthly reconciliation and resident workspace integration under active development.

**Billing Support**

- Rule and evidence evaluation, period review, preliminary provider-review artifacts, audit packets and claim preview.

**Presentation and Infrastructure**

- Streamlit resident and administration workspaces, controllers, presenters, composition roots and replaceable persistence adapters.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The application translates healthcare operational requirements into discrete software workflows. Treatment management, sensing, evidence recording and billing support are related but do not yet constitute a complete integrated clinical process.

| Capability | December 2026 maturity |
| --- | --- |
| Identity/access and administration | Implemented in source |
| Enrollment, consent and medical necessity | Partially represented |
| Treatment planning | Implemented in source; conditional UI |
| Monitoring and observations | Partially integrated |
| Treatment/provider review | Implemented in selected slices |
| RTM Communication and Activity Time | Partially implemented; current development includes uncommitted changes |
| Monthly reconciliation | Uncommitted development at audit baseline |
| Preliminary review successor | Historically offline-accepted within bounded scope |
| Billing evaluation and claim preview | Implemented in source |
| Claim export and submission | Disabled by runtime settings contract |
| Production deployment and clinical validation | Not established |

Implemented means source code exists, not that the current working tree has passed runtime acceptance.

<br>

### ![diagram-flow-horizontal](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

#### System Context

```mermaid
flowchart TD
    USER[Authorized Application User] <--> APP[Alerta Clinical Workflow]
    APP <-->|Authentication| AUTH[Firebase Authentication]
    APP <-->|Records| GS[(Google Sheets)]
    APP <-->|Sensing Data| RTDB[(Firebase RTDB)]
    APP <-->|Connectivity Status| AWS[AWS AppSync]
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef external fill:#475569,stroke:#475569,color:#FFFFFF
    class APP primary
    class USER,AUTH,GS,RTDB,AWS external
```

*Source-defined integration boundaries; live connectivity and deployment are unverified.*

#### Clinical Workflow Relationships

```mermaid
flowchart TD
    A[Resident and Provider Administration] --> B[Enrollment and Medical Necessity]
    B --> C[Treatment Planning]
    C --> D[Monitoring and Observations]
    D --> E[Human Provider Review]
    C --> F[Communication and Activity Time]
    E -.-> F
    F --> G[Monthly Evidence Reconciliation]
    G --> H[Billing Support and Claim Preview]
    E -.->|Potential Adjustment| C
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    class A,H primary
    class B,C,D,E,F,G processing
```

*Conceptual relationships between workflow slices, not a mandatory execution sequence or validated clinical protocol. Availability depends on scope, configuration and capability.*

#### RTM Evidence Lifecycle

```mermaid
flowchart TD
    A[Original Evidence] --> D[Append-Only Record History]
    A --> B[Validated Correction]
    A --> C[Validated Void]
    B --> D
    C --> D
    D --> E[Effective Evidence Projection]
    E --> F[Monthly Reconciliation]
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    classDef storage fill:#475569,stroke:#475569,color:#FFFFFF
    class A,F primary
    class B,C,E processing
    class D storage
```

*Simplified evidence history and projection; corrections and voids preserve lineage. Exact transition constraints vary by evidence type. Monthly reconciliation includes development work.*

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The December 19, 2026 documentation baseline was established through static source inspection and engineering diagrams. Verification areas include scoped access, provider authority, treatment-plan constraints, evidence ancestry, correction and void behavior, monthly reconciliation, and preliminary artifact integrity.

Automated test definitions exist, and a bounded preliminary successor workflow has historical offline acceptance. The current audit did not execute tests, launch the application, access external services or evaluate clinical validity. New uncommitted functionality has not been accepted by this audit. No CMS/CPT compliance, payer eligibility, production readiness or clinical approval is claimed.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

Representative demonstration views for this project include treatment planning, monitoring targets and observations, provider review, RTM evidence recording, and monthly evidence reconciliation.

<!-- Insert approved synthetic-data screenshots of available workflows here. Clearly identify development-only screens. -->

Public demonstrations must exclude actual patient, provider, tenant and operational data, credentials and service identifiers.

<br>

### ![user-round](../../../assets/icons/user-round-pen.svg) Accreditations

I designed and developed Alerta Clinical Workflow to translate remote therapeutic monitoring and homecare operational requirements into structured software workflows.

My engineering contributions include:

- Clinical and administrative workflow analysis and domain modeling.
- Design of treatment planning, monitoring and review concepts.
- Development of application use cases, authorization policies and repository contracts.
- Design of evidence lifecycle, traceability and monthly reconciliation mechanisms.
- Development of Streamlit interfaces and external service integration adapters.
- Development of engineering documentation and UML architecture models.

<!-- Confirm personal contribution statements before publication. -->

<br>

### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

This portfolio case study describes the engineering objectives, architecture and development status of Alerta Clinical Workflow. It does not distribute implementation source code, operational configuration or clinical records.

<!-- Confirm repository visibility, copyright ownership, licensing and approved public disclosure before publication. -->

[Return to Engineering Portfolio](../../../README.md)

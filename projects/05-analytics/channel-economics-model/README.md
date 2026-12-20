## Channel Analytics & Partner Economics

*Monte Carlo Simulation and Commercial Decision Support*

<p align="left">
    <img src="https://img.shields.io/badge/Quantitative%20Modeling-183153?style=for-the-badge" alt="Quantitative Modeling" height="28">
    <img src="https://img.shields.io/badge/Monte%20Carlo-475569?style=for-the-badge" alt="Monte Carlo" height="28">
    <img src="https://img.shields.io/badge/Probability%20Distributions-475569?style=for-the-badge" alt="Probability Distributions" height="28">
    <img src="https://img.shields.io/badge/Statistics-475569?style=for-the-badge" alt="Statistics" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Business%20Analytics-183153?style=for-the-badge" alt="Business Analytics" height="28">
    <img src="https://img.shields.io/badge/Scenario%20Analysis-475569?style=for-the-badge" alt="Scenario Analysis" height="28">
    <img src="https://img.shields.io/badge/Capacity%20Planning-475569?style=for-the-badge" alt="Capacity Planning" height="28">
    <img src="https://img.shields.io/badge/Financial%20Modeling-475569?style=for-the-badge" alt="Financial Modeling" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge" alt="Software Engineering" height="28">
    <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge" alt="Python" height="28">
    <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge" alt="Streamlit" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Architecture-183153?style=for-the-badge" alt="Software Architecture" height="28">
    <img src="https://img.shields.io/badge/Layered%20Architecture-475569?style=for-the-badge" alt="Layered Architecture" height="28">
    <img src="https://img.shields.io/badge/Use%20Cases-475569?style=for-the-badge" alt="Use Cases" height="28">
    <img src="https://img.shields.io/badge/DTOs-475569?style=for-the-badge" alt="DTOs" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Data%20Visualization-183153?style=for-the-badge" alt="Data Visualization" height="28">
    <img src="https://img.shields.io/badge/Plotly-475569?style=for-the-badge" alt="Plotly" height="28">
    <img src="https://img.shields.io/badge/Interactive%20Dashboards-475569?style=for-the-badge" alt="Interactive Dashboards" height="28">
</p>

*Project status: Implemented analytical workflows*
*- independent model validation and hosted deployment verification pending.*

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

Channel Analytics & Partner Economics is an interactive Python application designed to evaluate the operational capacity and commercial economics of delivering Remote Therapeutic Monitoring (RTM) services through channel partners and patient care assistants (PCAs).

The application combines configurable business assumptions, probabilistic workload simulation, financial calculations, and interactive scenario comparisons. It estimates patient-service capacity and modeled collections and compares fixed fees, percentage-based allocations, and combined payment arrangements.

The application is a planning and decision-support tool. Its results represent modeled outcomes rather than observed business performance, verified reimbursement, or billing eligibility.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

- Translate service-delivery assumptions into a configurable quantitative model.
- Estimate staffing capacity under uncertain patient-session workloads.
- Evaluate modeled service contributions, collections, staffing costs and partner payment arrangements.
- Support reproducible Monte Carlo experiments and comparative scenario analysis.
- Preserve the relationship between submitted assumptions and published results.
- Present statistical summaries and selected patient-level detail through an interactive interface.
- Separate analytical calculations from presentation and application composition.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area | Technology or Method |
| --- | --- |
| Application development | Python 3.12+ |
| Interactive web interface | Streamlit |
| Analytical modeling | Monte Carlo simulation; triangular probability distributions |
| Statistical summaries | Mean, median, empirical percentiles, minimum and maximum |
| Data visualization | Plotly |
| Software architecture | Layered architecture, use cases, controllers, presenters, DTOs |
| Application state | Streamlit session state |
| Data export | CSV in selected result views |
| Architecture documentation | UML component, sequence and deployment views |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Capacity-constrained workload simulation.** Each trial represents one PCA working for one month. Available patient-service time is derived from paid hours, productive time and coordination time. Patient session counts and durations are sampled from configurable triangular distributions. Complete patient-month workloads are admitted while capacity remains.

**Reproducibility and statistical interpretation.** Each trial uses a pseudorandom stream derived from the submitted seed and trial number. The application supports 1 to 5,000 trials and reports empirical summaries of valid outcomes. Safety-limited incomplete trials are counted separately. Undefined per-patient ratios from zero-patient trials are excluded from those summaries. Matching effective inputs, code and runtime are intended to reproduce results.

**Operational and financial separation.** Management-time and device-service calculations use distinct assumptions. Device-day weights are independent of session minutes. Reference amounts, eligibility adjustments, collection realization and allocation shares are configurable modeling inputs, not determinations of actual reimbursement.

**Comparative scenario design.** Alternative payment arrangements reuse workload trial outputs where applicable, supporting comparisons without introducing unnecessary sampling differences. Negative balances remain visible to identify modeled funding shortfalls.

**Submitted-result integrity.** Calculations execute on explicit submission. Successful runs publish a request snapshot and result view model. Subsequent edits may mark results stale; display controls operate on published results without rerunning the workload simulation.

**Architectural boundaries.** Application use cases implement validation and calculations; controllers coordinate execution and presenters construct view models. Composition roots assemble dependencies. Some presentation modules directly reference application DTOs and infrastructure helpers, so strict Clean Architecture conformance is not claimed.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

**Business and Partnership Modeling**

- Configurable baseline business assumptions and commercial arrangement calculations.
- Separate business-model and partnership-model application areas.

**PCA Workload Simulation**

- Capacity calculation, seeded sampling, patient-month admission and trial safeguards.
- Aggregated workload metrics and selected patient-session detail.

**Service and Financial Modeling**

- Modeled management-code units and expected device-service contributions.
- Reference amounts, collection adjustments, allocation shares, fees and wage comparisons.

**Scenario Comparison**

- Comparison of workload modes, device inclusion and payment arrangements.
- Shared workload outputs for candidate fee and allocation comparisons, including zero-percentage benchmarks.

**Presentation and Visualization**

- Streamlit input sections, validation feedback, interactive tables and Plotly charts.
- Controllers, presenters and session-held view models supporting submitted-run results.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

| Capability | Current maturity |
| --- | --- |
| Business and partnership modeling | Implemented in source |
| PCA capacity and workload simulation | Implemented in source |
| Modeled service and financial calculations | Implemented in source |
| Scenario and payment comparison | Implemented in source |
| Statistical summaries and selected patient detail | Implemented in source |
| Submitted-result snapshots and stale-state handling | Implemented in source |
| CSV export | Available in selected views according to source review |
| Durable result persistence and active authentication | Not established in active composition |
| Hosted deployment | Illustrated; not independently verified |
| Independent statistical and reimbursement validation | Not established |

The active analytical workflows execute in process. Published requests and results are retained in Streamlit session state; a database or external calculation service is not required by the reviewed composition.

<br>

### ![network](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

#### Analytical Processing Architecture

```mermaid
flowchart TD
    A[Interactive Streamlit Interface] --> B[Model Inputs and Validation]
    B --> C[Monte Carlo Simulation Engine]
    C --> D[Operational Capacity Analysis]
    D --> E[Financial and Collection Modeling]
    E --> F[Partner Economics and Scenario Comparison]
    F --> G[Statistical Summaries and Visualization]
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    class A,G primary
    class B,C,D,E,F processing
```

*Conceptual analytical processing view, not an exhaustive component dependency graph.*

#### Monte Carlo Simulation Workflow

```mermaid
flowchart TD
    A[Submitted Model Assumptions] --> B[Initialize Seeded Trial]
    B --> C[Calculate Available Service Capacity]
    C --> D[Sample and Admit Patient Workloads]
    D --> E{Trial Complete?}
    E -->|Yes| F[Calculate Modeled Management Results]
    E -->|No| X[Record Incomplete Trial]
    F --> G{More Trials?}
    X --> G
    G -->|Yes| B
    G -->|No| H[Aggregate Valid Trial Results]
    H --> I[Device, Fee and Allocation Calculations]
    I --> J[Publish Statistical Summaries and Comparisons]
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    class A,J primary
    class B,C,D,F,H,I processing
```

*Simplified submitted-run workflow. Incomplete trials are excluded from valid-trial summaries. Scenario comparison can reuse workload outputs for alternative arrangements.*

The detailed UML component and simulation execution sequence diagrams are maintained with the implementation documentation. The deployment illustration describes a possible GitHub and Streamlit hosting topology, not a verified live deployment.

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The architecture documentation is based on static source and configuration review. The documentation update did not execute the application, simulations or automated tests.

The implementation includes request validation, trial safety limits, seeded sampling, explicit handling of incomplete trials and a scenario reconciliation facility. These mechanisms support verification but do not establish independently validated statistical accuracy or regulatory compliance.

Model outputs are planning estimates. Clinical appropriateness, billing eligibility, actual reimbursement, commercial outcomes and hosted deployment remain outside the established verification scope.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

The application presents configurable model inputs, operational capacity estimates, statistical summaries, patient-session detail and comparative financial scenarios through an interactive Streamlit interface.



**Define Input Parameters**



![inputs-03](./assets/inputs-03.png)



![outputs-01](./assets/outputs-01.png)



![outputs-02](./assets/outputs-02.png)



**Results**



![inputs-02](./assets/inputs-02.png)





<br>


### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

This portfolio case study describes the engineering approach and selected application capabilities. It does not publish implementation source code, confidential commercial assumptions, partner-specific terms, operational data or credentials.

This project is the property of Justin Beres.

<br>

### ![user-round](../../../assets/icons/user-round-pen.svg) Accreditations

This program was designed and developed by Justin Beres to support quantitative evaluation of healthcare service-delivery models and alternative channel-partner arrangements. It includes:

- Translation of operational and commercial requirements into configurable analytical models.
- Design and implementation of capacity-constrained Monte Carlo simulation workflows, modeled service, collection and payment allocation calculations, comparative scenario analysis and statistical summaries,  layered application architecture, request/result models and presentation workflows, and interactive analytical interfaces and engineering documentation.

<!-- Confirm personal contribution statements before publication. -->

<br>

[Return to Engineering Portfolio](../../../README.md)

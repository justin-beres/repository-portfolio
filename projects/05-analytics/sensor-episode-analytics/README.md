## Alerta Analytics

<p align="left">
    <img src="https://img.shields.io/badge/Data%20Analytics-183153?style=for-the-badge" alt="Data Analytics" height="28">
    <img src="https://img.shields.io/badge/Time--Series-475569?style=for-the-badge" alt="Time-Series Analysis" height="28">
    <img src="https://img.shields.io/badge/Statistics-475569?style=for-the-badge" alt="Statistical Analysis" height="28">
    <img src="https://img.shields.io/badge/K--Means%20Clustering-475569?style=for-the-badge" alt="K-Means Clustering" height="28">
</p>
<p align="left">
    <img src="https://img.shields.io/badge/IoT%20Analytics-183153?style=for-the-badge" alt="IoT Analytics" height="28">
    <img src="https://img.shields.io/badge/Sensor%20Events-475569?style=for-the-badge" alt="Sensor Events" height="28">
    <img src="https://img.shields.io/badge/Episode%20Modeling-475569?style=for-the-badge" alt="Episode Modeling" height="28">
    <img src="https://img.shields.io/badge/Data%20Quality-475569?style=for-the-badge" alt="Data Quality" height="28">
</p>
<p align="left">
    <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge" alt="Software Engineering" height="28">
    <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge" alt="Python" height="28">
    <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge" alt="Streamlit" height="28">
    <img src="https://img.shields.io/badge/Layered%20Architecture-475569?style=for-the-badge" alt="Layered Architecture" height="28">
</p>
<p align="left">
    <img src="https://img.shields.io/badge/Data%20Visualization-183153?style=for-the-badge" alt="Data Visualization" height="28">
    <img src="https://img.shields.io/badge/Plotly-475569?style=for-the-badge" alt="Plotly" height="28">
    <img src="https://img.shields.io/badge/Matplotlib-475569?style=for-the-badge" alt="Matplotlib" height="28">
</p>


*Project status: Active development — mattress-pad sensor event and episode analytics. *

*Documentation snapshot: December 2026.*

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

Alerta Analytics is a Python-based analytical application for processing time-series events from ambient IoT sensors associated with the Alerta Home Platform. It explores how discrete sensor signals can be transformed into structured temporal intervals, data-quality diagnostics, and statistical summaries.

The current implementation focuses on mattress-pad sensor data. It loads a locally available Firebase Realtime Database JSON export, normalizes sensor events, constructs raw event-pair intervals, and evaluates evidence within defined reporting windows. Analytical workflows support descriptive statistics, period comparisons, trends, clustering, and visualization.

The longer-term objective is to establish a foundation for interpreting activity across multiple sensor types. Confirmed occupancy, movement patterns, and clinical interpretation are not established outcomes of the current application.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

- Normalize heterogeneous sensor records into consistent, traceable event contracts.
- Establish deterministic temporal ordering and interval construction.
- Distinguish raw signal intervals from interpreted occupancy and activity.
- Support timezone-aware reporting windows and interval overlap calculations.
- Identify data-quality issues and limitations in available sensor evidence.
- Develop reusable statistical calculation services and analytical visualizations.
- Separate domain rules, application workflows, data acquisition, and presentation.
- Establish foundations for future sensor-specific and multi-sensor analytical workflows.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area | Technology |
| --- | --- |
| Programming Language | Python 3.12+ |
| User Interface | Streamlit |
| Data Acquisition | Local Firebase RTDB JSON exports |
| Domain Modeling | Python dataclasses, entities, enumerations |
| Temporal Processing | UTC timestamps, timezone-aware reporting windows |
| Analytical Methods | Descriptive statistics, rolling calculations, period comparisons, K-means clustering |
| Data Visualization | Plotly, Matplotlib |
| Software Architecture | Layered architecture, ports and adapters, manual dependency injection |
| Automated Testing | Pytest, synthetic fixtures |
| Architecture Modeling | UML, PlantUML |
| Version Control | Git |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Event Normalization and Traceability**

Source records are translated into normalized sensor events with sensor identity, state, UTC timestamp, and optional source provenance. Invalid timestamps and unsupported state values are represented as rejected records.

**Temporal Modeling**

Raw episodes represent intervals between adjacent events from the same sensor. Events are ordered by timestamp with a deterministic tie-break for equal timestamps. The resulting interval is a representation of signal evidence, not an occupancy finding.

**Reporting Windows**

Mattress-pad analysis uses local-noon-to-local-noon reporting windows with UTC boundaries. Interval contributions are clipped to the applicable window. This distinguishes elapsed duration from local reporting dates and accommodates intervals spanning reporting boundaries.

**Evidence and Interpretation**

Candidate occupancy episodes represent provisional evidence spans. Missing or conflicting evidence is not automatically interpreted as occupancy or availability. Separate occupancy and transition derivation services exist in the domain but are not integrated into the current application workflow.

**Statistical Analysis**

Calculation services support descriptive statistics, rolling values, period comparisons, and clustering. Reuse across sensor types depends on compatible event semantics, reporting policies, and analytical contracts.

**Architecture and Extensibility**

The implementation uses horizontal software layers, application use cases, typed result contracts, controllers, presenters, and infrastructure adapters. Explicit composition supports dependency injection. Existing router coupling and mattress-specific loading and orchestration policies remain areas for architecture evaluation; full Clean Architecture conformance is not claimed.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

**Data Acquisition and Normalization**

- Local JSON dataset loading through an application-defined port.
- Sensor profile and event normalization, UTC timestamp processing, and rejected-record reporting.

**Sensor Event and Episode Domain**

- Sensor identities, event states, and source provenance.
- Adjacent-event interval construction and duration calculation.
- Separate domain foundations for occupancy and transition derivation (not integrated into the active workflow).

**Reporting Windows and Diagnostics**

- Mattress-specific reporting windows and interval clipping.
- Duplicate/conflicting timestamp, zero-duration, and unbounded-time diagnostics.
- Provisional candidate occupancy evidence and optional independent reference comparisons.

**Statistical and Period Analytics**

- Window summaries and period comparisons.
- Descriptive statistics, rolling calculations, candidate-boundary trends, and K-means clustering.

**Presentation and Visualization**

- Controllers, presenters, and analytical view models.
- Streamlit screens and Plotly/Matplotlib rendering adapters.

**Application Composition**

- Manual construction and injection of use cases, adapters, controllers, presenters, and GUI dependencies.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The current application is an analytical development environment for evaluating sensor-event processing and mattress-pad analytical methods. The active source-level workflow loads a local dataset, normalizes events, constructs raw intervals, builds window-specific diagnostics and candidate evidence, and presents selected analytical results.

| Capability | Current development status |
| --- | --- |
| Local JSON loading and normalization | Implemented in active source path |
| Raw episode labeling and diagnostics | Implemented in active source path |
| Mattress-pad candidate occupancy evidence | Implemented; provisional evidence only |
| Mattress-pad statistical and period analytics | Implemented in selected workflows |
| Occupancy and transition derivation | Domain services implemented; not integrated |
| Generalized multi-sensor activity analytics | Prospective |
| Production deployment and clinical validation | Not established |

Future development will evaluate sensor-specific interpretation strategies, shared analytical services, multi-sensor correlation semantics, and architecture changes needed to support additional analytical capabilities.

<br>

### ![network](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

The following conceptual diagram summarizes the current analytical data path rather than formal source-code dependencies or a production deployment.

![architecture](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\05-analytics\sensor-episode-analytics\assets\architecture.png)

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The repository includes automated tests and synthetic fixtures. Relevant verification areas include source normalization, temporal ordering, raw interval construction, reporting-window boundaries, diagnostic evidence, and analytical calculations.

The December 2026 documentation review was based on static source inspection. Application startup, tests, dataset loading, output generation, and external service access were not executed as part of that review. Runtime performance, generalized sensor support, and clinical validity are not established by the documentation.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

The following application screenshots illustrate the current analytical workflows, including sensor-event summaries, temporal trends, episode interval analysis, reporting-window timelines, and data-quality diagnostics. These capabilities represent the current development baseline and will continue to evolve as additional analytical methods and sensor types are incorporated.



**Dataset Overview**

![analytics-overview](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\05-analytics\sensor-episode-analytics\assets\analytics-overview.png)



**Trends**

<img src="C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\05-analytics\sensor-episode-analytics\assets\analytics-trends.png" alt="analytics-trends" style="zoom:70%;" />

**Episodes Timeline**

<img src="C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\05-analytics\sensor-episode-analytics\assets\analytics-episodes.png" alt="analytics-episodes" style="zoom:68%;" />



![analytics-intervals](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\05-analytics\sensor-episode-analytics\assets\analytics-intervals.png)





**Data Quality**

![analytics-data-quality](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\05-analytics\sensor-episode-analytics\assets\analytics-data-quality.png)





<br>

### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

Alerta Analytics is an engineering development project associated with the Alerta Home Platform. This case study describes its engineering objectives, analytical concepts, and high-level software architecture.

Customer and patient data, production exports, credentials, configuration values, and proprietary implementation details are excluded from this public-facing case study.

<br>

### ![user-round-pen](../../../assets/icons/user-round-pen.svg) My Role and Contributions

This program was designed and developed by Justin Beres to establish the analytical foundation for interpreting ambient IoT sensor data generated by the Alerta Home Platform, with the longer-term objective of supporting remote therapeutic monitoring and homecare clinical workflows. It includes: 

- Definition of sensor-event, temporal interval, episode, and transition domain models.
- Development of sensor-data normalization and temporal processing methods.
- Design, development, and implementation of statistical analytics, period comparisons, data-quality diagnostics, interactive analytical visualizations using Python, Streamlit, Plotly, and Matplotlib, the layered software architecture, application use cases, and infrastructure adapters.
- Development of engineering documentation and UML models to support architecture evaluation, maintainability, and future analytical capabilities.

<br>

[Return to Engineering Portfolio](../../../README.md)

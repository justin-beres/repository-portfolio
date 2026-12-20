## Software Architecture Diagram Studio

*UML Diagram Generator*

<p align="left">
    <img src="https://img.shields.io/badge/License-MIT-475569?style=for-the-badge&amp;labelColor=183153" alt="MIT License" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Architecture-183153?style=for-the-badge" alt="Software Architecture" height="28">
    <img src="https://img.shields.io/badge/Clean%20Architecture-475569?style=for-the-badge" alt="Clean Architecture" height="28">
    <img src="https://img.shields.io/badge/Modular%20Monolith-475569?style=for-the-badge" alt="Modular Monolith" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Architecture%20Modeling-183153?style=for-the-badge" alt="Architecture Modeling" height="28">
    <img src="https://img.shields.io/badge/UML-475569?style=for-the-badge" alt="UML" height="28">
    <img src="https://img.shields.io/badge/PlantUML-475569?style=for-the-badge" alt="PlantUML" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge" alt="Software Engineering" height="28">
    <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge" alt="Python" height="28">
    <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge" alt="Streamlit" height="28">
    <img src="https://img.shields.io/badge/Pandas-475569?style=for-the-badge" alt="Pandas" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Data%20Management-183153?style=for-the-badge" alt="Data Management" height="28">
    <img src="https://img.shields.io/badge/CSV-475569?style=for-the-badge" alt="CSV" height="28">
    <img src="https://img.shields.io/badge/Data%20Validation-475569?style=for-the-badge" alt="Data Validation" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Engineering%20Verification-183153?style=for-the-badge" alt="Engineering Verification" height="28">
    <img src="https://img.shields.io/badge/Pytest-475569?style=for-the-badge" alt="Pytest" height="28">
    <img src="https://img.shields.io/badge/Regression%20Testing-475569?style=for-the-badge" alt="Regression Testing" height="28">
</p>

*Project status: Active development*
- Deployment, Component, and constrained Activity diagram generation.
- Documentation snapshot: December 2026.*

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

Software Architecture Diagram Studio is a Python-based engineering application for creating UML diagrams from structured, editable model data. Engineers define diagram elements and relationships in interactive tables, generate PlantUML source and preview the corresponding rendered diagram, and download both PNG and editable PlantUML outputs.

The application provides a unified Streamlit interface for Deployment, Component, and Activity diagrams. Each feature owns its semantic model and validation rules while sharing technical infrastructure for configuration, persistence, and rendering. The current operating model is a trusted user running the application locally.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

- Provide a repeatable, data-driven workflow for architecture diagram authoring.
- Separate diagram semantics from presentation, persistence, and rendering technologies.
- Preserve feature-specific models and explicit relationship identifiers.
- Validate model integrity and supported generation semantics before rendering.
- Enable independent table saves without implicitly persisting unrelated edits.
- Maintain consistency between the current model, diagram preview, and downloadable outputs.
- Reuse technical infrastructure while supporting incremental addition of diagram types.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area | Technology |
| --- | --- |
| Programming language | Python 3.12+ |
| Interactive interface | Streamlit |
| Tabular data editing | pandas, Streamlit data editor |
| Modeling | UML, feature-specific entities and DTOs |
| Diagram generation | PlantUML, local Java runtime |
| Persistence | CSV, Python filesystem utilities |
| Configuration | JSON, typed application settings |
| Software architecture | Modular monolith, layered features, ports and adapters, dependency injection |
| Packaging and verification | setuptools, pytest, Streamlit AppTest |
| Version control | Git |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Feature-oriented architecture.** Deployment, Component, and Activity retain independent model contracts rather than sharing a universal diagram schema. Component and Activity use explicit domain packages aligned with Clean Architecture principles; Deployment retains its earlier DTO-centered organization.



**Validation and semantic boundaries.** Activity separates persistence integrity, generation readiness, and PlantUML compatibility. Incomplete but internally consistent authoring states can be saved without requiring a renderable graph. The supported Activity subset is acyclic and structured; it does not implement the complete UML specification.



**Selected-table persistence.** A save validates the full draft and the candidate persisted model containing only the selected table change. This prevents unresolved persisted references while retaining other unsaved drafts. Individual CSV replacement is atomic, but related saves are not a multi-file transaction.



**Preview consistency.** Explicit generation uses current editor values without saving them. Source and PNG are returned from the same generation operation. Changes to editor inputs invalidate stale previews and downloads; unchanged matching previews can survive navigation within the session.



**Dependency inversion.** Application-owned rendering and persistence ports isolate use cases from concrete technical adapters. Centralized composition assembles the runtime without executing feature operations.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

**Deployment Diagram Feature**

- Models deployment elements and relationships using feature-specific DTOs, validation, CSV adapters, and generation workflows.
- Retains a standalone launcher in addition to the unified application.

**Component Diagram Feature**

- Models components, interfaces, provided/required assignments, assembly connectors, and dependencies.
- Supports simplified package grouping and interface relationships rather than full UML composite structure.

**Activity Diagram Feature**

- Models activities, partitions, nodes, control flows, and explicit control-node pairs.
- Supports structured decisions, merges, forks, joins, actions, initial and activity-final nodes within a constrained acyclic subset.
- Separates semantic validation from PlantUML generation and rendering.

**Shared Technical Infrastructure**

- Typed configuration, low-level CSV utilities, and a local Java/PlantUML rendering adapter.
- Central composition and application-owned renderer contract.

**Presentation and Session Management**

- Unified navigation, feature-specific table editors, controllers, feedback, previews, and downloads.
- Separate persisted snapshots, unsaved drafts, and preview state.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The current application supports an interactive authoring workflow: load feature-specific CSV tables, edit model elements and relationships, explicitly save selected tables, generate a diagram from current draft values, and download PNG and PlantUML source.

| Capability | Current status |
| --- | --- |
| Deployment diagram generation | Operational |
| Component diagram generation | Operational; simplified semantics |
| Activity diagram generation | Operational; constrained structured subset |
| Selected-table persistence | Implemented; single-file atomic replacement |
| Preview and PNG/PlantUML downloads | Implemented |
| Sequence diagrams | Navigation placeholder |
| Quality Attribute Utility Tree | Navigation placeholder |
| Hosted deployment and multi-user operation | Not established |

The local runtime uses Python, Streamlit, configured CSV files, Java, and PlantUML. No application-level authentication, multi-file transactions, concurrent-write protection, or automatic external-file change detection is implemented.

<br>

### ![diagram-flow-horizontal](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

The following conceptual views summarize the local operating context and feature-oriented architecture. They are not exhaustive source dependency graphs.

**System Context**

```mermaid
flowchart LR
    U[Engineer] <-->|Browser| A[Diagram Studio]
    A <-->|Load and save| C[(CSV Model Data)]
    A <-->|Render| P[Local Java / PlantUML]
    A --> O[PNG and PlantUML Source]
    O --> U
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    classDef external fill:#475569,stroke:#475569,color:#FFFFFF
    class A primary
    class P,O processing
    class U,C external
```

**Software Component Architecture**

```mermaid
flowchart TD
    UI[Unified Streamlit Application]
    ROOT[Central Composition]
    subgraph F[Independent Diagram Features]
        D[Deployment]
        C[Component]
        A[Activity]
    end
    subgraph S[Shared Technical Infrastructure]
        CFG[Typed Configuration]
        CSV[CSV Utilities]
        R[PlantUML Renderer]
    end
    UI --> D & C & A
    ROOT -. assembles .-> F
    ROOT -. configures .-> S
    F --> S
    R --> J[Local Java / PlantUML]
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef feature fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    classDef shared fill:#475569,stroke:#475569,color:#FFFFFF
    class UI,ROOT primary
    class D,C,A feature
    class CFG,CSV,R,J shared
```

The implementation repository maintains detailed PlantUML architecture views and rendered SVGs, including the Activity domain class model, generation sequence, selected-table save workflow, and preview lifecycle.

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The documented regression suite covers semantic validation, application use cases, CSV adapters, controllers, dependency composition, architecture boundaries, Streamlit AppTests, and actual Java/PlantUML rendering. Independent fixtures and temporary datasets isolate persistence tests from editable sample data.

Engineering verification included execution of the full pytest regression suite, application composition tests, and Java/PlantUML environment checks. Clean-environment installation and manual browser acceptance testing were outside the scope of this verification. No production hosting or full UML specification conformance is claimed.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

The application demonstrates structured model editing, explicit diagram generation, and export of the rendered image and its editable source.



**Interactive Dynamic Relationship Table Editor**

![edit-table](./assets/edit-table.png)



**Generated UML Diagram Rendering**



![show-diagram](./assets/show-diagram.png)

<br>


### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

Software Architecture Diagram Studio was designed and developed by Justin Beres. The application is released under the MIT License, permitting use, modification, and redistribution subject to the terms of the license. Third-party libraries and tools remain subject to their respective licenses.

- [Source Code Repository](https://github.com/justin-beres/uml-diagrams-streamlit-app)
- [MIT License](https://github.com/justin-beres/uml-diagrams-streamlit-app?tab=MIT-1-ov-file)

<br>



### ![user-round-pen](../../../assets/icons/user-round-pen.svg) Accreditation

This program was designed and developed by Justin Beres to support repeatable, data-driven software architecture modeling and UML diagram generation. It includes:
- Design and development of the feature-oriented modular software architecture, the independent diagram domain models and validation rules, the reusable configuration and persistence infrastructure, the automated regression tests and architecture verification, and the engineering documentation and UML architecture models.
- Implementation of diagram generation and PlantUML rendering workflows, the interactive Streamlit interfaces, and the dependency injection and application composition.

<br>

[Return to Engineering Portfolio](../../../README.md)

## Accounting Ledger & Reconciliation

<p align="left">     <img src="https://img.shields.io/badge/Enterprise%20Applications-183153?style=for-the-badge"         alt="Enterprise Applications" height="28">     <img src="https://img.shields.io/badge/Business%20Process%20Automation-475569?style=for-the-badge"         alt="Business Process Automation" height="28">     <img src="https://img.shields.io/badge/Financial%20Operations-475569?style=for-the-badge"         alt="Financial Operations" height="28"> </p>

<p align="left">     <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge"         alt="Software Engineering" height="28">     <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge"         alt="Python" height="28">     <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge"         alt="Streamlit" height="28">     <img src="https://img.shields.io/badge/Layered%20Architecture-475569?style=for-the-badge"         alt="Layered Architecture" height="28"> </p>

<p align="left">     <img src="https://img.shields.io/badge/Data%20Integration-183153?style=for-the-badge"         alt="Data Integration" height="28">     <img src="https://img.shields.io/badge/Google%20Sheets-475569?style=for-the-badge"         alt="Google Sheets" height="28">     <img src="https://img.shields.io/badge/CSV-475569?style=for-the-badge"         alt="CSV" height="28">     <img src="https://img.shields.io/badge/QuickBooks%20IIF-475569?style=for-the-badge"         alt="QuickBooks IIF" height="28"> </p>

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview


The Accounting Ledger & Reconciliation application is an enterprise software application developed to streamline accounting transaction preparation, financial data transformation, journal entry generation, and accounting reconciliation.

The application addresses the operational challenge of processing financial transaction records originating from multiple financial institutions, each potentially employing different data formats, transaction descriptions, and classification conventions.

Source transactions are imported, normalized, validated, and transformed into a consistent accounting representation. The application supports the generation of canonical ledger records and double-entry journal entries, together with file-based integration with QuickBooks.

Additional workflows support transaction comparison, reconciliation review, exception handling, and durable reconciliation confirmations.

The application complements an existing accounting system rather than replacing its general ledger and financial reporting capabilities.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

The principal engineering objectives of the Accounting Ledger & Reconciliation application include:

- Reduce repetitive manual accounting transaction preparation.
- Integrate heterogeneous financial transaction data from multiple source accounts.
- Establish a consistent representation of financial transactions independent of source-specific formats.
- Apply configurable transaction classification and accounting reference mappings.
- Identify invalid, unresolved, and exceptional transactions for operator review.
- Generate canonical ledger records and double-entry accounting transactions.
- Support consistent transaction identity and detection of previously processed accounting entries.
- Facilitate file-based integration with an established accounting system.
- Support accounting reconciliation through transaction comparison, review, and confirmation workflows.
- Separate business rules and accounting workflows from presentation and external data integration.
- Preserve operator oversight of accounting decisions and persistence operations.

<br>

###  Business Process

The application supports a collection of related accounting workflows that transform source financial records into structured accounting transactions and facilitate subsequent reconciliation.

**1. Source Transaction Acquisition**

Financial transaction records are obtained from financial institutions through CSV exports. The operator selects the source account and corresponding transaction file for processing.

**2. Raw Transaction Preparation**

Source-specific readers interpret the financial institution's file format and prepare raw transaction records. Transaction occurrence identifiers and fingerprints support subsequent processing and comparison.

**3. Transaction Normalization**

Source transactions are transformed into a consistent representation using transaction description parsing, accounting reference data, classification rules, and validation.

Transactions that cannot be resolved or validated are identified for operator review.

**4. Canonical Ledger Generation**

Validated normalized transactions are transformed into canonical ledger records, providing a consistent accounting representation independent of the originating financial institution.

**5. Double-Entry Journal Generation**

Canonical ledger transactions are evaluated against accounting rules to generate corresponding journal entries and journal entry lines.

The workflow distinguishes newly generated, previously existing, rejected, and excluded accounting entries.

**6. Accounting System Integration**

Prepared journal entries can be exported to QuickBooks-compatible IIF files for operator-managed import into the external accounting system.

**7. Reconciliation and Confirmation**

Transaction-detail reports exported from QuickBooks can be compared against application transaction records.

Comparison results support subsequent operator review, reconciliation decisions, and durable confirmation or reversal operations.

These workflows are available through separate application screens and operator actions. They do not constitute a mandatory, fully automated linear execution sequence.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area              | Technology                                          |
| ----------------------------- | --------------------------------------------------- |
| Programming Language          | Python 3.12+                                        |
| User Interface Framework      | Streamlit                                           |
| Software Architecture         | Layered Architecture, Clean Architecture Principles |
| Domain Modeling               | Python Dataclasses, Entities, Value Objects         |
| Application Architecture      | Use Cases, Services, Ports and Adapters             |
| Remote Data Persistence       | Google Sheets                                       |
| External Service Integration  | Google Sheets API                                   |
| Financial Data Acquisition    | CSV                                                 |
| Accounting System Integration | QuickBooks IIF and CSV                              |
| Configuration Management      | JSON, Environment Variables, Streamlit Secrets      |
| Automated Testing             | Pytest                                              |
| Architecture Modeling         | UML, PlantUML                                       |
| Version Control               | Git, GitHub                                         |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Business Process Modeling**

The application translates accounting operational requirements into discrete software workflows.

Individual workflows address transaction acquisition, normalization, accounting preparation, export, comparison, and reconciliation review.

This separation supports operator oversight and independent execution of accounting activities.

**Canonical Data Representation**

Financial institutions employ different transaction formats, descriptions, and classification conventions.

The application separates source-specific data acquisition from normalized and canonical transaction representations.

This approach reduces the dependency of downstream accounting workflows on individual financial institution formats.

**Reference-Driven Transaction Classification**

Transaction classification incorporates configured accounting reference data and mapping rules.

This design supports the separation of accounting classification information from source-specific transaction parsing.

Unresolved mappings and invalid transactions are surfaced for operator review rather than silently accepted.

**Transaction Identity and Traceability**

The application distinguishes source transaction occurrences, normalized transaction identities, canonical ledger identities, and reconciliation confirmation identities.

These identity mechanisms support traceability across transaction processing stages and assist in identifying previously processed accounting records.

**Double-Entry Accounting**

The accounting workflow transforms eligible canonical transactions into journal entries and corresponding journal entry lines.

Validation and consistency checks are incorporated into accounting preparation before prepared records are made available for persistence or export.

**Operator-Controlled Persistence**

Accounting preparation and persistence are distinct operations within selected workflows.

The application supports reviewing prepared accounting records and associated exceptions before explicitly requesting persistence.

**Reconciliation and Durable Confirmations**

Transaction comparison and accounting reconciliation are treated as distinct activities.

A candidate transaction match does not automatically establish a confirmed reconciliation.

Explicit confirmation and reversal operations support the maintenance of reconciliation evidence and review history.

**External Accounting System Integration**

The application integrates with QuickBooks through file-based exchange.

Journal entries are prepared for IIF export, while transaction-detail CSV reports provide inputs for comparison and reconciliation.

The application does not require direct QuickBooks API integration for these workflows.

**Modular Software Architecture**

The application employs a layered software architecture influenced by Clean Architecture principles.

Presentation, application workflows, domain models, infrastructure adapters, and runtime composition are organized into distinct areas.

Application use cases and injected dependencies provide architectural separation, although some direct application-to-infrastructure dependencies remain.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

####  Financial Data Acquisition

- Source-account configuration and selection.
- Financial institution CSV readers.
- Source-specific transaction parsing.
- Raw transaction preparation.
- Transaction occurrence identification and fingerprinting.
- Batch preparation and persistence.

####  Transaction Normalization

- Transaction description interpretation.
- Accounting reference data retrieval.
- Configurable transaction classification.
- Transaction mapping and validation.
- Normalized transaction generation.
- Exception identification and review.

####  Canonical Ledger

- Consistent accounting transaction representation.
- Canonical transaction identity.
- Transformation of normalized financial records.
- Accounting validation.
- Accepted and rejected transaction results.

####  Double-Entry Accounting

- Journal entry generation.
- Journal entry line generation.
- Accounting category evaluation.
- Identification of existing accounting entries.
- Accounting consistency validation.
- Preparation of journal entries for persistence and export.

####  Accounting System Integration

- QuickBooks IIF file generation.
- Selection and preparation of journal entries for export.
- File-based accounting system integration.
- QuickBooks transaction-detail CSV acquisition.
- Separation of application processing from external accounting system operations.

####  Reconciliation and Confirmation

- Comparison of application and accounting system transaction records.
- Candidate transaction matching.
- Reconciliation run and record persistence.
- Review of previously saved reconciliation results.
- Explicit reconciliation confirmation and reversal.
- Durable reconciliation evidence and history.

####  Data Persistence and Reference Management

- Google Sheets repository adapters.
- Accounting reference data retrieval.
- Transaction batch persistence.
- Ledger and journal record persistence.
- Reconciliation record and confirmation persistence.
- Local CSV and IIF file generation.

####  Application Presentation

- Streamlit workflow navigation.
- Source account and transaction batch selection.
- Transaction review and exception presentation.
- Accounting preparation and review.
- Export configuration.
- Reconciliation review and confirmation interfaces.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The application was developed to translate recurring financial operational activities into structured, software-supported business processes.

The implementation combines financial domain modeling, data transformation, configurable accounting reference information, application workflows, and external data integration.

Source-specific financial records are progressively transformed into normalized transactions, canonical ledger records, and double-entry journal entries.

The operator is provided with review capabilities for transaction classification, validation exceptions, accounting preparation, and reconciliation decisions.

Google Sheets provides remote reference data and workflow persistence, while local files support financial data acquisition, generated results, and accounting system integration.

The application demonstrates how modular software architecture and domain-specific business rules can be applied to enterprise financial operations without replacing the existing accounting system.

<br>

### ![network](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

#### Business Process Workflow

The following simplified diagram illustrates the principal accounting workflows, beginning with financial transaction acquisition and continuing through normalization, accounting preparation, external accounting system integration, and reconciliation.

The diagram represents the conceptual relationships between workflows rather than a mandatory execution sequence.

<img src="C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\06-business-process\accounting-ledger-generation\assets\Screenshot 2026-12-19 174511.png" alt="Screenshot 2026-12-19 174511" style="zoom:125%;" />

<br>

#### System Context

The system context diagram illustrates the relationship between the accounting operator, the Ledger application, financial transaction files, remote data persistence, and the external accounting system.

The diagram emphasizes the separation between internal accounting preparation and operator-managed integration with QuickBooks.

![system-context](.\assets\system-context.png)

*Application boundaries and external data integration.*

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The engineering verification approach addresses transaction processing behavior, accounting consistency, data integration, and reconciliation workflows.

Principal verification areas include:

- Source-specific financial transaction import.
- Transaction identity and occurrence handling.
- Transaction normalization and classification.
- Accounting reference mapping.
- Invalid and unresolved transaction handling.
- Canonical ledger generation.
- Double-entry journal generation and accounting consistency.
- Previously processed transaction detection.
- QuickBooks IIF export preparation.
- Transaction comparison and reconciliation behavior.
- Reconciliation confirmation and reversal.
- Google Sheets persistence contracts.

The implementation repository contains automated tests and engineering documentation supporting these verification activities.

The portfolio documentation review was based on static source inspection. Full runtime verification and execution of the automated test suite were outside the scope of that review.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

The application provides dedicated interfaces for financial transaction preparation, accounting review, and reconciliation.

Representative demonstration views include:

**Transaction Normalization and Review**

Review of normalized financial transactions, accounting classifications, and unresolved transaction exceptions.

<img src="C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\06-business-process\accounting-ledger-generation\assets\select-account.png" alt="select-account" style="zoom:80%;" />

**Accounting Ledger and Journal Preparation**

Review of prepared canonical ledger records and double-entry accounting transactions before persistence or export.

<img src="C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\projects\06-business-process\accounting-ledger-generation\assets\je-prep.png" alt="je-prep" style="zoom:80%;" />

**Accounting Reconciliation**

Review of transaction comparison results and reconciliation confirmation decisions.

Only synthetic or explicitly approved demonstration data is used in public application illustrations.

<br>

### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

The Accounting Ledger & Reconciliation application was designed and developed by Justin Beres to support enterprise financial operations and accounting business processes.

The implementation source code is maintained in a private repository and is not publicly distributed.

This portfolio case study describes the application's engineering objectives, business processes, software architecture, and general implementation approach.

Financial transaction records, accounting reference information, operational configuration, credentials, and proprietary implementation details are excluded from public portfolio documentation.

<br>

### ![user-round-pen](../../../assets/icons/user-round-pen.svg) Accreditation

This program was designed and developed by Justin Beres to address operational accounting requirements through structured business processes, configurable data transformation, and modular software architecture, which included this scope:

- Analysis and definition of accounting business processes and translation of operational requirements into software use cases.
- Definition of transaction, ledger, journal entry, and reconciliation domain models and the canonical ledger and double-entry journal generation.
- Design and development of transaction normalization and classification workflows, the accounting reference mapping and validation mechanisms, transaction comparison and reconciliation workflows, data persistence interfaces and external service adapters,  and the Streamlit interfaces for accounting operations and exception review.
- Implementation of file-based integration with QuickBooks.
- Development of engineering documentation and UML architecture models.

<br>

[Return to Engineering Portfolio](../../../README.md)
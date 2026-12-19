## IoT Device Connectivity & Health Status

<p align="left">     <img src="https://img.shields.io/badge/IoT%20Device%20Management-183153?style=for-the-badge"         alt="IoT Device Management" height="28">     <img src="https://img.shields.io/badge/Firebase%20RTDB-475569?style=for-the-badge"         alt="Firebase RTDB" height="28">     <img src="https://img.shields.io/badge/AWS%20AppSync-475569?style=for-the-badge"         alt="AWS AppSync" height="28">     <img src="https://img.shields.io/badge/Google%20Sheets-475569?style=for-the-badge"         alt="Google Sheets" height="28"> </p>

<p align="left">     <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge"         alt="Software Engineering" height="28">     <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge"         alt="Python" height="28">     <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge"         alt="Streamlit" height="28">     <img src="https://img.shields.io/badge/Clean%20Architecture-475569?style=for-the-badge"         alt="Clean Architecture" height="28">     <img src="https://img.shields.io/badge/Firebase%20Auth-475569?style=for-the-badge"         alt="Firebase Auth" height="28"> </p>

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

The IoT Device Connectivity & Health Status application is an engineering and operational support tool developed for the Alerta Home Platform.

The application provides authorized platform administrators with a consolidated view of deployed IoT devices, including sensors and gateways associated with individual customer installations.

By integrating device configuration records, cloud-based connectivity information, and sensor event data, the application supports the identification and investigation of device connectivity issues without requiring administrators to access multiple cloud services independently.

The application employs Clean Architecture principles to separate business logic, external service integration, authentication, and user interface implementation.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

The principal engineering objectives of the application include:

- Provide a centralized interface for monitoring deployed IoT devices.
- Present device connectivity information by customer installation.
- Identify sensors reporting offline connectivity status.
- Provide access to the latest available sensor event information.
- Integrate device profiles and operational data from multiple cloud services.
- Restrict application access to authorized platform administrators.
- Establish architectural boundaries between application logic, infrastructure services, and presentation.
- Facilitate maintainability, testability, and future extension of the application.

<br>

####  Engineering Verification

The application verification approach addresses both functional behavior and architectural integrity.

Principal verification areas include:

- Authentication and administrator authorization.
- Protection of application data access.
- Customer installation selection and device profile retrieval.
- Sensor connectivity status retrieval.
- Retrieval of the latest available sensor events.
- Transformation of application results into presentation view models.
- Rendering of device summary metrics and detail views.
- Application dependency boundaries and repository organization.

Automated tests and application-level verification support the maintenance and continued development of the application.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area               | Technology                             |
| ------------------------------ | -------------------------------------- |
| Programming Language           | Python                                 |
| Application Framework          | Streamlit                              |
| Software Architecture          | Clean Architecture                     |
| Authentication                 | Firebase Authentication                |
| Authentication Integration     | Reusable Python authentication package |
| Device Connectivity Interface  | AWS AppSync                            |
| Operational Data Storage       | Firebase Realtime Database             |
| Configuration and Profile Data | Google Sheets                          |
| Architecture Modeling          | UML, PlantUML                          |
| Version Control                | Git, GitHub                            |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Architectural Separation**

The application is organized into presentation, application, domain, and infrastructure layers. Application use cases coordinate device administration and connectivity monitoring independently of the Streamlit user interface and external cloud service implementations.

**Dependency Inversion**

Application ports define the interfaces required to access tenant profiles, device profiles, sensor events, and connectivity information. Infrastructure adapters implement these interfaces, reducing direct dependencies between application logic and external service APIs.

**Application Composition**

Dedicated composition roots assemble application use cases, infrastructure adapters, and presentation dependencies. Protected application dependencies are constructed after the authentication and authorization guard has been satisfied.

**Authentication and Authorization**

Authentication is provided through a reusable Firebase authentication package. Application-specific authorization and session policies restrict access to approved platform administrators.

**Separation of Data Retrieval and Presentation**

Application use cases retrieve and coordinate operational data. A presenter transforms the resulting information into summary metrics and detail view models suitable for rendering by Streamlit.

**Connectivity Status Interpretation**

The application consumes connectivity status returned through the connectivity service interface rather than independently redefining device connectivity thresholds within the presentation layer.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

####  Presentation and User Interface

- Streamlit-based administrative application.
- Customer installation selection.
- Device connectivity summary metrics.
- Sensor and gateway detail views.
- Dedicated offline-sensor view.
- Presenter and view models for rendering application results.

####  Authentication and Access Control

- Integration with a reusable Firebase authentication package.
- Authentication of platform administrators.
- Application-specific administrator authorization policy.
- Session validation and management.
- Protection of operational data access.

####  Application Services

- Tenant and device administration use case.
- Live sensor connectivity status use case.
- Customer installation and device profile retrieval.
- Coordination of connectivity information and latest sensor events.
- Application ports defining required external service interfaces.

####  Cloud Service Integration

- AWS AppSync adapter for sensor connectivity status.
- Firebase Realtime Database repositories for operational data.
- Google Sheets repositories for profile and configuration data.
- Infrastructure adapters implementing application-defined interfaces.

####  Application Composition

- Assembly of application use cases and infrastructure adapters.
- Dependency injection across architectural boundaries.
- Integration of presentation components with application services.
- Construction of protected application dependencies following authorization.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The application was developed as an operational support tool for the administration of deployed Alerta Home IoT devices. The implementation integrates existing cloud services and device information sources into a unified administrative interface.

After successful authentication and authorization, the application retrieves the available customer profiles and associated device information. Sensor identifiers are supplied to the live-status use case, which obtains connectivity status and the latest available sensor event information through application-defined interfaces.

The resulting data is transformed into summary metrics and detailed device views, allowing administrators to review the connectivity of individual customer installations and identify sensors requiring further investigation.

The modular architecture supports independent development and maintenance of the user interface, application services, authentication integration, and cloud service adapters.

<br>

### ![network](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

#### UML Component Diagram

The following simplified UML component diagram illustrates the principal architectural boundaries, application services, infrastructure adapters, and external cloud service dependencies.

The diagram emphasizes the separation of presentation, application logic, domain policies, and infrastructure integration through application-defined interfaces.

![device-connectivity-components](./assets/device-connectivity-components.svg)

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

The application provides authorized platform administrators with a consolidated interface for reviewing deployed IoT devices, device configuration information, and connectivity status.

#### Customer Installation Overview

The customer installation overview provides customer selection, registered device counts, and summary connectivity metrics for the selected installation.

<p align="center">
    <img src="./assets/installation.png"
        alt="Customer Installation Overview" width="550">
</p>

<br>

#### Device Profile Management

Dedicated sensor and gateway views provide access to device configuration, hardware identification, firmware versions, device associations, and installation lifecycle information.

<table>
    <tr>
        <th>Sensor Profile</th>
        <th>Gateway Profile</th>
    </tr>
    <tr>
        <td width="50%">
            <img src="./assets//sensor.png"
                alt="Sensor Profile">
        </td>
        <td width="50%">
            <img src="./assets/gateway.png"
                alt="Gateway Profile">
        </td>
    </tr>
</table>

<br>

#### Device Connectivity Diagnostics

The offline-sensor view supports operational troubleshooting by presenting device connectivity state, the most recent online signal, and the latest recorded sensor activation.

<p align="center">
    <img src="./assets/offline.png"
        alt="Device Connectivity Diagnostics" width="550">
</p>
<br>

###  ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

The IoT Device Connectivity & Health Status application was developed to support the Alerta Home Platform.

This portfolio case study presents a high-level overview of the application's engineering objectives, software architecture, technology stack, and implementation approach.

Proprietary implementation details, production configuration information, authentication credentials, and customer operational data are excluded from this public documentation.

<br>

###  ![accreditation](../../../assets/icons/user-round-pen.svg) Accreditation

This program was designed and developed by Justin Beres to address the operational requirements of monitoring deployed Alerta Home IoT devices.

- Definition of application requirements and administrative workflows.
- Design of the application architecture and component boundaries.
- Development of application use cases and infrastructure integration.
- Implementation of the Streamlit administrative interface.
- Integration of authentication and application-specific authorization.
- Repository refactoring and software maintainability improvements.
- Development of UML architecture diagrams and engineering documentation.

<br>

[Return to Engineering Portfolio](../../../README.md)
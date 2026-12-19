## Firebase Authentication Package

<p align="left">
    <img src="https://img.shields.io/badge/Identity%20%26%20Access-183153?style=for-the-badge"
        alt="Identity &amp; Access" height="28">
    <img src="https://img.shields.io/badge/Firebase%20Auth-475569?style=for-the-badge"
        alt="Firebase Auth" height="28">
    <img src="https://img.shields.io/badge/REST%20API-475569?style=for-the-badge"
        alt="REST API" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge"
        alt="Software Engineering" height="28">
    <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge"
        alt="Python" height="28">
    <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge"
        alt="Streamlit" height="28">
    <img src="https://img.shields.io/badge/Clean%20Architecture-475569?style=for-the-badge"
        alt="Clean Architecture" height="28">
    <img src="https://img.shields.io/badge/Pytest-475569?style=for-the-badge"
        alt="Pytest" height="28">
</p>

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

The Firebase Authentication Package (`auth-firebase`) is a reusable Python package providing Firebase email/password authentication and a reusable Streamlit login interface.

The package was developed to establish a consistent authentication capability that can be integrated into multiple independently developed Streamlit applications without duplicating authentication logic.

Following successful authentication by Firebase, the package returns the authenticated Firebase user identifier (UID) and email address.

The consuming application retains responsibility for application-specific authorization, session management, and access to protected application resources.

The package employs Clean Architecture principles to separate authentication workflows, external service integration, and user interface implementation.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

The principal engineering objectives of the Firebase Authentication Package include:

- Develop a reusable and independently installable Python authentication package.
- Provide a consistent login interface across multiple Streamlit applications.
- Integrate Firebase email/password authentication through its REST API.
- Establish clear architectural boundaries between authentication logic, presentation, and external service integration.
- Separate authentication from application-specific authorization and session management.
- Support explicit configuration injection by consuming applications.
- Avoid dependencies on application-specific databases and configuration providers.
- Provide consistent handling of authentication failures and external service errors.
- Minimize unnecessary exposure and retention of authentication credentials and tokens.
- Facilitate independent testing, maintenance, and future extension.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area | Technology |
| --- | --- |
| Programming Language | Python |
| User Interface Framework | Streamlit |
| Software Architecture | Clean Architecture |
| Authentication Provider | Firebase Authentication |
| External Service Integration | REST API, HTTPS, JSON |
| Package Distribution | Python Packaging, pyproject.toml |
| Automated Testing | Pytest |
| Architecture Modeling | UML, PlantUML |
| Version Control | Git, GitHub |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Reusable Package Architecture**

The authentication capability is implemented as an independently installable Python package rather than as application-specific authentication code.

Consuming applications integrate the package through its public interfaces, allowing authentication functionality to be maintained independently of individual application implementations.

**Dependency Inversion**

The authentication use case depends on an application-defined authentication port rather than directly depending on Firebase Authentication.

An infrastructure adapter implements the authentication port and manages communication with the Firebase REST API.

This separation reduces coupling between application logic and the external authentication provider.

**Authentication and Authorization Separation**

The package is responsible for authenticating user credentials and returning the authenticated identity.

Application-specific permissions, administrator access policies, session duration, and authorization decisions remain the responsibility of the consuming application.

**Configuration Injection**

Firebase configuration is supplied explicitly by the consuming application.

The authentication package does not require a particular configuration file, secrets-management implementation, or application-specific configuration provider.

This design supports integration into applications with different deployment environments and configuration requirements.

**Minimal Authentication Result**

Following successful authentication, the package returns the Firebase UID and email address.

Authentication tokens are not exposed through the public authentication result. The package does not provide token refresh or application session management.

**Authentication Error Handling**

The Firebase authentication adapter translates external service responses and communication failures into defined application-level authentication outcomes.

The implementation addresses rejected credentials, connection failures, request timeouts, service errors, and malformed responses.

**Presentation Independence**

Authentication application logic is separated from the Streamlit login interface through controller and presenter components.

This architectural separation supports independent testing of authentication behavior and reduces coupling to the user interface framework.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

#### ![monitor](../../../assets/icons/monitor.svg) Presentation and User Interface

- Reusable Streamlit email/password login form.
- Collection and submission of authentication credentials.
- Presentation of authentication outcomes.
- User-facing authentication error messages.
- Password field clearing following form submission.

#### ![layers](../../../assets/icons/layers.svg) Authentication Application Services

- Authentication application use case.
- Authentication port defining the required external service interface.
- Authentication result data structures.
- Application-level authentication error handling.
- Coordination of credential validation through the authentication provider.

#### ![cloud](../../../assets/icons/cloud.svg) Firebase Authentication Integration

- REST-based integration with Firebase Authentication.
- HTTPS communication with the external authentication service.
- JSON request and response processing.
- Extraction of authenticated Firebase UID and email.
- Translation of external service failures into application-level outcomes.

#### ![network](../../../assets/icons/network.svg) Interface Adapters and Composition

- Login controller coordinating authentication requests.
- Presenter translating authentication outcomes for the user interface.
- Assembly of authentication application services and infrastructure adapters.
- Explicit injection of Firebase configuration and application dependencies.

#### ![package](../../../assets/icons/package.svg) Python Package Distribution

- Independently installable Python distribution.
- Defined public package interfaces.
- Package metadata and dependency configuration.
- Integration into consuming Python applications.
- Verification of public package imports.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The authentication package was developed to eliminate duplication of authentication functionality across independently developed Streamlit applications.

The implementation separates the reusable authentication capability from application-specific authorization policies and session management.

During authentication, the Streamlit login interface collects the user's email address and password and submits the credentials through the login controller.

The authentication use case delegates credential validation to the Firebase authentication adapter through an application-defined authentication port.

The adapter communicates with the Firebase Authentication service through its REST API and translates the response into an application-level authentication outcome.

Following successful authentication, the authenticated Firebase UID and email address are returned to the consuming application.

The consuming application can then apply its own authorization policies, establish its application session, and determine access to protected resources.

The package is configured as an installable Python distribution, allowing its authentication functionality to be integrated into multiple applications through a consistent public interface.

<br>

### ![network](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

#### Software Component Architecture

The following simplified architecture diagram illustrates the principal components of the reusable authentication package, its integration with consuming applications, and its external dependency on Firebase Authentication.

The architecture emphasizes dependency inversion, separation of responsibilities, explicit configuration injection, and the boundary between authentication and application-specific authorization.

<img src="./assets/auth-arch-diagram.png" alt="auth-arch-diagram" style="zoom:125%;" />

<br>

#### UML Deployment Diagram

The following UML deployment diagram illustrates an example deployment of a Streamlit application consuming the Firebase Authentication Package.

The deployment environment includes the client web browser, Streamlit Community Cloud, GitHub source repository, and external Firebase Authentication service.

![deployment-diagram](.\assets\deployment-diagram.png)

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The engineering verification approach addresses the functional behavior, architectural boundaries, and reusability of the authentication package.

Principal verification areas include:

- Successful email/password authentication.
- Handling of rejected authentication credentials.
- Handling of external service and communication failures.
- Translation of Firebase responses into application-level authentication results.
- Explicit configuration injection.
- Independence of authentication logic from consuming application authorization policies.
- Public package import behavior.
- Package installation and integration into consuming applications.

Automated testing supports independent verification and continued maintenance of the reusable authentication capability.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

The demonstration application illustrates the reusable Streamlit login interface and its integration with the Firebase Authentication Package.

The interface accepts email/password credentials and presents the resulting authentication outcome.

Following successful authentication, the authenticated Firebase identity is made available to the consuming application.

<p align="center">
    <img src="./assets/app-sign-in.png"
        alt="Firebase Authentication Login Interface" width="450">
</p>



<br>

### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

The Firebase Authentication Package was designed and developed by Justin Beres as a reusable Python software component.

This portfolio case study presents the package's engineering objectives, software architecture, implementation approach, and integration capabilities.

Production configuration, authentication credentials, and application-specific authorization information are excluded from the portfolio documentation.

<br>

### ![user-round-pen](../../../assets/icons/user-round-pen.svg) Accreditation

This program was designed and developed by Justin Beres to provide a reusable authentication capability for independently developed Python and Streamlit applications, which included this scope.

- Definition of package requirements, integration boundaries, and authentication result and error-handling behavior.
- Design and development of the software architecture using Clean Architecture principles, the authentication application use cases and interfaces, the reusable Streamlit login interface, and automated tests and engineering documentation.
- Implementation of the Firebase REST authentication adapter, the Python package configuration, and the public import interfaces.

<br>

[Return to Engineering Portfolio](../../../README.md)


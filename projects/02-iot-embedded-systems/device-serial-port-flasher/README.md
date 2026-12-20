## IoT Device Serial Configuration Tool

*Wedge Sensor Pairing Application*

<p align="left">
    <img src="https://img.shields.io/badge/Embedded%20Systems-183153?style=for-the-badge"
        alt="Embedded Systems" height="28">
    <img src="https://img.shields.io/badge/RP2040-475569?style=for-the-badge"
        alt="RP2040" height="28">
    <img src="https://img.shields.io/badge/MicroPython-475569?style=for-the-badge"
        alt="MicroPython" height="28">
    <img src="https://img.shields.io/badge/Device%20Configuration-475569?style=for-the-badge"
        alt="Device Configuration" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Device%20Communications-183153?style=for-the-badge"
        alt="Device Communications" height="28">
    <img src="https://img.shields.io/badge/Web%20Serial%20API-475569?style=for-the-badge"
        alt="Web Serial API" height="28">
    <img src="https://img.shields.io/badge/Serial%20Communication-475569?style=for-the-badge"
        alt="Serial Communication" height="28">
    <img src="https://img.shields.io/badge/Raw%20REPL-475569?style=for-the-badge"
        alt="Raw REPL" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Software%20Engineering-183153?style=for-the-badge"
        alt="Software Engineering" height="28">
    <img src="https://img.shields.io/badge/Python-475569?style=for-the-badge"
        alt="Python" height="28">
    <img src="https://img.shields.io/badge/JavaScript-475569?style=for-the-badge"
        alt="JavaScript" height="28">
    <img src="https://img.shields.io/badge/Streamlit-475569?style=for-the-badge"
        alt="Streamlit" height="28">
</p>

<p align="left">
    <img src="https://img.shields.io/badge/Web%20Technologies-183153?style=for-the-badge"
        alt="Web Technologies" height="28">
    <img src="https://img.shields.io/badge/HTML-475569?style=for-the-badge"
        alt="HTML" height="28">
    <img src="https://img.shields.io/badge/CSS-475569?style=for-the-badge"
        alt="CSS" height="28">
    <img src="https://img.shields.io/badge/Browser%20APIs-475569?style=for-the-badge"
        alt="Browser APIs" height="28">
</p>

*Project status: Implementation documented; runtime and hardware verification pending.*

<br>

### ![summary](../../../assets/icons/summary.svg) Project Overview

The IoT Device Serial Configuration Tool is a browser-based engineering utility developed to support sensor pairing configuration for an RP2040-class gateway associated with the Alerta Home Platform.

The application combines a Python Streamlit interface with a custom JavaScript browser component. The browser uses the Web Serial API to communicate directly with a connected device, retrieve configuration metadata, and update sensor pairing information through the MicroPython raw REPL and device filesystem.

The utility is intended to simplify device provisioning and maintenance by providing an interactive alternative to manual serial-console file operations. Although the interface uses the term “Flash,” the implemented operation updates pairing configuration files rather than programming firmware images.

<br>

### ![target](../../../assets/icons/target.svg) Engineering Objectives

The principal engineering objectives include:

- Provide an interactive interface for gateway sensor pairing configuration.
- Establish browser-originated serial communication with a connected embedded device.
- Retrieve existing device identification and pairing metadata.
- Validate sensor identifiers before preparing configuration updates.
- Require explicit operator confirmation before overwriting pairing information.
- Compare written configuration content with device read-back data.
- Communicate connection, transfer, and error states to the operator.
- Coordinate Python application state with browser-side device communication.

<br>

### ![layers](../../../assets/icons/layers.svg) Technology Stack

| Engineering Area | Technology |
| --- | --- |
| Embedded target | RP2040-class device |
| Device runtime | MicroPython |
| Device interface | Serial communication, MicroPython raw REPL |
| Browser hardware access | Web Serial API |
| Application language | Python 3.12+ (declared) |
| User interface | Streamlit 1.56+ (below 2.0, declared) |
| Custom browser component | JavaScript, HTML, CSS |
| Component data exchange | Base64-encoded file content, request/result models |
| Application state | Streamlit session state, browser component state |
| Configuration | JSON, environment variables, Streamlit secrets |
| Engineering documentation | UML, PlantUML, SVG |
| Version control | Git |

<br>

### ![pencil-line](../../../assets/icons/pencil-line.svg) Engineering Notes

**Browser-Originated Hardware Communication**

The serial port is selected and accessed by JavaScript executing in the operator's browser. The Python process supplies application data and receives component results; it does not open the operator's serial port through a Python serial library. This distinction allows the logical application server and hardware-access environment to be modeled separately without assuming a particular hosting topology.

**Python-to-Browser Component Boundary**

The Python adapter translates structured write requests into browser component data, encoding file bytes as base64. Component results are mapped back into Python models. The browser owns the serial streams, raw REPL interactions, and device communication state.

**Device Configuration and Read-Back**

The application validates five-character hexadecimal sensor identifiers and requires operator confirmation before preparing a pairing-file update. Browser logic writes the configuration and compares trimmed read-back text with the requested content before reporting completion. This comparison is not firmware verification.

**State and Connection Lifecycle**

Streamlit session state retains editable identifiers and pending requests. Browser-side state retains the serial service, metadata snapshot, and request markers where the component instance persists. The implementation attempts to handle reconnection, disconnect events, and duplicate requests within the current component instance.

**Update Integrity and Limitations**

The current write operation truncates the destination before completing the transfer. Atomic replacement, rollback, and recovery are not established. Failed requests can remain pending, and duplicate suppression across component recreation is unverified. These are important areas for subsequent engineering verification and improvement.

**Architecture Scope**

The active implementation is organized around the Streamlit screen, Python component adapter, configuration loading, and embedded JavaScript. It is not presented as a fully implemented Clean Architecture or domain-driven design system. Other tracked authentication and persistence modules are not established as part of the active pairing workflow.

<br>

### ![folder-dot](../../../assets/icons/folder-dot.svg) Engineering Subsystems

#### ![monitor](../../../assets/icons/monitor.svg) Application Presentation

- Device connection controls and configuration display.
- Sensor identifier editing, validation, and overwrite confirmation.
- Session state and pending configuration requests.
- Completion and error presentation.

#### ![workflow](../../../assets/icons/workflow.svg) Python Component Adapter

- Structured request and result models.
- Base64 encoding of pairing-file content.
- Python-to-browser component data exchange.
- Mapping of browser results to application state.

#### ![cpu](../../../assets/icons/cpu.svg) Browser Serial Communication

- Browser-mediated device selection and serial stream management.
- MicroPython raw REPL interaction.
- Configuration metadata retrieval and file-content transfer.
- Connection lifecycle and current-instance request suppression.

#### ![file-code](../../../assets/icons/file-code.svg) Device Configuration Interface

- Retrieval of device identification and sensor pairing files.
- Pairing configuration updates through the device filesystem.
- Text read-back comparison and metadata refresh.

#### ![settings](../../../assets/icons/settings.svg) Runtime Configuration

- Application composition and configuration loading.
- Settings and secret-provider integration.
- Application startup configuration.

<br>

### ![factory](../../../assets/icons/factory.svg) Product Realization

The application implements a source-described device maintenance workflow combining a Streamlit user interface, browser-side serial communication, and embedded-device file operations. The intended workflow supports retrieval, review, modification, and read-back of sensor pairing information.

| Capability | Current maturity |
| --- | --- |
| Browser serial device selection | Implemented in source; runtime unverified |
| Device metadata retrieval | Implemented in source; hardware unverified |
| Sensor ID validation and confirmation | Implemented in source |
| Pairing-file update and read-back | Implemented in source; hardware unverified |
| Reconnection and request suppression | Implemented with lifecycle limitations |
| Atomic update and rollback | Not established |
| Firmware image programming | Outside established functionality |
| Supported browser/device matrix | Not established |

The current baseline is a documented implementation, not a hardware-qualified production utility.

<br>

### ![diagram-flow-horizontal](../../../assets/icons/diagram-flow-horizontal.svg) System Diagrams

#### System Context

The following conceptual diagram emphasizes the separation between the Python application and browser-originated hardware access.

```mermaid
flowchart TD
    USER[Device Operator]
    APP[Python Streamlit Application]
    JS[Browser JavaScript Component]
    SERIAL[Web Serial API]
    MCU[RP2040 Gateway]
    FS[(MicroPython Filesystem)]
    USER --> JS
    APP <-->|Component Data and State| JS
    JS --> SERIAL
    SERIAL <-->|Serial Communication| MCU
    MCU <--> FS
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    classDef external fill:#475569,stroke:#475569,color:#FFFFFF
    class APP,JS primary
    class SERIAL,MCU processing
    class USER,FS external
```

#### Device Configuration Workflow

```mermaid
flowchart TD
    A[Select Serial Device] --> B[Read Device Configuration]
    B --> C[Review and Edit Sensor IDs]
    C --> D[Validate and Confirm]
    D --> E[Write Pairing Configuration]
    E --> F[Read Back Configuration]
    F --> G{Content Matches?}
    G -->|Yes| H[Report Completion]
    G -->|No| I[Report Error]
    classDef primary fill:#183153,stroke:#183153,color:#FFFFFF
    classDef processing fill:#3572A5,stroke:#3572A5,color:#FFFFFF
    class A,H primary
    class B,C,D,E,F processing
```

*Conceptual workflow; connection and transfer errors can occur before read-back. Error reporting does not establish rollback or recovery.*

Detailed system context, component, logical deployment, serial connection, and configuration-update sequence diagrams are maintained in the implementation documentation.

<br>

### ![clipboard-check](../../../assets/icons/clipboard-check.svg) Engineering Verification

The current engineering documentation is based on static source inspection. The scoped audit established the active application path and identified implementation constraints, but found no tracked tests. Application startup, dependency installation, browser behavior, and hardware operation were not verified during that audit.

Future verification priorities include simulated Web Serial tests, port selection and reconnection, component reruns, request lifecycle, partial-write handling, and controlled hardware acceptance testing. No firmware programming or production readiness is claimed.

<br>

### ![monitor](../../../assets/icons/monitor.svg) Application Demonstration

Representative demonstration views should illustrate device metadata retrieval, sensor pairing configuration editing, and operator confirmation.

![homepage](./assets/homepage.png)

<br>

### ![shield-check](../../../assets/icons/shield-check.svg) Source Code and Intellectual Property

This case study describes the engineering objectives, architecture, and general implementation approach of the device configuration utility developed for the Alerta Home Platform.

The portfolio description excludes credentials, customer information, actual device identifiers, and sensitive operational configuration.

<br>

### ![user-round](../../../assets/icons/user-round-pen.svg) Accreditation

This program was designed and developed by Justin Beres to support embedded-device provisioning and maintenance through a browser-based interface. It includes:

- Design of the Python and browser component interaction, the Streamlit configuration interface and request/result models, the configuration validation, operator confirmation, and read-back workflow, and the engineering documentation and UML models describing the active implementation and its limitations.
- Implementation of browser-side serial communication and MicroPython filesystem interaction.

<br>

[Return to Engineering Portfolio](../../../README.md)

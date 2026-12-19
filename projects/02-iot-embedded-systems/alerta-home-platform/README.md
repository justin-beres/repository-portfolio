## Alerta Home Platform


### ![summary](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\summary.svg) Project Overview

Alerta Home is an ambient IoT platform designed to provide visibility into the daily activities of older adults through unobtrusive environmental sensing, without relying on cameras, microphones, or wearable devices.

The platform integrates embedded sensing devices, wireless communications, an IoT gateway, cloud infrastructure, a caregiver mobile application, and a practitioner-facing web analytics application.

The project encompasses multidisciplinary engineering, including electronic hardware, embedded firmware, wireless communications, cloud services, software applications, data analytics, and commercial product realization.

<br>

### ![target](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\target.svg) Engineering Objectives

The principal engineering objectives of the Alerta Home platform include:

- Enable unobtrusive monitoring of activities within a residential environment.
- Integrate distributed embedded sensing devices into a connected IoT architecture.
- Establish reliable wireless communications between sensing devices and the IoT gateway.
- Enable remote connectivity through cellular communications.
- Transform sensor events into meaningful activity information.
- Provide accessible information to caregivers and healthcare practitioners.
- Design electronic devices suitable for commercial manufacturing and deployment.
- Establish a maintainable and extensible architecture across hardware, firmware, cloud services, and software applications.

<br>

### ![layers](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\layers.svg) Technology Stack

| Engineering Area              | Technology                    |
| ----------------------------- | ----------------------------- |
| Embedded Microcontrollers     | Raspberry Pi RP2040           |
| Embedded Firmware             | MicroPython                   |
| Local Wireless Communications | Sub-GHz RF communications     |
| Cellular Communications       | LTE-M / NB-IoT                |
| IoT Messaging                 | MQTT-SN                       |
| Cloud Infrastructure          | Amazon Web Services           |
| Application Backend           | Google Cloud and Firebase     |
| Mobile Application            | Qt                            |
| Analytics Applications        | Python                        |
| Web Application Development   | Streamlit                     |
| Software Architecture         | Clean Architecture            |
| Architecture Documentation    | UML and system block diagrams |

<br>

### ![pencil-line](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\pencil-line.svg) Engineering Notes

##### Separation of Sensor Communications and Internet Connectivity

The system architecture separates local wireless sensor communications from wide-area internet connectivity through a dedicated IoT gateway.

This architectural approach allows sensing devices to focus on event detection and local wireless communication, while the gateway manages connectivity between the residential sensing environment and cloud infrastructure.

The design reduces the complexity associated with providing independent internet connectivity for each sensing device and establishes a common integration point for distributed sensors.

Engineering considerations include wireless coverage, device power consumption, communication reliability, gateway availability, and system maintainability.

<br>

### ![folder-dot](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\folder-dot.svg) Engineering Subsystems


![cpu](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\cpu.svg) **Sensor Device Firmware**

- Sensor event detection and local wireless communication.
- Proprietary implementation

<br>

![wedge](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\router.svg) **Gateway Controller Firmware**

- Device integration and gateway control.
- Proprietary implementation


<br>

![firmware](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\cpu.svg) **Cellular Communications Firmware**

- Wide-area connectivity and cloud communication.
- Proprietary implementation


<br>

![middleware](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\cloud.svg) **Cloud Middleware**

- Device communication, event processing and backend integration.
- Proprietary implementation

<br>

![mobile](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\smartphone.svg) **Caregiver Mobile Application**

- Presentation of activity information to caregivers.
- Proprietary implementation

<br>

![analytics](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\chart-no-axes-combined.svg) **Sensor Analytics Applications**

- Transformation of sensor events into structured activity information.
- Proprietary implementation

<br>

![clinical](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\clipboard-list.svg) **Clinical Workflow Applications**

- Practitioner-facing monitoring and clinical workflow development.
- Proprietary implementation

<br>

### ![factory](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\factory.svg) Product Realization



The Alerta Home platform encompasses the development and realization of connected electronic products, extending beyond software implementation to physical product design, embedded electronics, manufacturing, and commercial deployment.

Product realization activities include:

- Product requirements and system architecture development.
- Electronic hardware and embedded firmware integration.
- Prototype development and engineering evaluation.
- Design for manufacturing and assembly.
- Coordination with contract manufacturing partners.
- Product verification and regulatory compliance activities.
- Transition from engineering prototypes to commercial production.
- Development of operational tools supporting device configuration, deployment, and connectivity monitoring.

<br>

### ![network](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\network.svg) System Diagrams

![alerta-home-iot-platform-overview](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\images\alerta-home-iot-platform-overview.png)



![alerta-home-iot-devices-summary](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\images\alerta-home-iot-devices-summary.png)





###  ![shield-check](C:\Users\jbere\Documents\Python\misc\repo-management\gh-repo-portfolio\repository-portfolio\assets\icons\shield-check.svg) Source Code and Intellectual Property

The Alerta Home platform is a proprietary commercial product developed by Justin Beres, Allazo Electronics, Inc., and Alerta Family, Inc.

The underlying embedded firmware, cloud middleware, software applications, and associated engineering documentation are maintained in private repositories. Proprietary source code, confidential implementation details, and commercially sensitive information are excluded. Company-owned materials are included only where authorized for public disclosure.


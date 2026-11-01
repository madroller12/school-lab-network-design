# Classroom Network Design & 3D Interactive Planner

A web-based interactive project featuring a 3D structural model and network infrastructure layout for a computer system engineering laboratory. Developed as an academic project for the Systems and Networks course.

## Overview

This application showcases the physical and logical network architecture for a high-school computer laboratory. It includes an embedded interactive 3D environment, technical documentation regarding cabling infrastructure, Cisco Packet Tracer network simulation topologies, and an initial hardware deployment budget estimate.

## Key Features

- **Interactive 3D Classroom View:** Embedded HomeByMe 3D model allowing 360-degree exploration of the computer lab environment.
- **Network Cabling Analysis:** Detailed overview of Ethernet (Cat 5e/Cat 6), HDMI, and power cable distribution.
- **Network Architecture Specifications:** Segmentation guidelines including VLAN partitioning, Cisco Layer 2/3 switching, and wireless access points.
- **Budgeting & Cost Estimation:** Detailed cost breakdown table for hardware deployment and room infrastructure.
- **Responsive Layout:** CSS-based UI designed for clean navigation across different screen resolutions.

## Tech Stack

- **HTML5:** Semantic markup structure (`header`, `nav`, `main`, `section`, `table`, `footer`).
- **CSS3:** Custom styles, flexbox layout positioning, and responsive container styling.
- **Embedded Web APIs:** iFrame integration for 3D model visualization.

## Setup and Local Execution
- Clone or download the repository.
- Open index.html in any web browser with an active internet connection (required to render the embedded 3D model iframe).

## Project Structure

```text
├── css/
│   └── styles.css          # Centralized global stylesheet
├── img/
│   ├── AulaPT.jpg          # Cisco Packet Tracer network topology screenshot
│   └── cabbelaggio.png     # Wiring and cabling diagram
├── pages/
│   ├── cables.html         # Network cabling & architecture breakdown
│   ├── conclusions.html    # Final project summary & evaluation
│   ├── contatti.html       # Development team contacts
│   └── preventivo.html     # Infrastructure cost estimation table
├── index.html              # Main landing page with 3D planner view
└── README.md               # Project documentation
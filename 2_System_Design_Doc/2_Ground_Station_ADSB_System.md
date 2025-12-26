# Implement Ground Station ADS-B Controller Function for Aviation Cyber Range

**Project Design Purpose** : The primary objective of this project is to simulate parts of the core functional components of an aviation ADS-B (Automatic Dependent Surveillance–Broadcast) system within the [Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range System](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) (version : `v_0.2.2`). Rather than replicating a full operational ADS-B infrastructure, the project focuses on modeling the airport ADS-B ground station’s antenna and controller's function to support the training, experimentation, and security-oriented analysis.

This article is organized into three main sections:

- **Background Information about ADS-B** : A concise overview of the ADS-B system and the specific functions simulated within the aviation cyber range system.
- **Ground Station ADS-B Controller Design** : The architecture and communication logic of the simulated ground station ADS-B controller and the interaction with other components in the cyber range. 
- **User Interface of ADS-B Information** :  The design and visualization of surveillance data as presented on the tower’s HMI ATC panel.

**Important** : The real ADS-B is significantly more complex than the implementation presented in this project. Within this cyber range, we distill the essential system behaviors, communication logic, Human–Machine Interaction (HMI), and cybersecurity scenarios without the overhead of full avionics fidelity (this is **NOT** a 1:1 emulation).

![](img/logo_mid.png)

```python
# Author:      Yuancheng Liu
# Created:     2025/12/20
# Version:     v_0.2.3
# Copyright:   Copyright (c) 2025 Liu Yuancheng
# License:     GNU General Public License V3
```

**Table of Contents**

[TOC]

------

### Introduction

The **Automatic Dependent Surveillance–Broadcast (ADS-B)** system represents a cornerstone of modern air traffic surveillance. Unlike traditional secondary surveillance radar (SSR), which relies on ground-based interrogation, ADS-B is automatic (requiring no external stimulus), dependent on high-precision Global Navigation Satellite System (GNSS) data for positioning, and broadcast-based. This architecture allows aircraft to periodically transmit their state vector—including identity, altitude, velocity, and precise coordinates—to both ground stations and other nearby aircraft, creating a shared, real-time tactical picture of the airspace.

In the development [Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range System](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc), simulating the function of the ADS-B is also critical request. As illustrated in the diagram below, the cyber range specifically simulates the Ground Station Segment (highlight in the red rectangle) of the broader ADS-B ecosystem.

![](2_Ground_Station_ADSB_System/s_04.png)

```
Orignal image source link : https://www.sportys.com/blog/ads-b-101-what-you-need-know/?srsltid=AfmBOorXll9byFukKBcTwg5EilCH3MslsuXFGzUCiaYz9Hbk3wRUY4Kb
```

The simulated ground station automatically receives ADS-B messages broadcast by cyber range cyber range aircraft simulator operating in the airport’s surrounding airspace. These data are decoded and processed by the ground station controller to extract mission-critical surveillance information/message. This data is then visualized on a airport tower ATC Human-Machine Interface (HMI) with a radar-style Air Traffic Control (ATC) display. This setup allows cyber range users to interact with realistic air traffic flows and analyze the integrity of data exchange within a controlled, simulated environment.

In parallel, the project integrates airport weather and environmental sensor data into the ground station controller. The controller aggregates this information and broadcasts airport status and weather data back to nearby aircraft, reflecting the bidirectional information exchange commonly found in modern aviation communication systems. 

#### Technical Implementation Introduction 

The core logic of the **Ground Station ADS-B Controller** is implemented using the project [Python Virtual IEC 62541 OPC-UA-TCP PLC Simulator](https://www.linkedin.com/pulse/python-virtual-plc-simulator-iec-62541-opc-ua-tcp-protocol-liu-pm1pc). In this implementation, the OPC UA protocol is used to simulate the communication channel between the ADS-B ground station controller and the airport tower **ATC HMI**, reflecting how modern airport subsystems exchange operational data through standardized industrial protocols. This approach allows the ADS-B controller logic to be treated as an OT component rather than a purely IT application.

For **airport weather data acquisition**, the system integrates live meteorological information by querying the Google Weather API based on the airport’s configured geographic location (city). The retrieved weather parameters—such as wind conditions, visibility, and temperature—are normalized and injected into the ground station controller as sensor inputs, emulating data streams typically produced by airport weather radars and environmental monitoring systems.

The tower ATC control HMI is implemented by following the visual and interaction design introduced in the **[Retro-ADSB-Radar](https://github.com/nicespoon/retro-adsb-radar)** project. The interface presents both received aircraft ADS-B messages and broadcast airport information using a combined list-based view and a radar-style Air Traffic Control (ATC) display, as shown in Figure below. This design provides operators with intuitive situational awareness while remaining lightweight and suitable for cyber range deployment.

![](2_Ground_Station_ADSB_System/s_05.png)

These implementation choices ensure that the aviation cyber range simulates not only ADS-B message exchange, but also the **underlying Industrial Control Systems (ICS) and Operational Technology (OT) communication patterns** that modern airports rely on. This layered design makes the platform well suited for training, system behavior analysis, and aviation-focused cybersecurity experimentation.



------


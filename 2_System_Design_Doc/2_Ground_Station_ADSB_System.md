# Implement Ground Station ADS-B Controller Function for Aviation Cyber Range

**Project Design Purpose** : This project aims to simulate the key functional components of an aviation ADS-B ( Automatic Dependent Surveillance–Broadcast ) system within the [Mini OT Aviation CAT-II Airport Runway Lights Management Simulation System](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) (version : `v_0.2.2`). Rather than replicating a full operational ADS-B infrastructure, the project focuses on modeling the airport ADS-B ground station’s antenna and controller's function to support the training, experimentation, and security-oriented analysis.

This article is structured into three main sections:

- **Background Information about ADS-B** : A concise overview of the ADS-B system and the specific functions simulated within the aviation cyber range.
- **Ground Station ADS-B Controller Design** : The architecture and communication logic of the simulated ground station ADS-B controller and the interaction with other components in the cyber range. 
- **User Interface of ADS-B Information** : The design and presentation of ADS-B surveillance data on the tower HMI ATC panel.

**Important** : The real ADS-B is significantly more complex than the what I implement in the simulation system, in the cyber range we will distill (**NOT** 1:1 emulate) the main idea of system behavior, communication logic, human–machine interaction, and cybersecurity scenarios without the overhead of full avionics fidelity.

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

The Automatic Dependent Surveillance–Broadcast (ADS-B) is a modern air traffic surveillance technology that enables aircraft to periodically broadcast their precise position, velocity, altitude, and identification using onboard GNSS (Global Navigation Satellite System) data. Unlike traditional radar, ADS-B is *automatic* (no interrogation required), *dependent* on satellite navigation, and *broadcast-based*, allowing multiple receivers to use the same transmission simultaneously.













The simulated ground station automatically receives ADS-B messages broadcast by aircraft operating in the airport’s surrounding airspace. These messages are decoded and processed by the ground station controller, and the resulting aircraft surveillance information—such as position, altitude, speed, and identification—is visualized on the **tower control HMI**, using a radar-style ATC display. This enables cyber range users to observe air traffic behavior and ground–air data flows in a manner consistent with real-world ATC operations



This project aims to simulate part of the function for the aviation ADS-B (Automatic Dependent Surveillance-Broadcast) system in the airport cyber range system. It will focused on simulate the airport's ground station's ADS-B antenna and controller to auto receive the planes' ADS-B information then show the information in the tower's control HMI's radar display panel and also collect all the airport weather sensor's data then broadcast the airport's information with the weather data to the airplane around.

This article will include 3 main sections: 

- Background information about ADS-B : A short introduction about the ADS-B system and the function I will simulate in the aviation cyber range system. 
- Ground station ADS-B Controller design : the design of the ground station ADS-B controller and the communication link in the ADS-B system
- The user interface of the ADS-B information: introduce the ADS-B display UI on the tower HMI ATC panel  

Important : the real ADS-B is much more complex, in the cyber range we will distill (**NOT** 1:1 emulate) a few OT processes from the real world and use digital constructs to represent them. 
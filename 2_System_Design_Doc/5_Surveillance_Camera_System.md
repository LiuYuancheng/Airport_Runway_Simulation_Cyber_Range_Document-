# Implement Virtual Surveillance IP Camera System (SICS) in Aviation Airport Runway Cyber Twin

**Project Design Purpose** : The primary objective of this project is to  design and implement a virtual **Surveillance IP Camera System (SICS)** that simulates the core functional components of an airport runway surveillance environment within the within the [Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) (version : `v_0.2.2`). This virtual SICS provides a  **fully software-defined representation** of a runway surveillance system without any specific hardware. It models the essential visual monitoring capabilities commonly found in airport OT–IT integrated environments such as IP-based surveillance cameras, Air Traffic Control (ATC) tower monitoring dashboard, Video storage and retrieval systems. 

This article is structured into three main sections:

- **Introduction to Runway Virtual SICS** : A overview of the Surveillance IP Camera System, including its architecture, background, and operational role within the airport runway cyber twin environment.
- **Runway Virtual SICS Design** : A detailed description of the system architecture, individual components, network configuration, communication protocols, and data flow and storage mechanisms.
- **Use Cases and System Configuration** : Demonstration of the monitoring dashboard UI, practical usage scenarios, and step-by-step configuration of the virtual SICS within the aviation cyber range.

**Important** :The real-world Surveillance IP Camera System deployed in airport environments is significantly more complex and involves highly specialized, safety-critical infrastructure. This project does not aim to provide a 1:1 digital twin replication. Instead, it delivers a purpose-driven cyber twin abstraction that captures the essential operational and security-relevant characteristics of the system, enabling effective use in training, research, and cybersecurity exercises.

![](img/logo_mid.png)

```python
# Author:      Yuancheng Liu
# Created:     2026/04/12
# Version:     v_0.1.1
# Copyright:   Copyright (c) 2026 Liu Yuancheng
# License:     GNU General Public License V3
```

**Table of Contents**

[TOC]

------

### 1. Project Introduction

This project is part of the accessory IT–OT sub-systems (focus more on OT domain) within the [Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc). It aims to simulate a daytime IP camera–based visual surveillance system deployed around the main runway, supporting airport ground operations and enhancing situational awareness for Air Traffic Control (ATC) monitoring and decision-making. The Image show below shows the usage of the SICS in the cyber exercise:

![](5_Surveillance_Camera_System/s_02.png)

As a sub system of fully software based cyber twin , there are several problem need to solve such as: 

- How to generate the camera video source based on the simulated physical word scenario. 
- How to make the camera looks nearly as a real one when red team attack it during the cyber exeise. 
- How to sychcronize the time and interaction between the camera view and other components in the cyber twin.

For solving some of the problem,  I develop the [Python Virtual Motion-JPEG Camera Simulator](https://www.linkedin.com/pulse/python-virtual-motion-jpeg-camera-simulation-system-yuancheng-liu-xff7c) module to implement virtual camera to full fill the special request of the cyber exercise.

#### 1.1 Abstract and Background 

The **Runway Surveillance IP Camera System (SICS)** is a critical component of modern airport infrastructure, providing real-time visual monitoring to support safe and efficient airside operations. The system needs to provide high levels of visibility, reliability, and coordination  to ensure safety under both normal and adverse conditions and enables continuous observation of runway conditions, aircraft movements, and ground activities, enhancing situational awareness for operators in the Air Traffic Control (ATC) tower and airport operation centers.

A typical SICS consists of several interconnected components across the **Operational Technology (OT)** and **Information Technology (IT)** domains, including:

- **IP Cameras (fixed, PTZ, thermal)** deployed along the runway and taxiways
- **Communication networks** for real-time video transmission
- **Video Management Systems (VMS)** for centralized control, visualization and analytics
- **Storage systems** for recording and playback of surveillance data
- **Operator interfaces (HMI)** located in ATC towers or control rooms for live monitoring and decision-making

This article introduces a **virtualized implementation of SICS** within an aviation cyber range, focusing on the core functional components, system architecture, and data flow across OT and IT environments. By abstracting key elements such as IP cameras, video management systems, and storage services, the project provides a practical platform for **cybersecurity training, system analysis, and attack simulation**, while maintaining alignment with real-world operational concepts.

#### 1.2 IEC 62264 System Architecture 

As part of the cyber range the main 5 components introduced in the the SICS background section are highlighted in the cyber twins 4 layer IEC 62264 architecture diagram as shown below:

![](5_Surveillance_Camera_System/s_03.png)

[1] Fixed Cameras Video Generator : Set in the physical item level(layer0) generate the simulated video based on the plane and other components in the physical world simulator. 

[2] Camera Simulator: set in the OT controller level (layer1) and connect to the OT network, covert the simulate video to Monition-JPEG stream and send to the tower Video Management Systems. 

[3] Video Management Systems:  set in the airport tower Lan(layer2) control the camera setting and collect video from different camera simulators then combine them. 

[4] Two Camera Monitor dashboard: set in the airport tower Lan(layer2), a Dashboard to show all the camera's video and analysis result in one screen for ATC officer to check. 

[5] Storage systems : Set in the operation managment Zone level (layer3) with a historian data base server to record all the camera's videos a compressed files.
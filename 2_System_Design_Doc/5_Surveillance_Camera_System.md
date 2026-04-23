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

This project is part (one of the four main OT sub-system) of the accessory IT–OT sub-systems (focus more on OT domain) within the [Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) as shown in the below diagram. Within the cyber range, the Runway Surveillance IP Camera System (SICS) acts as a key subsystem that provides real-time visual feedback of runway activities, including aircraft movement and ground operations.

![](5_Surveillance_Camera_System//s_01.png)

It aims to simulate a daytime IP camera–based visual surveillance system deployed around the main runway, supporting airport ground operations and enhancing situational awareness for Air Traffic Control (ATC) monitoring and decision-making. The Image show below shows the usage of the SICS in the cyber exercise:

![](5_Surveillance_Camera_System/s_02.png)

The system I developed will focus on the core functional components, system architecture, and data flow across OT and IT environments. By abstracting key elements such as IP cameras, video management systems, and storage services, the project provides a practical platform for: Cybersecurity training, System behavior analysis and Attack and defense simulation

#### 1.1 Abstract and Background

The Runway Surveillance IP Camera System (SICS) is a critical component of modern airport infrastructure, providing real-time visual monitoring to support safe and efficient airside operations. The system must deliver high levels of visibility, reliability, and coordination under both normal and adverse conditions. It enables continuous observation of runway conditions, aircraft movements, and ground activities, thereby enhancing situational awareness for operators in the Air Traffic Control (ATC) tower and airport operations centers.

A typical SICS consists of several interconnected components across both **Operational Technology (OT)** and **Information Technology (IT)** domains, including:

- **IP Cameras (fixed, PTZ, thermal)** deployed along runways and taxiways
- **Communication networks** enabling real-time video transmission
- **Video Management Systems (VMS)** for centralized control, visualization, and analytics
- **Storage systems** for recording and playback of surveillance data
- **Operator interfaces (HMI)** located in ATC towers or control rooms

#### 1.2 Problem State Identification 

As part of a software-defined aviation cyber twin, the implementation of SICS introduces several technical challenges need to be solved:

- **Realistic video generation** : How to generate camera video streams that accurately reflect the simulated physical world (e.g., aircraft movement, runway status).
- **System realism under adversarial conditions** : How to ensure the virtual cameras behave similarly to real devices when subjected to red team activities (e.g., spoofing, scanning, or exploitation).
- **Time synchronization and interaction consistency** : How to synchronize video streams and system states with other cyber twin components (e.g., runway lighting systems, control signals, and events).

#### 1.3 Technical Stack State 

To address these challenges, a **Python-based virtual camera module** was developed: [Python Virtual Motion-JPEG Camera Simulator](https://www.linkedin.com/pulse/python-virtual-motion-jpeg-camera-simulation-system-yuancheng-liu-xff7c). This module enables the generation of **realistic Motion-JPEG video streams** from simulated environments, allowing the virtual cameras to:

- Mimic real IP camera behavior at the protocol level
- Integrate into OT networks (blue team) and the airport cyber range physical world simulator module.
- Support cybersecurity exercises with realistic attack surfaces with the customized vulnerability configuration.



------

### 2. IEC-62264 System Architecture 

Within the cyber range, the SICS is mapped onto a four-layer architecture based on IEC 62264 industry system design structure standard. The five main components introduced earlier are distributed across these layers as follows diagram: 

![](5_Surveillance_Camera_System/s_03.png)

**[1] Fixed Cameras Video Generator (Layer 0 – Physical Process Level)**

This component represents the physical layer of the system. It generates simulated video streams based on the state of the components in the cyber twin's physical world simulator module such as the aircraft movement, refueling progress and some other runway activities.

**[2] Motion-JPEG Camera Simulator (Layer 1 – OT Control Level)**

Connected to the OT-SCADA network, this component converts simulated video signal into Motion-JPEG video streams and emulates the behavior of real IP cameras. It serves as the interface between the physical world simulation and airport tower room monitoring system.

**[3] Video Management System (Layer 2 – Supervisory Control Level)**

Deployed within the airport tower room internal LAN (workstation), the VMS is responsible for:

- Managing IP cameras' configurations and aggregating video streams from multiple sources. 
- Providing centralized raw camera motion-JPEG stream processing, monitoring and control.

**[4] Camera Monitoring Dashboard (Layer 2 – Supervisory Control Level)**

This dashboard provides a unified monitoring Human–Machine Interface (HMI) for ATC operators. It displays live video feeds and associated analytics, enabling real-time monitoring and decision-making.

**[5] Storage System (Layer 3 – Operations Management Level)**

Located in the operations management zone, this component includes a historian database server responsible for:

- Recording surveillance videos.
- Managing compressed video storage
- Supporting playback and forensic analysis



------

### 3. System Design

The system includes 3 different camera setup simulation modules in the runway take off area, runway landing area and the taxi way refueling area in the cyber range, one tower room surveillance dashboard module and one historian data archive module. The system workflow diagram is shown below with four main module:

![](5_Surveillance_Camera_System/s_04.png)

- **Physical World CAM Lens Simulators** : Track the plane position in the physical world simulator and generate the related image index information and fill in the camera simulator module.
- **IP Camera Simulator**: 3 VM to simulate the IP camera with the local image data base to covert the current image idx to real motion-JPEG video stream. 
- **Tower Room Camera manager module** : Periodic fetch motion-JPEG from different cameras, re-size the image display on the monitor dashboard and save the combined image in local and provide the FTP server.
- **Historian data archive module** : Periodic use FTP client to fetch the image data from the camera monitor workstation and compressed the image based on hour and save the data in historian data base.

#### 3.1 Design of Physical World CAM Lens Simulator

In the physical world simulator we plant 3 camera at runway take off area, landing area and the taxi-way refueling area as shown in the below image. The Physical World Camera Lens Simulator includes 3 module: Airport Planes Ground Position Tracker, Camera Lens Simulation and the Camera Image Index Data Manger. 

![](5_Surveillance_Camera_System/s_05.png)

**3.1.1 Plane Position Tracker to View Frame**

For each camera lens view range, we will add one plane tracker module, the tracker will keep monitoring the position of every plane, if plane enter the view range, based on the current plane position and the plane state (baggage loading, plane refueling), the simulated lens view will generate the related image "Frame" which matching to the current plane position and state, such as the below take off view generating example below:

![](5_Surveillance_Camera_System/s_07.png)

**3.1.2 Camera Lens Simulation**

Each camera lens include a camera allocated a position in the physical world simulated (camera icon) and the lens view range (two dash line from the camera icon). When the user clicked the "Camera Icon", the related lens'  "simulated view" window will pop-up as shown below, we use several gif image to simulate the "real view" from the lens direction aim to the related area of the airport. 

![](5_Surveillance_Camera_System/s_06.png)

**3.1.3 Camera Image Index Data Manger**

The Camera Image Index Data manager is part of the data manager module which will be the interface for the communication between cyber range physical world simulator and the IP camera simulator module. The module will have one UDP server to handling multiple camera module's connection so we can setup multiple cameras to aim the same view area in the future implementation.  It will convert the convert lens frame to the image index which need to "captured" by the camera (The image are saved in the related camera VM), then user UDP to send to the related camera module. 



#### 3.2 Design of the IP Camera Simulator

To linked to the 3 different Cam Lens, I use the [Python_Virtual_Motion-JPEG_Camera_Simulator](https://github.com/LiuYuancheng/Python_Virtual_MotionJPEG_Camera) module to create 3 camera running on 3 different VM. Each IP Camera Simulator includes four main part: 

**Physical world connector** : 

Periodically connect to the physical world simulator module to fetch the current camera image index matching information. 

**Image Frame Data Base** :  Each camera will have one image file data base with every frame include the plane in the camera view or not in the camera view. Each image has its index to matching with the current camera view scenario. The image data base of take off camera is used as an example shown below: 

![](5_Surveillance_Camera_System/s_08.png)

**Image Controller Module**: 

The main controller module to take the image index and find the related frame then combine the frame to a motion-JPEG video stream. 

**Flask Camera Host Module** : 

A management web application that mimics Axis-style camera pages. It exposes camera configuration, stream endpoints, user controls, and logs — making the simulator usable both as a realistic test camera and as a convincing honeypot UI. 

#### 3.3 Design of Tower Room SICS Manager

In the airport control room, the will be 2 main screen for the ATC operator as shown below. The 

![](5_Surveillance_Camera_System/s_09.png)

The Tower Room SICS Manager will have a 3 main section : 

The Motion-JPEG video stream feather to get the video stream from 3 different camera and the tower HMI information panel. So the information such as radar, camera, ADS-B information, weather information, VHF record are all shown in the same dashboard with the same time stamp. 



Then the "Multi-Camera View Monitor Dashboard" aggregates multiple virtual camera streams into one unified monitoring interface. It fetches MJPEG video feeds through HTTP API calls and displays them in a configurable multi-view layout. The network topology and configuration of the camera simulators and the dashboard is shown below:

The display dashboard feature includes:

- Configurable grid layout 2x2  for custom display setups.
- Adjustable stream FPS and resolution for performance tuning.
- Allows multiple dashboards to subscribe to the same camera stream

The dashboard view will be saved in the record folder as one image every 0.3 second, then the SICS Manager will start a FTP server use the [Python FTP](https://github.com/LiuYuancheng/Python_FTP_Server_and_Client) module to upload the combined image to the historian data server. 



#### 3.4 Design of Video Archive Server

The Video Archive Server design is very simple with 2 main part:

The Video Archive server will set in Operations Management Level network, it will use FTP to fetch the combined image from the dashboard server periodically, then provide the image to other service program in higher level network. 

Every one hour, the combined image will be Zipped as one file and save in the historian database for archiving.  




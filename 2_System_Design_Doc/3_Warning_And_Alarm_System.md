# Design of Warning, Alarm and Fault Alert System of Aviation Cyber Range

**Project Design Purpose** : This article will introduce the detailed design methodology and functional objectives for implementing the Warning, Alarm, and Fault Alert System within the [Mini OT Aviation CAT-II Airport Runway Lights Management Simulation System](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) (v_0.2.2). This subsystem plays a crucial role in supporting cyber range training focused on airport operational technology (OT) safety, reliability, and cybersecurity awareness.

This design document introduces the following three core development areas:

- **Alert Logic and Scenario Simulation** : Detailed design of programmable conditions to trigger warnings, alarms, and fault alerts within the aviation cyber twin.
- **User Interface Indicators and Animation Effects** : Visual representation of alarm states in both the physical world simulator and tower Human-Machine Interface (HMI), ensuring intuitive, operationally realistic feedback.
- **PLC Setup for Automated Fault Detection** : Development of control logic that continuously monitors simulated components to detect electrical faults and initiate appropriate alert responses.

![](img/logo_mid.png)

```python
# Author:      Yuancheng Liu
# Created:     2025/11/25
# Version:     v_0.2.2
# Copyright:   Copyright (c) 2025 Liu Yuancheng
# License:     GNU General Public License V3
```

**Table of Contents**

[TOC]

------

### Introduction

Modern airports rely on highly sophisticated Runway Light Warning and Fault Alert Systems to ensure safe aircraft operations during takeoff, landing, taxiing, and emergency scenarios. In real-world airport operations, runway lighting systems are essential for aircraft navigation, especially under low-visibility conditions. Any operational anomaly—whether a lighting failure, electrical disturbance, or unauthorized control action—poses significant safety risk. Therefore, runway control towers rely on comprehensive alerting mechanisms to monitor system health and guide safe decision-making.

To accurately replicate this operational environment, the aviation cyber range includes a virtualized runway lighting management platform capable of generating realistic warning and alarm scenarios for both **tower operators** and **maintenance engineers**:

- **Warning and Alarm Simulation for Operational Control** : Tower ATC officers require timely alerts to manage aircraft traffic safely. The system simulates visual and audible alarms triggered by abnormal states, such as runway stop bar failures or reduced lighting intensity.
- **Fault Detection and Alert Mechanism for Engineering Response** : Maintenance personnel rely on fault diagnostics to identify root causes. The simulation incorporates electrical-based failure detection—such as power loss, cable faults, and component malfunctions—to support troubleshooting exercises.

The aviation runway simulation cyber twin system typically categorizes alerts into **warnings**, **alarms**, and **fault notifications**, each representing a different level of operational impact. The system provides 11 types of runway warning, 18 types of runway alarm, 4 type of aircraft alert for simulating different abnormal scenarios (As shown below). 

![](3_Warning_And_Alarm_Img/s_03.png)

**General Warning Notifications** indicate conditions that require ATCO attention but do not immediately compromise safety. These may include reduced brightness levels, minor degradation in lamp output, or early-stage power fluctuations.

**Alarm Scenarios** are triggered when critical runway lighting elements are malfunctioning or become unavailable. Examples include loss of stop bar control, complete power off for approach lighting, or sudden blackout of runway edge lights. Alarms demand immediate corrective action and may require closing the runway until the issue is resolved.

**Fault Alerts** provide detailed diagnostic information about electrical, communication, or equipment-level failures. These may include transformer faults, cable insulation breakdown or unresponsive remote control modules. Fault alerts are essential for maintenance teams to quickly isolate the defective component and restore full functionality.



------

### Warning and the Alarm Trigger Function

The system provides 11 types of runway warning, 18 types of runway alarm, 4 types of aircraft alert for simulating different abnormal scenarios. This section will introduce the detail of the all the warning and the alarm triggered condition. 







Runway Edge Light Power Off






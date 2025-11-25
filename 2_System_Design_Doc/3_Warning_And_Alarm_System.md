# Design of Warning, Alarm and Fault Alert System of Aviation Cyber Range

This document will introduce the detailed design of the runway tower control warning and alarm feature and the system operation fault detection and alert generation feature in the [**Mini OT Aviation CAT-II Airport Runway Lights Management Simulation System**](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) (v_0.2.1). The warning and alarm is very important for the tower operator to do the runway aircraft traffic control and the  system fault detection and alert generation function is the most important for the maintenance engineer.  The cyber range will simulate part of the warning alarm and alert system/scenario for the cyber exercise and training, today I will introduce three main section: 

- The detail design logic of simulating different raising the warning alarm and fault alert in the aviation cyber twin. 
- The UI effect and animation to represent the alarm and warning situation in the cyber twin's physical simulator and tower HMI. 
- The design of the PLC ladder logic for auto detect the simulated components' fault (electrical) scenario.  

![](img/logo_mid.png)

```python
# Author:      Yuancheng Liu
# Created:     2025/11/25
# Version:     v_0.2.2
# Copyright:   Copyright (c) 2025 Liu Yuancheng
```

**Table of Contents**

[TOC]

------

### Introduction

The warning and alarm is very important for the tower operator to do the runway aircraft traffic control and the  system fault detection and alert generation function is the most important for the maintenance engineer. 
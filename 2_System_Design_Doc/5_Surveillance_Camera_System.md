# Implement Virtual Surveillance IP Camera System (SICS) in Aviation Airport Runway Cyber Twin

**Project Design Purpose** : The primary objective of this project is to simulate parts of the core functional components of a runway Surveillance IP Camera System(SICS) within the [Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc) (version : `v_0.2.2`). The Virtual IP Camera System is a fully digital simulation without any specific hardware can cover the general visual surveillance components in airport OT and IT environment such as the IP camera, ATC-Tower monitor, video storage data base. 

This article is organized into three main sections:

- Introduction of runway virtual SICS:  A concise overview of the system with the general structure,  background information and main functions/roles for the system in airport runway cyber twin.
- Runway virtual SICS Design: The detailed design of system architecture,  each components , the network configuration, protocol usage and data flow & storage. 
- Use case and configuration of the SICS: the user interface of the monitor dashboard, usage example and configuration steps for the virtual runway SICS in the aviation cyber twin.

**Important** : The real Surveillance IP Camera System in airport is significantly more complex than the implementation shown in this project. Within this cyber twin, we distill (this is **NOT** a 1:1 emulation as the digital twin) the essential system behaviors, logic, Human–Machine Interface(HMI) for supporting the OT training, experimentation, and security-oriented analysis usage.

![](img/logo_mid.png)

```python
# Author:      Yuancheng Liu
# Created:     2026/04/12
# Version:     v_0.1.1
# Copyright:   Copyright (c) 2026 Liu Yuancheng
# License:     GNU General Public License V3
```


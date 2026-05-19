# OT Attack Scenario for Aviation Runway Lights Management Simulation System

[TOC]

------

### OT Spoofing Attack Scenario 01 : Disrupt Plane Landing Progress

In this attack scenario, the attacker will try to inject false PLC command to one of the lights power control PLC and one indicator state control PLC. 

The OT attack targeted PLC is shown below: 

![](img/s_01.png)

Attacked Impacted Lights: 

- Runway-23 extension lights: Power Cut Off 
- Runway-23 ALS Approach Bar Light: Power Cut Off 
- Runway-23 Precision approach path indicator : Power Cut Off 
- Runway-23 Caution Zoom-02 : Caution state activated. 

When the attacker injected false data to the PLC `RW23-P-PLC` and `RW23-S-PLC` , In the physical world people will see the abnoral light state and related flashing alert as shown below: 

![](img/s_02.png)

The alert message is shown at the right side of each error as shown bleow:

![](img/s_03.png)

In the Tower control HMI the ATC operator can observe the light state abnormal from the light dashboard as shown below:

![](img/s_05.png)

Disruption of  Plane Landing Progress : When the plane try to land, the pilot find all the Approach Lighting System (ALS) are not visible and caution zoom activated means some thing wrong (such as incident) happened at the runway, so the pilot execute the landing cancel progress and do the emergency life up progress as shown below:

![](img/s_04.png)



------

### OT Spoofing Attack Scenario 02 : Delay Plane Takeoff Progress

In this attack scenario, the attacker will try to inject false PLC command to one of taxi indicator state control PLC to delay the plane take off progress 


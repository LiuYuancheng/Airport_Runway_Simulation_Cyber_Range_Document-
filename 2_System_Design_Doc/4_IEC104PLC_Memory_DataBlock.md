# Aviation Runway Cyber Range IEC104PLC Memory Point Setting

This document will introduce the 5 airport runway system IEC104 PLC's Memory Point configuration.

![](img/logo_mid.png)

**Table of Contents**

[TOC]

------

### Airport Critical Infra Control PLC 

- **VM Name** : air-ed-plc01-air
- **PLC IP Address**: 10.107.108.5
- **PLC type** : IEC104-PLC
- **PLC Station Index**: 11

#### Airport CI State Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP`

| Memory Point IOA | Point Type | Memory Point Val Type | Init Val | Physical Component ID           |
| ---------------- | ---------- | --------------------- | -------- | ------------------------------- |
| 01               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_Runway_Edge_Light           |
| 02               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_Beacon_Tower_Light          |
| 03               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_Takeoff_Hold_Indicator      |
| 04               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_Taxiway_Center_Indicator    |
| 05               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_Tower_Obstruction_Indicator |
| 06               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_VHF_Antenna_Power           |
| 07               | MP         | `c104.Type.M_SP_NA_1` | False    | [M]_Radar_Tower_Power           |
|                  |            |                       |          |                                 |

#### Airport CI Power Controller Memory Config

Auto Mode: `c104.Step.INVALID_0` , Manual Power OFF :  `c104.Step.LOWER` , Manual  Power ON : `c104.Step.HIGHER`, Changeable Point Type: `CP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val              | Physical Component ID           |
| ---------------- | ---------- | --------------------- | --------------------- | ------------------------------- |
| 11               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_Runway_Edge_Light           |
| 12               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_Beacon_Tower_Light          |
| 13               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_Takeoff_Hold_Indicator      |
| 14               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_Taxiway_Center_Indicator    |
| 15               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_Tower_Obstruction_Indicator |
| 16               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_VHF_Antenna_Power           |
| 17               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [M]_Radar_Tower_Power           |
|                  |            |                       |                       |                                 |



------

### Airport Runway W-12 Light Power Control PLC 

- **VM Name** : air-ed-plc02-air
- **PLC IP Address**: 10.107.108.6
- **PLC type** : IEC104-PLC
- **PLC Station Index**: 12

#### Airport Runway Light Power Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val | Physical Component ID    |
| ---------------- | ---------- | --------------------- | -------- | ------------------------ |
| 01               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Extend_Line_Light    |
| 02               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Approach_Bar_Light   |
| 03               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Threshold_Light      |
| 04               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Landing_ALS_PAPI     |
| 05               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Caution_Zone01_Light |
| 06               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Caution_Zone02_Light |
| 07               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Taxiway01_Clearance  |
| 08               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Taxiway02_Clearance  |

#### Airport Runway Light Power Controller Memory Config

Auto Mode: `c104.Step.INVALID_0` , Manual  Power OFF :  `c104.Step.LOWER` , Manual  Power ON : `c104.Step.HIGHER`, Changeable Point Type: `CP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val              | Physical Component ID    |
| ---------------- | ---------- | --------------------- | --------------------- | ------------------------ |
| 11               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Extend_Line_Light    |
| 12               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Approach_Bar_Light   |
| 13               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Threshold_Light      |
| 14               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Landing_ALS_PAPI     |
| 15               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Caution_Zone01_Light |
| 16               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Caution_Zone02_Light |
| 17               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Taxiway01_Clearance  |
| 18               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Taxiway02_Clearance  |



------

### Airport Runway E-23 Light Power Control PLC 

- **VM Name** : air-ed-plc03-air
- **PLC IP Address**: 10.107.108.7
- **PLC type** : IEC104-PLC
- **PLC Station Index**: 13

#### Airport Runway Light Power Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val | Physical Component ID    |
| ---------------- | ---------- | --------------------- | -------- | ------------------------ |
| 01               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Extend_Line_Light    |
| 02               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Approach_Bar_Light   |
| 03               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Threshold_Light      |
| 04               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Landing_ALS_PAPI     |
| 05               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Caution_Zone01_Light |
| 06               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Caution_Zone02_Light |
| 07               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Taxiway01_Clearance  |
| 08               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Taxiway02_Clearance  |

#### Airport Runway Light Power Controller Memory Config

Auto Mode: `c104.Step.INVALID_0` , Manual  Power OFF :  `c104.Step.LOWER` , Manual  Power ON : `c104.Step.HIGHER`, Changeable Point Type: `CP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val              | Physical Component ID    |
| ---------------- | ---------- | --------------------- | --------------------- | ------------------------ |
| 11               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Extend_Line_Light    |
| 12               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Approach_Bar_Light   |
| 13               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Threshold_Light      |
| 14               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Landing_ALS_PAPI     |
| 15               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Caution_Zone01_Light |
| 16               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Caution_Zone02_Light |
| 17               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Taxiway01_Clearance  |
| 18               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Taxiway02_Clearance  |



------

### Airport Runway W-12 Light State Control PLC 

- **VM Name** : air-ed-plc04-air
- **PLC IP Address**: 10.107.108.8
- **PLC type** : IEC104-PLC
- **PLC Station Index**: 14

#### Airport Runway Light State Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val | Physical Component ID    |
| ---------------- | ---------- | --------------------- | -------- | ------------------------ |
| 01               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Extend_Line_Light    |
| 02               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Approach_Bar_Light   |
| 03               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Threshold_Light      |
| 04               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Landing_ALS_PAPI     |
| 05               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Caution_Zone01_Light |
| 06               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Caution_Zone02_Light |
| 07               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Taxiway01_Clearance  |
| 08               | MP         | `c104.Type.M_SP_NA_1` | False    | [W]_Taxiway02_Clearance  |

#### Airport Runway Light State Controller Memory Config

Auto Mode: `c104.Step.INVALID_0` , Manual  Power OFF :  `c104.Step.LOWER` , Manual  Power ON : `c104.Step.HIGHER`, Changeable Point Type: `CP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val              | Physical Component ID    |
| ---------------- | ---------- | --------------------- | --------------------- | ------------------------ |
| 11               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Extend_Line_Light    |
| 12               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Approach_Bar_Light   |
| 13               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Threshold_Light      |
| 14               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Landing_ALS_PAPI     |
| 15               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Caution_Zone01_Light |
| 16               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Caution_Zone02_Light |
| 17               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Taxiway01_Clearance  |
| 18               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [W]_Taxiway02_Clearance  |



------

### Airport Runway E-23 Light State Control PLC 

- **VM Name** : air-ed-plc05-air
- **PLC IP Address**: 10.107.108.9
- **PLC type** : IEC104-PLC
- **PLC Station Index**: 15

#### Airport Runway Light State Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val | Physical Component ID    |
| ---------------- | ---------- | --------------------- | -------- | ------------------------ |
| 01               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Extend_Line_Light    |
| 02               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Approach_Bar_Light   |
| 03               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Threshold_Light      |
| 04               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Landing_ALS_PAPI     |
| 05               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Caution_Zone01_Light |
| 06               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Caution_Zone02_Light |
| 07               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Taxiway01_Clearance  |
| 08               | MP         | `c104.Type.M_SP_NA_1` | False    | [E]_Taxiway02_Clearance  |

#### Airport Runway Light State Controller Memory Config

Auto Mode: `c104.Step.INVALID_0` , Manual  Power OFF :  `c104.Step.LOWER` , Manual  Power ON : `c104.Step.HIGHER`, Changeable Point Type: `CP`

| Memory Point IOA | Point Type | Memory Point Type     | Init Val              | Physical Component ID    |
| ---------------- | ---------- | --------------------- | --------------------- | ------------------------ |
| 11               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Extend_Line_Light    |
| 12               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Approach_Bar_Light   |
| 13               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Threshold_Light      |
| 14               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Landing_ALS_PAPI     |
| 15               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Caution_Zone01_Light |
| 16               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Caution_Zone02_Light |
| 17               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Taxiway01_Clearance  |
| 18               | CP         | `c104.Type.C_RC_TA_1` | `c104.Step.INVALID_0` | [E]_Taxiway02_Clearance  |



------

> last edit by LiuYuancheng (liu_yuan_cheng@hotmail.com) by 14/09/2025 if you have any problem, please send me a message. 
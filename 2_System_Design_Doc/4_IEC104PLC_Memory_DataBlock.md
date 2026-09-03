# Aviation Runway Cyber Range IEC104PLC Memory Point Setting

This document will introduce the five airport runway system IEC104 PLC(s) Memory Point configuration and one ADS-B ground station OPC-UA_TCP receiver's memory name space and object. 

![](img/logo_mid.png)

- **Airport Critical Infra Control PLC (IEC104)** : The PLC Simulation VM used to monitor and control all the critical Infra components in the airport area.
- **Airport Runway W-12 Light Power Control PLC (IEC104)** : The PLC Simulation VM used to monitor and control all the power supply for the lights allocated at the West-12 runway area.
- **Airport Runway E-23 Light Power Control PLC (IEC104)** : The PLC Simulation VM used to monitor and control all the power supply for the lights allocated at the East-23 runway area.  
- **Airport Runway W-12 Light State Control PLC (IEC104)** : The PLC Simulation VM used to monitor and control all the lights state allocated at the East-23 runway area.  
- **Airport Runway E-23 Light State Control PLC (IEC104)** : The PLC Simulation VM used to monitor and control all the lights state allocated at the East-23 runway area.  
- **Airport ADS-B Ground Station Receiver PLC (OPC-UA_TCP)** : The PLC Simulation VM used to receive and covert the ADS-B data generate from the ADS-B ground receiver.

```python
# Author:      Yuancheng Liu
# Created:     2026/08/29
# Version:     v_0.1.1
```

**Table of Contents**

[TOC]

------

### 1. Airport Critical Infra Control PLC 

The PLC Simulation VM used to monitor and control all the critical Infra components in the airport area.

- **VM Name** : air-ed-plc01-air
- **PLC IP Address** : 10.107.108.5 (IP address will be change based on the cyber exercise green team's configuration)
- **PLC Com OT protocol type** : IEC104-PLC (port : 2404)
- **PLC Station Index** : 11

#### 1.1 Airport CI State Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type : `MP` (read only)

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

#### 1.2 Airport CI Power Controller Memory Config

Auto Mode : `c104.Step.INVALID_0` , Manual Power OFF :  `c104.Step.LOWER` , Manual  Power ON : `c104.Step.HIGHER`, Changeable Point Type: `CP`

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

### 2. Airport Runway W-12 Light Power Control PLC 

The PLC Simulation VM used to monitor and control all the power supply for the lights allocated at the West-12 runway area.  

- **VM Name** : air-ed-plc02-air
- **PLC IP Address** : 10.107.108.6 (IP address will be change based on the cyber exercise green team's configuration)
- **PLC Com OT protocol type** : IEC104-PLC (port : 2404)
- **PLC Station Index** : 12

#### 2.1 Airport Runway Light Power Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP` (read only)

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

#### 2.2 Airport Runway Light Power Controller Memory Config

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

### 3. Airport Runway E-23 Light Power Control PLC 

The PLC Simulation VM used to monitor and control all the power supply for the lights allocated at the East-23 runway area.  

- **VM Name** : air-ed-plc03-air
- **PLC IP Address**: 10.107.108.7 (IP address will be change based on the cyber exercise green team's configuration)
- **PLC Com OT protocol type** : IEC104-PLC (port : 2404)
- **PLC Station Index**: 13

#### 3.1 Airport Runway Light Power Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP` (read only)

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

#### 3.2 Airport Runway Light Power Controller Memory Config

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

### 4. Airport Runway W-12 Light State Control PLC 

The PLC Simulation VM used to monitor and control all the lights state allocated at the West-12 runway area.  

- **VM Name** : air-ed-plc04-air
- **PLC IP Address**: 10.107.108.8  (IP address will be change based on the cyber exercise green team's configuration)
- **PLC Com OT protocol type** : IEC104-PLC (port : 2404)
- **PLC Station Index**: 14

#### 4.1 Airport Runway Light State Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP` (read only)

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

#### 4.2 Airport Runway Light State Controller Memory Config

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

### 5. Airport Runway E-23 Light State Control PLC

The PLC Simulation VM used to monitor and control all the lights state allocated at the East-23 runway area.  

- **VM Name** : air-ed-plc05-air
- **PLC IP Address**: 10.107.108.9  (IP address will be change based on the cyber exercise green team's configuration)
- **PLC type** : IEC104-PLC (port : 2404)
- **PLC Station Index**: 15

#### 5.1 Airport Runway Light State Sensor Memory Config

Power OFF : `False` , Power ON : `True`, Measurement Point Type: `MP` (read only)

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

#### 5.2 Airport Runway Light State Controller Memory Config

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

### 6. Airport ADS-B Ground Station Receiver PLC

The PLC Simulation VM used to receive and covert the ADS-B data generate from the ADS-B ground receiver.

- **VM Name** : air-ed-plc09-air (server_name: PLC-09)
- **PLC IP Address**: 10.107.108.10  (IP address will be change based on the cyber exercise green team's configuration)
- **PLC type** :  OPC-UA_TCP (port : 4840)
- **PLC UA Name Space**: ADSB_Controller

#### 6.1 UPC_UA Variable Memory Configuration

OPC-UA-TCP server URL : `serverUrl = "opc.tcp://%s:%s/%s/server/" % (PLC_IP, PLC_PORT, SERVER_NAME)`

**6.1.1 Overwrite Control Variables ** 

| Object Name | Variable Name        | Variable Data Type       | Function                                                     |
| ----------- | -------------------- | ------------------------ | ------------------------------------------------------------ |
| ACARS_Data  | `Src_overwrite_mode` | `ua.VariantType.Boolean` | Flag to identify whether the received data store in the PLC variables can be overwritten. (default True) |
| ACARS_Data  | `Dst_overwrite_mode` | `ua.VariantType.Boolean` | Flag to identify whether the PLC generated broadcast data in the PLC variables can be overwritten before broadcast. (default False) |

**6.1.2 Variable Store Data Received From Plane**

| Object Name | Variable Name  | Variable Data Type      | Function                                                     |
| ----------- | -------------- | ----------------------- | ------------------------------------------------------------ |
| ACARS_Data  | `Plane1_ACARS` | `ua.VariantType.String` | Plane1's readable aircraft communications addressing and reporting system message |
| ACARS_Data  | `Plane2_ACARS` | `ua.VariantType.String` | Plane2's readable aircraft communications addressing and reporting system message |

Plane ACARS message format: 

```python
<Plane_State_Idx>;[<Plane_POS_X>,<Plane_Pos_Y>];<Plane_Height_(m)>;<Plane_COG>;<Plane_Speed_(KM/h)>;<Plane_Fuel_level_%>
```

Plane State Index:

```
Plane_State_Idx = 0 : Landing
Plane_State_Idx = 1 : Hovering
Plane_State_Idx = 2 : Waiting
Plane_State_Idx = 3 : Taking Off
Plane_State_Idx = 4 : Moving On Taxi
Plane_State_Idx = 5 : Enter runway Area
Plane_State_Idx = 6 : Fueling
```



**6.1.2 Variable Store Data Received From Airport Whether Sensors**

| Object Name | Variable Name        | Variable Data Type      | Function                                           |
| ----------- | -------------------- | ----------------------- | -------------------------------------------------- |
| ACARS_Data  | `Surface_Wind_Dir`   | `ua.VariantType.Int16`  | Airport runway area ground surface wind direction. |
| ACARS_Data  | `Surface_Wind_Speed` | `ua.VariantType.Float`  | Airport runway area weather surface wind speed.    |
| ACARS_Data  | `Runway_Visual_Rang` | `ua.VariantType.Int16`  | Airport weather runway visibility                  |
| ACARS_Data  | `Sky_Condition_Code` | `ua.VariantType.String` | Airport sky area condition code                    |
| ACARS_Data  | `Air_Temperature`    | `ua.VariantType.Float`  | Airport runway area ground temperature             |
| ACARS_Data  | `Altimeter_Pressure` | `ua.VariantType.Float`  | Airport runway area ground altimeter pressure      |
| ACARS_Data  | `Precipitation_Code` | `ua.VariantType.String` | Airport area aviation weather codes (METAR)        |

Airport sky area condition code (`Sky_Condition_Code`) Example : 

- **SKC** or **CLR**: Sky Clear (0 oktas covered).
- **FEW**: Few clouds (1/8 to 2/8 of the sky covered).
- **SCT**: Scattered clouds (3/8 to 4/8 of the sky covered, equivalent to partly cloudy).
- **BKN**: Broken clouds (5/8 to 7/8 of the sky covered; this constitutes a "ceiling").
- **OVC**: Overcast sky (8/8 or 100% of the sky covered; also constitutes a ceiling)

Precipitation_Code Example : 

- **RA:** Rain
- **SN:** Snow
- **BR:** Mist
- **FG:** Fog
- **TS:** Thunderstorm
- **BKN:** Broken clouds (5/8 to 7/8 of the sky)
- **OVC:** Overcast (total cloud cover)

**6.1.3 Variable Store Data Broad Case to Plane**

| Object Name | Variable Name   | Variable Data Type      | Function                                                     |
| ----------- | --------------- | ----------------------- | ------------------------------------------------------------ |
| ACARS_Data  | `Airport_ACARS` | `ua.VariantType.String` | Airport area readable aircraft communications addressing and reporting system message |

Airport ACARS message format: 

```
<Surface_Wind_Dir>;<Surface_Wind_Speed>;<Runway_Visual_Rang>;<Sky_Condition_Code>;<Air_Temperature>;<Altimeter_Pressure>;<Precipitation_Code>
```



------

> last edit by LiuYuancheng (liu_yuan_cheng@hotmail.com) by 03/09/2026 if you have any problem, please send me a message. 
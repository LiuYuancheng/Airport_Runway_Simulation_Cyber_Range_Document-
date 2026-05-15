# Implement Ground Station ADS-B Controller Function for Aviation Cyber Range

[us English](2_Ground_Station_ADSB_System.md) | **cn 中文**

**项目设计目的**：此项目的主要目标是模拟航空 ADS-B（广播式自动相关监视）系统的核心功能组件的部分功能，该系统位于[Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc)（版本：`v_0.2.2`）中。该项目并非复制完整的可操作 ADS-B 基础设施，而是侧重于对机场 ADS-B 地面站的天线和控制器的功能进行建模，以支持 OT 培训、实验和安全导向型分析。

本文分为三个主要部分：

- **关于 ADS-B 的背景信息**：简要概述 ATC ADS-B 系统以及航空网络靶场系统中模拟的特定功能。
- **地面站 ADS-B 控制器设计**：模拟地面站 ADS-B 控制器的架构和通信逻辑，以及与网络靶场中其他组件的交互。
- **ADS-B 信息的用户界面**：监控数据的设计和可视化，如塔台 ATC HMI（人机界面）ATC 面板上所示。

**重要提示**：实际的 ADS-B 比本项目中展示的实现方式复杂得多。在此网络靶场中，我们提取（这**不是** 1:1 的数字孪生仿真）基本的系统行为、逻辑、人机界面 (HMI) 和网络安全场景，而没有完整航空电子保真度的开销。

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

### 1. 项目介绍

**广播式自动相关监视 (ADS-B)** 系统是现代空中交通监视的基石。与传统的二次监视雷达 (SSR) 依赖于地面询问不同，ADS-B 是自动的（无需外部刺激），依赖于高精度全球导航卫星系统 (GNSS) 数据进行定位，并且基于广播。这种架构允许飞机定期将其状态向量（包括身份、高度、速度和精确坐标）传输到地面站和其他附近的飞机，从而创建共享的实时空域战术图。

在[Mini OT Aviation CAT-II Airport Runway Simulation Cyber Range System](https://www.linkedin.com/pulse/aviation-runway-lights-management-simulation-system-yuancheng-liu-5rzhc)的开发中，模拟 ADS-B 的功能是一项关键要求。如下图所示，网络靶场专门模拟了更广泛的 ADS-B 生态系统的地面站部分（红色矩形突出显示）

![](2_Ground_Station_ADSB_System/s_04.png)

```
Original image source link : https://www.sportys.com/blog/ads-b-101-what-you-need-know/?srsltid=AfmBOorXll9byFukKBcTwg5EilCH3MslsuXFGzUCiaYz9Hbk3wRUY4Kb
```

模拟地面站自动接收由网络靶场的飞机模拟器在机场周围空域中广播的 ADS-B 消息。这些数据由地面站控制器解码和处理，以提取任务关键型监视信息/消息。然后，这些数据将通过雷达式空中交通管制 (ATC) 显示在机场塔台 ATC 人机界面 (HMI) 上进行可视化。此设置允许网络靶场用户与真实的空中交通流量进行交互，并分析受控模拟环境中数据交换的完整性。

同时，该项目将机场天气和环境传感器的数据集成到地面站控制器中。控制器汇总此信息并将机场状态和天气数据广播回附近的飞机，从而反映了现代航空通信系统中常见的双向信息交换。

#### 1.1 技术实现介绍

地面站 ADS-B 控制器的核心逻辑是使用项目[Python Virtual IEC 62541 OPC-UA-TCP PLC Simulator](https://www.linkedin.com/pulse/python-virtual-plc-simulator-iec-62541-opc-ua-tcp-protocol-liu-pm1pc)实现的。在此实现中，OPC UA 协议用于模拟 ADS-B 地面站控制器和机场塔台 ATC HMI 之间的通信通道，从而反映了现代机场子系统如何通过标准化工业协议交换操作数据。

对于机场天气数据采集功能，系统通过基于机场配置的地理位置（城市）查询 Google Weather API 来集成实时气象信息。检索到的天气参数（例如风况、能见度和温度）被标准化并保存到地面站控制器中作为传感器输入，从而模拟通常由机场天气雷达和环境监测系统产生的数据流。

塔台 ATC 控制 HMI 是按照**[Retro-ADSB-Radar](https://github.com/nicespoon/retro-adsb-radar)**项目中介绍的视觉和交互设计实现的。该界面使用组合的基于列表的视图和雷达式空中交通管制 (ATC) 显示来呈现接收到的飞机 ADS-B 消息和广播的机场信息，如下图所示。

![](2_Ground_Station_ADSB_System/s_05.png)

这些实现选择确保航空网络靶场不仅模拟 ADS-B 消息交换，还模拟现代机场所依赖的底层工业控制系统 (ICS) 和运营技术 (OT) 通信模式。这种分层设计使该平台非常适合 OT 系统安全培训、系统行为分析和实验。



------


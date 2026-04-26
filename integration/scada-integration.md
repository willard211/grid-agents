# SCADA系统集成方案

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | v1.0 |
| 日期 | 2026-04-25 |
| 状态 | 草稿 |

---

## 1. SCADA系统概述

### 1.1 国网SCADA系统架构

国网SCADA系统按层级分为配网SCADA和主网SCADA两大类：

| 类型 | 部署层级 | 核心功能 | 规模 |
|------|---------|---------|------|
| 主网SCADA | 省级/地市级 | 电网稳定监控、调度自动化 | 5000+测点/变电站 |
| 配网SCADA | 地市级/县级 | 配网监控、故障处理 | 10000+测点/开闭所 |

典型架构：

```
┌─────────────────────────────────────────────────────────────────┐
│                      国网SCADA系统架构                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐       │
│   │   主站系统  │     │   主站系统  │     │   主站系统  │       │
│   │  (调度中心) │     │  (运检中心) │     │  (供电中心) │       │
│   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘       │
│          │                   │                   │               │
│          └───────────────────┴───────────────────┘               │
│                              │                                   │
│                              ▼                                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   通信网关层 (IEC 61850/IEC 104)         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│          ┌───────────────────┴───────────────────┐               │
│          ▼                   ▼                   ▼               │
│   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐       │
│   │     RTU     │     │     PDC     │     │    Gateway  │       │
│   │ 远程终端装置 │     │  数据集中器  │     │   协议网关   │       │
│   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘       │
│          │                   │                   │               │
│          ▼                   ▼                   ▼               │
│   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐       │
│   │   变电站    │     │   环网柜    │     │   电能表    │       │
│   │  (继电保护) │     │  (配电终端) │     │  (采集终端) │       │
│   └─────────────┘     └─────────────┘     └─────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 主流厂商

| 厂商 | 产品 | 协议支持 | 市场占比 |
|------|------|---------|---------|
| 南瑞集团 | NS3000、DSClaw | IEC 61850/IEC 104/DLMS | ~40% |
| 许继电气 | XJ-8000 | IEC 61850/IEC 104/DLMS | ~25% |
| 四方股份 | CSC-2000 | IEC 61850/IEC 104 | ~20% |
| 其他 | 南瑞继保/深瑞 | IEC 61850/IEC 104/DLMS | ~15% |

### 1.3 通信协议

| 协议 | 类型 | 特点 | 适用场景 |
|------|------|------|---------|
| **IEC 61850** | 服务端/客户端 | 智能变电站标准，面向对象建模 | 变电站站内通信 |
| **IEC 104** | 主站通信 | 基于TCP/IP的远动协议 | SCADA主站与RTU通信 |
| **DLMS/COSEM** | 计量协议 | 电能表数据交换标准 | 计量终端采集 |
| **Modbus TCP** | 通用协议 | 简单高效 | 配网终端采集 |

---

## 2. 集成架构设计

### 2.1 整体集成架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    SCADA系统集成架构                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                        SCADA系统                         │   │
│   │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│   │   │ 南瑞    │  │ 许继    │  │ 四方    │  │ DLMS    │   │   │
│   │   │ NS3000  │  │ XJ-8000 │  │ CSC-2000│  │ 电表    │   │   │
│   │   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘   │   │
│   │        │            │            │            │          │   │
│   │        └────────────┴────────────┴────────────┘          │   │
│   │                        │                                  │   │
│   │              IEC 61850 / IEC 104 / DLMS                   │   │
│   └────────────────────────┼─────────────────────────────────┘   │
│                            │                                     │
│                            ▼                                     │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   协议适配层 (Adapter Layer)              │   │
│   │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│   │   │  IEC    │  │  IEC    │  │  DLMS   │  │  Modbus │   │   │
│   │   │ 61850   │  │  104    │  │ Adapter │  │ Adapter │   │   │
│   │   │ Adapter │  │ Adapter │  │         │  │         │   │   │
│   │   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘   │   │
│   └────────┼────────────┼────────────┼────────────┼─────────┘   │
│            │            │            │            │             │
│            └────────────┴────────────┴────────────┘             │
│                            │                                   │
│                            ▼                                   │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                   OpenClaw Gateway                      │  │
│   │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │  │
│   │   │  REST   │  │  MQTT   │  │ WebSocket│  │  Kafka  │   │  │
│   │   │  API    │  │ Broker  │  │          │  │  Sink  │   │  │
│   │   └─────────┘  └─────────┘  └─────────┘  └─────────┘   │  │
│   └─────────────────────────────────────────────────────────┘  │
│                            │                                   │
│                            ▼                                   │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                   PicoClaw Agent层                       │  │
│   │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │  │
│   │   │ Sensor  │  │Terminal │  │ Field   │  │  Mini   │   │  │
│   │   │ Agent   │  │ Agent   │  │ Worker  │  │Analytics│   │  │
│   │   │         │  │         │  │ Agent   │  │ Agent   │   │  │
│   │   └─────────┘  └─────────┘  └─────────┘  └─────────┘   │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 数据流向

#### 2.2.1 数据采集流向（SCADA → OpenClaw → PicoClaw）

```
┌─────────────────────────────────────────────────────────────────┐
│                      数据采集流向                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   SCADA系统                                                     │
│        │                                                        │
│        │ 1. 原始数据 (IEC 61850 MMS / IEC 104 ASDU)              │
│        ▼                                                        │
│   协议适配器                                                     │
│        │                                                        │
│        │ 2. 协议解析 → 数据标准化                                │
│        ▼                                                        │
│   OpenClaw Gateway                                              │
│        │                                                        │
│        │ 3. 统一数据模型 (MQTT/Kafka)                           │
│        ▼                                                        │
│   数据湖 (TDengine)                                             │
│        │                                                        │
│        │ 4. 时序数据存储                                         │
│        ▼                                                        │
│   PicoClaw Agent                                                │
│        │                                                        │
│        │ 5. 规则引擎处理 / 边缘决策                              │
│        ▼                                                        │
│   告警/指令输出                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

延迟预算：
- 数据采集延迟: < 50ms
- 协议解析延迟: < 10ms
- Gateway处理延迟: < 20ms
- 数据湖写入延迟: < 10ms
- PicoClaw决策延迟: < 10ms
- 合计: < 100ms ✓
```

#### 2.2.2 控制指令反向传递（PicoClaw → OpenClaw → SCADA）

```
┌─────────────────────────────────────────────────────────────────┐
│                      控制指令反向传递                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   PicoClaw Agent                                                │
│        │                                                        │
│        │ 1. 遥控指令 (Remote Control Request)                   │
│        ▼                                                        │
│   OpenClaw Gateway                                              │
│        │                                                        │
│        │ 2. 指令验证 → 路由 → 协议转换                          │
│        ▼                                                        │
│   协议适配器                                                     │
│        │                                                        │
│        │ 3. IEC 61850 Control / IEC 104 Command                │
│        ▼                                                        │
│   SCADA系统                                                     │
│        │                                                        │
│        │ 4. 指令执行 → 状态回传                                 │
│        ▼                                                        │
│   指令状态确认                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

延迟预算：
- 指令生成: < 5ms
- Gateway路由: < 10ms
- 协议转换: < 15ms
- SCADA执行: < 100ms
- 状态回传: < 70ms
- 合计: < 200ms ✓
```

---

## 3. 协议适配器设计

### 3.1 IEC 61850适配器

IEC 61850是智能变电站的核心通信标准，采用客户端/服务端架构。

#### 3.1.1 适配器类型

| 类型 | 模式 | 说明 |
|------|------|------|
| **服务端模式** | 被动接收 | SCADA Data Bridge 作为IED服务器，SCADA主站订阅数据 |
| **客户端模式** | 主动采集 | SCADA Data Bridge 作为MMS客户端，主动召唤数据 |

#### 3.1.2 数据模型映射

```
IEC 61850 Logical Node → OpenClaw Data Model

┌─────────────────────────────────────────────────────────────────┐
│  IEC 61850 Logical Node                                          │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │   MMTR      │    │   MSPC      │    │   GGIO      │          │
│  │  (电能测量) │    │ (开关控制)  │    │ (通用IO)    │          │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘          │
│         │                  │                  │                │
│         ▼                  ▼                  ▼                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              OpenClaw Standard Model                     │   │
│  │   measurements[ { tag, value, unit, quality, timestamp } ]│   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.3 适配器配置

```yaml
# iec61850_adapter.yaml

adapter:
  type: iec61850
  mode: client  # client | server

  connection:
    local_ip: 10.100.1.50
    local_port: 102
    remote_ip: 10.100.2.10
    remote_port: 102
    tls_enabled: true
    tlc_cert: /certs/iec61850_client.pfx
    tls_password: ${TLS_PASSWORD}

  mapping:
    logical_nodes:
      - name: MMTR1
        description: 总加量测
        data_objects:
          - do: TotWh
            tag: TOTAL_ACTIVE_ENERGY
            type: energy
            unit: kWh
          - do: TotVArh
            tag: TOTAL_REACTIVE_ENERGY
            type: energy
            unit: kvarh

      - name: GGIO1
        description: 开关状态
        data_objects:
          - do: Ind1
            tag: BREAKER_STATUS_1
            type: digital
          - do: Ind2
            tag: BREAKER_STATUS_2
            type: digital

      - name: MSPC1
        description: 遥控节点
        control_objects:
          - do: Pos
            tag: BREAKER_CONTROL
            type: control
            require_selection: true
            require_operate: true

  polling:
    report_mode: unbuffered  # unbuffered | buffered
    trigged_condition: qchg  # quality change | upd | integrity
    period_ms: 1000

  performance:
    max_connections: 10
    connection_timeout_ms: 5000
    operation_timeout_ms: 3000
```

### 3.2 IEC 104适配器

IEC 104是SCADA主站与RTU通信的远动协议，基于TCP/IP。

#### 3.2.1 帧类型支持

| 帧类型 | ASDU类型 | 说明 |
|--------|---------|------|
| **监视方向** | M_SP_NA_1 (1) | 单点信息 |
| **监视方向** | M_DP_NA_1 (3) | 双点信息 |
| **监视方向** | M_ME_NA_1 (9) | 归一化测量值 |
| **监视方向** | M_ME_NC_1 (13) | 短浮点测量值 |
| **监视方向** | M_SP_TB_1 (30) | 带时标的单点信息 |
| **控制方向** | C_SC_NA_1 (45) | 单点命令 |
| **控制方向** | C_DC_NA_1 (46) | 双点命令 |
| **控制方向** | C_SE_NA_1 (48) | 归一化设定命令 |

#### 3.2.2 适配器配置

```yaml
# iec104_adapter.yaml

adapter:
  type: iec104
  mode: master  # master | slave

  connection:
    local_ip: 10.100.1.50
    local_port: 2404
    remote_ip: 10.100.2.10
    remote_port: 2404
    tls_enabled: false

  protocol:
    origin_address: 0x01
    common_address: 0x01
    link_address_length: 2

  asdu_mapping:
    - asdu_type: 9
      tag: VOLTAGE_A
      description: A相电压
      scale: 0.1
      unit: kV

    - asdu_type: 9
      tag: VOLTAGE_B
      description: B相电压
      scale: 0.1
      unit: kV

    - asdu_type: 13
      tag: CURRENT_A
      description: A相电流
      scale: 0.1
      unit: A

    - asdu_type: 13
      tag: POWER
      description: 有功功率
      scale: 0.1
      unit: kW

    - asdu_type: 45
      tag: BREAKER_OPEN
      description: 断路器分闸命令
      require_selection: true

    - asdu_type: 46
      tag: BREAKER_CLOSE
      description: 断路器合闸命令
      require_selection: true

  performance:
    k_value: 12      # 发送未确认帧数
    w_value: 8       # 接收确认帧数
    t0_timeout: 30  # 连接超时(秒)
    t1_timeout: 15  # 发送超时(秒)
    t2_timeout: 10  # 确认超时(秒)
    t3_timeout: 20  # 探查间隔(秒)
```

### 3.3 DLMS/COSEM适配器

DLMS/COSEM是电能表数据采集协议，广泛用于计量系统。

#### 3.3.1 OBIS映射

```
┌─────────────────────────────────────────────────────────────────┐
│  DLMS/COSEM OBIS → OpenClaw Model                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  OBIS Code: 1-1:1.4.0.255*                                      │
│       │                                                         │
│       ├── 1 (能源类型: 电能)                                     │
│       ├── 1 (通道: 1)                                            │
│       ├── 1.4.0 (计量参数: 正向有功总)                           │
│       └── 255* (备选域)                                         │
│       │                                                         │
│       ▼                                                         │
│  OpenClaw Tag: ACTIVE_POWER_FORWARD_TOTAL                       │
│                                                                 │
│  OBIS Code: 1-1:2.4.0.255*                                      │
│       │                                                         │
│       └── 2.4.0 (计量参数: 反向有功总)                           │
│       │                                                         │
│       ▼                                                         │
│  OpenClaw Tag: ACTIVE_POWER_REVERSE_TOTAL                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.3.2 适配器配置

```yaml
# dlms_adapter.yaml

adapter:
  type: dlms_cosem
  mode: meter  # meter | concentrator

  connection:
    protocol: hdlc  # hdlc | wrapper
    local_ip: 10.100.1.50
    local_port: 4059
    remote_ip: 10.100.2.20
    remote_port: 4059

  authentication:
    type: low_security  # low_security | high_security | none
    system_title: "SCHC"
    authentication_key: ${DLMS_AUTH_KEY}
    encryption_key: ${DLMS_ENC_KEY}

  obis_mapping:
    - obis: "1-1:1.4.0.255*"
      tag: ACTIVE_POWER_FORWARD
      description: 正向有功电能
      unit: kWh
      data_type: double

    - obis: "1-1:2.4.0.255*"
      tag: ACTIVE_POWER_REVERSE
      description: 反向有功电能
      unit: kWh
      data_type: double

    - obis: "1-1:3.4.0.255*"
      tag: REACTIVE_POWER_FORWARD
      description: 正向无功电能
      unit: kvarh
      data_type: double

    - obis: "1-1:9.4.0.255*"
      tag: VOLTAGE_L1
      description: L1相电压
      unit: V
      data_type: double

    - obis: "1-1:9.6.0.255*"
      tag: CURRENT_L1
      description: L1相电流
      unit: A
      data_type: double

  polling:
    interval_seconds: 900  # 15分钟采集间隔
    retry_count: 3
    retry_interval_seconds: 60
```

### 3.4 协议转换规则

#### 3.4.1 数据质量标识映射

| SCADA Quality | OpenClaw Quality | 说明 |
|---------------|------------------|------|
| 0x00 | GOOD | 正常 |
| 0x01 | GOOD | 正常(保留) |
| 0x10 | SUSPECT | 被取代 |
| 0x20 | SUSPECT | 被覆盖 |
| 0x40 | INVALID | 无效 |
| 0x80 | INVALID | 错误 |

#### 3.4.2 时区处理

```
时区统一使用UTC时间，遵循规则：

1. SCADA数据携带本地时间戳
2. 协议适配器统一转换为UTC
3. 转换公式: UTC = LocalTime - TimeZoneOffset
4. 夏令时处理: 适配器根据配置自动切换

示例：
- SCADA时区: CST (+08:00)
- 本地时间: 2026-04-25 10:30:00 CST
- UTC时间:  2026-04-25 02:30:00 UTC
```

---

## 4. 数据模型映射

### 4.1 SCADA → OpenClaw数据模型映射

```
┌─────────────────────────────────────────────────────────────────┐
│  SCADA原始数据 → OpenClaw标准数据模型                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SCADA Data (厂商私有格式)                                      │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Protocol Adapter                              │   │
│  │                                                          │   │
│  │   Input:                                                  │   │
│  │   - IEC 61850 DataAttribute: MMTR1.TotWh.stVal           │   │
│  │   - IEC 104 ASDU Type 9: 归一化测量值                      │   │
│  │   - DLMS OBIS: 1-1:1.4.0.255*                            │   │
│  │                                                          │   │
│  │   Output:                                                 │   │
│  │   - OpenClaw Telemetry Message                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│       │                                                         │
│       ▼                                                         │
│  OpenClaw Standard Model                                        │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                         │   │
│  │    "data_type": "REALTIME_TELEMETRY",                    │   │
│  │    "source": {                                           │   │
│  │      "system": "SCADA",                                  │   │
│  │      "province": "江苏",                                 │   │
│  │      "station": "南京变电站A",                           │   │
│  │      "device_id": "DTU-001"                              │   │
│  │    },                                                    │   │
│  │    "timestamp": "2026-04-25T10:30:00.123Z",             │   │
│  │    "measurements": [                                     │   │
│  │      { "tag": "VOLTAGE_A", "value": 10.5, ... }         │   │
│  │    ]                                                     │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 测点映射表设计

测点映射表是SCADA数据接入的核心配置，采用YAML格式管理。

```yaml
# point_mapping.yaml

mapping_version: "2026-04-25"
description: "国网SCADA测点映射表"

providers:
  - name: 南瑞
    product: NS3000
    protocol: iec61850

    logical_node_mapping:
      - logical_node: MMTR1
        description: 电能测量
        measurements:
          - do: TotWh
            tag: ACTIVE_ENERGY_FORWARD_TOTAL
            unit: kWh
            scale: 1
          - do: TotVArh
            tag: REACTIVE_ENERGY_FORWARD_TOTAL
            unit: kvarh
            scale: 1
          - do: Hz
            tag: FREQUENCY
            unit: Hz
            scale: 0.01

      - logical_node: GGIO1
        description: 开关状态
        measurements:
          - do: Ind1
            tag: BREAKER_1_STATUS
            mapping: "0=open,1=closed"
          - do: Ind2
            tag: BREAKER_2_STATUS
            mapping: "0=open,1=closed"

      - logical_node: MSPC1
        description: 遥控节点
        controls:
          - do: Pos
            tag: BREAKER_1_CONTROL
            require_selection: true
            require_operate: true

  - name: 许继
    product: XJ-8000
    protocol: iec104

    asdu_mapping:
      - asdu_type: 9
        qualifier: 0
        tag: VOLTAGE_A
        unit: kV
        scale: 0.1
        description: A相电压

      - asdu_type: 9
        qualifier: 1
        tag: VOLTAGE_B
        unit: kV
        scale: 0.1
        description: B相电压

      - asdu_type: 13
        qualifier: 0
        tag: CURRENT_A
        unit: A
        scale: 0.1
        description: A相电流

      - asdu_type: 45
        qualifier: 0
        tag: BREAKER_OPEN_CMD
        description: 断路器分闸
        require_selection: true

      - asdu_type: 46
        qualifier: 0
        tag: BREAKER_CLOSE_CMD
        description: 断路器合闸
        require_selection: true

  - name: 四方
    product: CSC-2000
    protocol: iec61850

    logical_node_mapping:
      - logical_node: MHAI1
        description: 模拟量输入
        measurements:
          - do: Amp
            tag: CURRENT_MAGNITUDE
            unit: A
            scale: 0.01
          - do: Vol
            tag: VOLTAGE_MAGNITUDE
            unit: kV
            scale: 0.1
```

### 4.3 告警模型映射

```yaml
# alert_mapping.yaml

告警映射配置:

scada_alerts:
  - scada_code: 0x0001
    description: 电压越限
    severity_mapping:
      "HIGH": critical
      "LOW": critical
      "HIGH_HIGH": critical
      "LOW_LOW": critical
    openclaw_severity: critical
    openclaw_type: THRESHOLD_VIOLATION

  - scada_code: 0x0002
    description: 电流越限
    severity_mapping:
      "HIGH": warning
      "LOW": warning
    openclaw_severity: warning
    openclaw_type: THRESHOLD_VIOLATION

  - scada_code: 0x0003
    description: 通信中断
    openclaw_severity: critical
    openclaw_type: COMMUNICATION_FAILURE

  - scada_code: 0x0004
    description: 设备故障
    openclaw_severity: critical
    openclaw_type: EQUIPMENT_FAILURE

  - scada_code: 0x0005
    description: 开关变位
    openclaw_severity: warning
    openclaw_type: STATE_CHANGE

# 告警数据模型转换
alarm_transformation:
  input_format: SCADA_ALARM
  output_format: OpenClaw_ALERT

  field_mapping:
    scada.alarm_code -> openclaw.alertType
    scada.description -> openclaw.message
    scada.severity -> openclaw.severity
    scada.timestamp -> openclaw.triggeredAt
    scada.station -> openclaw.source.location
    scada.device_id -> openclaw.source.deviceId
```

---

## 5. 实时数据集成

### 5.1 数据采集方案

#### 5.1.1 采集模式

| 采集模式 | 适用场景 | 优点 | 缺点 |
|---------|---------|------|------|
| **主动召唤** | 批量初始化 | 数据完整 | 实时性差 |
| **变化上送** | 实时监控 | 流量小 | 可能丢失变化 |
| **周期上送** | 稳态监控 | 稳定可控 | 带宽占用 |
| **混合模式** | 生产环境 | 综合最优 | 配置复杂 |

推荐采用**混合模式**：
- 启动时全量召唤
- 运行中变化上送
- 定时补召（完整性校验）

#### 5.1.2 采集配置

```yaml
# data_collection.yaml

collection:
  mode: hybrid  # active_survey | change_report | cycle_report | hybrid

  startup:
    full_survey_enabled: true
    timeout_seconds: 300
    batch_size: 100

  runtime:
    change_report_enabled: true
    integrity_report_interval_seconds: 3600  # 1小时补召一次

  quality_filter:
    exclude_invalid: true
    exclude_suspect: false
    quality_check_enabled: true

  buffering:
    enabled: true
    buffer_size: 10000
    flush_interval_ms: 100

  performance:
    max_points_per_second: 5000
    connection_retry_count: 3
    connection_retry_delay_seconds: 5
```

### 5.2 数据缓存策略

```
┌─────────────────────────────────────────────────────────────────┐
│                      数据缓存架构                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   协议适配器                                                     │
│        │                                                        │
│        │ Raw Data                                               │
│        ▼                                                        │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              内存缓存 (Ring Buffer)                       │  │
│   │   Capacity: 10000 points                                 │  │
│   │   Strategy: LIFO (Latest In First Out)                   │  │
│   │   Purpose: 瞬时流量削峰                                 │  │
│   └─────────────────────────────────────────────────────────┘  │
│        │                                                        │
│        │ Batch Data                                            │
│        ▼                                                        │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              Redis缓存 (热点数据)                        │  │
│   │   Key Pattern: scada:{station}:{tag}                   │  │
│   │   TTL: 3600 seconds                                     │  │
│   │   Purpose: 快速查询 / 数据共享                          │  │
│   └─────────────────────────────────────────────────────────┘  │
│        │                                                        │
│        │ Historical Data                                       │
│        ▼                                                        │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │           TDengine时序数据库 (历史数据)                  │  │
│   │   Stable: scada_telemetry                               │  │
│   │   Retention: 90 days (可配置)                           │  │
│   │   Purpose: 长期存储 / 分析                              │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```yaml
# cache_config.yaml

cache:
  memory:
    type: ring_buffer
    capacity: 10000
    strategy: lifo

  redis:
    enabled: true
    hosts:
      - host: 10.100.1.100
        port: 6379
      - host: 10.100.1.101
        port: 6379
    password: ${REDIS_PASSWORD}
    database: 0
    key_prefix: scada
    ttl_seconds: 3600

  tdengine:
    enabled: true
    host: 10.100.1.200
    port: 6030
    username: root
    password: ${TDENGINE_PASSWORD}
    database: scada
    stable: scada_telemetry
    retention_days: 90
```

### 5.3 数据质量标识处理

数据质量标识是SCADA数据的核心元数据，决定数据的可用性。

```yaml
# quality_handling.yaml

quality_handling:
  rules:
    - quality: GOOD
      description: 数据有效且刷新
      action: PASS
      propagate_to_openclaw: true

    - quality: SUSPECT
      description: 数据可疑(被取代/覆盖)
      action: PASS_WITH_FLAG
      propagate_to_openclaw: true
      flag: "quality_suspect"

    - quality: INVALID
      description: 数据无效
      action: DROP
      propagate_to_openclaw: false
      alert_enabled: true
      alert_type: DATA_QUALITY_FAILURE

    - quality: BLOCKED
      description: 数据被封锁
      action: DROP
      propagate_to_openclaw: false

  anomaly_detection:
    enabled: true
    spike_threshold: 10.0  # 10倍变化
    stuck_threshold_seconds: 300  # 数据停滞

    actions:
      - type: FLAG
        description: 标记异常数据
      - type: ALERT
        description: 上报告警
        severity: warning

  imputation:
    enabled: true
    strategy: linear_interpolation
    max_gap_seconds: 60
    fallback_strategy: last_valid
```

---

## 6. 控制指令集成

### 6.1 遥控指令下发流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      遥控指令下发流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   PicoClaw Agent                                                │
│        │                                                        │
│        │ RemoteControlRequest                                   │
│        │ { requestId, deviceId, operation, safetyCheck, ... }   │
│        ▼                                                        │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              OpenClaw Gateway                            │  │
│   │   1. 指令验证 (权限/参数)                                │  │
│   │   2. 路由选择 (目标SCADA)                                │  │
│   │   3. 指令编号生成 (唯一ID)                               │  │
│   └─────────────────────────────────────────────────────────┘  │
│        │                                                        │
│        │ ControlCommand                                         │
│        │ { commandId, targetAddress, asduType, ... }           │
│        ▼                                                        │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              协议适配器 (IEC 61850/IEC 104)              │  │
│   │   1. 协议转换                                            │  │
│   │   2. 指令组包                                            │  │
│   │   3. SBO操作选择 → 执行                                  │  │
│   └─────────────────────────────────────────────────────────┘  │
│        │                                                        │
│        │ IEC 61850: Select → Operate                           │
│        │ IEC 104: C_SE_NA_1 / C_DC_NA_1                        │
│        ▼                                                        │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                        SCADA系统                          │  │
│   │   1. 权限校验                                            │  │
│   │   2. 条件判断 (防误操作)                                  │  │
│   │   3. 执行指令                                            │  │
│   │   4. 结果回传                                             │  │
│   └─────────────────────────────────────────────────────────┘  │
│        │                                                        │
│        │ Execution Result                                       │
│        ▼                                                        │
│   状态回传: CommandResult → OpenClaw → PicoClaw                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 指令校验和安全机制

#### 6.2.1 安全校验层级

```yaml
# control_security.yaml

control_security:
  layers:
    - name: 权限校验
      check_type: RBAC
      description: 操作员是否有权限执行该类型指令
      fail_action: REJECT

    - name: 设备状态校验
      check_type: STATE_VALIDATION
      description: 设备当前状态是否允许该操作
      fail_action: REJECT

    - name: 逻辑闭锁校验
      check_type: INTERLOCK_CHECK
      description: 是否满足五防闭锁条件
      fail_action: REJECT

    - name: 命令延时校验
      check_type: DELAY_CHECK
      description: 命令是否在有效期内
      timeout_seconds: 10
      fail_action: REJECT

    - name: 操作员确认
      check_type: HUMAN_CONFIRMATION
      description: 高危操作需要操作员确认
      required_for:
        - BREAKER_CLOSE
        - BREAKER_OPEN
        - SETPOINT_CHANGE
      fail_action: WAIT_CONFIRMATION

  interlock_logic:
    # 五防闭锁规则示例
    breaker_closing_rules:
      - condition: "breaker_status == 'OPEN'"
        description: 断路器必须在分位"
        severity: ERROR

      - condition: "ground_switch_status == 'OPEN'"
        description: 地刀必须分开"
        severity: ERROR

      - condition: "adjacent_breaker_status == 'OPEN'"
        description: 临刀必须分开"
        severity: WARNING

    breaker_opening_rules:
      - condition: "load_current < 100"
        description: 负载电流应小于100A"
        severity: WARNING

  audit:
    enabled: true
    log_all_commands: true
    log_failed_attempts: true
    audit_level: DETAILED
```

#### 6.2.2 指令状态机

```
┌─────────────────────────────────────────────────────────────────┐
│                      遥控指令状态机                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐                                                  │
│   │ PENDING  │  指令已接收，待处理                               │
│   └────┬─────┘                                                  │
│        │                                                         │
│        ▼                                                         │
│   ┌──────────┐                                                  │
│   │ VALIDATED│  安全校验通过                                     │
│   └────┬─────┘                                                  │
│        │                                                         │
│        ▼                                                         │
│   ┌──────────┐                                                  │
│   │ SELECTED │  SBO选择完成 (IEC 61850)                          │
│   └────┬─────┘                                                  │
│        │                                                         │
│        ▼                                                         │
│   ┌──────────┐                                                  │
│   │OPERATING │  执行中                                           │
│   └────┬─────┘                                                  │
│        │                                                         │
│        ▼                                                         │
│   ┌──────────┐                                                  │
│   │COMPLETED │  执行成功                                        │
│   └──────────┘                                                  │
│                                                                 │
│        │ 失败路径                                                │
│        ▼                                                         │
│   ┌──────────┐     ┌──────────┐     ┌──────────┐               │
│   │ FAILED   │ ──▶ │ SELECT   │ ──▶ │ VALIDATED │               │
│   └──────────┘     │ FAILED   │     └──────────┘               │
│                    └──────────┘                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.3 指令状态回传

```yaml
# command_result.yaml

command_result:
  status_types:
    - name: PENDING
      description: 指令待处理
      terminal: false

    - name: VALIDATED
      description: 校验通过
      terminal: false

    - name: SELECTED
      description: 选择完成
      terminal: false

    - name: OPERATING
      description: 执行中
      terminal: false

    - name: COMPLETED
      description: 执行成功
      terminal: true

    - name: FAILED
      description: 执行失败
      terminal: true

    - name: SELECT_FAILED
      description: 选择失败
      terminal: true

    - name: TIMEOUT
      description: 执行超时
      terminal: true

    - name: CANCELLED
      description: 已取消
      terminal: true

  result_format:
    command_id: "cmd-uuid-123"
    status: "COMPLETED"
    executed_at: "2026-04-25T10:30:05.123Z"
    execution_duration_ms: 150
    result:
      success: true
      device_status: "CLOSED"
    error: null

  mqtt_topic:
    format: "sgcc/{province}/{city}/pico/{agentId}/result"
    qos: 1
```

---

## 7. 性能指标

### 7.1 核心性能指标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| **数据采集延迟** | < 100ms | SCADA→OpenClaw |
| **指令下发延迟** | < 200ms | OpenClaw→SCADA |
| **系统容量(测点)** | 100万+ | 单实例支持 |
| **采集频率** | 1000/s | 每秒采集点数 |
| **并发连接数** | 100+ | SCADA系统连接数 |
| **协议转换吞吐** | 10000/s | 协议转换速率 |
| **系统可用性** | 99.99% | 年度可用率 |

### 7.2 延迟预算分解

```
数据采集延迟分解 (< 100ms):

┌─────────────────────────────────────────────────────────────────┐
│                      延迟预算                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   SCADA数据生成:              10ms                               │
│        │                                                          │
│        ▼                                                          │
│   网络传输:                   20ms                               │
│        │                                                          │
│        ▼                                                          │
│   协议解析:                   10ms                               │
│        │                                                          │
│        ▼                                                          │
│   数据标准化:                  5ms                               │
│        │                                                          │
│        ▼                                                          │
│   Gateway处理:               20ms                               │
│        │                                                          │
│        ▼                                                          │
│   Kafka写入:                 15ms                               │
│        │                                                          │
│        ▼                                                          │
│   ─────────────────────────────────────                         │
│   总计:                      80ms ✓                              │
│                                                                 │
│   余量:                      20ms                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

控制指令延迟分解 (< 200ms):

┌─────────────────────────────────────────────────────────────────┐
│                      延迟预算                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   指令生成:                   5ms                               │
│        │                                                          │
│        ▼                                                          │
│   安全校验:                  10ms                               │
│        │                                                          │
│        ▼                                                          │
│   协议转换:                  15ms                               │
│        │                                                          │
│        ▼                                                          │
│   SCADA处理:                100ms                               │
│        │                                                          │
│        ▼                                                          │
│   结果回传:                  50ms                               │
│        │                                                          │
│        ▼                                                          │
│   ─────────────────────────────────────                         │
│   总计:                     180ms ✓                              │
│                                                                 │
│   余量:                      20ms                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 容量规划

```yaml
# capacity_planning.yaml

capacity:
  single_instance:
    max_points: 1000000
    max_connections: 100
    throughput_per_second: 10000
    memory_mb: 4096

  scaling:
    horizontal: true
    max_instances: 10
    load_balancer: kafka_partition

  resource_per_adapter:
    iec61850_adapter:
      memory_mb: 512
      cpu_cores: 1

    iec104_adapter:
      memory_mb: 256
      cpu_cores: 0.5

    dlms_adapter:
      memory_mb: 256
      cpu_cores: 0.5
```

---

## 8. 部署方案

### 8.1 适配器部署位置

```
┌─────────────────────────────────────────────────────────────────┐
│                      适配器部署架构                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   地市级数据中心                          │   │
│   │                                                          │   │
│   │   ┌─────────────────────────────────────────────────┐   │  │
│   │   │          SCADA Data Bridge (Docker)              │   │  │
│   │   │   ┌─────────┐  ┌─────────┐  ┌─────────┐       │   │  │
│   │   │   │  IEC    │  │  IEC    │  │  DLMS   │       │   │  │
│   │   │   │ 61850   │  │  104    │  │ Adapter │       │   │  │
│   │   │   │ Adapter │  │ Adapter │  │         │       │   │  │
│   │   │   └─────────┘  └─────────┘  └─────────┘       │   │  │
│   │   └─────────────────────────────────────────────────┘   │  │
│   │                        │                               │   │
│   │                        ▼                               │   │
│   │   ┌─────────────────────────────────────────────────┐   │  │
│   │   │              OpenClaw Gateway                    │   │  │
│   │   └─────────────────────────────────────────────────┘   │  │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              │ VPN/DMI专线                      │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   省级平台                                │   │
│   │   OpenClaw + PicoClaw Analytics + TDengine             │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 网络架构（防火墙穿越）

```yaml
# network_architecture.yaml

network:
  zones:
    - name: SCADA_ZONE
      description: SCADA系统内网
      security_level: high
      cidr: 10.100.0.0/16

    - name: DMZ
      description: 数据采集隔离区
      security_level: medium
      cidr: 10.101.0.0/24

    - name: AGENT_ZONE
      description: Agent运行区
      security_level: medium
      cidr: 10.102.0.0/24

    - name: PLATFORM_ZONE
      description: 省级平台
      security_level: low
      cidr: 10.103.0.0/16

  firewalls:
    - name: SCADA_TO_DMZ
      from_zone: SCADA_ZONE
      to_zone: DMZ
      rules:
        - protocol: tcp
          port: 102
          description: IEC 61850 MMS
        - protocol: tcp
          port: 2404
          description: IEC 104
        - protocol: tcp
          port: 4059
          description: DLMS

    - name: DMZ_TO_AGENT
      from_zone: DMZ
      to_zone: AGENT_ZONE
      rules:
        - protocol: tcp
          port: 1883
          description: MQTT
        - protocol: tcp
          port: 9092
          description: Kafka

    - name: AGENT_TO_PLATFORM
      from_zone: AGENT_ZONE
      to_zone: PLATFORM_ZONE
      rules:
        - protocol: tcp
          port: 8443
          description: HTTPS API

  vpn:
    type: IPsec
    description: 与SCADA系统互联
    bandwidth_mbps: 100
```

### 8.3 高可用方案

```yaml
# high_availability.yaml

high_availability:
  deployment:
    type: active_standby  # active_standby | active_active
    heartbeat_interval_seconds: 5
    failover_timeout_seconds: 30

  adapter_ha:
    - adapter_type: iec61850
      instances: 2
      mode: active_standby
      health_check:
        type: tcp_connect
        endpoint: "10.101.1.10:102"
        interval_seconds: 10

    - adapter_type: iec104
      instances: 2
      mode: active_standby
      health_check:
        type: protocol_status
        interval_seconds: 10

    - adapter_type: dlms
      instances: 2
      mode: active_standby
      health_check:
        type: meter_response
        interval_seconds: 60

  gateway_ha:
    openclaw_gateway:
      instances: 2
      mode: active_standby
      vip: 10.101.1.100
      health_check:
        type: http
        endpoint: "/health"
        interval_seconds: 5

  data_resilience:
    kafka:
      replication_factor: 3
      min_insync_replicas: 2

    redis:
      mode: cluster
      nodes: 6
      failover: automatic

    tdengine:
      mode: cluster
      dnodes: 3
      vgroups: 3
```

---

## 9. 试点验证计划

### 9.1 实验室集成测试

```
┌─────────────────────────────────────────────────────────────────┐
│                      实验室测试计划                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   阶段1: 单协议适配器测试 (第1-2周)                               │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ 测试项:                                                  │   │
│   │ □ IEC 61850适配器 - 厂商模拟器对接                      │   │
│   │ □ IEC 104适配器 - 主站模拟器对接                         │   │
│   │ □ DLMS适配器 - 电表模拟器对接                            │   │
│   │                                                          │   │
│   │ 通过标准:                                                │   │
│   │ - 数据采集延迟 < 100ms                                   │   │
│   │ - 协议解析正确率 > 99.9%                                 │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   阶段2: 端到端集成测试 (第3-4周)                                │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ 测试项:                                                  │   │
│   │ □ SCADA模拟器 → 适配器 → OpenClaw → PicoClaw             │   │
│   │ □ 控制指令反向传递验证                                  │   │
│   │ □ 数据模型映射正确性验证                                │   │
│   │ □ 告警生成和推送验证                                    │   │
│   │                                                          │   │
│   │ 通过标准:                                                │   │
│   │ - 端到端延迟 < 150ms (含OpenClaw处理)                    │   │
│   │ - 数据丢包率 < 0.1%                                      │   │
│   │ - 告警准确率 > 99%                                       │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   阶段3: 性能和压力测试 (第5-6周)                                │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ 测试项:                                                  │   │
│   │ □ 单实例100万测点                                        │   │
│   │ □ 1000并发连接                                          │   │
│   │ □ 10000点/秒采集                                        │   │
│   │ □ 故障倒换验证                                          │   │
│   │                                                          │   │
│   │ 通过标准:                                                │   │
│   │ - CPU使用率 < 70%                                        │   │
│   │ - 内存使用率 < 80%                                       │   │
│   │ - 倒换时间 < 30s                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 现网割接方案

```yaml
# cutover_plan.yaml

cutover:
  strategy: parallel_run  # parallel_run | big_bang | phased

  phases:
    - name: 试点变电站接入
      duration_weeks: 4
      scope:
        sites: 3
        points: 1000
      validation:
        data_accuracy: ">99%"
        latency_p99: "<150ms"
        stability: ">99.9%"

    - name: 扩大试点范围
      duration_weeks: 8
      scope:
        sites: 20
        points: 10000
      validation:
        data_accuracy: ">99.5%"
        latency_p99: "<120ms"
        stability: ">99.95%"

    - name: 全面接入
      duration_weeks: 12
      scope:
        sites: 100
        points: 100000
      validation:
        data_accuracy: ">99.9%"
        latency_p99: "<100ms"
        stability: ">99.99%"

  risk_mitigation:
    rollback_enabled: true
    rollback_duration_minutes: 30
    traffic_switching: gradual  # gradual | immediate
    monitoring_interval_seconds: 60
```

### 9.3 验证指标

| 指标类别 | 指标名称 | 目标值 | 测试方法 |
|---------|---------|--------|---------|
| **功能** | 数据采集完整率 | > 99.9% | 对比原始数据和接收数据 |
| **功能** | 协议解析正确率 | > 99.9% | 解析结果与Wireshark对比 |
| **功能** | 告警生成准确率 | > 99% | 人工审核告警样本 |
| **性能** | 数据采集延迟P99 | < 100ms | APM埋点测量 |
| **性能** | 指令下发延迟P99 | < 200ms | APM埋点测量 |
| **性能** | 并发连接数 | 100+ | 压力测试工具 |
| **性能** | 采集吞吐量 | 10000/s | 压测工具 |
| **可用性** | 系统可用性 | 99.99% | 7x24运行统计 |
| **可用性** | 故障倒换时间 | < 30s | 故障注入测试 |
| **安全** | 指令校验通过率 | 100% | 安全测试用例 |
| **安全** | 审计日志完整率 | 100% | 日志完整性检查 |

---

## 10. 风险点和应对

### 10.1 协议兼容性风险

| 风险 | 描述 | 影响 | 应对措施 |
|------|------|------|---------|
| **厂商私有扩展** | 各厂商对IEC 61850有私有扩展 | 数据解析失败 | 1. 建立厂商映射表<br>2. 现场适配器配置<br>3. 增量扩展机制 |
| **版本不一致** | 不同厂商IEC 61850版本差异 | 部分功能不兼容 | 1. 版本协商机制<br>2. 功能降级策略<br>3. 现场升级支持 |
| **协议混用** | 同一变电站多种协议并存 | 集成复杂度增加 | 1. 多协议并行适配<br>2. 统一数据模型<br>3. 接口标准化 |
| **时序依赖** | 某些控制命令有时序要求 | 操作失败 | 1. 命令序列缓存<br>2. 重试机制<br>3. 超时控制 |

### 10.2 实时性风险

| 风险 | 描述 | 影响 | 应对措施 |
|------|------|------|---------|
| **网络抖动** | 主站与SCADA网络不稳定 | 数据延迟/丢失 | 1. 数据缓冲<br>2. 断线重连<br>3. 补召机制 |
| **流量峰值** | 多站同时上报数据 | 系统过载 | 1. 流量整形<br>2. 优先级调度<br>3. 水平扩展 |
| **GC停顿** | JVM GC导致延迟突增 | 业务中断 | 1. G1垃圾回收调优<br>2. 堆外内存<br>3. 监控预警 |
| **数据库瓶颈** | TDengine写入性能不足 | 数据积压 | 1. 分区表优化<br>2. 批量写入<br>3. 读写分离 |

### 10.3 安全合规风险

| 风险 | 描述 | 影响 | 应对措施 |
|------|------|------|---------|
| **等保合规** | 等保2.0三级要求 | 无法上线 | 1. 安全测评介入<br>2. 国密算法集成<br>3. 审计日志完善 |
| **误操作风险** | 遥控指令误下发 | 电网事故 | 1. 五防闭锁校验<br>2. 操作员确认<br>3. 双重验证 |
| **数据泄露** | SCADA数据外泄 | 安全事件 | 1. 网络隔离<br>2. 数据加密<br>3. 访问控制 |
| **厂商后门** | 第三方设备存在后门 | 系统入侵 | 1. 设备安全评估<br>2. 协议过滤<br>3. 行为监控 |

### 10.4 风险矩阵

| 风险 | 可能性 | 影响 | 风险等级 | 优先级 |
|------|--------|------|---------|--------|
| 等保合规不通过 | 高 | 高 | **极高** | P0 |
| 厂商私有扩展兼容 | 高 | 中 | **高** | P1 |
| 误操作导致电网事故 | 低 | 极高 | **高** | P1 |
| 实时性不达标 | 中 | 高 | **高** | P1 |
| 数据泄露 | 低 | 高 | **中** | P2 |
| 网络抖动 | 高 | 中 | **中** | P2 |

---

## 附录

### 附录A: 参考标准

| 标准号 | 名称 | 版本 |
|--------|------|------|
| GB/T 33601 | 电网调度自动化系统 | 2015 |
| IEC 61850 | 变电站通信网络和系统 | 2.0 |
| IEC 60870-5-104 | 远动设备及系统 | 2006 |
| DLMS/COSEM | 电能表数据交换协议 | 1.3 |
| DL/T 860 | 变电站通信网络和系统 | 74 |

### 附录B: 配置模板

完整配置模板见：
- `C:/Users/31072/projects/sgcc-distributed-agent/integration/config/`

### 附录C: 术语表

| 术语 | 说明 |
|------|------|
| RTU | Remote Terminal Unit，远程终端装置 |
| DTU | Distribution Terminal Unit，配电终端 |
| FTU | Feeder Terminal Unit，馈线终端 |
| TTU | Transformer Terminal Unit，变压器终端 |
| PDC | Phasor Data Concentrator，同步相量数据集中器 |
| IED | Intelligent Electronic Device，智能电子设备 |
| SBO | Select-Before-Operate，选择后操作 |
| ASDU | Application Service Data Unit，应用服务数据单元 |

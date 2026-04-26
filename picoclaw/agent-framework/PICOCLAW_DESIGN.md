# PicoClaw Agent 详细设计

## 1. 概述

### 1.1 定位

PicoClaw 是部署在地市/县级的轻量级分布式 Agent，具备：
- 极小资源占用 (<50MB)
- 快速启动 (<3秒)
- 离线自治能力
- 边缘实时决策

### 1.2 Agent 类型

| 类型 | 部署位置 | 核心功能 |
|------|---------|---------|
| Sensor Agent | 变电站/配电房 | 数据采集、异常检测 |
| Terminal Agent | 环网柜/开闭所 | 当地控制、状态监控 |
| Field Worker Agent | 运维班组 | 任务接收、现场上报 |
| Customer Interface Agent | 营业厅/线上 | 简单查询、业务受理 |
| Mini-Analytics Agent | 区县公司 | 局部分析、报表生成 |

## 2. 架构设计

### 2.1 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      PicoClaw Agent 架构                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PicoClaw Runtime                       │   │
│  │                                                          │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │   │
│  │  │ Message │  │   Task  │  │  State  │  │   Log   │  │   │
│  │  │ Handler │  │ Engine  │  │ Manager │  │ Manager │  │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  │   │
│  │       │            │            │            │         │   │
│  │       └────────────┴────────────┴────────────┘         │   │
│  │                          │                               │   │
│  │                          ▼                               │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │              Agent Core (轻量级)                  │   │   │
│  │  │   • 意图理解    • 任务分解    • 规则引擎        │   │   │
│  │  │   • 本地决策    • 异常处理    • 心跳上报        │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  │                          │                               │   │
│  │                          ▼                               │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │              Plugin Interface                     │   │   │
│  │  │   • Device Plugin      • Protocol Plugin         │   │   │
│  │  │   • Analytics Plugin   • Custom Plugin          │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Device / System Layer                    │   │
│  │   • DTU/FTU/TTU  • PLC  • Smart Meter  • 传感器网络    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 组件规格

| 组件 | 规格 | 说明 |
|------|------|------|
| 消息处理器 | <5MB | 轻量级 WebSocket/MQTT 客户端 |
| 任务引擎 | <10MB | 任务队列 + 简单规则引擎 |
| 状态管理器 | <5MB | 本地状态缓存 |
| 日志管理器 | <5MB | 本地日志缓冲 |
| Agent Core | <15MB | 核心推理能力 |
| Plugin 接口 | <5MB | 插件加载器 |
| **总计** | **<50MB** | 完整运行时 |

## 3. 核心接口

### 3.1 Agent 运行时接口

```typescript
// PicoClaw 运行时接口

interface PicoClawAgent {
  // 生命周期
  initialize(config: AgentConfig): Promise<void>;
  start(): Promise<void>;
  stop(): Promise<void>;

  // 连接管理
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  isConnected(): boolean;

  // 消息处理
  send(message: AgentMessage): Promise<void>;
  onMessage(handler: MessageHandler): void;
  onAlert(handler: AlertHandler): void;

  // 状态管理
  getStatus(): AgentStatus;
  getMetrics(): AgentMetrics;

  // 本地存储
  localStore: LocalStore;
}

interface AgentConfig {
  agentId: string;
  agentType: AgentType;
  province: string;
  city: string;
  district?: string;

  // 连接配置
  gateway: {
    websocket?: {
      url: string;
      reconnect: boolean;
      heartbeatInterval: number;
    };
    mqtt?: {
      broker: string;
      topics: string[];
      qos: 0 | 1 | 2;
    };
  };

  // 能力配置
  capabilities: Capability[];

  // 本地存储
  storage: {
    type: 'sqlite' | 'leveldb';
    path: string;
    maxSizeMB: number;
  };

  // 离线配置
  offline: {
    enabled: boolean;
    maxOfflineHours: number;
    syncOnReconnect: boolean;
  };
}

type AgentType =
  | 'sensor'
  | 'terminal'
  | 'field-worker'
  | 'customer-interface'
  | 'mini-analytics';

interface Capability {
  name: string;
  version: string;
  parameters?: Record<string, unknown>;
  models?: string[];  // 嵌入的模型名称
}
```

### 3.2 Sensor Agent 接口

```typescript
// Sensor Agent 专用接口

interface SensorAgent extends PicoClawAgent {
  // 数据采集
  startCollection(intervalMs: number): void;
  stopCollection(): void;

  // 阈值配置
  setThresholds(thresholds: SensorThreshold[]): void;

  // 告警配置
  configureAlerts(alertRules: AlertRule[]): void;

  // 数据查询
  getLatestData(points: string[]): Promise<SensorData[]>;
  getHistoricalData(query: DataQuery): Promise<SensorData[]>;
}

interface SensorThreshold {
  point: string;
  low?: number;
  high?: number;
  rateOfChange?: number;
  severity: 'info' | 'warning' | 'critical';
}

interface AlertRule {
  id: string;
  condition: AlertCondition;
  severity: 'warning' | 'critical';
  actions: AlertAction[];
  cooldownSeconds: number;
}

interface AlertCondition {
  type: 'threshold' | 'rate' | 'pattern' | 'combined';
  expression: string;  // 如: "voltage > 240 OR current > 100"
}

interface AlertAction {
  type: 'local' | 'mqtt' | 'websocket';
  payload: unknown;
}
```

### 3.3 Terminal Agent 接口

```typescript
// Terminal Agent 专用接口

interface TerminalAgent extends PicoClawAgent {
  // 控制指令
  executeCommand(command: ControlCommand): Promise<CommandResult>;
  getAvailableCommands(): ControlCommand[];

  // 状态监控
  monitorStatus(): Promise<DeviceStatus[]>;
  getDeviceInfo(deviceId: string): Promise<DeviceInfo>;

  // 遥控
  remoteControl(request: RemoteControlRequest): Promise<RemoteControlResult>;
}

interface ControlCommand {
  commandId: string;
  deviceId: string;
  commandType: 'switch' | 'setpoint' | 'sequence';
  parameters: Record<string, unknown>;
  priority: 'normal' | 'urgent';
  requireConfirmation: boolean;
}

interface CommandResult {
  commandId: string;
  success: boolean;
  executedAt: Date;
  result?: unknown;
  error?: {
    code: string;
    message: string;
  };
}

interface RemoteControlRequest {
  requestId: string;
  deviceId: string;
  operation: 'open' | 'close' | 'adjust';
  targetValue?: number;
  safetyCheck: boolean;
  humanApprovalRequired: boolean;
}
```

## 4. 通信协议

### 4.1 MQTT Topic 结构

```
PicoClaw MQTT Topic 规范:

sgcc/
├── {province}/
│   ├── {city}/
│   │   │
│   │   ├── pico/
│   │   │   └── {agentId}/
│   │   │       ├── status          # 设备状态 (QoS 1)
│   │   │       ├── telemetry       # 遥测数据 (QoS 0)
│   │   │       ├── alert           # 告警上报 (QoS 1)
│   │   │       ├── command         # 下发命令 (QoS 2)
│   │   │       └── result          # 命令结果 (QoS 1)
│   │   │
│   │   └── edge/
│   │       └── {edgeNodeId}/
│   │           ├── status
│   │           └── data
│   │
│   └── gateway/
│       └── {gatewayId}/
│           └── upstream

# 全局 Topic
sgcc/global/
├── alert/                   # 紧急告警
├── broadcast/                # 广播消息
└── sync/                    # 同步消息
```

### 4.2 消息格式

```json
{
  "message": {
    "header": {
      "messageId": "msg-uuid-123",
      "timestamp": "2026-04-25T10:30:00.123Z",
      "version": "1.0"
    },
    "source": {
      "agentId": "pico-sensor-nj-001",
      "agentType": "sensor",
      "province": "江苏",
      "city": "南京",
      "location": "变电站A-配电房1"
    },
    "type": "TELEMETRY",
    "qos": 0,
    "payload": {
      "data": [
        {
          "tag": "VOLTAGE_A",
          "value": 10.5,
          "unit": "kV",
          "quality": "GOOD",
          "timestamp": "2026-04-25T10:30:00.100Z"
        },
        {
          "tag": "CURRENT_A",
          "value": 1250.3,
          "unit": "A",
          "quality": "GOOD",
          "timestamp": "2026-04-25T10:30:00.100Z"
        }
      ]
    }
  }
}
```

## 5. 本地存储

### 5.1 SQLite Schema

```sql
-- PicoClaw 本地数据库 Schema

-- 设备状态表
CREATE TABLE device_status (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    device_id TEXT NOT NULL,
    tag TEXT NOT NULL,
    value REAL NOT NULL,
    quality TEXT,
    timestamp DATETIME NOT NULL,
    synced INTEGER DEFAULT 0,
    UNIQUE(device_id, tag, timestamp)
);

-- 告警记录表
CREATE TABLE alerts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    alert_id TEXT UNIQUE NOT NULL,
    severity TEXT NOT NULL,
    device_id TEXT,
    tag TEXT,
    condition TEXT,
    value REAL,
    threshold REAL,
    timestamp DATETIME NOT NULL,
    acknowledged INTEGER DEFAULT 0,
    resolved INTEGER DEFAULT 0,
    resolved_at DATETIME,
    synced INTEGER DEFAULT 0
);

-- 命令记录表
CREATE TABLE commands (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    command_id TEXT UNIQUE NOT NULL,
    device_id TEXT NOT NULL,
    command_type TEXT NOT NULL,
    parameters TEXT,  -- JSON
    issued_at DATETIME NOT NULL,
    completed_at DATETIME,
    status TEXT NOT NULL,  -- pending, executing, completed, failed
    result TEXT,  -- JSON
    error TEXT,
    synced INTEGER DEFAULT 0
);

-- 配置缓存表
CREATE TABLE config_cache (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at DATETIME NOT NULL
);

-- 待同步队列
CREATE TABLE sync_queue (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    table_name TEXT NOT NULL,
    record_id INTEGER NOT NULL,
    operation TEXT NOT NULL,  -- insert, update, delete
    created_at DATETIME NOT NULL,
    retry_count INTEGER DEFAULT 0
);

-- 索引
CREATE INDEX idx_device_status_synced ON device_status(synced);
CREATE INDEX idx_device_status_time ON device_status(timestamp);
CREATE INDEX idx_alerts_synced ON alerts(synced);
CREATE INDEX idx_commands_synced ON commands(synced);
```

### 5.2 离线同步策略

```typescript
// 离线同步策略

interface SyncPolicy {
  // 同步触发条件
  trigger: 'interval' | 'threshold' | 'manual' | 'reconnect';

  // 同步间隔
  intervalMinutes: number;

  // 数据保留
  retentionDays: number;

  // 批量大小
  batchSize: number;

  // 冲突解决
  conflictResolution: 'server-wins' | 'client-wins' | 'merge';
}

const defaultSyncPolicy: SyncPolicy = {
  trigger: 'interval',
  intervalMinutes: 5,

  retentionDays: 7,

  batchSize: 1000,

  conflictResolution: 'server-wins'
};
```

## 6. 边缘决策

### 6.1 决策规则引擎

```typescript
// 轻量级规则引擎

interface Rule {
  id: string;
  name: string;
  priority: number;
  condition: Condition;
  actions: Action[];
  enabled: boolean;
}

interface Condition {
  type: 'simple' | 'compound';
  expression: string;
  variables: string[];
}

interface Action {
  type: 'local' | 'send' | 'store';
  parameters: Record<string, unknown>;
}

// 示例规则
const faultDetectionRule: Rule = {
  id: 'rule-001',
  name: '电压越限告警',
  priority: 100,
  condition: {
    type: 'compound',
    expression: 'voltage_a > 11.5 OR voltage_a < 9.5',
    variables: ['voltage_a']
  },
  actions: [
    {
      type: 'send',
      parameters: {
        topic: 'alert',
        severity: 'critical',
        message: '电压越限'
      }
    },
    {
      type: 'store',
      parameters: {
        table: 'alerts',
        data: { severity: 'critical' }
      }
    }
  ],
  enabled: true
};
```

### 6.2 决策延迟预算

```
端到端决策延迟预算 (目标 < 100ms):

┌─────────────────────────────────────────────────────────────────┐
│                      决策延迟分解                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  数据采集:              10ms                                    │
│       │                                                          │
│       ▼                                                          │
│  本地规则匹配:           5ms                                    │
│       │                                                          │
│       ▼                                                          │
│  状态更新:               5ms                                    │
│       │                                                          │
│       ▼                                                          │
│  告警生成:               2ms                                    │
│       │                                                          │
│       ▼                                                          │
│  MQTT发送:             20ms                                    │
│       │                                                          │
│       ▼                                                          │
│  ─────────────────────────────────────────                       │
│  总计:                 42ms  ✓                                  │
│                                                                 │
│  余量:                 58ms                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 7. 部署配置

### 7.1 Docker 部署

```dockerfile
# PicoClaw Agent Docker 镜像

FROM python:3.11-slim

WORKDIR /app

# 依赖
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 应用代码
COPY src/ ./src/
COPY config/ ./config/

# 资源限制
# Memory: < 50MB
# CPU: 0.5 core

ENV PYTHONUNBUFFERED=1
ENV LOG_LEVEL=INFO

# 健康检查
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:8080/health')"

# 启动
CMD ["python", "-m", "picoclaw.agent", "--config", "/app/config/agent.yaml"]
```

### 7.2 配置示例

```yaml
# agent.yaml - Sensor Agent 配置示例

agent:
  id: pico-sensor-nj-001
  type: sensor
  province: 江苏
  city: 南京
  district: 江宁
  location: "变电站A-配电房1"

  # 能力
  capabilities:
    - name: voltage_monitoring
      version: "1.0"
    - name: current_monitoring
      version: "1.0"
    - name: fault_detection
      version: "1.0"

# 连接配置
connection:
  gateway:
    type: mqtt
    broker: mqtt://gateway-nj.sgcc.com.cn:1883
    topics:
      subscribe:
        - "sgcc/江苏/南京/pico/+/command"
      publish:
        - "sgcc/江苏/南京/pico/pico-sensor-nj-001/telemetry"
        - "sgcc/江苏/南京/pico/pico-sensor-nj-001/alert"
        - "sgcc/江苏/南京/pico/pico-sensor-nj-001/status"
    qos: 1
    reconnect:
      enabled: true
      base_delay_ms: 1000
      max_delay_ms: 30000

# 数据采集配置
collection:
  interval_ms: 1000
  points:
    - tag: VOLTAGE_A
      device: PLC-001
      address: 40001
      scale: 0.1
    - tag: VOLTAGE_B
      device: PLC-001
      address: 40002
      scale: 0.1
    - tag: CURRENT_A
      device: PLC-001
      address: 40003
      scale: 0.1

# 阈值配置
thresholds:
  - tag: VOLTAGE_A
    low: 9.5
    high: 11.5
    severity: critical
  - tag: CURRENT_A
    high: 2000
    severity: warning

# 本地存储
storage:
  type: sqlite
  path: /data/picoclaw.db
  max_size_mb: 100
  retention_days: 7

# 离线配置
offline:
  enabled: true
  max_offline_hours: 72
  sync_on_reconnect: true

# 监控配置
monitoring:
  health_check_port: 8080
  metrics_enabled: true
```

## 8. 规格汇总

| 规格 | 目标值 | 说明 |
|------|--------|------|
| 内存占用 | <50MB | 完整运行时 |
| 启动时间 | <3秒 | 从冷启动到就绪 |
| CPU 使用 | <10% | 峰值 |
| 离线存储 | 72小时 | 断网持续运行 |
| 决策延迟 | <100ms | 端到端告警 |
| MQTT 延迟 | <20ms | 消息发送 |
| 电池寿命 | 数年 | 太阳能供电 |
| 工作温度 | -40°C ~ 70°C | 工业级 |

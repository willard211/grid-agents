# 通信协议架构

## 1. 协议层次设计

```
┌─────────────────────────────────────────────────────────────────┐
│                         协议层次                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    应用层 (Application)                   │   │
│  │                                                          │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐            │   │
│  │  │ OpenClaw  │  │  Swarms   │  │  REST/    │            │   │
│  │  │ Protocol  │  │ Protocol  │  │  gRPC     │            │   │
│  │  └───────────┘  └───────────┘  └───────────┘            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    传输层 (Transport)                     │   │
│  │                                                          │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐            │   │
│  │  │ WebSocket │  │   MQTT    │  │   gRPC    │            │   │
│  │  │ (实时指令) │  │ (物联网)  │  │ (高性能)  │            │   │
│  │  └───────────┘  └───────────┘  └───────────┘            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    安全层 (Security)                      │   │
│  │                                                          │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐            │   │
│  │  │   TLS     │  │   mTLS    │  │   国密    │            │   │
│  │  │ (标准加密) │  │ (双向认证) │  │ (SM2/3/4)│            │   │
│  │  └───────────┘  └───────────┘  └───────────┘            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    网络层 (Network)                      │   │
│  │                                                          │   │
│  │  ┌─────────────────────────────────────────────────┐     │   │
│  │  │  电力专用网络(SPN) / 5G专网 / 光纤骨干网         │     │   │
│  │  └─────────────────────────────────────────────────┘     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 2. 通信模式矩阵

| 通信模式 | 协议 | 适用场景 | 示例 | 延迟要求 |
|---------|------|---------|------|----------|
| 实时指令下发 | WebSocket | Mission Control → 省级 | 应急停机、负荷调节 | <100ms |
| 实时状态上报 | WebSocket | PicoClaw → 省级 | 设备状态、告警信息 | <500ms |
| 任务下发 | REST/gRPC | 省级 → 地市 | 巡检任务、工单派发 | <1s |
| 批量数据上报 | MQTT | PicoClaw → 省级 | 定时采集、日志上报 | <5s |
| 复杂推理请求 | gRPC双向流 | 任意层级 | 深度分析、策略计算 | <5s |
| 人工审批触发 | WebSocket+回调 | 任意层级 | 重大决策审批 | <60s |

## 3. WebSocket 实时通信

### 3.1 连接架构

```
WebSocket 连接架构:

┌─────────────────────────────────────────────────────────────────┐
│                     Mission Control (总部)                       │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    WebSocket Gateway                       │ │
│  │   ┌─────────────────────────────────────────────────┐     │ │
│  │   │  连接管理: 10,000+ 并发连接                      │     │ │
│  │   │  消息路由: 按省份/类型分发                         │     │ │
│  │   │  心跳检测: 30s间隔                                │     │ │
│  │   └─────────────────────────────────────────────────┘     │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────▼───────┐       ┌───────▼───────┐
│ 省级Gateway   │       │ 省级Gateway   │
│  (华东)       │       │  (华北)       │
│  ┌─────────┐ │       │  ┌─────────┐ │
│  │ WS Client│ │       │  │ WS Client│ │
│  └─────────┘ │       │  └─────────┘ │
└───────────────┘       └───────────────┘
```

### 3.2 消息格式

```json
// WebSocket 消息格式
{
  "header": {
    "message_id": "uuid-v4",
    "timestamp": "2026-04-25T10:30:00.123Z",
    "message_type": "ALERT_NOTIFY"
  },
  "source": {
    "agent_id": "picoclaw-sensor-001",
    "tier": 3,
    "province": "江苏",
    "city": "南京"
  },
  "target": {
    "agent_id": "provincial-tactical-001",
    "tier": 2,
    "province": "江苏"
  },
  "payload": {
    "alert_type": "FAULT_DETECTED",
    "severity": "HIGH",
    "device_id": "DTU-001",
    "location": "配电房A",
    "timestamp": "2026-04-25T10:30:00.100Z",
    "data": {
      "voltage_anomaly": true,
      "current_spike": 3.2,
      "confidence": 0.92
    }
  }
}
```

## 4. MQTT 物联网通信

### 4.1 Topic 结构

```
MQTT Topic 层级:

sgcc/
├── {province}/
│   ├── {city}/
│   │   ├── pico/
│   │   │   ├── {device_id}/status      # 设备状态
│   │   │   ├── {device_id}/telemetry   # 遥测数据
│   │   │   └── {device_id}/command     # 下发命令
│   │   └── edge/
│   │       ├── {node_id}/status
│   │       └── {node_id}/data
│   └── gateway/
│       └── {gateway_id}/upstream
└── global/
    ├── alert/
    └── broadcast/
```

### 4.2 QoS 配置

| Topic Pattern | QoS | 说明 |
|--------------|-----|------|
| */status | QoS 1 | 设备状态, 需要可靠投递 |
| */telemetry | QoS 0 | 遥测数据, 可丢失 |
| */command | QoS 2 | 控制命令, 精确一次 |
| */alert | QoS 1 | 告警信息, 必须送达 |

## 5. gRPC 高性能通信

### 5.1 服务定义

```protobuf
// 智能体通信服务
service AgentService {
  // 发送任务请求
  rpc SubmitTask(TaskRequest) returns (TaskResponse);

  // 流式任务结果
  rpc StreamTaskResults(TaskRequest) returns (stream TaskResult);

  // 双向流实时通信
  rpc BidirectionalStream(stream AgentMessage) returns (stream AgentMessage);

  // 健康检查
  rpc HealthCheck(HealthCheckRequest) returns (HealthCheckResponse);
}

// 任务请求
message TaskRequest {
  string task_id = 1;
  TaskType type = 2;
  map<string, string> parameters = 3;
  int32 priority = 4;
  string source_agent = 5;
  string target_agent = 6;
}

// 任务结果
message TaskResult {
  string task_id = 1;
  TaskStatus status = 2;
  bytes result_data = 3;
  int64 processing_time_ms = 4;
  string error_message = 5;
}
```

## 6. 消息类型定义

```typescript
// 消息类型枚举
enum MessageType {
  // 任务类
  TASK_REQUEST = "TASK_REQUEST",           // 任务请求
  TASK_RESPONSE = "TASK_RESPONSE",           // 任务响应
  TASK_CANCEL = "TASK_CANCEL",              // 取消任务

  // 状态类
  STATUS_REPORT = "STATUS_REPORT",          // 状态上报
  HEARTBEAT = "HEARTBEAT",                 // 心跳
  SYNC_REQUEST = "SYNC_REQUEST",            // 同步请求

  // 告警类
  ALERT_NOTIFY = "ALERT_NOTIFY",           // 告警通知
  ALERT_ACK = "ALERT_ACK",                 // 告警确认
  ALERT_RESOLVE = "ALERT_RESOLVE",         // 告警解除

  // 控制类
  COMMAND_EXECUTE = "COMMAND_EXECUTE",    // 控制指令
  COMMAND_RESULT = "COMMAND_RESULT",       // 指令结果

  // 审批类
  APPROVAL_REQUEST = "APPROVAL_REQUEST",    // 审批请求
  APPROVAL_RESPONSE = "APPROVAL_RESPONSE",  // 审批响应

  // 查询类
  QUERY_REQUEST = "QUERY_REQUEST",         // 查询请求
  QUERY_RESPONSE = "QUERY_RESPONSE"        // 查询响应
}

// 优先级定义
enum Priority {
  CRITICAL = 0;  // 毫秒级, 电网保护
  HIGH = 1;      // 秒级, 故障处理
  NORMAL = 2;    // 分钟级, 日常任务
  LOW = 3;       // 可延迟, 后台任务
}
```

## 7. 协议转换

```
协议转换架构:

┌─────────────────────────────────────────────────────────────────┐
│                     协议转换层 (Protocol Bridge)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   REST API   │◄──►│   Message    │◄──►│   gRPC      │       │
│  │   Client    │    │   Broker     │    │   Client    │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│         │                   │                   │                │
│         │                   │                   │                │
│         ▼                   ▼                   ▼                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Protocol Transform                      │   │
│  │                                                          │   │
│  │   JSON ◄──────────► Internal ◄──────────► Protobuf       │   │
│  │                                                          │   │
│  │   REST Verbs ◄──────────► Message Types                   │   │
│  │                                                          │   │
│  │   HTTP Headers ◄──────────► Custom Metadata                │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Router / Switch                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
      ┌───────────┐    ┌───────────┐    ┌───────────┐
      │  OpenClaw │    │   MQTT    │    │  PicoClaw │
      │  Gateway  │    │  Broker   │    │  Devices  │
      └───────────┘    └───────────┘    └───────────┘
```

## 8. 容错与重试

### 8.1 重试策略

```yaml
retry_policy:
  max_retries: 3
  backoff:
    initial_ms: 1000
    multiplier: 2
    max_ms: 30000
    jitter: true

  retry_conditions:
    - NETWORK_ERROR
    - TIMEOUT
    - SERVICE_UNAVAILABLE
    - RATE_LIMITED

  no_retry_conditions:
    - INVALID_REQUEST
    - UNAUTHORIZED
    - FORBIDDEN
```

### 8.2 熔断降级

```yaml
circuit_breaker:
  failure_threshold: 5
  success_threshold: 2
  timeout_seconds: 60

  fallback:
    enabled: true
    fallback_response:
      status: "DEGRADED"
      message: "服务降级中，请稍后重试"
      retry_after_seconds: 30
```

# OpenClaw Gateway 详细设计

## 1. 概述

### 1.1 定位

OpenClaw Gateway 是省级智能体系统的核心组件，负责：
- 管理 PicoClaw 终端连接
- 协调 Domain Expert Agents
- 与 Mission Control 通信
- 路由和分发任务

### 1.2 部署架构

```
┌─────────────────────────────────────────────────────────────────┐
│                     OpenClaw Gateway 部署架构                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    负载均衡层 (LB)                        │   │
│  │              ┌─────────┐  ┌─────────┐                  │   │
│  │              │  LB #1  │  │  LB #2  │   (主备)       │   │
│  │              └────┬────┘  └────┬────┘                  │   │
│  └───────────────────┼─────────────┼───────────────────────┘   │
│                      │             │                            │
│  ┌───────────────────┼─────────────┼───────────────────────┐ │
│  │                   │   Gateway 集群 │                        │ │
│  │   ┌───────────┐   │  ┌───────────┐   │                    │ │
│  │   │ Gateway   │◄──┼─►│ Gateway   │◄──┼─►                │ │
│  │   │ Instance  │   │  │ Instance  │   │                    │ │
│  │   │    #1     │   │  │    #2     │   │                    │ │
│  │   └─────┬─────┘   │  └─────┬─────┘   │                    │ │
│  └─────────┼───────────┼────────┼─────────┼────────────────┘   │
│            │           │        │         │                    │
│  ┌─────────┼───────────┼────────┼─────────┼────────────────┐   │
│  │         │           │        │         │                  │ │
│  │  ┌──────┴──────┐  │ ┌──────┴──────┐ │                    │ │
│  │  │  Redis      │  │ │  Redis     │  │   Message Queue   │ │
│  │  │  Cluster    │◄─┼►│  Cluster   │◄─┼─►  (Kafka)       │ │
│  │  └─────────────┘  │ └─────────────┘ │                    │ │
│  │         │         │        │        │                    │ │
│  └─────────┼─────────┼────────┼────────┼────────────────────┘ │
│            │         │        │        │                        │
└────────────┼─────────┼────────┼────────┼────────────────────────┘
             │         │        │        │
             ▼         ▼        ▼        ▼
        ┌────────┐ ┌────────┐ ┌────────┐
        │PicoClaw│ │PicoClaw│ │Mission │
        │Agents  │ │Agents  │ │Control │
        └────────┘ └────────┘ └────────┘
```

## 2. 核心组件

### 2.1 组件架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      Gateway 核心组件                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Connection Manager                      │   │
│  │  • PicoClaw 连接管理                                     │   │
│  │  • 连接池管理                                            │   │
│  │  • 心跳检测                                              │   │
│  │  • 断线重连                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     Message Router                       │   │
│  │  • 消息路由                                              │   │
│  │  • 消息过滤                                              │   │
│  │  • 优先级队列                                            │   │
│  │  • 死信队列                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Task Scheduler                       │   │
│  │  • 任务分发                                              │   │
│  │  • 负载均衡                                              │   │
│  │  • 任务状态跟踪                                          │   │
│  │  • 超时管理                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Agent Registry                         │   │
│  │  • Agent 注册/注销                                        │   │
│  │  • Agent 元数据                                          │   │
│  │  • 能力映射                                              │   │
│  │  • 状态管理                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 组件详细规格

#### Connection Manager

| 规格 | 目标值 |
|------|--------|
| 最大连接数 | 10,000+ |
| 心跳间隔 | 30秒 |
| 断线检测时间 | 90秒 |
| 最大重连次数 | 5 |
| 重连间隔 | 1-30秒 (指数退避) |

#### Message Router

| 规格 | 目标值 |
|------|--------|
| 消息吞吐量 | 50,000/秒 |
| 路由延迟 | <1ms |
| 队列数量 | 1000+ |
| 消息大小限制 | 1MB |

#### Task Scheduler

| 规格 | 目标值 |
|------|--------|
| 并发任务数 | 5,000+ |
| 任务队列深度 | 50,000+ |
| 调度延迟 | <5ms |
| 任务超时 | 可配置 (默认5分钟) |

## 3. 接口设计

### 3.1 WebSocket 接口

```typescript
// WebSocket 服务端接口

interface GatewayWebSocketServer {
  // 连接管理
  onConnect(handler: (agentId: string, metadata: AgentMetadata) => void): void;
  onDisconnect(handler: (agentId: string, reason: string) => void): void;

  // 消息处理
  onMessage(handler: (agentId: string, message: AgentMessage) => void): void;

  // 发送消息
  send(agentId: string, message: AgentMessage): Promise<void>;
  broadcast(agents: string[], message: AgentMessage): Promise<void>;

  // 状态查询
  getConnections(): ConnectionInfo[];
  getAgentStatus(agentId: string): AgentStatus | null;
}

// 代理元数据
interface AgentMetadata {
  agentId: string;
  agentType: 'picoclaw' | 'expert' | 'bridge';
  tier: 2 | 3;
  province: string;
  city?: string;
  capabilities: string[];
  version: string;
}

// Agent 消息
interface AgentMessage {
  header: MessageHeader;
  envelope: MessageEnvelope;
  payload: unknown;
}

// 消息头
interface MessageHeader {
  messageId: string;
  timestamp: string;
  source: {
    agentId: string;
    tier: number;
    province: string;
    city?: string;
  };
  target: {
    agentId?: string;
    tier?: number;
    province?: string;
    city?: string;
    type?: 'broadcast' | 'multicast';
  };
}

// 消息信封
interface MessageEnvelope {
  messageType: MessageType;
  priority: 'CRITICAL' | 'HIGH' | 'NORMAL' | 'LOW';
  ttlSeconds?: number;
  correlationId?: string;
  replyTo?: string;
}

// 消息类型
enum MessageType {
  // 任务类
  TASK_REQUEST = 'TASK_REQUEST',
  TASK_RESPONSE = 'TASK_RESPONSE',
  TASK_CANCEL = 'TASK_CANCEL',

  // 状态类
  STATUS_REPORT = 'STATUS_REPORT',
  HEARTBEAT = 'HEARTBEAT',
  SYNC_REQUEST = 'SYNC_REQUEST',

  // 告警类
  ALERT_NOTIFY = 'ALERT_NOTIFY',
  ALERT_ACK = 'ALERT_ACK',
  ALERT_RESOLVE = 'ALERT_RESOLVE',

  // 控制类
  COMMAND_EXECUTE = 'COMMAND_EXECUTE',
  COMMAND_RESULT = 'COMMAND_RESULT',

  // 审批类
  APPROVAL_REQUEST = 'APPROVAL_REQUEST',
  APPROVAL_RESPONSE = 'APPROVAL_RESPONSE',

  // 查询类
  QUERY_REQUEST = 'QUERY_REQUEST',
  QUERY_RESPONSE = 'QUERY_RESPONSE'
}
```

### 3.2 REST API 接口

```yaml
# Gateway REST API 规范

openapi: 3.0.0
info:
  title: OpenClaw Gateway API
  version: 1.0.0

paths:
  # 连接管理
  /api/v1/agents:
    get:
      summary: 获取所有 Agent 列表
      parameters:
        - name: type
          in: query
          schema:
            type: string
        - name: status
          in: query
          schema:
            type: string
      responses:
        200:
          body:
            application/json:
              schema:
                type: object
                properties:
                  agents:
                    type: array
                    items:
                      $ref: '#/components/schemas/AgentInfo'

  /api/v1/agents/{agentId}:
    get:
      summary: 获取单个 Agent 信息
      parameters:
        - name: agentId
          in: path
          required: true
      responses:
        200:
          body:
            application/json:
              schema:
                $ref: '#/components/schemas/AgentInfo'

    delete:
      summary: 注销 Agent
      parameters:
        - name: agentId
          in: path
          required: true
      responses:
        204:
          description: 删除成功

  # 任务管理
  /api/v1/tasks:
    post:
      summary: 提交任务
      body:
        application/json:
          schema:
            $ref: '#/components/schemas/TaskRequest'
      responses:
        202:
          body:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'

    get:
      summary: 查询任务列表
      parameters:
        - name: status
          in: query
        - name: agentId
          in: query
      responses:
        200:
          body:
            application/json:
              schema:
                type: object
                properties:
                  tasks:
                    type: array

  /api/v1/tasks/{taskId}:
    get:
      summary: 查询任务状态
      parameters:
        - name: taskId
          in: path
          required: true
      responses:
        200:
          body:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskStatus'

    delete:
      summary: 取消任务
      parameters:
        - name: taskId
          in: path
          required: true
      responses:
        204:

  # 消息推送
  /api/v1/messages:
    post:
      summary: 发送消息给 Agent
      body:
        application/json:
          schema:
            type: object
            properties:
              targetAgentId:
                type: string
              message:
                $ref: '#/components/schemas/AgentMessage'
      responses:
        202:
          description: 消息已排队

  # 统计
  /api/v1/stats:
    get:
      summary: 获取网关统计信息
      responses:
        200:
          body:
            application/json:
              schema:
                type: object
                properties:
                  connections:
                    type: integer
                  messagesPerSecond:
                    type: number
                  activeTasks:
                    type: integer
```

### 3.3 gRPC 接口

```protobuf
// Gateway gRPC 服务定义

syntax = "proto3";

package sgcc.gateway.v1;

service GatewayService {
  // 连接管理
  rpc Register(RegisterRequest) returns (RegisterResponse);
  rpc Heartbeat(HeartbeatRequest) returns (HeartbeatResponse);
  rpc Unregister(UnregisterRequest) returns (UnregisterResponse);

  // 任务管理
  rpc SubmitTask(TaskSubmission) returns (TaskSubmissionResponse);
  rpc GetTaskStatus(TaskStatusRequest) returns (TaskStatusResponse);
  rpc CancelTask(TaskCancelRequest) returns (TaskCancelResponse);
  rpc StreamTaskResults(TaskResultsRequest) returns (stream TaskResult);

  // 消息
  rpc SendMessage(MessageRequest) returns (MessageResponse);
  rpc StreamMessages(stream MessageInput) returns (stream MessageOutput);

  // 批量操作
  rpc BatchSubmitTasks(stream TaskSubmission) returns (stream TaskSubmissionResponse);
}

message AgentMetadata {
  string agent_id = 1;
  string agent_type = 2;
  string province = 3;
  string city = 4;
  repeated string capabilities = 5;
  string version = 6;
}

message RegisterRequest {
  AgentMetadata metadata = 1;
}

message RegisterResponse {
  bool success = 1;
  string gateway_id = 2;
  string error = 3;
}

message HeartbeatRequest {
  string agent_id = 1;
  SystemStatus status = 2;
}

message SystemStatus {
  double cpu_usage = 1;
  double memory_usage = 2;
  int32 active_tasks = 3;
}

message TaskSubmission {
  string task_id = 1;
  string task_type = 2;
  map<string, string> parameters = 3;
  int32 priority = 4;
  string target_agent_id = 5;
  int32 timeout_seconds = 6;
}

message TaskSubmissionResponse {
  string task_id = 1;
  bool accepted = 2;
  string error = 3;
}
```

## 4. 数据模型

### 4.1 Agent Registry

```typescript
// Agent 注册表

interface AgentRegistryEntry {
  agentId: string;
  agentType: 'picoclaw' | 'expert' | 'bridge';

  // 位置
  tier: 2 | 3;
  province: string;
  city?: string;
  district?: string;

  // 连接信息
  connection: {
    protocol: 'websocket' | 'mqtt' | 'grpc';
    remoteAddress: string;
    connectedAt: Date;
    lastHeartbeat: Date;
    status: 'online' | 'offline' | 'busy' | 'idle';
  };

  // 能力
  capabilities: {
    name: string;
    version: string;
    parameters?: Record<string, unknown>;
  }[];

  // 负载
  load: {
    activeTasks: number;
    maxTasks: number;
    cpuUsage: number;
    memoryUsage: number;
  };

  // 元数据
  metadata: Record<string, string>;
  tags: string[];

  // 版本
  version: string;
  sdkVersion: string;
}
```

### 4.2 Task Model

```typescript
// 任务模型

interface Task {
  taskId: string;
  taskType: string;
  priority: 'CRITICAL' | 'HIGH' | 'NORMAL' | 'LOW';

  // 创建
  createdAt: Date;
  createdBy: string;

  // 目标
  targetAgentId?: string;
  targetAgentType?: string;
  targetProvince?: string;
  targetCity?: string;

  // 参数
  parameters: Record<string, unknown>;

  // 调度
  scheduledAt?: Date;
  startedAt?: Date;
  completedAt?: Date;

  // 状态
  status: 'pending' | 'queued' | 'dispatched' | 'running' | 'completed' | 'failed' | 'cancelled';
  progress?: number;

  // 结果
  result?: unknown;
  error?: {
    code: string;
    message: string;
    retryable: boolean;
  };

  // 追踪
  history: {
    timestamp: Date;
    status: string;
    message?: string;
    agentId?: string;
  }[];

  // 超时
  timeoutSeconds: number;
  retryPolicy?: {
    maxRetries: number;
    backoffMs: number;
  };
}
```

## 5. 消息流转

### 5.1 任务下发流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      任务下发流程                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [Mission Control]                                               │
│         │                                                       │
│         │ 1. SubmitTask (gRPC)                                 │
│         ▼                                                       │
│  [Gateway Task Queue]                                           │
│         │                                                       │
│         │ 2. Enqueue (按优先级)                                 │
│         ▼                                                       │
│  [Task Scheduler]                                               │
│         │                                                       │
│         │ 3. Route & Dispatch                                   │
│         ▼                                                       │
│  [Target Agent] ──► 4. TASK_REQUEST (WebSocket)                │
│         │                                                       │
│         │ 5. Execute                                            │
│         ▼                                                       │
│  [Agent]                                                        │
│         │                                                       │
│         │ 6. TASK_RESPONSE                                      │
│         ▼                                                       │
│  [Gateway] ──► 7. TaskResult (gRPC Stream)                       │
│         │                                                       │
│         │ 8. Update Task Status                                 │
│         ▼                                                       │
│  [Task Store]                                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 告警上报流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      告警上报流程                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [PicoClaw Sensor]                                              │
│         │                                                       │
│         │ 1. ALERT_NOTIFY (MQTT)                                │
│         ▼                                                       │
│  [Gateway MQTT Broker]                                          │
│         │                                                       │
│         │ 2. Route to Alert Processor                           │
│         ▼                                                       │
│  [Alert Processor]                                              │
│         │                                                       │
│         │ 3. Alert Aggregation & Enrichment                      │
│         ▼                                                       │
│  [Expert Agent] ──► 4. Fault Diagnosis Request                  │
│         │                                                       │
│         │ 5. Diagnosis Result                                    │
│         ▼                                                       │
│  [Alert Coordinator]                                             │
│         │                                                       │
│         │ 6. ESCALATE if needed (WebSocket)                     │
│         ▼                                                       │
│  [Mission Control / 省级 Dashboard]                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 6. 配置规格

### 6.1 Gateway 配置

```yaml
# gateway.yaml

gateway:
  # 基本信息
  id: gateway-js-001  # 省份-序号
  name: "江苏省级网关"
  province: "江苏"
  region: "华东"

  # 监听配置
  listen:
    websocket:
      host: "0.0.0.0"
      port: 18789
      path: "/ws"
    mqtt:
      host: "0.0.0.0"
      port: 1883
    grpc:
      host: "0.0.0.0"
      port: 18790

  # 连接配置
  connection:
    maxConnections: 10000
    heartbeatIntervalSeconds: 30
    disconnectTimeoutSeconds: 90
    maxReconnectAttempts: 5
    reconnectBaseDelayMs: 1000
    reconnectMaxDelayMs: 30000

  # 任务配置
  task:
    maxConcurrentTasks: 5000
    queueDepth: 50000
    defaultTimeoutSeconds: 300
    maxTimeoutSeconds: 3600
    retryEnabled: true
    defaultMaxRetries: 3

  # 消息配置
  message:
    maxSizeBytes: 1048576  # 1MB
    compressionEnabled: true
    compressionThresholdBytes: 10240  # 10KB

  # 安全配置
  security:
    requireTls: true
    requireMtls: true
    tokenExpirationMinutes: 60
    allowedAgentTypes:
      - picoclaw
      - expert
      - bridge

  # 上游配置
  upstream:
    missionControl:
      - url: "wss://mc.sgcc.com.cn:18789"
        weight: 100
        enabled: true
    parentGateway:
      - url: "grpc://parent-gateway:18790"
        weight: 100
        enabled: true

  # 存储配置
  storage:
    redis:
      cluster:
        - host: "redis-1.sgcc.com.cn"
          port: 6379
        - host: "redis-2.sgcc.com.cn"
          port: 6379
        - host: "redis-3.sgcc.com.cn"
          port: 6379
      database: 0
      password: "${REDIS_PASSWORD}"
    kafka:
      brokers:
        - "kafka-1.sgcc.com.cn:9092"
        - "kafka-2.sgcc.com.cn:9092"
        - "kafka-3.sgcc.com.cn:9092"
      topics:
        tasks: "gateway.tasks"
        alerts: "gateway.alerts"
        events: "gateway.events"

  # 监控配置
  monitoring:
    metricsEnabled: true
    metricsPort: 9090
    tracingEnabled: true
    tracingEndpoint: "http://jaeger.sgcc.com.cn:14268"
    logLevel: "INFO"
```

## 7. 高可用设计

### 7.1 集群架构

```
高可用架构:

┌─────────────────────────────────────────────────────────────────┐
│                         负载均衡层                                │
│              (VIP / DNS + 健康检查)                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   Gateway    │   │   Gateway    │   │   Gateway    │
│   Instance    │   │   Instance    │   │   Instance    │
│     #1        │   │     #2        │   │     #3        │
│  (Active)     │   │  (Standby)    │   │  (Standby)    │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│     Redis     │   │     Redis    │   │     Redis    │
│   Cluster     │◄──│   Cluster     │◄──│   Cluster    │
│     #1        │   │     #2        │   │     #3        │
└───────────────┘   └───────────────┘   └───────────────┘
                            │
                            ▼
                  ┌─────────────────┐
                  │     Kafka        │
                  │   Cluster       │
                  └─────────────────┘
```

### 7.2 故障切换

| 故障场景 | 检测方式 | 切换时间 | 切换方式 |
|---------|---------|---------|---------|
| Gateway 实例宕机 | LB 健康检查 | <10秒 | 流量切换到其他实例 |
| Redis 主节点故障 | Redis Sentinel | <30秒 | 自动选主 |
| Kafka  broker 故障 | Kafka Leader 选举 | <10秒 | 自动 ISR 切换 |
| 上游 MC 故障 | 主动探测 | <5秒 | 切换到备用 MC |

## 8. 性能指标

| 指标 | 目标值 | 测量方式 |
|------|--------|---------|
| 并发连接数 | 10,000+ | 连接计数器 |
| 消息吞吐量 | 50,000/秒 | 消息计数器 |
| 消息延迟 (P99) | <50ms | 延迟直方图 |
| 任务调度延迟 (P99) | <5ms | 调度延迟直方图 |
| 告警端到端延迟 | <200ms | 端到端追踪 |
| API 响应时间 (P99) | <100ms | API 延迟直方图 |
| 系统可用性 | 99.99% | 可用性监控 |

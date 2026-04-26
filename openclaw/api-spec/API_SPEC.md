# API 接口详细设计

## 1. API 架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        API 架构分层                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    外部 API (External)                    │   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐             │   │
│  │   │  REST   │  │ GraphQL │  │ WebSocket │             │   │
│  │   │   API    │  │   API    │  │   API     │             │   │
│  │   └─────────┘  └─────────┘  └─────────┘             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    API Gateway                             │   │
│  │   • 认证授权    • 流量控制    • 请求路由                  │   │
│  │   • 日志审计    • 协议转换    • 熔断降级                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    内部 API (Internal)                      │   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐             │   │
│  │   │  gRPC   │  │  Kafka  │  │ 内部    │             │   │
│  │   │   API    │  │  Events  │  │  REST   │             │   │
│  │   └─────────┘  └─────────┘  └─────────┘             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 2. REST API 规范

### 2.1 基础信息

```
基础URL: https://api.sgcc-distributed-agent.com/v1

认证: Bearer Token (OAuth 2.0)
格式: JSON
编码: UTF-8
```

### 2.2 统一响应格式

```typescript
// 成功响应
{
  "success": true,
  "data": { ... },
  "meta": {
    "requestId": "req-uuid-123",
    "timestamp": "2026-04-25T10:30:00Z"
  }
}

// 错误响应
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "参数验证失败",
    "details": [
      {
        "field": "name",
        "message": "名称不能为空"
      }
    ]
  },
  "meta": {
    "requestId": "req-uuid-123",
    "timestamp": "2026-04-25T10:30:00Z"
  }
}
```

### 2.3 Agent 管理 API

```yaml
# Agent 管理 API

paths:

  # 获取 Agent 列表
  /agents:
    get:
      summary: 获取 Agent 列表
      tags:
        - Agent Management
      parameters:
        - name: province
          in: query
          schema:
            type: string
          description: 省份筛选
        - name: city
          in: query
          schema:
            type: string
          description: 地市筛选
        - name: type
          in: query
          schema:
            type: string
            enum: [sensor, terminal, field-worker, customer-interface, mini-analytics]
        - name: status
          in: query
          schema:
            type: string
            enum: [online, offline, busy, idle]
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        200:
          description: 成功
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  data:
                    type: object
                    properties:
                      items:
                        type: array
                        items:
                          $ref: '#/components/schemas/Agent'
                      pagination:
                        $ref: '#/components/schemas/Pagination'

  # 获取单个 Agent
  /agents/{agentId}:
    get:
      summary: 获取 Agent 详情
      tags:
        - Agent Management
      parameters:
        - name: agentId
          in: path
          required: true
          schema:
            type: string
      responses:
        200:
          description: 成功
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  data:
                    $ref: '#/components/schemas/AgentDetail'

  # Agent 注册
  /agents/register:
    post:
      summary: Agent 注册
      tags:
        - Agent Management
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AgentRegistration'
      responses:
        201:
          description: 注册成功
        409:
          description: Agent 已存在

  # Agent 注销
  /agents/{agentId}/unregister:
    post:
      summary: Agent 注销
      tags:
        - Agent Management
      parameters:
        - name: agentId
          in: path
          required: true
          schema:
            type: string
      responses:
        204:
          description: 注销成功

  # 获取 Agent 状态
  /agents/{agentId}/status:
    get:
      summary: 获取 Agent 实时状态
      tags:
        - Agent Management
      parameters:
        - name: agentId
          in: path
          required: true
          schema:
            type: string
      responses:
        200:
          description: 成功
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  data:
                    $ref: '#/components/schemas/AgentStatus'
```

### 2.4 任务管理 API

```yaml
# 任务管理 API

paths:

  # 提交任务
  /tasks:
    post:
      summary: 提交新任务
      tags:
        - Task Management
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - taskType
                - parameters
              properties:
                taskType:
                  type: string
                  description: 任务类型
                parameters:
                  type: object
                  description: 任务参数
                priority:
                  type: string
                  enum: [CRITICAL, HIGH, NORMAL, LOW]
                  default: NORMAL
                targetAgentId:
                  type: string
                  description: 目标 Agent ID (可选)
                targetAgentType:
                  type: string
                  description: 目标 Agent 类型 (可选)
                timeoutSeconds:
                  type: integer
                  default: 300
                  description: 超时时间
      responses:
        202:
          description: 任务已接受
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  data:
                    type: object
                    properties:
                      taskId:
                        type: string
                      status:
                        type: string
                      acceptedAt:
                        type: string
                        format: date-time

  # 查询任务列表
  /tasks:
    get:
      summary: 查询任务列表
      tags:
        - Task Management
      parameters:
        - name: status
          in: query
          schema:
            type: string
            enum: [pending, queued, dispatched, running, completed, failed, cancelled]
        - name: agentId
          in: query
          schema:
            type: string
        - name: createdAfter
          in: query
          schema:
            type: string
            format: date-time
        - name: createdBefore
          in: query
          schema:
            type: string
            format: date-time
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
      responses:
        200:
          description: 成功

  # 查询任务详情
  /tasks/{taskId}:
    get:
      summary: 查询任务详情
      tags:
        - Task Management
      parameters:
        - name: taskId
          in: path
          required: true
          schema:
            type: string
      responses:
        200:
          description: 成功
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  data:
                    $ref: '#/components/schemas/TaskDetail'

  # 取消任务
  /tasks/{taskId}/cancel:
    post:
      summary: 取消任务
      tags:
        - Task Management
      parameters:
        - name: taskId
          in: path
          required: true
          schema:
            type: string
      responses:
        200:
          description: 取消成功
        400:
          description: 任务无法取消
```

### 2.5 告警 API

```yaml
# 告警 API

paths:

  # 查询告警列表
  /alerts:
    get:
      summary: 查询告警列表
      tags:
        - Alert Management
      parameters:
        - name: severity
          in: query
          schema:
            type: string
            enum: [info, warning, critical]
        - name: status
          in: query
          schema:
            type: string
            enum: [active, acknowledged, resolved]
        - name: startTime
          in: query
          schema:
            type: string
            format: date-time
        - name: endTime
          in: query
          schema:
            type: string
            format: date-time
        - name: province
          in: query
          schema:
            type: string
        - name: city
          in: query
          schema:
            type: string
        - name: page
          in: query
          schema:
            type: integer
      responses:
        200:
          description: 成功

  # 确认告警
  /alerts/{alertId}/acknowledge:
    post:
      summary: 确认告警
      tags:
        - Alert Management
      parameters:
        - name: alertId
          in: path
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                comment:
                  type: string
                acknowledgedBy:
                  type: string
      responses:
        200:
          description: 确认成功

  # 解决告警
  /alerts/{alertId}/resolve:
    post:
      summary: 解决告警
      tags:
        - Alert Management
      parameters:
        - name: alertId
          in: path
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                resolution:
                  type: string
                  description: 解决方案
                resolvedBy:
                  type: string
      responses:
        200:
          description: 解决成功
```

## 3. 数据模型

### 3.1 Agent 模型

```typescript
// Agent 基础信息
interface Agent {
  agentId: string;
  agentType: AgentType;
  name: string;

  // 位置
  location: {
    province: string;
    city: string;
    district?: string;
    detailedAddress?: string;
    coordinates?: {
      longitude: number;
      latitude: number;
    };
  };

  // 连接状态
  status: 'online' | 'offline' | 'busy' | 'idle';
  lastHeartbeat: string;

  // 能力
  capabilities: Capability[];

  // 版本
  version: string;
  sdkVersion: string;
}

// Agent 详细信息
interface AgentDetail extends Agent {
  // 连接信息
  connection: {
    protocol: 'websocket' | 'mqtt' | 'grpc';
    remoteAddress: string;
    connectedAt: string;
    messageCount: number;
  };

  // 性能指标
  metrics: {
    cpuUsage: number;
    memoryUsage: number;
    uptime: number;
  };

  // 负载
  load: {
    activeTasks: number;
    maxTasks: number;
  };

  // 统计
  stats: {
    totalTasks: number;
    completedTasks: number;
    failedTasks: number;
    alertsTriggered: number;
  };
}

// Agent 状态
interface AgentStatus {
  agentId: string;
  status: 'online' | 'offline' | 'busy' | 'idle';
  heartbeat: string;
  metrics: {
    cpuUsage: number;
    memoryUsage: number;
  };
  activeTasks: number;
}
```

### 3.2 Task 模型

```typescript
// 任务
interface Task {
  taskId: string;
  taskType: string;
  priority: 'CRITICAL' | 'HIGH' | 'NORMAL' | 'LOW';

  // 创建信息
  createdAt: string;
  createdBy: string;

  // 目标
  target?: {
    agentId?: string;
    agentType?: string;
    province?: string;
    city?: string;
  };

  // 状态
  status: 'pending' | 'queued' | 'dispatched' | 'running' | 'completed' | 'failed' | 'cancelled';
  progress?: number;

  // 时间
  startedAt?: string;
  completedAt?: string;

  // 结果
  result?: unknown;
  error?: TaskError;
}

// 任务详情
interface TaskDetail extends Task {
  // 完整历史
  history: TaskHistoryEntry[];

  // 关联的 Agent
  assignedAgent?: {
    agentId: string;
    name: string;
    type: string;
  };

  // 参数
  parameters: Record<string, unknown>;
}

// 任务错误
interface TaskError {
  code: string;
  message: string;
  retryable: boolean;
}

// 任务历史
interface TaskHistoryEntry {
  timestamp: string;
  status: string;
  message?: string;
  agentId?: string;
}
```

### 3.3 Alert 模型

```typescript
// 告警
interface Alert {
  alertId: string;
  severity: 'info' | 'warning' | 'critical';

  // 来源
  source: {
    agentId?: string;
    deviceId?: string;
    province: string;
    city: string;
    location?: string;
  };

  // 内容
  alertType: string;
  message: string;

  // 状态
  status: 'active' | 'acknowledged' | 'resolved';
  triggeredAt: string;
  acknowledgedAt?: string;
  resolvedAt?: string;

  // 数据
  data?: Record<string, unknown>;
}

// 告警详情
interface AlertDetail extends Alert {
  // 确认信息
  acknowledgedBy?: string;
  acknowledgedComment?: string;

  // 解决信息
  resolvedBy?: string;
  resolution?: string;

  // 关联任务
  relatedTasks?: string[];

  // 历史
  history: AlertHistoryEntry[];
}
```

## 4. 认证与授权

### 4.1 OAuth 2.0

```yaml
# OAuth 2.0 配置

oauth:
  issuer: https://auth.sgcc-distributed-agent.com
  tokenEndpoint: /oauth/token
  authorizationEndpoint: /oauth/authorize

  clients:
    - clientId: gateway-api
      grantTypes:
        - client_credentials
      scopes:
        - agent:read
        - agent:write
        - task:read
        - task:write
        - alert:read
        - alert:write
        - admin

    - clientId: dashboard
      grantTypes:
        - authorization_code
      scopes:
        - agent:read
        - task:read
        - alert:read
        - alert:write

    - clientId: pico-agent
      grantTypes:
        - client_credentials
      scopes:
        - agent:register
        - task:execute
        - telemetry:write
        - alert:write
```

### 4.2 JWT Token 格式

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "client-id",
    "iss": "https://auth.sgcc-distributed-agent.com",
    "aud": ["api.sgcc-distributed-agent.com"],
    "exp": 1745600000,
    "iat": 1745596400,
    "jti": "token-uuid",
    "scope": [
      "agent:read",
      "agent:write",
      "task:read"
    ],
    "client_type": "gateway",
    "province": "江苏",
    "agent_permissions": [
      "read:own",
      "write:own"
    ]
  }
}
```

## 5. 错误码

### 5.1 错误码定义

| 错误码 | HTTP 状态码 | 说明 |
|--------|------------|------|
| VALIDATION_ERROR | 400 | 参数验证失败 |
| INVALID_REQUEST | 400 | 请求格式错误 |
| UNAUTHORIZED | 401 | 未认证 |
| FORBIDDEN | 403 | 无权限 |
| NOT_FOUND | 404 | 资源不存在 |
| CONFLICT | 409 | 资源冲突 |
| TASK_NOT_CANCELLABLE | 400 | 任务无法取消 |
| AGENT_OFFLINE | 400 | Agent 不在线 |
| RATE_LIMITED | 429 | 请求过于频繁 |
| INTERNAL_ERROR | 500 | 服务器内部错误 |
| SERVICE_UNAVAILABLE | 503 | 服务不可用 |

### 5.2 错误响应示例

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "参数验证失败",
    "details": [
      {
        "field": "priority",
        "message": "priority 必须是 CRITICAL, HIGH, NORMAL, LOW 之一",
        "value": "URGENT"
      }
    ]
  },
  "meta": {
    "requestId": "req-uuid-123",
    "timestamp": "2026-04-25T10:30:00Z"
  }
}
```

## 6. 限流策略

### 6.1 限流配置

```yaml
rate_limiting:
  enabled: true

  # 默认限制
  defaults:
    requests_per_minute: 100
    requests_per_hour: 1000
    burst: 20

  # 按客户端类型
  by_client_type:
    gateway:
      requests_per_minute: 10000
      requests_per_hour: 100000

    dashboard:
      requests_per_minute: 100
      requests_per_hour: 1000

    pico_agent:
      requests_per_minute: 1000
      requests_per_hour: 10000

  # 按端点
  by_endpoint:
    POST /tasks:
      requests_per_minute: 1000

    POST /tasks/batch:
      requests_per_minute: 10

    GET /tasks:
      requests_per_minute: 100
```

## 7. WebSocket API

### 7.1 连接

```
WebSocket URL: wss://api.sgcc-distributed-agent.com/ws/v1

认证: 通过 URL 参数传递 token
wss://api.sgcc-distributed-agent.com/ws/v1?token=<jwt_token>
```

### 7.2 消息格式

```typescript
// 客户端 -> 服务端
interface ClientMessage {
  type: 'subscribe' | 'unsubscribe' | 'ping';
  payload?: unknown;
}

// 服务端 -> 客户端
interface ServerMessage {
  type: 'task' | 'alert' | 'status' | 'pong';
  payload: unknown;
  timestamp: string;
}

// 订阅消息
interface SubscribeMessage {
  type: 'subscribe';
  payload: {
    channels: string[];
  };
}

// 告警消息
interface AlertMessage {
  type: 'alert';
  payload: Alert;
}
```

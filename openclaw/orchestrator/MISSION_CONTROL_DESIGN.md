# Mission Control 详细设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | 1.0.0 |
| 更新日期 | 2026-04-25 |
| 状态 | 草稿 |

---

## 1. Mission Control定位与职责

### 1.1 总部级战略规划

Mission Control是国家电网分布式智能体系统的最高层级编排中心，负责全网战略级决策和协调。

**战略规划职责**：
- 十年电力发展规划制定
- 年度投资计划优化
- 重大工程决策支持
- 政策影响评估分析

**决策模式**：
- AI辅助决策（人工最终审批）
- 多Agent协作推理
- 大规模数据分析支撑

### 1.2 跨省协调与资源调配

**跨省协调范围**：
- 27个省级电网全覆盖
- 跨区电力交易协调
- 省间负荷调度优化
- 丰枯互济资源调配

**资源调配能力**：
- 全国电力平衡预测
- 发电资源优化调度
- 输电能力全局优化
- 新能源消纳协调

### 1.3 应急指挥与决策

**应急指挥等级**：
| 等级 | 场景 | 响应时效 |
|------|------|----------|
| I级 | 全国性重大事故 | 毫秒级 |
| II级 | 跨省重大故障 | 秒级 |
| III级 | 省内重大故障 | 分钟级 |

**指挥链路**：
```
总部应急指挥中心 → 省级Gateway → 地市PicoClaw → 现场执行
```

### 1.4 全网态势感知

**态势感知维度**：
- 负荷态势：全国实时负荷曲线
- 发电态势：各类电源出力状态
- 网络态势：输电网运行状态
- 设备态势：关键设备健康度
- 市场态势：电力交易行情

---

## 2. 整体架构设计

### 2.1 OpenClaw Orchestrator核心组件

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                      MISSION CONTROL ORCHESTRATOR                                │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                         API Gateway Layer                                │   │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │   │ REST API    │  │ WebSocket   │  │  gRPC       │  │  MQTT       │  │   │
│  │   │ Server      │  │ Server      │  │  Server     │  │  Broker     │  │   │
│  │   │ :18880      │  │ :18889      │  │  :18890     │  │  :18883     │  │   │
│  │   └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      │                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                      Core Orchestration Layer                            │   │
│  │                                                                           │   │
│  │   ┌───────────────────┐  ┌───────────────────┐                          │   │
│  │   │  Agent Registry   │  │  Task Scheduler   │                          │   │
│  │   │  & Discovery      │  │  (Priority Queue)│                          │   │
│  │   └───────────────────┘  └───────────────────┘                          │   │
│  │   ┌───────────────────┐  ┌───────────────────┐                          │   │
│  │   │  Message Router  │  │  Session Manager  │                          │   │
│  │   │  (Multi-protocol) │  │  (Redis Cluster)  │                          │   │
│  │   └───────────────────┘  └───────────────────┘                          │   │
│  │   ┌───────────────────┐  ┌───────────────────┐                          │   │
│  │   │  Load Balancer   │  │  Health Monitor   │                          │   │
│  │   │  (27省Gateway)   │  │  (Real-time)      │                          │   │
│  │   └───────────────────┘  └───────────────────┘                          │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      │                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                     Mission Control Agents                                │   │
│  │                                                                           │   │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │   │  Strategic  │  │   Cross-    │  │   Global    │  │    Risk &   │  │   │
│  │   │  Planner    │  │  Provincial│  │  Resource   │  │ Compliance  │  │   │
│  │   │  Agent      │  │ Coordinator │  │  Allocator  │  │   Monitor   │  │   │
│  │   │             │  │   Agent     │  │   Agent     │  │    Agent    │  │   │
│  │   └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │                          ┌─────────────┐                                  │   │
│  │                          │ Emergency   │                                  │   │
│  │                          │  Command    │                                  │   │
│  │                          │   Agent     │                                  │   │
│  │                          └─────────────┘                                  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      │                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                      Integration Layer                                    │   │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │   │   Kafka     │  │   Redis     │  │   Gateway   │  │    MC       │  │   │
│  │   │  Producer   │  │   Cluster   │  │   Client    │  │   Client    │  │   │
│  │   └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 与27省Gateway的连接架构

**连接拓扑**：
```
                    ┌─────────────────────────────────────────┐
                    │         MISSION CONTROL (总部)           │
                    │                                          │
                    │  ┌──────────────────────────────────┐  │
                    │  │   Gateway Connection Manager      │  │
                    │  │   - 27 WebSocket Channels        │  │
                    │  │   - 27 gRPC Streams               │  │
                    │  │   - Load Balancing                │  │
                    │  └──────────────────────────────────┘  │
                    └─────────────────────────────────────────┘
                           │           │           │
           ┌───────────────┼───────────┼───────────┼───────────────┐
           │               │           │           │               │
           ▼               ▼           ▼           ▼               ▼
    ┌───────────┐  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
    │ 华北电网  │  │ 华东电网  │ │ 华中电网  │ │  西北电网  │ │  ...      │
    │ Gateway   │  │ Gateway   │ │ Gateway   │ │  Gateway  │ │           │
    │           │  │           │ │           │ │           │ │           │
    │ ·北京     │  │ ·江苏     │ │ ·湖北     │ │ ·陕西     │ │ ·...      │
    │ ·天津     │  │ ·浙江     │ │ ·湖南     │ │ ·甘肃     │ │           │
    │ ·河北     │  │ ·安徽     │ │ ·河南     │ │ ·青海     │ │           │
    │ ·山西     │  │ ·福建     │ │ ·江西     │ │ ·宁夏     │ │           │
    │ ·山东     │  │ ·上海     │ │ ·重庆     │ │ ·新疆     │ │           │
    └───────────┘  └───────────┘ └───────────┘ └───────────┘ └───────────┘
```

**连接规格**：
| 指标 | 目标值 |
|------|--------|
| Gateway连接数 | 27个省级 |
| WebSocket并发 | 10,000+ |
| gRPC流数 | 500+ |
| 心跳间隔 | 30秒 |
| 超时断开 | 90秒 |

### 2.3 消息总线集成

**Kafka主题设计**：
```yaml
kafka:
  topics:
    # 任务下发
    mc_tasks:
      name: "mc.tasks"
      partitions: 27
      replication_factor: 3
      retention_hours: 168  # 7天

    # 跨省协调
    cross_provincial:
      name: "mc.cross.provincial"
      partitions: 54
      replication_factor: 3
      retention_hours: 72

    # 应急指挥
    emergency:
      name: "mc.emergency"
      partitions: 9
      replication_factor: 5
      retention_hours: 720  # 30天

    # 告警上报
    alerts:
      name: "mc.alerts"
      partitions: 27
      replication_factor: 3
      retention_hours: 720

    # 态势感知
    situational:
      name: "mc.situational"
      partitions: 27
      replication_factor: 3
      retention_hours: 24

    # 交易协调
    trading:
      name: "mc.trading"
      partitions: 54
      replication_factor: 3
      retention_hours: 168
```

**EMQX MQTT主题**：
```
# 总部订阅主题
sgcc/mc/
├── alerts/#              # 全网告警
├── situational/#         # 态势数据
├── trading/#             # 交易信息
└── emergency/#           # 应急事件

# 总部发布主题
sgcc/provincial/{province}/
├── commands/#            # 控制指令
├── tasks/#               # 任务下发
└── broadcasts/#          # 全网广播
```

### 2.4 数据存储架构

**Redis Cluster配置**：
```yaml
redis:
  cluster:
    - host: "mc-redis-1.sgcc.com.cn"
      port: 6379
    - host: "mc-redis-2.sgcc.com.cn"
      port: 6379
    - host: "mc-redis-3.sgcc.com.cn"
      port: 6379
    - host: "mc-redis-4.sgcc.com.cn"
      port: 6379
    - host: "mc-redis-5.sgcc.com.cn"
      port: 6379
    - host: "mc-redis-6.sgcc.com.cn"
      port: 6379

  databases:
    db0: "会话状态"
    db1: "任务队列"
    db2: "Agent注册表"
    db3: "实时负荷"
    db4: "告警缓存"
    db5: "跨省协调锁"
```

**时序数据存储（InfluxDB）**：
```yaml
influxdb:
  url: "http://influxdb-mc.sgcc.com.cn:8086"
  database: "mc_telemetry"
  retention_policies:
    - name: "raw"
      duration: "7d"
    - name: "1h_avg"
      duration: "30d"
      resolution: "1h"
    - name: "1d_avg"
      duration: "365d"
      resolution: "1d"
```

---

## 3. 核心Agent设计

### 3.1 Strategic Planner Agent（战略规划）

**职责**：十年规划、年度投资计划、重大工程决策支持

**能力矩阵**：
| 能力 | 描述 | 决策延迟 |
|------|------|----------|
| 长期负荷预测 | 10年尺度区域负荷预测 | 分钟级 |
| 投资回报分析 | 项目IRR/NPV计算 | 分钟级 |
| 资源规划优化 | 电源/网架规划优化 | 分钟级 |
| 政策影响评估 | 电价/碳排放政策影响 | 秒级 |

**输入数据**：
- 历史负荷数据（10年+）
- 经济发展规划
- 电源规划数据
- 碳排放政策
- 电网拓扑数据

**输出产物**：
- 十年电力平衡方案
- 年度投资计划建议
- 重大项目优先级排序
- 政策调整建议

**配置规格**：
```python
# Strategic Planner Agent配置
STRATEGIC_PLANNER_CONFIG = {
    "instance_count": 2,
    "ha_mode": "active-standby",
    "model": "claude-sonnet-4",
    "context_window": "200K tokens",
    "decision_latency": "minutes",
    "max_concurrent_planning": 5,
}
```

### 3.2 Cross-Provincial Coordinator Agent（跨省协调）

**职责**：跨区电力调度、丰枯互济、省间交易协调

**协调场景**：
| 场景 | 触发条件 | 协调范围 |
|------|----------|----------|
| 电力余缺互济 | 某省负荷缺口>5% | 相关省份 |
| 跨区交易 | 省间价格差>阈值 | 买卖双方 |
| 新能源消纳 | 弃风/弃光>阈值 | 周边省份 |
| 故障互助 | 某省故障停电 | 周边省份 |

**协作流程**：
```
1. 监测省间电力流
2. 检测协调需求
3. 生成协调方案
4. 向相关省Gateway下发协调指令
5. 跟踪执行结果
6. 评估协调效果
```

**配置规格**：
```python
# Cross-Provincial Coordinator配置
CROSS_PROVINCIAL_CONFIG = {
    "instance_count": 4,
    "ha_mode": "active-active",
    "coordination_regions": [
        "华东", "华北", "华中", "东北", "西北", "西南"
    ],
    "decision_latency": "seconds",
    "max_concurrent_coordinations": 100,
    "consensus_timeout": 30,  # 秒
}
```

### 3.3 Emergency Command Agent（应急指挥）

**职责**：重大事故应急指挥、预案启动、资源调度

**事故分级**：
```python
class EmergencyLevel(Enum):
    LEVEL_1 = 1  # 特别重大
    LEVEL_2 = 2  # 重大
    LEVEL_3 = 3  # 较大
    LEVEL_4 = 4  # 一般
```

**应急流程**：
```
┌─────────────────────────────────────────────────────────────────┐
│                    应急指挥流程                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐                                                │
│  │  事故检测    │                                                │
│  └──────┬───────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │  等级判定    │  ──→ I级/II级/III级/IV级                       │
│  └──────┬───────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │  预案匹配    │  ──→ 读取应急预案                               │
│  └──────┬───────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │  资源调度    │  ──→ 下发救援指令                              │
│  └──────┬───────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │  进度跟踪    │  ──→ 实时状态反馈                              │
│  └──────┬───────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │  事件归档    │  ──→ 复盘分析                                   │
│  └──────────────┘                                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**配置规格**：
```python
# Emergency Command Agent配置
EMERGENCY_COMMAND_CONFIG = {
    "instance_count": 1,
    "ha_mode": "active-hot-standby",
    "decision_latency": "milliseconds",
    "pre_plan_cache_size": 1000,
    "max_concurrent_emergencies": 10,
    "notification_channels": ["SMS", "WeChat", "Voice"],
}
```

### 3.4 Global Resource Allocator Agent（资源调配）

**职责**：全国范围的电力资源优化配置

**优化目标**：
- 发电成本最小化
- 输电损耗最小化
- 新能源消纳最大化
- 系统安全性最大化

**优化周期**：
| 类型 | 周期 | 时效要求 |
|------|------|----------|
| 日前调度 | 24小时 | 15分钟 |
| 小时级调度 | 1小时 | 5分钟 |
| 分钟级调度 | 15分钟 | 1分钟 |
| 实时调度 | 5分钟 | 秒级 |

**配置规格**：
```python
# Global Resource Allocator配置
RESOURCE_ALLOCATOR_CONFIG = {
    "instance_count": 2,
    "ha_mode": "active-standby",
    "optimization_interval": 300,  # 5分钟
    "optimization_horizon": 24,  # 24小时
    "generation_units": 5000,
    "transmission_lines": 10000,
    "decision_latency": "minutes",
}
```

### 3.5 Risk & Compliance Monitor Agent（风险合规）

**职责**：风险预警、合规审查、安全监管

**监控维度**：
| 类型 | 指标 | 阈值 |
|------|------|------|
| 市场风险 | 价格波动 | ±10% |
| 运行风险 | 备用率 | <15% |
| 安全风险 | 线路潮流 | >90% |
| 合规风险 | 交易合规 | 100% |
| 网络风险 | 攻击检测 | 实时 |

**告警级别**：
```python
class RiskLevel(Enum):
    GREEN = 0   # 正常
    YELLOW = 1  # 预警
    ORANGE = 2  # 较高风险
    RED = 3     # 高风险
    BLACK = 4   # 极高风险
```

**配置规格**：
```python
# Risk & Compliance Monitor配置
RISK_MONITOR_CONFIG = {
    "instance_count": 3,
    "ha_mode": "active-active",
    "monitoring_interval": 1,  # 1秒
    "risk_indicators": 100,
    "compliance_rules": 500,
    "decision_latency": "seconds",
}
```

---

## 4. 跨省协调机制

### 4.1 省间负荷调度

**调度协议**：
```python
# 省间负荷调度消息格式
{
    "header": {
        "message_id": "uuid-v4",
        "timestamp": "2026-04-25T10:30:00.123Z",
        "source": "mc-cross-provincial-001",
        "target": ["gateway-js-001", "gateway-zj-001"]
    },
    "envelope": {
        "message_type": "CROSS_PROVINCIAL_LOAD_DISPATCH",
        "priority": "HIGH",
        "correlation_id": "dispatch-uuid"
    },
    "payload": {
        "dispatch_type": "peak_shaving",  # or "valley_filling"
        "source_province": "华东-江苏",
        "target_provinces": ["华东-浙江"],
        "power_mw": 500,
        "duration_hours": 4,
        "start_time": "2026-04-25T14:00:00Z",
        "price_cny_mwh": 450,
        "requires_ack": true,
        "ack_timeout_seconds": 60
    }
}
```

**协调算法**：
```
1. 负荷预测聚合（27省）
2. 区域电力平衡计算
3. 最优跨区调度方案
4. 省间价格谈判
5. 调度指令下发
6. 执行跟踪与调整
```

### 4.2 跨区故障互助

**互助触发条件**：
- 单省发电装机故障>5%
- 跨省输电通道故障
- 区域电网解列
- 重大自然灾害

**互助流程**：
```
A省故障
    │
    ▼
Mission Control检测
    │
    ▼
计算互助需求
    │
    ▼
向B省、C省发送互助请求
    │
    ├──► B省确认响应 → 启动备用容量
    └──► C省确认响应 → 启动备用容量
    │
    ▼
跨省调度指令下发
    │
    ▼
执行跟踪与评估
```

### 4.3 资源应急调配

**调配资源类型**：
| 类型 | 调配能力 | 响应时间 |
|------|----------|----------|
| 旋转备用 | 5000MW | 分钟级 |
| 调峰电源 | 10000MW | 15分钟 |
| 应急电源 | 2000MW | 小时级 |
| 省间互济 | 50000MW | 实时 |

### 4.4 协调协议设计

**协调状态机**：
```
┌──────────┐    send_request    ┌──────────────┐
│  IDLE    │ ─────────────────►│  REQUESTED   │
└──────────┘                   └──────┬───────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │ack              │nack              │timeout
                    ▼                 ▼                  ▼
           ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
           │   ACCEPTED  │   │   REJECTED   │   │   TIMEOUT    │
           └──────┬───────┘   └──────────────┘   └──────┬───────┘
                  │                                        │
                  │ execute                                │
                  ▼                                        ▼
           ┌──────────────┐                        ┌──────────────┐
           │  EXECUTING   │ ────────────────────► │    IDLE      │
           └──────┬───────┘      complete         └──────────────┘
                  │
                  │ fail
                  ▼
           ┌──────────────┐
           │   FAILED     │
           └──────────────┘
```

---

## 5. 应急指挥流程

### 5.1 预案自动匹配

**预案库结构**：
```python
class EmergencyPrePlan:
    plan_id: str
    name: str
    level: EmergencyLevel
    trigger_conditions: List[Condition]
    actions: List[EmergencyAction]
    resources: Dict[str, int]
    involved_provinces: List[str]
    estimated_duration_hours: float
    contact_groups: List[str]
```

**匹配算法**：
```
1. 提取事故特征（类型、位置、规模、影响）
2. 匹配触发条件
3. 计算匹配度分数
4. 选择最优预案
5. 如无匹配预案，生成临时方案
```

### 5.2 资源调度指令

**指令格式**：
```json
{
    "command_id": "cmd-uuid",
    "command_type": "EMERGENCY_RESOURCE_DISPATCH",
    "priority": "CRITICAL",
    "source": "mc-emergency-command-001",
    "targets": [
        {
            "province": "江苏",
            "gateway": "gateway-js-001",
            "resource_type": "reserve_power",
            "quantity_mw": 1000,
            "dispatch_time": "2026-04-25T10:35:00Z",
            "duration_hours": 24
        }
    ],
    "execution_mode": "immediate",
    "requires_feedback": true,
    "feedback_interval_seconds": 300
}
```

### 5.3 指挥链路上报

**上报链路**：
```
现场执行层（PicoClaw）
        │
        │ 状态上报
        ▼
地市协调层（地市Gateway）
        │
        │ 聚合上报
        ▼
省级指挥层（省级Gateway）
        │
        │ 综合上报
        ▼
总部指挥层（Mission Control）
        │
        │ 决策下达
        ▼
省级执行层
        │
        ▼
地市执行层
        │
        ▼
现场执行层
```

**上报内容**：
| 上报类型 | 频率 | 内容 |
|----------|------|------|
| 应急启动 | 即时 | 启动时间、级别、预案 |
| 进度报告 | 5分钟 | 执行进度、发现问题 |
| 资源使用 | 15分钟 | 资源到位数量、使用情况 |
| 事件升级 | 即时 | 升级原因、影响范围 |
| 应急结束 | 即时 | 结束时间、持续时长、效果评估 |

### 5.4 多省协同

**协同组织架构**：
```
                    ┌─────────────────────┐
                    │   总部应急指挥部     │
                    │   (Mission Control)  │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
         ▼                     ▼                     ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  省A应急指挥   │  │  省B应急指挥   │  │  省C应急指挥   │
│                 │  │                 │  │                 │
│ ·资源调配       │  │ ·资源调配       │  │ ·资源调配       │
│ ·进度跟踪       │  │ ·进度跟踪       │  │ ·进度跟踪       │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                     │                     │
         └─────────────────────┼─────────────────────┘
                               │
                    ┌──────────┴──────────┐
                    │   跨省协调指令      │
                    └─────────────────────┘
```

---

## 6. 性能指标

### 6.1 核心指标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 管理的Gateway数 | 27个省级 | 全覆盖 |
| 并发任务数 | 10,000+ | 万级并发 |
| 跨省协调延迟 | <1秒 | P99 |
| 应急响应延迟 | <100ms | 毫秒级 |
| 消息吞吐量 | 100,000/秒 | 峰值 |
| API响应时间 | <200ms | P99 |
| 系统可用性 | 99.999% | 年度99.999% |

### 6.2 Agent级指标

| Agent | 决策延迟 | 并发处理 |
|-------|----------|----------|
| Strategic Planner | 分钟级 | 5 |
| Cross-Provincial Coordinator | 秒级 | 100 |
| Emergency Command | 毫秒级 | 10 |
| Global Resource Allocator | 分钟级 | 10 |
| Risk & Compliance Monitor | 秒级 | 1000 |

### 6.3 可靠性指标

| 指标 | 目标值 |
|------|--------|
| 单点故障恢复 | <30秒 |
| 数据同步RPO | <5秒 |
| 故障切换RTO | <60秒 |
| 消息持久化 | 99.9999% |
| 告警零漏报 | 99.99% |

### 6.4 容量规划

| 阶段 | Gateway数 | 并发任务 | 存储容量 |
|------|-----------|----------|----------|
| Y1 | 1-3 | 1,000 | 10TB |
| Y2 | 27 | 10,000 | 100TB |
| Y3 | 27+备 | 50,000 | 500TB |
| Y5 | 27×2 | 100,000 | 2PB |

---

## 7. 高可用设计

### 7.1 部署架构

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              高可用部署架构                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│                          ┌─────────────────────┐                                │
│                          │    负载均衡器       │                                │
│                          │   (VIP + Keepalived)│                                │
│                          └──────────┬──────────┘                                │
│                                     │                                            │
│                    ┌─────────────────┼─────────────────┐                        │
│                    │                 │                 │                        │
│                    ▼                 ▼                 ▼                        │
│           ┌───────────────┐ ┌───────────────┐ ┌───────────────┐             │
│           │  Mission      │ │  Mission      │ │  Mission      │             │
│           │  Control #1   │ │  Control #2   │ │  Control #3   │             │
│           │  Active       │ │  Standby      │ │  Standby      │             │
│           └───────┬───────┘ └───────┬───────┘ └───────┬───────┘             │
│                   │                 │                 │                        │
│                   └─────────────────┼─────────────────┘                        │
│                                     │                                            │
│                          ┌──────────┴──────────┐                               │
│                          │   共享存储         │                               │
│                          │   (GlusterFS/NFS)   │                               │
│                          └──────────┬──────────┘                               │
│                                     │                                            │
│         ┌───────────────────────────┼───────────────────────────┐              │
│         │                           │                           │              │
│         ▼                           ▼                           ▼              │
│  ┌───────────────┐         ┌───────────────┐         ┌───────────────┐       │
│  │  Redis        │         │  Redis        │         │  Redis        │       │
│  │  Cluster #1   │◄───────►│  Cluster #2   │◄───────►│  Cluster #3   │       │
│  └───────────────┘         └───────────────┘         └───────────────┘       │
│                                                                                  │
│                          ┌─────────────────────┐                                │
│                          │   Kafka Cluster    │                                │
│                          │   (3 Broker × 3)   │                                │
│                          └─────────────────────┘                                │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 7.2 故障切换机制

```python
# 故障切换流程

class FailoverController:
    async def monitor_health(self):
        """健康监控"""
        while True:
            for instance in self.instances:
                health = await self.check_health(instance)
                if not health:
                    await self.handle_instance_failure(instance)

    async def handle_instance_failure(self, instance):
        """处理实例故障"""
        # 1. 标记为不可用
        await self.mark_unavailable(instance)

        # 2. 提升备机
        standby = await self.promote_standby()
        if standby:
            # 3. 更新路由
            await self.update_routes(standby)
            # 4. 通知相关方
            await self.notify_stakeholders(instance, standby)

        # 5. 启动故障恢复
        await self.schedule_recovery(instance)
```

---

## 8. 安全设计

### 8.1 认证授权

```yaml
security:
  authentication:
    method: "mtls"
    ca_cert_path: "/etc/mc/certs/ca.crt"
    cert_path: "/etc/mc/certs/server.crt"
    key_path: "/etc/mc/certs/server.key"

  authorization:
    rbac:
      enabled: true
      model: "ABAC"
      policies:
        - role: "strategic_planner"
          permissions: ["read:strategy", "write:plan"]
        - role: "emergency_commander"
          permissions: ["*"]
```

### 8.2 通信安全

```yaml
security:
  communication:
    tls_version: "1.3"
    cipher_suites:
      - "TLS_AES_256_GCM_SHA384"
      - "TLS_CHACHA20_POLY1305_SHA256"
    mqtt_tls: true
    websocket_tls: true
```

---

## 9. 配置完整示例

```yaml
# mission_control.yaml - 完整配置

mission_control:
  id: mc-001
  name: "国家电网总部指挥中心"
  region: "华北"

  # API配置
  api:
    rest:
      host: "0.0.0.0"
      port: 18880
      workers: 16
    websocket:
      host: "0.0.0.0"
      port: 18889
      max_connections: 10000
    grpc:
      host: "0.0.0.0"
      port: 18890
      max_concurrent_calls: 1000
    mqtt:
      host: "0.0.0.0"
      port: 18883
      max_connections: 50000

  # Gateway连接配置
  gateway_connections:
    heartbeat_interval_seconds: 30
    disconnect_timeout_seconds: 90
    reconnect_max_attempts: 10
    connection_pool_size: 100

  # Agent配置
  agents:
    strategic_planner:
      instances: 2
      ha_mode: "active-standby"
    cross_provincial_coordinator:
      instances: 4
      ha_mode: "active-active"
    emergency_command:
      instances: 1
      ha_mode: "active-hot-standby"
    global_resource_allocator:
      instances: 2
      ha_mode: "active-standby"
    risk_compliance_monitor:
      instances: 3
      ha_mode: "active-active"

  # Kafka配置
  kafka:
    brokers:
      - "kafka-mc-1.sgcc.com.cn:9092"
      - "kafka-mc-2.sgcc.com.cn:9092"
      - "kafka-mc-3.sgcc.com.cn:9092"
    topics:
      tasks: "mc.tasks"
      cross_provincial: "mc.cross.provincial"
      emergency: "mc.emergency"
      alerts: "mc.alerts"
      situational: "mc.situational"
      trading: "mc.trading"

  # Redis配置
  redis:
    cluster:
      - host: "mc-redis-1.sgcc.com.cn"
        port: 6379
      - host: "mc-redis-2.sgcc.com.cn"
        port: 6379
      - host: "mc-redis-3.sgcc.com.cn"
        port: 6379
      - host: "mc-redis-4.sgcc.com.cn"
        port: 6379
      - host: "mc-redis-5.sgcc.com.cn"
        port: 6379
      - host: "mc-redis-6.sgcc.com.cn"
        port: 6379

  # 高可用配置
  ha:
    enabled: true
    heartbeat_interval: 5
    failover_timeout: 30

  # 监控配置
  monitoring:
    metrics_enabled: true
    metrics_port: 9090
    tracing_enabled: true
    tracing_endpoint: "http://jaeger.sgcc.com.cn:14268"
    log_level: "INFO"
```

---

## 附录

### A. 消息类型汇总

| 消息类型 | 方向 | 优先级 | 说明 |
|----------|------|--------|------|
| TASK_REQUEST | 下发 | HIGH | 任务下发 |
| TASK_RESPONSE | 上报 | NORMAL | 任务结果 |
| ALERT_NOTIFY | 上报 | CRITICAL | 告警通知 |
| COMMAND_EXECUTE | 下发 | CRITICAL | 控制指令 |
| STATUS_REPORT | 上报 | NORMAL | 状态报告 |
| CROSS_PROVINCIAL | 横向 | HIGH | 跨省协调 |
| EMERGENCY_DISPATCH | 下发 | CRITICAL | 应急调度 |
| TRADING_REQUEST | 双向 | HIGH | 交易请求 |

### B. 关键类列表

| 模块 | 类名 | 用途 |
|------|------|------|
| orchestrator | MissionControlOrchestrator | 主编排器 |
| orchestrator | AgentRegistry | Agent注册表 |
| orchestrator | TaskScheduler | 任务调度器 |
| orchestrator | MessageRouter | 消息路由器 |
| orchestrator | GatewayConnectionManager | Gateway连接管理 |
| agents | StrategicPlannerAgent | 战略规划Agent |
| agents | CrossProvincialCoordinatorAgent | 跨省协调Agent |
| agents | EmergencyCommandAgent | 应急指挥Agent |
| agents | GlobalResourceAllocatorAgent | 资源调配Agent |
| agents | RiskComplianceMonitorAgent | 风险合规Agent |
| ha | FailoverController | 故障切换控制器 |
| ha | HealthMonitor | 健康监控器 |

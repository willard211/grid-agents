# 系统架构总览

## 1. 设计目标

构建一套**三级分布式智能体架构**，支撑国家电网全网级（总部）的智能化运营。

## 2. 架构层次

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           MISSION CONTROL (总部指挥中心)                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                     OPENCLAW ORCHESTRATOR AGENT                          │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │   │
│  │  │  Strategic  │  │  Cross-Prov │  │   Global    │  │   Risk &    │    │   │
│  │  │  Planner    │  │  Coordinator│  │  Resource   │  │   Compliance │    │   │
│  │  │  Agent      │  │  Agent      │  │  Allocator  │  │   Monitor   │    │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────┘
                                           │
                    ┌───────────────────────┼───────────────────────┐
                    │    WebSocket          │   REST/gRPC           │
                    │  (实时指令)           │  (批量/异步)           │
┌───────────────────┼───────────────────────┼───────────────────────┼───────────────────┐
│                   │    PROVINCIAL BRAIN   │                       │                   │
│  华北电网         │    (华东电网)         │    华中电网            │   ...             │
│                   │                       │                       │                   │
│  OpenClaw Gateway │    OpenClaw Gateway   │   OpenClaw Gateway   │                   │
│  ┌─────────────┐  │  ┌─────────────┐     │  ┌─────────────┐      │                   │
│  │ Provincial  │  │  │ Provincial  │     │  │ Provincial  │      │                   │
│  │ Tactical    │  │  │ Tactical    │     │  │ Tactical    │      │                   │
│  │ Coordinator │  │  │ Coordinator │     │  │ Coordinator │      │                   │
│  └─────────────┘  │  └─────────────┘     │  └─────────────┘      │                   │
│                    │                       │                       │                   │
│  ┌─────────────┐  │  ┌─────────────┐     │  ┌─────────────┐      │                   │
│  │  Domain     │  │  │  Domain     │     │  │  Domain     │      │                   │
│  │  Expert     │  │  │  Expert     │     │  │  Expert     │      │                   │
│  │  Agents     │  │  │  Agents     │     │  │  Agents     │      │                   │
│  └─────────────┘  │  └─────────────┘     │  └─────────────┘      │                   │
└───────────────────┼───────────────────────┼───────────────────────┼───────────────────┘
                    │                       │                       │
        ┌───────────┴───────┐       ┌───────┴────────┐       ┌───────┴───────┐
        │  PICOCLAW LAYER   │       │  PICOCLAW LAYER │       │  PICOCLAW LAYER │
        │  (地市/县级智能体) │       │                 │       │                 │
        │                    │       │                 │       │                 │
        │  ┌───┐  ┌───┐  ┌───┐│       │                 │       │                 │
        │  │ P │  │ P │  │ P ││       │                 │       │                 │
        │  │ C │  │ C │  │ C ││       │                 │       │                 │
        │  └───┘  └───┘  └───┘│       │                 │       │                 │
        │    │      │      │  │       │                 │       │                 │
        │  [传感器] [终端] [设备]│       │                 │       │                 │
        └────────────────────┘       └─────────────────┘       └─────────────────┘
```

## 3. 三级智能体职责

### Level 1: 总部 Mission Control

| 智能体 | 职责 | 决策延迟 |
|--------|------|----------|
| Strategic Planner | 十年规划、年度投资计划 | 分钟级 |
| Cross-Provincial Coordinator | 跨区电力调度、省间交易 | 秒级 |
| Global Resource Allocator | 全国电力资源优化配置 | 分钟级 |
| Risk & Compliance Monitor | 风险预警、合规审查 | 秒级 |
| Emergency Command | 重大事故应急指挥 | 毫秒级 |

### Level 2: 省级 Provincial Brain

| 智能体 | 职责 | 支撑业务 |
|--------|------|----------|
| Provincial Tactical Coordinator | 省内战术协调、任务分发 | 日常运营 |
| Grid Operations Expert | 负荷预测、故障检测 | 调度控制 |
| Customer Service Intelligence | 95598工单智能处理 | 客户中心 |
| Data Analytics | 用电行为分析、设备健康度 | 数据中心 |
| Integration Bridge | SAP/ERP、GIS、SCADA接入 | 信息通信 |

### Level 3: 地市 PicoClaw Agents

| 类型 | 部署 | 功能 |
|------|------|------|
| Sensor Agent | 变电站 | 设备状态采集、异常检测 |
| Terminal Agent | 环网柜 | 当地控制指令执行 |
| Field Worker Agent | 运维班组 | 巡检任务、现场数据上报 |
| Customer Interface Agent | 营业厅 | 简单查询、预约受理 |
| Mini-Analytics Agent | 区县公司 | 局部数据聚合、报表生成 |

## 4. 规模指标

| 层级 | 指标 | 目标值 |
|------|------|--------|
| Mission Control | 并发任务数 | 10,000+ |
| Mission Control | WebSocket连接 | 10,000+ |
| 省级 Gateway | 管理的PicoClaw | 500+ |
| 省级 Gateway | 日处理工单 | 10万+ |
| PicoClaw | 内存占用 | <50MB |
| PicoClaw | 启动时间 | <3秒 |

## 5. 技术选型

| 组件 | 选型 | 说明 |
|------|------|------|
| 主大脑框架 | OpenClaw + Swarms | Gateway架构，多Agent编排 |
| 轻量级Agent | PicoClaw (自研) | <50MB边缘部署 |
| 实时通信 | WebSocket | 指令下发、状态上报 |
| 物联网通信 | MQTT | 低带宽设备接入 |
| 高性能通信 | gRPC | 双向流、复杂推理 |
| 消息队列 | Kafka | 跨系统异步集成 |
| 缓存/状态 | Redis Cluster | 分布式状态管理 |

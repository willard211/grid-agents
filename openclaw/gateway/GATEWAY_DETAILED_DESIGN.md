# OpenClaw Gateway 详细设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | 1.0.0 |
| 更新日期 | 2026-04-25 |
| 状态 | 草稿 |

---

## 1. 概述

### 1.1 定位

OpenClaw Gateway 是国家电网分布式智能体系统的省级核心组件，部署于27个省级节点，负责管理500万+ PicoClaw终端连接、协调Domain Expert Agents、以及与总部Mission Control通信。

### 1.2 技术栈

- **运行时**: Python 3.11+
- **通信协议**: WebSocket + MQTT + gRPC
- **缓存/会话**: Redis Cluster
- **消息队列**: Apache Kafka
- **网络模型**: asyncio + uvloop

### 1.3 性能目标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 并发连接数 | 10,000+ | 单实例 |
| 消息吞吐量 | 50,000/秒 | 峰值 |
| 消息延迟 (P99) | <50ms | 端到端 |
| 任务调度延迟 (P99) | <5ms | 调度器内部 |
| 系统可用性 | 99.99% | 年度 |

---

## 2. 核心架构

### 2.1 模块划分

```
┌─────────────────────────────────────────────────────────────────┐
│                      Gateway 核心模块                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      API Layer                            │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │   │
│  │   │ REST API│  │WebSocket│  │  gRPC   │  │  MQTT   │    │   │
│  │   │ Server  │  │ Server  │  │ Server  │  │ Broker  │    │   │
│  │   └─────────┘  └─────────┘  └─────────┘  └─────────┘    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Core Services                         │   │
│  │   ┌───────────────┐  ┌───────────────┐                 │   │
│  │   │Connection     │  │Message        │                 │   │
│  │   │Manager        │  │Router         │                 │   │
│  │   └───────────────┘  └───────────────┘                 │   │
│  │   ┌───────────────┐  ┌───────────────┐                 │   │
│  │   │Task           │  │Agent          │                 │   │
│  │   │Scheduler      │  │Registry       │                 │   │
│  │   └───────────────┘  └───────────────┘                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Integration Layer                     │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │   │
│  │   │  Redis   │  │  Kafka  │  │Expert   │  │  MC     │  │   │
│  │   │ Client   │  │ Producer│  │ Agent   │  │ Client  │  │   │
│  │   └─────────┘  └─────────┘  └─────────┘  └─────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 接口定义

#### 2.2.1 Connection Manager 接口

```python
# connection_manager.py

from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum
from typing import Optional, Dict, List, Callable
from asyncio import StreamReader, StreamWriter
import uuid

class ConnectionState(Enum):
    CONNECTING = "connecting"
    CONNECTED = "connected"
    AUTHENTICATED = "authenticated"
    DISCONNECTING = "disconnecting"
    DISCONNECTED = "disconnected"

class ConnectionProtocol(Enum):
    WEBSOCKET = "websocket"
    MQTT = "mqtt"
    GRPC = "grpc"

@dataclass
class Connection:
    connection_id: str
    agent_id: str
    protocol: ConnectionProtocol
    remote_address: str
    state: ConnectionState
    connected_at: float
    last_heartbeat: float
    metadata: Dict[str, str]

class IConnectionManager(ABC):
    """连接管理器接口"""

    @abstractmethod
    async def register_connection(self, agent_id: str, protocol: ConnectionProtocol,
                                   reader: StreamReader, writer: StreamWriter,
                                   metadata: Dict[str, str]) -> Connection:
        """注册新连接"""
        pass

    @abstractmethod
    async def unregister_connection(self, connection_id: str) -> None:
        """注销连接"""
        pass

    @abstractmethod
    async def get_connection(self, connection_id: str) -> Optional[Connection]:
        """获取连接信息"""
        pass

    @abstractmethod
    async def get_agent_connections(self, agent_id: str) -> List[Connection]:
        """获取Agent的所有连接"""
        pass

    @abstractmethod
    async def update_heartbeat(self, connection_id: str) -> None:
        """更新心跳时间戳"""
        pass

    @abstractmethod
    async def get_active_connections_count(self) -> int:
        """获取活跃连接数"""
        pass

    @abstractmethod
    async def on_connection_event(self, event_type: str,
                                   handler: Callable[[Connection], None]) -> None:
        """注册连接事件处理器"""
        pass
```

#### 2.2.2 Message Router 接口

```python
# message_router.py

from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum
from typing import Optional, Dict, List, Any
import json

class MessagePriority(Enum):
    CRITICAL = 0   # 毫秒级, 电网保护
    HIGH = 1       # 秒级, 故障处理
    NORMAL = 2     # 分钟级, 日常任务
    LOW = 3        # 可延迟, 后台任务

class MessageType(Enum):
    TASK_REQUEST = "TASK_REQUEST"
    TASK_RESPONSE = "TASK_RESPONSE"
    TASK_CANCEL = "TASK_CANCEL"
    STATUS_REPORT = "STATUS_REPORT"
    HEARTBEAT = "HEARTBEAT"
    SYNC_REQUEST = "SYNC_REQUEST"
    ALERT_NOTIFY = "ALERT_NOTIFY"
    ALERT_ACK = "ALERT_ACK"
    ALERT_RESOLVE = "ALERT_RESOLVE"
    COMMAND_EXECUTE = "COMMAND_EXECUTE"
    COMMAND_RESULT = "COMMAND_RESULT"
    APPROVAL_REQUEST = "APPROVAL_REQUEST"
    APPROVAL_RESPONSE = "APPROVAL_RESPONSE"
    QUERY_REQUEST = "QUERY_REQUEST"
    QUERY_RESPONSE = "QUERY_RESPONSE"

@dataclass
class RoutingRule:
    rule_id: str
    name: str
    priority: int
    condition: Dict[str, Any]  # 路由条件
    target_queue: str
    target_handlers: List[str]
    enabled: bool = True

@dataclass
class RoutedMessage:
    message_id: str
    message_type: MessageType
    priority: MessagePriority
    source_agent_id: str
    target_agent_id: Optional[str]
    payload: Any
    routing_path: List[str]
    timestamp: float

class IMessageRouter(ABC):
    """消息路由器接口"""

    @abstractmethod
    async def route_message(self, message: Dict[str, Any]) -> RoutedMessage:
        """路由消息"""
        pass

    @abstractmethod
    async def register_rule(self, rule: RoutingRule) -> None:
        """注册路由规则"""
        pass

    @abstractmethod
    async def unregister_rule(self, rule_id: str) -> None:
        """注销路由规则"""
        pass

    @abstractmethod
    async def get_queue_depth(self, queue_name: str) -> int:
        """获取队列深度"""
        pass

    @abstractmethod
    async def get_pending_messages(self) -> Dict[str, int]:
        """获取各队列待处理消息数"""
        pass
```

#### 2.2.3 Task Scheduler 接口

```python
# task_scheduler.py

from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional, Dict, List, Any, Callable
from datetime import datetime
import uuid

class TaskStatus(Enum):
    PENDING = "pending"           # 已提交,待调度
    QUEUED = "queued"             # 已入队
    DISPATCHED = "dispatched"    # 已分发到Agent
    RUNNING = "running"           # 执行中
    COMPLETED = "completed"      # 已完成
    FAILED = "failed"            # 失败
    CANCELLED = "cancelled"       # 已取消

class TaskPriority(Enum):
    CRITICAL = 0
    HIGH = 1
    NORMAL = 2
    LOW = 3

@dataclass
class Task:
    task_id: str
    task_type: str
    priority: TaskPriority
    status: TaskStatus

    # 创建信息
    created_at: datetime
    created_by: str

    # 目标
    target_agent_id: Optional[str] = None
    target_agent_type: Optional[str] = None
    target_province: Optional[str] = None
    target_city: Optional[str] = None

    # 参数
    parameters: Dict[str, Any] = field(default_factory=dict)

    # 时间戳
    scheduled_at: Optional[datetime] = None
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None

    # 状态
    progress: float = 0.0
    assigned_agent_id: Optional[str] = None

    # 结果
    result: Optional[Any] = None
    error: Optional[Dict[str, Any]] = None

    # 追踪
    history: List[Dict[str, Any]] = field(default_factory=list)

    # 超时配置
    timeout_seconds: int = 300
    max_retries: int = 3

class ITaskScheduler(ABC):
    """任务调度器接口"""

    @abstractmethod
    async def submit_task(self, task: Task) -> str:
        """提交任务,返回task_id"""
        pass

    @abstractmethod
    async def cancel_task(self, task_id: str) -> bool:
        """取消任务"""
        pass

    @abstractmethod
    async def get_task_status(self, task_id: str) -> Optional[Task]:
        """获取任务状态"""
        pass

    @abstractmethod
    async def update_task_progress(self, task_id: str, progress: float) -> None:
        """更新任务进度"""
        pass

    @abstractmethod
    async def complete_task(self, task_id: str, result: Any) -> None:
        """完成任务"""
        pass

    @abstractmethod
    async def fail_task(self, task_id: str, error: Dict[str, Any]) -> None:
        """标记任务失败"""
        pass

    @abstractmethod
    async def get_pending_tasks(self, limit: int = 100) -> List[Task]:
        """获取待调度任务"""
        pass

    @abstractmethod
    async def on_task_event(self, event_type: str,
                            handler: Callable[[Task], None]) -> None:
        """注册任务事件处理器"""
        pass
```

#### 2.2.4 Agent Registry 接口

```python
# agent_registry.py

from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional, Dict, List, Set
from datetime import datetime

class AgentType(Enum):
    PICOCLAW = "picoclaw"
    EXPERT = "expert"
    BRIDGE = "bridge"

class AgentStatus(Enum):
    ONLINE = "online"
    OFFLINE = "offline"
    BUSY = "busy"
    IDLE = "idle"

class Tier(Enum):
    TIER_2 = 2  # 省级
    TIER_3 = 3  # 地市/县级

@dataclass
class Capability:
    name: str
    version: str
    parameters: Optional[Dict[str, str]] = None

@dataclass
class AgentLoad:
    active_tasks: int = 0
    max_tasks: int = 100
    cpu_usage: float = 0.0
    memory_usage: float = 0.0

@dataclass
class AgentRegistryEntry:
    agent_id: str
    agent_type: AgentType
    tier: Tier

    # 位置
    province: str
    city: Optional[str] = None
    district: Optional[str] = None

    # 连接信息
    connection: Dict[str, any] = field(default_factory=dict)
    status: AgentStatus = AgentStatus.OFFLINE
    connected_at: Optional[datetime] = None
    last_heartbeat: Optional[datetime] = None

    # 能力
    capabilities: List[Capability] = field(default_factory=list)

    # 负载
    load: AgentLoad = field(default_factory=AgentLoad)

    # 元数据
    metadata: Dict[str, str] = field(default_factory=dict)
    tags: Set[str] = field(default_factory=set)

    # 版本
    version: str = ""
    sdk_version: str = ""

class IAgentRegistry(ABC):
    """Agent注册表接口"""

    @abstractmethod
    async def register_agent(self, entry: AgentRegistryEntry) -> bool:
        """注册Agent"""
        pass

    @abstractmethod
    async def unregister_agent(self, agent_id: str) -> bool:
        """注销Agent"""
        pass

    @abstractmethod
    async def update_agent_status(self, agent_id: str, status: AgentStatus) -> None:
        """更新Agent状态"""
        pass

    @abstractmethod
    async def update_agent_heartbeat(self, agent_id: str) -> None:
        """更新心跳"""
        pass

    @abstractmethod
    async def update_agent_load(self, agent_id: str, load: AgentLoad) -> None:
        """更新负载信息"""
        pass

    @abstractmethod
    async def get_agent(self, agent_id: str) -> Optional[AgentRegistryEntry]:
        """获取Agent信息"""
        pass

    @abstractmethod
    async def get_agents_by_type(self, agent_type: AgentType) -> List[AgentRegistryEntry]:
        """按类型查询Agent"""
        pass

    @abstractmethod
    async def get_agents_by_location(self, province: str, city: Optional[str] = None) -> List[AgentRegistryEntry]:
        """按位置查询Agent"""
        pass

    @abstractmethod
    async def get_agents_by_capability(self, capability: str) -> List[AgentRegistryEntry]:
        """按能力查询Agent"""
        pass

    @abstractmethod
    async def get_idle_agents(self, agent_type: AgentType, capability: Optional[str] = None) -> List[AgentRegistryEntry]:
        """获取空闲Agent"""
        pass

    @abstractmethod
    async def get_online_agents_count(self) -> Dict[str, int]:
        """获取在线Agent统计"""
        pass
```

---

## 3. Connection Manager 设计

### 3.1 功能概述

Connection Manager 负责管理所有PicoClaw终端的连接，具备：
- 连接池管理
- 心跳机制
- 断线检测
- 自动重连

### 3.2 连接池管理

```python
# 连接池实现

import asyncio
import weakref
from typing import Dict, Optional
from dataclasses import dataclass, field
from datetime import datetime
import logging

logger = logging.getLogger(__name__)

@dataclass
class ConnectionPoolConfig:
    max_connections: int = 10000
    max_connections_per_agent: int = 5
    connection_timeout_seconds: int = 30
    idle_timeout_seconds: int = 3600
    max_idle_connections: int = 1000

class ConnectionPool:
    """连接池"""

    def __init__(self, config: ConnectionPoolConfig):
        self.config = config
        self._connections: Dict[str, Connection] = {}
        self._agent_connections: Dict[str, Set[str]] = {}
        self._lock = asyncio.Lock()
        self._resource_pool = asyncio.Semaphore(config.max_connections)

    async def acquire(self) -> Connection:
        """获取连接配额"""
        await self._resource_pool.acquire()
        return Connection()

    async def release(self) -> None:
        """释放连接配额"""
        self._resource_pool.release()

    async def add_connection(self, agent_id: str, connection: Connection) -> None:
        """添加连接到池"""
        async with self._lock:
            if agent_id not in self._agent_connections:
                self._agent_connections[agent_id] = set()

            # 检查单Agent连接数限制
            if len(self._agent_connections[agent_id]) >= self.config.max_connections_per_agent:
                raise RuntimeError(f"Agent {agent_id} exceeded max connections")

            self._connections[connection.connection_id] = connection
            self._agent_connections[agent_id].add(connection.connection_id)

            logger.info(f"Connection {connection.connection_id} added for agent {agent_id}")

    async def remove_connection(self, connection_id: str) -> Optional[Connection]:
        """移除连接"""
        async with self._lock:
            connection = self._connections.pop(connection_id, None)
            if connection:
                agent_id = connection.agent_id
                if agent_id in self._agent_connections:
                    self._agent_connections[agent_id].discard(connection_id)

                logger.info(f"Connection {connection_id} removed")

            return connection

    async def get_connection(self, connection_id: str) -> Optional[Connection]:
        """获取连接"""
        return self._connections.get(connection_id)

    async def get_agent_connections(self, agent_id: str) -> List[Connection]:
        """获取Agent的所有连接"""
        async with self._lock:
            connection_ids = self._agent_connections.get(agent_id, set())
            return [self._connections[cid] for cid in connection_ids if cid in self._connections]

    async def get_stats(self) -> Dict[str, int]:
        """获取连接池统计"""
        async with self._lock:
            return {
                "total_connections": len(self._connections),
                "total_agents": len(self._agent_connections),
                "available_slots": self.config.max_connections - len(self._connections)
            }
```

### 3.3 心跳机制

```python
# 心跳检测实现

import asyncio
from typing import Dict, Callable
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)

class HeartbeatManager:
    """心跳管理器"""

    def __init__(self, config: HeartbeatConfig):
        self.config = config
        self._last_heartbeat: Dict[str, float] = {}
        self._missed_heartbeats: Dict[str, int] = {}
        self._lock = asyncio.Lock()
        self._checksum = 0
        self._running = False
        self._task: Optional[asyncio.Task] = None

    async def start(self) -> None:
        """启动心跳检测"""
        self._running = True
        self._task = asyncio.create_task(self._heartbeat_check_loop())
        logger.info("Heartbeat manager started")

    async def stop(self) -> None:
        """停止心跳检测"""
        self._running = False
        if self._task:
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass
        logger.info("Heartbeat manager stopped")

    async def record_heartbeat(self, connection_id: str) -> None:
        """记录心跳"""
        async with self._lock:
            current_time = datetime.now().timestamp()
            self._last_heartbeat[connection_id] = current_time

            # 重置丢失计数
            if connection_id in self._missed_heartbeats:
                del self._missed_heartbeats[connection_id]

    async def _heartbeat_check_loop(self) -> None:
        """心跳检测循环"""
        check_interval = self.config.check_interval_seconds
        timeout = self.config.disconnect_timeout_seconds

        while self._running:
            try:
                await asyncio.sleep(check_interval)

                current_time = datetime.now().timestamp()
                stale_connections = []

                async with self._lock:
                    for connection_id, last_time in list(self._last_heartbeat.items()):
                        elapsed = current_time - last_time
                        if elapsed > timeout:
                            stale_connections.append(connection_id)

                # 处理超时连接
                for connection_id in stale_connections:
                    await self._handle_connection_timeout(connection_id)

            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Heartbeat check error: {e}")

    async def _handle_connection_timeout(self, connection_id: str) -> None:
        """处理连接超时"""
        async with self._lock:
            self._missed_heartbeats[connection_id] = self._missed_heartbeats.get(connection_id, 0) + 1
            missed_count = self._missed_heartbeats[connection_id]

        logger.warning(f"Connection {connection_id} missed heartbeat #{missed_count}")

        # 触发断连回调
        if self.config.on_disconnect_handler:
            await self.config.on_disconnect_handler(connection_id, "heartbeat_timeout")
```

### 3.4 重连策略

```python
# 重连策略实现

import asyncio
import random
from typing import Callable, Optional
from dataclasses import dataclass
from datetime import datetime
import logging

logger = logging.getLogger(__name__)

@dataclass
class ReconnectConfig:
    enabled: bool = True
    base_delay_ms: int = 1000
    max_delay_ms: int = 30000
    max_attempts: int = 5
    jitter: float = 0.3  # 随机抖动因子

class ExponentialBackoff:
    """指数退避算法"""

    def __init__(self, config: ReconnectConfig):
        self.config = config
        self._attempt_counts: Dict[str, int] = {}
        self._last_attempt_time: Dict[str, float] = {}

    def calculate_delay(self, connection_id: str) -> float:
        """计算延迟时间"""
        attempt = self._attempt_counts.get(connection_id, 0)

        # 指数计算
        delay_ms = self.config.base_delay_ms * (2 ** attempt)
        delay_ms = min(delay_ms, self.config.max_delay_ms)

        # 添加抖动
        if self.config.jitter > 0:
            jitter_range = delay_ms * self.config.jitter
            delay_ms += random.uniform(-jitter_range, jitter_range)

        return delay_ms / 1000.0  # 转换为秒

    def record_attempt(self, connection_id: str) -> None:
        """记录重连尝试"""
        self._attempt_counts[connection_id] = self._attempt_counts.get(connection_id, 0) + 1
        self._last_attempt_time[connection_id] = datetime.now().timestamp()

    def should_retry(self, connection_id: str) -> bool:
        """判断是否应该重连"""
        attempts = self._attempt_counts.get(connection_id, 0)
        return attempts < self.config.max_attempts

    def reset(self, connection_id: str) -> None:
        """重置计数器"""
        if connection_id in self._attempt_counts:
            del self._attempt_counts[connection_id]
        if connection_id in self._last_attempt_time:
            del self._last_attempt_time[connection_id]

class ReconnectManager:
    """重连管理器"""

    def __init__(self, config: ReconnectConfig,
                 on_reconnect: Callable[[str], None]):
        self.config = config
        self._on_reconnect = on_reconnect
        self._backoff = ExponentialBackoff(config)
        self._pending_reconnects: Dict[str, asyncio.Task] = {}
        self._lock = asyncio.Lock()

    async def schedule_reconnect(self, connection_id: str) -> None:
        """调度重连"""
        if not self.config.enabled:
            logger.info(f"Reconnect disabled for {connection_id}")
            return

        if not self._backoff.should_retry(connection_id):
            logger.warning(f"Max reconnect attempts reached for {connection_id}")
            return

        async with self._lock:
            if connection_id in self._pending_reconnects:
                logger.info(f"Reconnect already scheduled for {connection_id}")
                return

        self._backoff.record_attempt(connection_id)
        delay = self._backoff.calculate_delay(connection_id)

        logger.info(f"Scheduling reconnect for {connection_id} in {delay:.2f}s")

        task = asyncio.create_task(self._delayed_reconnect(connection_id, delay))
        async with self._lock:
            self._pending_reconnects[connection_id] = task

    async def _delayed_reconnect(self, connection_id: str, delay: float) -> None:
        """延迟重连"""
        try:
            await asyncio.sleep(delay)
            await self._on_reconnect(connection_id)
        except asyncio.CancelledError:
            pass
        except Exception as e:
            logger.error(f"Reconnect failed for {connection_id}: {e}")
        finally:
            async with self._lock:
                self._pending_reconnects.pop(connection_id, None)

    async def cancel_reconnect(self, connection_id: str) -> None:
        """取消重连"""
        async with self._lock:
            task = self._pending_reconnects.pop(connection_id, None)
            if task:
                task.cancel()
                self._backoff.reset(connection_id)
```

### 3.5 配置参数

```yaml
# connection_manager.yaml

connection:
  pool:
    max_connections: 10000
    max_connections_per_agent: 5
    idle_timeout_seconds: 3600

  heartbeat:
    interval_seconds: 30
    check_interval_seconds: 10
    disconnect_timeout_seconds: 90

  reconnect:
    enabled: true
    base_delay_ms: 1000
    max_delay_ms: 30000
    max_attempts: 5
    jitter: 0.3
```

---

## 4. Message Router 设计

### 4.1 功能概述

Message Router 负责消息的路由、分发和负载均衡，支持：
- 多优先级队列
- 死信队列
- 消息过滤
- 流量控制

### 4.2 路由表设计

```python
# 路由表实现

from typing import Dict, List, Optional, Any
from dataclasses import dataclass, field
import json

@dataclass
class RouteTableEntry:
    """路由表条目"""
    destination_type: str          # "agent", "queue", "topic"
    destination_id: str            # Agent ID, Queue Name, Topic
    filter_rules: Dict[str, Any]   # 过滤规则
    priority: int = 0
    weight: int = 1                # 负载均衡权重
    enabled: bool = True

class RouteTable:
    """路由表"""

    def __init__(self):
        self._routes: Dict[str, List[RouteTableEntry]] = {}  # message_type -> routes
        self._wildcard_routes: List[RouteTableEntry] = []
        self._lock = asyncio.Lock()

    async def add_route(self, message_type: str, entry: RouteTableEntry) -> None:
        """添加路由规则"""
        async with self._lock:
            if message_type not in self._routes:
                self._routes[message_type] = []
            self._routes[message_type].append(entry)

    async def remove_route(self, message_type: str, route_id: str) -> None:
        """移除路由规则"""
        async with self._lock:
            if message_type in self._routes:
                self._routes[message_type] = [
                    r for r in self._routes[message_type]
                    if r.destination_id != route_id
                ]

    async def lookup(self, message: Dict[str, Any]) -> List[RouteTableEntry]:
        """查找路由"""
        message_type = message.get("type", "")
        results = []

        async with self._lock:
            # 精确匹配
            if message_type in self._routes:
                results.extend(self._routes[message_type])

            # 通配符匹配
            results.extend([r for r in self._wildcard_routes if r.enabled])

        # 应用过滤规则
        filtered = [r for r in results if self._match_filter(r, message)]

        # 按优先级排序
        filtered.sort(key=lambda r: r.priority, reverse=True)

        return filtered

    def _match_filter(self, entry: RouteTableEntry, message: Dict[str, Any]) -> bool:
        """匹配过滤规则"""
        for key, expected in entry.filter_rules.items():
            actual = message.get(key)
            if isinstance(expected, list):
                if actual not in expected:
                    return False
            elif actual != expected:
                return False
        return True
```

### 4.3 消息分发

```python
# 消息分发实现

import asyncio
from typing import Dict, List, Any, Optional
from dataclasses import dataclass
from enum import Enum
from collections import defaultdict
import logging

logger = logging.getLogger(__name__)

class LoadBalancingStrategy(Enum):
    ROUND_ROBIN = "round_robin"
    LEAST_CONNECTIONS = "least_connections"
    WEIGHTED = "weighted"
    RANDOM = "random"

@dataclass
class MessageQueue:
    """消息队列"""
    name: str
    priority: int
    max_size: int
    current_size: int = 0
    consumers: List[str] = field(default_factory=list)
    dispatch_count: int = 0

class MessageDistributor:
    """消息分发器"""

    def __init__(self, strategy: LoadBalancingStrategy = LoadBalancingStrategy.ROUND_ROBIN):
        self.strategy = strategy
        self._queues: Dict[str, MessageQueue] = {}
        self._queue_order: List[str] = []  # 用于轮询
        self._round_robin_index: Dict[str, int] = defaultdict(int)
        self._lock = asyncio.Lock()

    async def add_queue(self, queue: MessageQueue) -> None:
        """添加队列"""
        async with self._lock:
            self._queues[queue.name] = queue
            self._queue_order.append(queue.name)

    async def remove_queue(self, queue_name: str) -> None:
        """移除队列"""
        async with self._lock:
            if queue_name in self._queues:
                del self._queues[queue_name]
                self._queue_order.remove(queue_name)

    async def enqueue(self, queue_name: str, message: Any) -> bool:
        """入队"""
        async with self._lock:
            if queue_name not in self._queues:
                raise ValueError(f"Queue {queue_name} not found")

            queue = self._queues[queue_name]
            if queue.current_size >= queue.max_size:
                logger.warning(f"Queue {queue_name} is full")
                return False

            queue.current_size += 1
            return True

    async def dispatch(self, message: Any, targets: List[str]) -> Dict[str, bool]:
        """分发消息到目标"""
        results = {}

        for target in targets:
            success = await self._dispatch_to_target(message, target)
            results[target] = success

        return results

    async def _dispatch_to_target(self, message: Any, target: str) -> bool:
        """分发到单个目标"""
        if self.strategy == LoadBalancingStrategy.ROUND_ROBIN:
            return await self._dispatch_round_robin(message, target)
        elif self.strategy == LoadBalancingStrategy.LEAST_CONNECTIONS:
            return await self._dispatch_least_connections(message, target)
        else:
            return await self._dispatch_round_robin(message, target)

    async def _dispatch_round_robin(self, message: Any, consumer: str) -> bool:
        """轮询分发"""
        index = self._round_robin_index[consumer]
        self._round_robin_index[consumer] = (index + 1) % 1000
        return True

    async def _dispatch_least_connections(self, message: Any, consumer: str) -> bool:
        """最少连接分发"""
        return True

    async def get_queue_depth(self, queue_name: str) -> int:
        """获取队列深度"""
        async with self._lock:
            queue = self._queues.get(queue_name)
            return queue.current_size if queue else 0
```

### 4.4 死信队列

```python
# 死信队列实现

import asyncio
from typing import Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from datetime import datetime
import json
import logging

logger = logging.getLogger(__name__)

@dataclass
class DeadLetterEntry:
    """死信条目"""
    message_id: str
    original_queue: str
    error_code: str
    error_message: str
    payload: Any
    timestamp: float
    retry_count: int = 0
    handler: Optional[str] = None

class DeadLetterQueue:
    """死信队列"""

    def __init__(self, config: DeadLetterConfig):
        self.config = config
        self._entries: Dict[str, DeadLetterEntry] = {}
        self._lock = asyncio.Lock()
        self._handlers: Dict[str, Callable] = {}

    async def add_entry(self, entry: DeadLetterEntry) -> None:
        """添加死信条目"""
        async with self._lock:
            self._entries[entry.message_id] = entry

        logger.warning(f"Message {entry.message_id} added to DLQ: {entry.error_message}")

        # 触发处理
        if entry.handler and entry.handler in self._handlers:
            await self._handlers[entry.handler](entry)

    async def retry_message(self, message_id: str) -> bool:
        """重试消息"""
        async with self._lock:
            entry = self._entries.get(message_id)
            if not entry:
                return False

            if entry.retry_count >= self.config.max_retries:
                logger.warning(f"Message {message_id} exceeded max retries")
                return False

            entry.retry_count += 1

        logger.info(f"Retrying message {message_id}, attempt {entry.retry_count}")
        return True

    async def get_entry(self, message_id: str) -> Optional[DeadLetterEntry]:
        """获取死信条目"""
        async with self._lock:
            return self._entries.get(message_id)

    async def register_handler(self, name: str, handler: Callable) -> None:
        """注册死信处理函数"""
        self._handlers[name] = handler
```

### 4.5 配置参数

```yaml
# message_router.yaml

message:
  max_size_bytes: 1048576  # 1MB
  compression_enabled: true
  compression_threshold_bytes: 10240  # 10KB

  queues:
    - name: critical
      priority: 0
      max_size: 10000
    - name: high
      priority: 1
      max_size: 50000
    - name: normal
      priority: 2
      max_size: 100000
    - name: low
      priority: 3
      max_size: 200000
    - name: dead_letter
      priority: -1
      max_size: 50000

  routing:
    default_strategy: round_robin

  dead_letter:
    max_retries: 3
    retention_hours: 72
```

---

## 5. Task Scheduler 设计

### 5.1 功能概述

Task Scheduler 负责任务的调度、分发和状态跟踪，支持：
- 优先级调度
- 任务队列管理
- 超时管理
- 重试策略

### 5.2 任务状态机

```
┌─────────────────────────────────────────────────────────────────┐
│                      任务状态机                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐                                                    │
│  │ PENDING  │──►(submit)──►┌──────────┐                          │
│  └──────────┘               │  QUEUED  │                          │
│                              └────┬─────┘                          │
│                                   │(schedule)                     │
│                                   ▼                               │
│                              ┌──────────┐                         │
│                              │DISPATCHED│                          │
│                              └────┬─────┘                          │
│                                   │(agent_received)                │
│                                   ▼                               │
│                              ┌──────────┐                         │
│                              │ RUNNING  │                          │
│                              └────┬─────┘                          │
│                    ┌─────────────┼─────────────┐                  │
│                    │             │             │                  │
│                    ▼             ▼             ▼                  │
│              ┌──────────┐ ┌──────────┐ ┌──────────┐             │
│              │COMPLETED │ │  FAILED  │ │CANCELLED │             │
│              └──────────┘ └──────────┘ └──────────┘             │
│                                   │                              │
│                         (retry if allowed)                       │
│                                   ▼                               │
│                              ┌──────────┐                         │
│                              │  QUEUED  │                          │
│                              └──────────┘                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 任务队列实现

```python
# 任务队列实现

import asyncio
from typing import Dict, List, Optional, Any
from dataclasses import dataclass, field
from enum import Enum
from heapq import heappush, heappop
import uuid
from datetime import datetime
import logging

logger = logging.getLogger(__name__)

class PriorityQueue:
    """优先级队列"""

    def __init__(self):
        self._heap: List[tuple] = []
        self._lock = asyncio.Lock()

    async def enqueue(self, priority: int, task_id: str) -> None:
        """入队"""
        async with self._lock:
            # (priority, counter, task_id) 元组用于稳定排序
            heappush(self._heap, (priority, uuid.uuid4(), task_id))

    async def dequeue(self) -> Optional[str]:
        """出队"""
        async with self._lock:
            if not self._heap:
                return None
            _, _, task_id = heappop(self._heap)
            return task_id

    async def peek(self) -> Optional[str]:
        """查看队首"""
        async with self._lock:
            if not self._heap:
                return None
            _, _, task_id = self._heap[0]
            return task_id

    async def size(self) -> int:
        """获取队列大小"""
        async with self._lock:
            return len(self._heap)

    async def remove(self, task_id: str) -> bool:
        """移除指定任务"""
        async with self._lock:
            original_len = len(self._heap)
            self._heap = [(p, c, t) for p, c, t in self._heap if t != task_id]
            return len(self._heap) < original_len

class TaskQueueManager:
    """任务队列管理器"""

    def __init__(self, config: TaskQueueConfig):
        self.config = config
        self._queues: Dict[TaskPriority, PriorityQueue] = {
            TaskPriority.CRITICAL: PriorityQueue(),
            TaskPriority.HIGH: PriorityQueue(),
            TaskPriority.NORMAL: PriorityQueue(),
            TaskPriority.LOW: PriorityQueue(),
        }
        self._task_metadata: Dict[str, Dict[str, Any]] = {}
        self._lock = asyncio.Lock()

    async def submit(self, task: Task) -> None:
        """提交任务到队列"""
        async with self._lock:
            priority = task.priority.value if isinstance(task.priority, TaskPriority) else task.priority
            queue = self._queues.get(TaskPriority(priority))
            if queue:
                await queue.enqueue(priority, task.task_id)
                self._task_metadata[task.task_id] = {
                    "task": task,
                    "submitted_at": datetime.now().timestamp()
                }
                logger.debug(f"Task {task.task_id} submitted to queue with priority {priority}")

    async def schedule_next(self) -> Optional[Task]:
        """调度下一个任务"""
        # 按优先级顺序检查队列
        for priority in [TaskPriority.CRITICAL, TaskPriority.HIGH,
                         TaskPriority.NORMAL, TaskPriority.LOW]:
            queue = self._queues[priority]
            task_id = await queue.dequeue()

            if task_id:
                metadata = self._task_metadata.pop(task_id, None)
                if metadata:
                    return metadata["task"]

        return None

    async def cancel(self, task_id: str) -> bool:
        """取消任务"""
        for queue in self._queues.values():
            if await queue.remove(task_id):
                self._task_metadata.pop(task_id, None)
                logger.info(f"Task {task_id} cancelled")
                return True
        return False

    async def get_queue_depth(self) -> Dict[str, int]:
        """获取各队列深度"""
        result = {}
        for priority, queue in self._queues.items():
            result[priority.name] = await queue.size()
        return result
```

### 5.4 任务超时管理

```python
# 任务超时管理实现

import asyncio
from typing import Dict, Callable, Optional
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)

class TaskTimeoutManager:
    """任务超时管理器"""

    def __init__(self, config: TaskTimeoutConfig):
        self.config = config
        self._task_timers: Dict[str, asyncio.Task] = {}
        self._lock = asyncio.Lock()
        self._on_timeout: Optional[Callable] = None

    async def set_on_timeout(self, handler: Callable) -> None:
        """设置超时处理函数"""
        self._on_timeout = handler

    async def start_task_timer(self, task: Task) -> None:
        """启动任务计时器"""
        if task.timeout_seconds <= 0:
            return

        async with self._lock:
            if task.task_id in self._task_timers:
                logger.warning(f"Timer already exists for task {task.task_id}")
                return

        timer = asyncio.create_task(self._task_timeout(task.task_id, task.timeout_seconds))
        async with self._lock:
            self._task_timers[task.task_id] = timer

        logger.debug(f"Timer started for task {task.task_id}, timeout={task.timeout_seconds}s")

    async def cancel_task_timer(self, task_id: str) -> None:
        """取消任务计时器"""
        async with self._lock:
            timer = self._task_timers.pop(task_id, None)
            if timer:
                timer.cancel()
                try:
                    await timer
                except asyncio.CancelledError:
                    pass

    async def _task_timeout(self, task_id: str, timeout_seconds: int) -> None:
        """任务超时处理"""
        try:
            await asyncio.sleep(timeout_seconds)

            logger.warning(f"Task {task_id} timed out after {timeout_seconds}s")

            if self._on_timeout:
                await self._on_timeout(task_id)

        except asyncio.CancelledError:
            pass
        except Exception as e:
            logger.error(f"Error in task timeout handler: {e}")
```

### 5.5 配置参数

```yaml
# task_scheduler.yaml

task:
  max_concurrent_tasks: 5000
  queue_depth: 50000

  scheduling:
    default_priority: NORMAL
    max_schedule_delay_ms: 100

  timeout:
    default_seconds: 300
    max_seconds: 3600
    check_interval_seconds: 10

  retry:
    enabled: true
    default_max_retries: 3
    backoff:
      initial_ms: 1000
      multiplier: 2
      max_ms: 30000
```

---

## 6. Agent Registry 设计

### 6.1 功能概述

Agent Registry 负责管理所有Agent的注册信息、状态和健康检查：
- Agent注册/注销
- 状态管理
- 能力映射
- 健康检查

### 6.2 注册表存储

```python
# Agent注册表存储实现

import asyncio
from typing import Dict, List, Optional, Set
from datetime import datetime
import json
import logging

logger = logging.getLogger(__name__)

class AgentRegistryStore:
    """Agent注册表存储(Redis后端)"""

    def __init__(self, redis_client):
        self.redis = redis_client
        self._key_prefix = "agent:registry:"
        self._index_keys = {
            "type": "agent:index:type",
            "province": "agent:index:province",
            "city": "agent:index:city",
            "status": "agent:index:status",
            "capability": "agent:index:capability",
        }

    async def save(self, entry: AgentRegistryEntry) -> None:
        """保存Agent条目"""
        key = f"{self._key_prefix}{entry.agent_id}"
        data = self._serialize_entry(entry)

        async with self.redis.pipeline() as pipe:
            # 保存主数据
            await pipe.set(key, json.dumps(data))

            # 更新索引
            await pipe.sadd(f"{self._index_keys['type']}:{entry.agent_type.value}",
                          entry.agent_id)
            await pipe.sadd(f"{self._index_keys['province']}:{entry.province}",
                          entry.agent_id)
            if entry.city:
                await pipe.sadd(f"{self._index_keys['city']}:{entry.city}",
                              entry.agent_id)
            await pipe.sadd(f"{self._index_keys['status']}:{entry.status.value}",
                          entry.agent_id)

            # 更新能力索引
            for cap in entry.capabilities:
                await pipe.sadd(f"{self._index_keys['capability']}:{cap.name}",
                              entry.agent_id)

            await pipe.execute()

    async def delete(self, agent_id: str) -> bool:
        """删除Agent条目"""
        key = f"{self._key_prefix}{agent_id}"
        entry = await self.get(agent_id)
        if not entry:
            return False

        async with self.redis.pipeline() as pipe:
            await pipe.delete(key)

            # 删除索引
            await pipe.srem(f"{self._index_keys['type']}:{entry.agent_type.value}",
                          agent_id)
            await pipe.srem(f"{self._index_keys['province']}:{entry.province}",
                          agent_id)
            if entry.city:
                await pipe.srem(f"{self._index_keys['city']}:{entry.city}",
                              agent_id)
            await pipe.srem(f"{self._index_keys['status']}:{entry.status.value}",
                          agent_id)

            for cap in entry.capabilities:
                await pipe.srem(f"{self._index_keys['capability']}:{cap.name}",
                              agent_id)

            await pipe.execute()

        return True

    async def get(self, agent_id: str) -> Optional[AgentRegistryEntry]:
        """获取Agent条目"""
        key = f"{self._key_prefix}{agent_id}"
        data = await self.redis.get(key)
        if not data:
            return None
        return self._deserialize_entry(json.loads(data))

    async def get_by_type(self, agent_type: AgentType) -> List[AgentRegistryEntry]:
        """按类型查询"""
        agent_ids = await self.redis.smembers(f"{self._index_keys['type']}:{agent_type.value}")
        entries = []
        for agent_id in agent_ids:
            entry = await self.get(agent_id)
            if entry:
                entries.append(entry)
        return entries

    async def get_by_location(self, province: str, city: Optional[str] = None) -> List[AgentRegistryEntry]:
        """按位置查询"""
        if city:
            agent_ids = await self.redis.smembers(f"{self._index_keys['city']}:{city}")
        else:
            agent_ids = await self.redis.smembers(f"{self._index_keys['province']}:{province}")

        entries = []
        for agent_id in agent_ids:
            entry = await self.get(agent_id)
            if entry and entry.province == province:
                entries.append(entry)
        return entries

    async def get_by_capability(self, capability: str) -> List[AgentRegistryEntry]:
        """按能力查询"""
        agent_ids = await self.redis.smembers(f"{self._index_keys['capability']}:{capability}")
        entries = []
        for agent_id in agent_ids:
            entry = await self.get(agent_id)
            if entry and entry.status == AgentStatus.ONLINE:
                entries.append(entry)
        return entries

    async def update_status(self, agent_id: str, status: AgentStatus) -> None:
        """更新状态"""
        entry = await self.get(agent_id)
        if not entry:
            return

        # 删除旧状态索引
        await self.redis.srem(f"{self._index_keys['status']}:{entry.status.value}", agent_id)

        # 更新状态
        entry.status = status
        await self.save(entry)

        # 添加新状态索引
        await self.redis.sadd(f"{self._index_keys['status']}:{status.value}", agent_id)

    def _serialize_entry(self, entry: AgentRegistryEntry) -> Dict:
        """序列化条目"""
        return {
            "agent_id": entry.agent_id,
            "agent_type": entry.agent_type.value,
            "tier": entry.tier.value,
            "province": entry.province,
            "city": entry.city,
            "district": entry.district,
            "status": entry.status.value,
            "connected_at": entry.connected_at.isoformat() if entry.connected_at else None,
            "last_heartbeat": entry.last_heartbeat.isoformat() if entry.last_heartbeat else None,
            "capabilities": [
                {"name": c.name, "version": c.version, "parameters": c.parameters}
                for c in entry.capabilities
            ],
            "load": {
                "active_tasks": entry.load.active_tasks,
                "max_tasks": entry.load.max_tasks,
                "cpu_usage": entry.load.cpu_usage,
                "memory_usage": entry.load.memory_usage,
            },
            "metadata": entry.metadata,
            "tags": list(entry.tags),
            "version": entry.version,
            "sdk_version": entry.sdk_version,
        }

    def _deserialize_entry(self, data: Dict) -> AgentRegistryEntry:
        """反序列化条目"""
        return AgentRegistryEntry(
            agent_id=data["agent_id"],
            agent_type=AgentType(data["agent_type"]),
            tier=Tier(data["tier"]),
            province=data["province"],
            city=data.get("city"),
            district=data.get("district"),
            status=AgentStatus(data["status"]),
            connected_at=datetime.fromisoformat(data["connected_at"]) if data.get("connected_at") else None,
            last_heartbeat=datetime.fromisoformat(data["last_heartbeat"]) if data.get("last_heartbeat") else None,
            capabilities=[
                Capability(name=c["name"], version=c["version"], parameters=c.get("parameters"))
                for c in data.get("capabilities", [])
            ],
            load=AgentLoad(**data.get("load", {})),
            metadata=data.get("metadata", {}),
            tags=set(data.get("tags", [])),
            version=data.get("version", ""),
            sdk_version=data.get("sdk_version", ""),
        )
```

### 6.3 健康检查

```python
# 健康检查实现

import asyncio
from typing import Dict, List, Callable, Optional
from datetime import datetime, timedelta
from dataclasses import dataclass
import logging

logger = logging.getLogger(__name__)

@dataclass
class HealthCheckResult:
    """健康检查结果"""
    agent_id: str
    healthy: bool
    score: float  # 0-100
    details: Dict[str, Any]
    timestamp: datetime

class HealthChecker:
    """健康检查器"""

    def __init__(self, config: HealthCheckConfig):
        self.config = config
        self._last_results: Dict[str, HealthCheckResult] = {}
        self._lock = asyncio.Lock()
        self._running = False
        self._task: Optional[asyncio.Task] = None

    async def start(self) -> None:
        """启动健康检查"""
        self._running = True
        self._task = asyncio.create_task(self._health_check_loop())
        logger.info("Health checker started")

    async def stop(self) -> None:
        """停止健康检查"""
        self._running = False
        if self._task:
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass

    async def check_agent(self, agent_id: str, registry: IAgentRegistry) -> HealthCheckResult:
        """检查单个Agent"""
        entry = await registry.get_agent(agent_id)
        if not entry:
            return HealthCheckResult(
                agent_id=agent_id,
                healthy=False,
                score=0,
                details={"error": "Agent not found"},
                timestamp=datetime.now()
            )

        # 计算健康分数
        score = 100
        details = {}

        # 心跳检查
        if entry.last_heartbeat:
            elapsed = (datetime.now() - entry.last_heartbeat).total_seconds()
            if elapsed > self.config.max_heartbeat_age_seconds:
                score -= 50
                details["heartbeat_stale"] = True
        else:
            score -= 30
            details["no_heartbeat"] = True

        # 负载检查
        if entry.load.cpu_usage > self.config.max_cpu_usage:
            score -= 20
            details["cpu_high"] = entry.load.cpu_usage

        if entry.load.memory_usage > self.config.max_memory_usage:
            score -= 20
            details["memory_high"] = entry.load.memory_usage

        # 活跃任务检查
        if entry.load.active_tasks >= entry.load.max_tasks:
            score -= 10
            details["task_capacity_full"] = True

        healthy = score >= self.config.min_healthy_score

        result = HealthCheckResult(
            agent_id=agent_id,
            healthy=healthy,
            score=score,
            details=details,
            timestamp=datetime.now()
        )

        async with self._lock:
            self._last_results[agent_id] = result

        return result

    async def get_last_result(self, agent_id: str) -> Optional[HealthCheckResult]:
        """获取上次检查结果"""
        async with self._lock:
            return self._last_results.get(agent_id)

    async def _health_check_loop(self) -> None:
        """健康检查循环"""
        interval = self.config.check_interval_seconds

        while self._running:
            try:
                await asyncio.sleep(interval)
                # 健康检查逻辑
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Health check error: {e}")
```

### 6.4 配置参数

```yaml
# agent_registry.yaml

registry:
  heartbeat:
    max_age_seconds: 90
    check_interval_seconds: 30

  health_check:
    enabled: true
    check_interval_seconds: 60
    min_healthy_score: 60
    max_cpu_usage: 90
    max_memory_usage: 90
    max_heartbeat_age_seconds: 120
```

---

## 7. Domain Expert Agent 编排设计

### 7.1 功能概述

Domain Expert Agent是部署在省级的专业领域智能体,Gateway负责其编排和协调:
- 专家Agent注册
- 任务路由到专家Agent
- 结果聚合
- 故障处理

### 7.2 编排器实现

```python
# 专家Agent编排器

import asyncio
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from enum import Enum
import logging

logger = logging.getLogger(__name__)

class ExpertType(Enum):
    FAULT_DIAGNOSIS = "fault_diagnosis"
    LOAD_FORECASTING = "load_forecasting"
    POWER_QUALITY = "power_quality"
    MAINTENANCE_PLANNING = "maintenance_planning"
    SECURITY_ASSESSMENT = "security_assessment"

@dataclass
class ExpertAgentInfo:
    """专家Agent信息"""
    agent_id: str
    expert_type: ExpertType
    province: str
    capabilities: List[str]
    status: str
    current_load: int
    max_load: int

class ExpertAgentOrchestrator:
    """专家Agent编排器"""

    def __init__(self, registry: IAgentRegistry, task_scheduler: ITaskScheduler):
        self.registry = registry
        self.task_scheduler = task_scheduler
        self._expert_cache: Dict[ExpertType, List[ExpertAgentInfo]] = {}
        self._cache_time: float = 0
        self._cache_ttl: float = 300  # 5分钟缓存

    async def refresh_expert_cache(self) -> None:
        """刷新专家Agent缓存"""
        current_time = datetime.now().timestamp()
        if current_time - self._cache_time < self._cache_ttl:
            return

        experts = await self.registry.get_agents_by_type(AgentType.EXPERT)
        self._expert_cache.clear()

        for expert in experts:
            for cap in expert.capabilities:
                expert_type = self._capability_to_expert_type(cap.name)
                if expert_type:
                    info = ExpertAgentInfo(
                        agent_id=expert.agent_id,
                        expert_type=expert_type,
                        province=expert.province,
                        capabilities=[c.name for c in expert.capabilities],
                        status=expert.status.value,
                        current_load=expert.load.active_tasks,
                        max_load=expert.load.max_tasks,
                    )
                    if expert_type not in self._expert_cache:
                        self._expert_cache[expert_type] = []
                    self._expert_cache[expert_type].append(info)

        self._cache_time = current_time
        logger.debug(f"Expert cache refreshed: {len(self._expert_cache)} types")

    def _capability_to_expert_type(self, capability: str) -> Optional[ExpertType]:
        """能力转换为专家类型"""
        mapping = {
            "fault_diagnosis": ExpertType.FAULT_DIAGNOSIS,
            "load_forecasting": ExpertType.LOAD_FORECASTING,
            "power_quality_analysis": ExpertType.POWER_QUALITY,
            "maintenance_planning": ExpertType.MAINTENANCE_PLANNING,
            "security_assessment": ExpertType.SECURITY_ASSESSMENT,
        }
        return mapping.get(capability)

    async def route_to_expert(self, task_type: str, payload: Dict[str, Any],
                              province: str) -> Optional[str]:
        """路由任务到专家Agent"""
        await self.refresh_expert_cache()

        expert_type = self._task_type_to_expert_type(task_type)
        if not expert_type:
            logger.warning(f"No expert type for task type: {task_type}")
            return None

        experts = self._expert_cache.get(expert_type, [])
        if not experts:
            logger.warning(f"No experts available for type: {expert_type}")
            return None

        # 选择负载最低的专家
        available = [e for e in experts if e.status == "online" and e.current_load < e.max_load]
        if not available:
            logger.warning(f"No available experts for type: {expert_type}")
            return None

        selected = min(available, key=lambda e: e.current_load)
        logger.info(f"Selected expert {selected.agent_id} for task type {task_type}")

        return selected.agent_id

    def _task_type_to_expert_type(self, task_type: str) -> Optional[ExpertType]:
        """任务类型转换为专家类型"""
        mapping = {
            "fault_analysis": ExpertType.FAULT_DIAGNOSIS,
            "load_prediction": ExpertType.LOAD_FORECASTING,
            "power_quality": ExpertType.POWER_QUALITY,
            "maintenance": ExpertType.MAINTENANCE_PLANNING,
            "security_check": ExpertType.SECURITY_ASSESSMENT,
        }
        return mapping.get(task_type)

    async def aggregate_results(self, task_ids: List[str]) -> Dict[str, Any]:
        """聚合多个专家Agent的结果"""
        results = []
        for task_id in task_ids:
            task = await self.task_scheduler.get_task_status(task_id)
            if task and task.result:
                results.append(task.result)

        if not results:
            return {"aggregated": None, "count": 0}

        return {
            "aggregated": results,
            "count": len(results),
            "timestamp": datetime.now().isoformat()
        }
```

---

## 8. Redis 会话管理设计

### 8.1 功能概述

Redis用于会话管理和实时数据缓存:
- 会话存储
- 实时状态缓存
- 发布/订阅
- 分布式锁

### 8.2 会话存储设计

```python
# Redis会话管理实现

import asyncio
import json
from typing import Dict, Optional, Any
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)

class SessionData:
    """会话数据"""

    def __init__(self, session_id: str, agent_id: str):
        self.session_id = session_id
        self.agent_id = agent_id
        self.data: Dict[str, Any] = {}
        self.created_at = datetime.now()
        self.updated_at = datetime.now()
        self.expires_at = datetime.now() + timedelta(hours=1)

class RedisSessionStore:
    """Redis会话存储"""

    def __init__(self, redis_client):
        self.redis = redis_client
        self._key_prefix = "session:"
        self._lock_key_prefix = "lock:session:"

    async def create_session(self, agent_id: str, initial_data: Optional[Dict] = None) -> SessionData:
        """创建会话"""
        session_id = f"{agent_id}:{datetime.now().timestamp()}"
        session = SessionData(session_id, agent_id)

        if initial_data:
            session.data.update(initial_data)

        await self._save_session(session)
        logger.debug(f"Session created: {session_id}")

        return session

    async def get_session(self, session_id: str) -> Optional[SessionData]:
        """获取会话"""
        key = f"{self._key_prefix}{session_id}"
        data = await self.redis.get(key)

        if not data:
            return None

        return self._deserialize_session(session_id, json.loads(data))

    async def update_session(self, session_id: str, data: Dict[str, Any]) -> None:
        """更新会话"""
        session = await self.get_session(session_id)
        if not session:
            raise ValueError(f"Session not found: {session_id}")

        session.data.update(data)
        session.updated_at = datetime.now()
        session.expires_at = datetime.now() + timedelta(hours=1)

        await self._save_session(session)

    async def delete_session(self, session_id: str) -> None:
        """删除会话"""
        key = f"{self._key_prefix}{session_id}"
        await self.redis.delete(key)
        logger.debug(f"Session deleted: {session_id}")

    async def acquire_lock(self, session_id: str, timeout_seconds: int = 10) -> bool:
        """获取会话锁"""
        key = f"{self._lock_key_prefix}{session_id}"
        lock_value = datetime.now().timestamp()

        # NX: 仅在不存在时设置
        result = await self.redis.set(key, lock_value, nx=True, ex=timeout_seconds)
        return result is not None

    async def release_lock(self, session_id: str) -> None:
        """释放会话锁"""
        key = f"{self._lock_key_prefix}{session_id}"
        await self.redis.delete(key)

    async def _save_session(self, session: SessionData) -> None:
        """保存会话"""
        key = f"{self._key_prefix}{session.session_id}"
        data = self._serialize_session(session)
        await self.redis.set(key, json.dumps(data), ex=3600)  # 1小时过期

    def _serialize_session(self, session: SessionData) -> Dict:
        """序列化会话"""
        return {
            "agent_id": session.agent_id,
            "data": session.data,
            "created_at": session.created_at.isoformat(),
            "updated_at": session.updated_at.isoformat(),
        }

    def _deserialize_session(self, session_id: str, data: Dict) -> SessionData:
        """反序列化会话"""
        session = SessionData(session_id, data["agent_id"])
        session.data = data.get("data", {})
        session.created_at = datetime.fromisoformat(data["created_at"])
        session.updated_at = datetime.fromisoformat(data["updated_at"])
        return session
```

### 8.3 发布/订阅

```python
# 发布订阅实现

import asyncio
from typing import Dict, List, Callable, Any
import logging

logger = logging.getLogger(__name__)

class PubSubManager:
    """发布订阅管理器"""

    def __init__(self, redis_client):
        self.redis = redis_client
        self._subscriptions: Dict[str, List[Callable]] = {}
        self._pubsub = None
        self._listener_task: Optional[asyncio.Task] = None

    async def publish(self, channel: str, message: Any) -> int:
        """发布消息"""
        if isinstance(message, dict):
            message = json.dumps(message)
        elif not isinstance(message, str):
            message = str(message)

        return await self.redis.publish(channel, message)

    async def subscribe(self, channel: str, handler: Callable) -> None:
        """订阅频道"""
        if channel not in self._subscriptions:
            self._subscriptions[channel] = []

        self._subscriptions[channel].append(handler)

        if not self._pubsub:
            self._pubsub = self.redis.pubsub()
            await self._pubsub.subscribe(channel)
            self._listener_task = asyncio.create_task(self._listen())

    async def unsubscribe(self, channel: str, handler: Callable) -> None:
        """取消订阅"""
        if channel in self._subscriptions:
            self._subscriptions[channel].remove(handler)

            if not self._subscriptions[channel]:
                del self._subscriptions[channel]
                if self._pubsub:
                    await self._pubsub.unsubscribe(channel)

    async def _listen(self) -> None:
        """监听消息"""
        try:
            async for message in self._pubsub.listen():
                channel = message["channel"]
                if channel in self._subscriptions:
                    for handler in self._subscriptions[channel]:
                        try:
                            await handler(message["data"])
                        except Exception as e:
                            logger.error(f"Handler error for channel {channel}: {e}")
        except asyncio.CancelledError:
            pass
```

---

## 9. Kafka 消息集成设计

### 9.1 功能概述

Kafka用于异步消息处理和事件流:
- 任务队列
- 告警流
- 事件日志

### 9.2 生产者实现

```python
# Kafka生产者实现

import asyncio
from typing import Dict, Any, Optional
from dataclasses import dataclass
import json
import logging
from datetime import datetime

logger = logging.getLogger(__name__)

@dataclass
class KafkaTopicConfig:
    """Kafka主题配置"""
    name: str
    partitions: int = 6
    replication_factor: int = 3
    retention_hours: int = 72

class KafkaProducerClient:
    """Kafka生产者客户端"""

    def __init__(self, config: KafkaConfig):
        self.config = config
        self._producer: Optional[AIOKafkaProducer] = None
        self._topics: Dict[str, KafkaTopicConfig] = {}

    async def start(self) -> None:
        """启动生产者"""
        from aiokafka import AIOKafkaProducer

        self._producer = AIOKafkaProducer(
            bootstrap_servers=self.config.brokers,
            value_serializer=lambda v: json.dumps(v).encode("utf-8"),
            key_serializer=lambda k: k.encode("utf-8") if k else None,
            acks="all",
            enable_idempotence=True,
            max_batch_size=16384,
            linger_ms=10,
        )

        await self._producer.start()
        logger.info("Kafka producer started")

    async def stop(self) -> None:
        """停止生产者"""
        if self._producer:
            await self._producer.stop()
            logger.info("Kafka producer stopped")

    async def register_topic(self, topic_config: KafkaTopicConfig) -> None:
        """注册主题"""
        self._topics[topic_config.name] = topic_config

    async def send(self, topic: str, value: Dict[str, Any],
                   key: Optional[str] = None) -> bool:
        """发送消息"""
        if not self._producer:
            raise RuntimeError("Producer not started")

        try:
            result = await self._producer.send_and_wait(topic, value, key=key)
            logger.debug(f"Message sent to {topic}, partition={result.partition}, offset={result.offset}")
            return True
        except Exception as e:
            logger.error(f"Failed to send message to {topic}: {e}")
            return False

    async def send_batch(self, topic: str, messages: List[Dict[str, Any]],
                         key_field: Optional[str] = None) -> int:
        """批量发送"""
        if not self._producer:
            raise RuntimeError("Producer not started")

        count = 0
        for msg in messages:
            key = msg.get(key_field) if key_field else None
            if await self.send(topic, msg, key=key):
                count += 1

        return count

    # 预定义主题的便捷方法

    async def send_task_event(self, event_type: str, task_id: str,
                               data: Dict[str, Any]) -> bool:
        """发送任务事件"""
        message = {
            "event_type": event_type,
            "task_id": task_id,
            "timestamp": datetime.now().isoformat(),
            "data": data,
        }
        return await self.send(self.config.topics["tasks"], message, key=task_id)

    async def send_alert(self, alert_id: str, severity: str,
                         province: str, data: Dict[str, Any]) -> bool:
        """发送告警"""
        message = {
            "alert_id": alert_id,
            "severity": severity,
            "province": province,
            "timestamp": datetime.now().isoformat(),
            "data": data,
        }
        return await self.send(self.config.topics["alerts"], message, key=alert_id)

    async def send_event(self, event_type: str, source: str,
                         data: Dict[str, Any]) -> bool:
        """发送通用事件"""
        message = {
            "event_type": event_type,
            "source": source,
            "timestamp": datetime.now().isoformat(),
            "data": data,
        }
        return await self.send(self.config.topics["events"], message)
```

### 9.3 消费者实现

```python
# Kafka消费者实现

import asyncio
from typing import Dict, Any, Optional, Callable, List
from dataclasses import dataclass
import json
import logging

logger = logging.getLogger(__name__)

@dataclass
class ConsumerConfig:
    """消费者配置"""
    group_id: str
    topics: List[str]
    auto_offset_reset: str = "earliest"
    enable_auto_commit: bool = True
    max_poll_records: int = 100

class KafkaConsumerClient:
    """Kafka消费者客户端"""

    def __init__(self, config: ConsumerConfig):
        self.config = config
        self._consumer: Optional[AIOKafkaConsumer] = None
        self._handlers: Dict[str, Callable] = {}
        self._running = False
        self._task: Optional[asyncio.Task] = None

    async def start(self) -> None:
        """启动消费者"""
        from aiokafka import AIOKafkaConsumer

        self._consumer = AIOKafkaConsumer(
            *self.config.topics,
            bootstrap_servers=KafkaConfig.brokers,
            group_id=self.config.group_id,
            auto_offset_reset=self.config.auto_offset_reset,
            enable_auto_commit=self.config.enable_auto_commit,
            value_deserializer=lambda v: json.loads(v.decode("utf-8")),
        )

        await self._consumer.start()
        self._running = True
        self._task = asyncio.create_task(self._consume_loop())
        logger.info(f"Kafka consumer started for topics: {self.config.topics}")

    async def stop(self) -> None:
        """停止消费者"""
        self._running = False
        if self._task:
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass

        if self._consumer:
            await self._consumer.stop()
            logger.info("Kafka consumer stopped")

    def register_handler(self, topic: str, handler: Callable) -> None:
        """注册消息处理器"""
        self._handlers[topic] = handler

    async def _consume_loop(self) -> None:
        """消费循环"""
        try:
            async for message in self._consumer:
                if not self._running:
                    break

                topic = message.topic
                if topic in self._handlers:
                    try:
                        await self._handlers[topic](message.value)
                    except Exception as e:
                        logger.error(f"Handler error for {topic}: {e}")
                else:
                    logger.warning(f"No handler for topic: {topic}")

        except asyncio.CancelledError:
            pass
```

### 9.4 主题配置

```yaml
# kafka_topics.yaml

kafka:
  topics:
    tasks:
      name: "gateway.tasks"
      partitions: 12
      replication_factor: 3
      retention_hours: 168  # 7天

    alerts:
      name: "gateway.alerts"
      partitions: 12
      replication_factor: 3
      retention_hours: 720  # 30天

    events:
      name: "gateway.events"
      partitions: 6
      replication_factor: 3
      retention_hours: 168  # 7天

    telemetry:
      name: "gateway.telemetry"
      partitions: 24
      replication_factor: 3
      retention_hours: 24  # 1天
```

---

## 10. 性能指标

### 10.1 性能目标

| 指标 | 目标值 | 实际测量方法 |
|------|--------|-------------|
| 并发连接数 | 10,000+ | 连接计数器 (Prometheus) |
| 消息吞吐量 | 50,000/秒 | 消息计数器 (Prometheus) |
| 消息延迟 P50 | <10ms | 延迟直方图 |
| 消息延迟 P99 | <50ms | 延迟直方图 |
| 任务调度延迟 P99 | <5ms | 调度延迟直方图 |
| 告警端到端延迟 | <200ms | 端到端追踪 (Jaeger) |
| API响应时间 P99 | <100ms | API延迟直方图 |
| Redis操作延迟 | <5ms | Redis延迟直方图 |
| Kafka生产延迟 | <10ms | Kafka延迟直方图 |
| 系统可用性 | 99.99% | 可用性监控 |

### 10.2 性能测试方案

```python
# 性能测试脚本

import asyncio
import statistics
from datetime import datetime
import time

class PerformanceBenchmark:
    """性能基准测试"""

    def __init__(self, gateway):
        self.gateway = gateway
        self.results = {}

    async def benchmark_connections(self, target_count: int = 10000) -> Dict:
        """连接性能测试"""
        start_time = time.time()
        connections = []

        # 并发建立连接
        async def create_connection(i):
            conn = await self.gateway.connection_manager.create_connection(
                agent_id=f"benchmark-agent-{i}"
            )
            return conn

        tasks = [create_connection(i) for i in range(target_count)]
        connections = await asyncio.gather(*tasks)

        duration = time.time() - start_time

        return {
            "connections_established": target_count,
            "duration_seconds": duration,
            "connections_per_second": target_count / duration,
        }

    async def benchmark_throughput(self, duration_seconds: int = 60) -> Dict:
        """吞吐量测试"""
        message_counts = []
        start_time = time.time()

        # 收集消息计数
        async def count_messages():
            while time.time() - start_time < duration_seconds:
                count = self.gateway.message_router.get_message_count()
                message_counts.append((time.time(), count))
                await asyncio.sleep(1)

        counter_task = asyncio.create_task(count_messages())

        # 发送消息
        async def send_messages():
            for i in range(50000):
                await self.gateway.message_router.route_message(
                    {"type": "TEST", "payload": {"i": i}}
                )

        send_task = asyncio.create_task(send_messages())

        await asyncio.gather(counter_task, send_task)

        # 计算吞吐量
        if len(message_counts) >= 2:
            total_messages = message_counts[-1][1] - message_counts[0][1]
            duration = message_counts[-1][0] - message_counts[0][0]
            throughput = total_messages / duration
        else:
            throughput = 0

        return {
            "total_messages": total_messages,
            "duration_seconds": duration,
            "messages_per_second": throughput,
        }

    async def benchmark_latency(self, request_count: int = 1000) -> Dict:
        """延迟测试"""
        latencies = []

        for _ in range(request_count):
            start = time.time()
            await self.gateway.message_router.route_message(
                {"type": "TEST", "payload": {"test": True}}
            )
            latency_ms = (time.time() - start) * 1000
            latencies.append(latency_ms)

        return {
            "latency_p50": statistics.median(latencies),
            "latency_p99": statistics.quantiles(latencies, n=100)[98],
            "latency_max": max(latencies),
            "latency_avg": statistics.mean(latencies),
        }
```

---

## 11. 高可用设计

### 11.1 架构概述

```
┌─────────────────────────────────────────────────────────────────┐
│                      高可用架构                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    负载均衡层 (VIP)                      │   │
│  │              Health Check + 自动故障检测                 │   │
│  └────────────────────────┬────────────────────────────────┘   │
│                           │                                      │
│       ┌───────────────────┼───────────────────┐                 │
│       │                   │                   │                  │
│       ▼                   ▼                   ▼                  │
│  ┌───────────┐     ┌───────────┐     ┌───────────┐             │
│  │  Gateway  │     │  Gateway  │     │  Gateway  │             │
│  │   #1      │     │   #2      │     │   #3      │             │
│  │ Active    │     │ Standby   │     │ Standby   │             │
│  └─────┬─────┘     └─────┬─────┘     └─────┬─────┘             │
│        │                 │                 │                    │
│        └─────────────────┼─────────────────┘                    │
│                          │                                      │
│       ┌──────────────────┼──────────────────┐                  │
│       │                  │                  │                  │
│       ▼                  ▼                  ▼                  │
│  ┌───────────┐     ┌───────────┐     ┌───────────┐             │
│  │   Redis   │     │   Redis   │     │   Redis   │             │
│  │ Cluster #1│◄───►│ Cluster #2│◄───►│ Cluster #3│             │
│  └───────────┘     └───────────┘     └───────────┘             │
│                          │                                      │
│                          ▼                                      │
│                   ┌───────────┐                                 │
│                   │   Kafka   │                                 │
│                   │  Cluster  │                                 │
│                   └───────────┘                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 11.2 主备切换

```python
# 主备切换实现

import asyncio
from typing import Optional, Callable
from datetime import datetime
from enum import Enum
import logging

logger = logging.getLogger(__name__)

class InstanceState(Enum):
    """实例状态"""
    STARTING = "starting"
    ACTIVE = "active"
    STANDBY = "standby"
    FAILING_OVER = "failing_over"
    STOPPING = "stopping"

class HAProvider:
    """高可用提供商"""

    def __init__(self, config: HAConfig):
        self.config = config
        self._state = InstanceState.STARTING
        self._leader_lock_key = "gateway:leader:lock"
        self._state_file_key = "gateway:state"
        self._redis = config.redis

    async def initialize(self) -> None:
        """初始化HA"""
        # 尝试获取领导权
        await self._try_acquire_leadership()

        # 启动状态监控
        asyncio.create_task(self._state_monitor_loop())

    async def _try_acquire_leadership(self) -> bool:
        """尝试获取领导权"""
        # 使用Redis SET NX EX获取分布式锁
        leader_key = f"{self._leader_lock_key}:{self.config.instance_id}"
        result = await self._redis.set(
            leader_key,
            datetime.now().isoformat(),
            nx=True,
            ex=self.config.leader_ttl_seconds
        )

        if result:
            self._state = InstanceState.ACTIVE
            logger.info(f"Instance {self.config.instance_id} became leader")
            return True
        else:
            self._state = InstanceState.STANDBY
            logger.info(f"Instance {self.config.instance_id} is standby")
            return False

    async def _state_monitor_loop(self) -> None:
        """状态监控循环"""
        while True:
            try:
                await asyncio.sleep(self.config.health_check_interval_seconds)

                # 检查领导权是否仍然有效
                leader_key = f"{self._leader_lock_key}:{self.config.instance_id}"
                exists = await self._redis.exists(leader_key)

                if self._state == InstanceState.ACTIVE and not exists:
                    logger.warning("Lost leadership, attempting to reacquire")
                    await self._try_acquire_leadership()

                elif self._state == InstanceState.STANDBY and exists:
                    # 检查当前是否是主
                    is_leader = await self._check_if_leader()
                    if not is_leader:
                        await self._try_acquire_leadership()

            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"State monitor error: {e}")

    async def _check_if_leader(self) -> bool:
        """检查是否是主"""
        leader_key = f"{self._leader_lock_key}:{self.config.instance_id}"
        return await self._redis.exists(leader_key)

    async def initiate_failover(self) -> None:
        """发起故障切换"""
        if self._state != InstanceState.ACTIVE:
            logger.warning("Cannot failover from non-active state")
            return

        self._state = InstanceState.FAILING_OVER
        logger.info("Initiating failover")

        # 通知其他组件准备切换
        # 等待连接断开
        await asyncio.sleep(self.config.graceful_shutdown_seconds)

        # 释放领导权锁
        leader_key = f"{self._leader_lock_key}:{self.config.instance_id}"
        await self._redis.delete(leader_key)

        self._state = InstanceState.STANDBY
        logger.info("Failover completed, now standby")

    async def is_active(self) -> bool:
        """是否主实例"""
        return self._state == InstanceState.ACTIVE

    async def get_state(self) -> InstanceState:
        """获取当前状态"""
        return self._state
```

### 11.3 故障检测与恢复

```python
# 故障检测与恢复实现

import asyncio
from typing import Dict, Callable, Optional
from dataclasses import dataclass
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)

@dataclass
class HealthStatus:
    """健康状态"""
    component: str
    healthy: bool
    last_check: datetime
    consecutive_failures: int

class故障检测器:
    """故障检测器"""

    def __init__(self):
        self._health_status: Dict[str, HealthStatus] = {}
        self._failure_threshold = 3
        self._handlers: Dict[str, Callable] = {}

    async def record_check(self, component: str, healthy: bool) -> None:
        """记录健康检查结果"""
        status = self._health_status.get(component)

        if healthy:
            if status:
                status.consecutive_failures = 0
            else:
                self._health_status[component] = HealthStatus(
                    component=component,
                    healthy=True,
                    last_check=datetime.now(),
                    consecutive_failures=0
                )
        else:
            if status:
                status.consecutive_failures += 1
                if status.consecutive_failures >= self._failure_threshold:
                    await self._trigger_recovery(component)
            else:
                self._health_status[component] = HealthStatus(
                    component=component,
                    healthy=False,
                    last_check=datetime.now(),
                    consecutive_failures=1
                )

    async def _trigger_recovery(self, component: str) -> None:
        """触发恢复"""
        logger.warning(f"Component {component} failed health checks, triggering recovery")

        if component in self._handlers:
            try:
                await self._handlers[component]()
            except Exception as e:
                logger.error(f"Recovery handler error for {component}: {e}")

    def register_recovery_handler(self, component: str, handler: Callable) -> None:
        """注册恢复处理器"""
        self._handlers[component] = handler

    async def get_health_status(self, component: str) -> Optional[HealthStatus]:
        """获取健康状态"""
        return self._health_status.get(component)
```

### 11.4 灾备设计

```yaml
# 灾备配置

disaster_recovery:
  # 异地灾备
  cross_region:
    enabled: true
    replication: async
    target_regions:
      - name: "华东-备"
        gateway_url: "https://gateway-dr-east.sgcc.com.cn"
      - name: "华北-备"
        gateway_url: "https://gateway-dr-north.sgcc.com.cn"

  # RPO (Recovery Point Objective)
  rpo_minutes: 5

  # RTO (Recovery Time Objective)
  rto_minutes: 15

  # 数据同步
  data_sync:
    redis:
      replication: async
      sync_interval_seconds: 30

    kafka:
      mirror_enabled: true
      topics:
        - gateway.tasks
        - gateway.alerts
        - gateway.events
```

---

## 12. 配置完整示例

```yaml
# gateway.yaml - 完整配置

gateway:
  id: gateway-js-001
  name: "江苏省级网关"
  province: "江苏"
  region: "华东"

  # 监听配置
  listen:
    websocket:
      host: "0.0.0.0"
      port: 18789
      path: "/ws"
      max_connections: 10000
      message_size_limit: 1048576

    mqtt:
      host: "0.0.0.0"
      port: 1883
      max_connections: 50000
      topic_prefix: "sgcc"

    grpc:
      host: "0.0.0.0"
      port: 18790
      max_concurrent_calls: 1000

  # 连接配置
  connection:
    heartbeat_interval_seconds: 30
    disconnect_timeout_seconds: 90
    max_reconnect_attempts: 5
    reconnect_base_delay_ms: 1000
    reconnect_max_delay_ms: 30000

  # 任务配置
  task:
    max_concurrent_tasks: 5000
    queue_depth: 50000
    default_timeout_seconds: 300
    max_timeout_seconds: 3600

  # 消息配置
  message:
    max_size_bytes: 1048576
    compression_enabled: true
    compression_threshold_bytes: 10240

  # 安全配置
  security:
    require_tls: true
    tls_cert_path: "/etc/gateway/certs/server.crt"
    tls_key_path: "/etc/gateway/certs/server.key"
    require_mtls: true
    ca_cert_path: "/etc/gateway/certs/ca.crt"
    token_expiration_minutes: 60

  # Redis配置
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
    pool_size: 100
    socket_timeout: 5

  # Kafka配置
  kafka:
    brokers:
      - "kafka-1.sgcc.com.cn:9092"
      - "kafka-2.sgcc.com.cn:9092"
      - "kafka-3.sgcc.com.cn:9092"
    topics:
      tasks: "gateway.tasks"
      alerts: "gateway.alerts"
      events: "gateway.events"
      telemetry: "gateway.telemetry"
    producer:
      acks: "all"
      retries: 3
      batch_size: 16384
      linger_ms: 10
    consumer:
      group_id: "gateway-group"
      auto_offset_reset: "earliest"

  # 高可用配置
  ha:
    enabled: true
    leader_ttl_seconds: 30
    health_check_interval_seconds: 10
    graceful_shutdown_seconds: 30

  # 监控配置
  monitoring:
    metrics_enabled: true
    metrics_port: 9090
    tracing_enabled: true
    tracing_endpoint: "http://jaeger.sgcc.com.cn:14268"
    log_level: "INFO"

  # 专家Agent配置
  expert_agents:
    cache_ttl_seconds: 300
    selection_strategy: "least_load"
```

---

## 附录

### A. 模块依赖关系

```
API Layer
    ├── REST API Server
    ├── WebSocket Server
    ├── gRPC Server
    └── MQTT Broker
           │
           ▼
Core Services
    ├── Connection Manager ───► Redis
    ├── Message Router ──────► Redis, Kafka
    ├── Task Scheduler ──────► Redis, Kafka
    └── Agent Registry ──────► Redis
           │
           ▼
Integration Layer
    ├── Expert Agent Client ───► gRPC
    ├── Mission Control Client ─► WebSocket
    └── Kafka Producer/Consumer
```

### B. 关键类列表

| 模块 | 类名 | 用途 |
|------|------|------|
| connection_manager | ConnectionPool | 连接池管理 |
| connection_manager | HeartbeatManager | 心跳检测 |
| connection_manager | ReconnectManager | 重连管理 |
| message_router | RouteTable | 路由表 |
| message_router | MessageDistributor | 消息分发 |
| message_router | DeadLetterQueue | 死信队列 |
| task_scheduler | PriorityQueue | 优先级队列 |
| task_scheduler | TaskQueueManager | 任务队列管理 |
| task_scheduler | TaskTimeoutManager | 超时管理 |
| agent_registry | AgentRegistryStore | 注册表存储 |
| agent_registry | HealthChecker | 健康检查 |
| expert_orchestrator | ExpertAgentOrchestrator | 专家编排器 |
| redis | RedisSessionStore | 会话存储 |
| redis | PubSubManager | 发布订阅 |
| kafka | KafkaProducerClient | Kafka生产者 |
| kafka | KafkaConsumerClient | Kafka消费者 |
| ha | HAProvider | 高可用提供商 |
| ha | FaultDetector | 故障检测器 |

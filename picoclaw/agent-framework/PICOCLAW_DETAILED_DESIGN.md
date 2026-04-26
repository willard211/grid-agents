# PicoClaw Agent 详细设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | 1.0.0 |
| 更新日期 | 2026-04-25 |
| 状态 | 草稿 |

---

## 1. 概述

### 1.1 定位

PicoClaw是部署在地市/县级的轻量级分布式Agent,具备极小资源占用、快速启动和离线自治能力,适用于电力物联网边缘场景。

### 1.2 技术约束

| 约束 | 目标值 |
|------|--------|
| 内存占用 | <50MB |
| 启动时间 | <3秒 |
| 离线存储 | 72小时 |
| 决策延迟 | <100ms |
| MQTT延迟 | <20ms |

### 1.3 Agent类型

| 类型 | 部署位置 | 核心功能 |
|------|---------|---------|
| Sensor Agent | 变电站/配电房 | 数据采集、异常检测 |
| Terminal Agent | 环网柜/开闭所 | 当地控制、状态监控 |
| Field Worker Agent | 运维班组 | 任务接收、现场上报 |
| Customer Interface Agent | 营业厅/线上 | 简单查询、业务受理 |
| Mini-Analytics Agent | 区县公司 | 局部分析、报表生成 |

---

## 2. Agent 运行时架构

### 2.1 核心模块

```
┌─────────────────────────────────────────────────────────────────┐
│                      PicoClaw Agent 架构                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PicoClaw Runtime                       │   │
│  │                                                          │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │  │ Message │  │   Task  │  │  State  │  │   Log   │   │   │
│  │  │ Handler │  │ Engine  │  │ Manager │  │ Manager │   │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘   │   │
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
│  │  │   • Device Plugin      • Protocol Plugin        │   │   │
│  │  │   • Analytics Plugin   • Custom Plugin         │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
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

### 2.3 接口定义

```python
# picoclaw/interfaces.py

from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional, Dict, List, Any, Callable
import asyncio

class AgentType(Enum):
    SENSOR = "sensor"
    TERMINAL = "terminal"
    FIELD_WORKER = "field-worker"
    CUSTOMER_INTERFACE = "customer-interface"
    MINI_ANALYTICS = "mini-analytics"

class AgentStatus(Enum):
    INITIALIZING = "initializing"
    ONLINE = "online"
    OFFLINE = "offline"
    ERROR = "error"
    SUSPENDED = "suspended"

class ConnectionState(Enum):
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    CONNECTED = "connected"
    AUTHENTICATED = "authenticated"
    RECONNECTING = "reconnecting"

@dataclass
class AgentConfig:
    """Agent配置"""
    agent_id: str
    agent_type: AgentType
    province: str
    city: str
    district: Optional[str] = None
    location: Optional[str] = None

    # 连接配置
    gateway: Dict[str, Any] = field(default_factory=dict)

    # 能力配置
    capabilities: List[Dict[str, str]] = field(default_factory=list)

    # 存储配置
    storage: Dict[str, Any] = field(default_factory=dict)

    # 离线配置
    offline: Dict[str, Any] = field(default_factory=dict)

@dataclass
class AgentMetrics:
    """Agent指标"""
    cpu_usage: float
    memory_usage: float
    uptime_seconds: int
    messages_sent: int
    messages_received: int
    tasks_completed: int
    tasks_failed: int

class IPicoClawAgent(ABC):
    """PicoClaw Agent接口"""

    @abstractmethod
    async def initialize(self, config: AgentConfig) -> None:
        """初始化Agent"""
        pass

    @abstractmethod
    async def start(self) -> None:
        """启动Agent"""
        pass

    @abstractmethod
    async def stop(self) -> None:
        """停止Agent"""
        pass

    @abstractmethod
    async def connect(self) -> None:
        """连接到Gateway"""
        pass

    @abstractmethod
    async def disconnect(self) -> None:
        """断开连接"""
        pass

    @abstractmethod
    async def is_connected(self) -> bool:
        """检查连接状态"""
        pass

    @abstractmethod
    async def send_message(self, message: Dict[str, Any]) -> None:
        """发送消息"""
        pass

    @abstractmethod
    async def get_status(self) -> AgentStatus:
        """获取状态"""
        pass

    @abstractmethod
    async def get_metrics(self) -> AgentMetrics:
        """获取指标"""
        pass
```

### 2.4 插件系统

```python
# picoclaw/plugin_system.py

import importlib
import sys
from typing import Dict, List, Optional, Any
from abc import ABC, abstractmethod
from dataclasses import dataclass
import logging

logger = logging.getLogger(__name__)

@dataclass
class PluginMetadata:
    """插件元数据"""
    name: str
    version: str
    author: str
    description: str
    dependencies: List[str] = field(default_factory=list)

class Plugin(ABC):
    """插件基类"""

    def __init__(self, metadata: PluginMetadata):
        self.metadata = metadata
        self._enabled = False

    @abstractmethod
    async def initialize(self, config: Dict[str, Any]) -> None:
        """初始化插件"""
        pass

    @abstractmethod
    async def start(self) -> None:
        """启动插件"""
        pass

    @abstractmethod
    async def stop(self) -> None:
        """停止插件"""
        pass

    @abstractmethod
    async def execute(self, method: str, params: Dict[str, Any]) -> Any:
        """执行插件方法"""
        pass

    @property
    def enabled(self) -> bool:
        return self._enabled

class PluginLoader:
    """插件加载器"""

    def __init__(self):
        self._plugins: Dict[str, Plugin] = {}
        self._plugin_paths: List[str] = []

    def add_plugin_path(self, path: str) -> None:
        """添加插件路径"""
        if path not in self._plugin_paths:
            self._plugin_paths.append(path)

    async def load_plugin(self, plugin_name: str, plugin_class: type,
                          config: Dict[str, Any]) -> Plugin:
        """加载插件"""
        try:
            plugin = plugin_class()
            await plugin.initialize(config)
            await plugin.start()
            plugin._enabled = True

            self._plugins[plugin_name] = plugin
            logger.info(f"Plugin {plugin_name} loaded successfully")

            return plugin

        except Exception as e:
            logger.error(f"Failed to load plugin {plugin_name}: {e}")
            raise

    async def unload_plugin(self, plugin_name: str) -> None:
        """卸载插件"""
        plugin = self._plugins.get(plugin_name)
        if plugin:
            await plugin.stop()
            plugin._enabled = False
            del self._plugins[plugin_name]
            logger.info(f"Plugin {plugin_name} unloaded")

    async def get_plugin(self, plugin_name: str) -> Optional[Plugin]:
        """获取插件"""
        return self._plugins.get(plugin_name)

    async def list_plugins(self) -> List[str]:
        """列出所有插件"""
        return list(self._plugins.keys())

    async def execute_plugin(self, plugin_name: str, method: str,
                            params: Dict[str, Any]) -> Any:
        """执行插件方法"""
        plugin = self._plugins.get(plugin_name)
        if not plugin:
            raise ValueError(f"Plugin {plugin_name} not found")

        return await plugin.execute(method, params)
```

---

## 3. 消息处理引擎设计

### 3.1 功能概述

消息处理引擎负责：
- MQTT/WebSocket消息接收
- 消息解析和验证
- 消息路由到处理器
- 消息序列化/反序列化

### 3.2 MQTT实现

```python
# picoclaw/mqtt_client.py

import asyncio
from typing import Dict, Any, Optional, Callable, List
from dataclasses import dataclass
import json
import logging
import ssl
from datetime import datetime

logger = logging.getLogger(__name__)

@dataclass
class MQTTConfig:
    """MQTT配置"""
    broker: str
    port: int = 1883
    username: Optional[str] = None
    password: Optional[str] = None
    client_id: str
    keepalive: int = 60
    qos: int = 1
    topics: Dict[str, str] = field(default_factory=dict)  # subscribe topics
    use_tls: bool = False

class MQTTClient:
    """MQTT客户端"""

    def __init__(self, config: MQTTConfig):
        self.config = config
        self._client: Optional[mqtt_client] = None
        self._message_handlers: Dict[str, Callable] = {}
        self._connected = False
        self._reconnect_task: Optional[asyncio.Task] = None
        self._loop = asyncio.get_event_loop()

        # 重连配置
        self._reconnect_enabled = True
        self._reconnect_base_delay = 1.0
        self._reconnect_max_delay = 30.0
        self._reconnect_delay = self._reconnect_base_delay

    async def connect(self) -> None:
        """连接到MQTT Broker"""
        import mqtt_client

        self._client = mqtt_client.Client(
            client_id=self.config.client_id,
            keepalive=self.config.keepalive
        )

        # 设置认证
        if self.config.username and self.config.password:
            self._client.username_pw_set(
                self.config.username,
                self.config.password
            )

        # 设置TLS
        if self.config.use_tls:
            self._client.tls_set(
                cert_reqs=ssl.CERT_REQUIRED,
                tls_version=ssl.PROTOCOL_TLS
            )

        # 设置回调
        self._client.on_connect = self._on_connect
        self._client.on_disconnect = self._on_disconnect
        self._client.on_message = self._on_message

        try:
            await self._loop.run_in_executor(
                None,
                self._client.connect,
                self.config.broker,
                self.config.port,
                60
            )

            # 订阅主题
            for topic in self.config.topics.values():
                await self._loop.run_in_executor(
                    None,
                    self._client.subscribe,
                    topic,
                    self.config.qos
                )

            self._client.loop_start()
            self._connected = True
            logger.info(f"Connected to MQTT broker: {self.config.broker}")

        except Exception as e:
            logger.error(f"Failed to connect to MQTT broker: {e}")
            raise

    async def disconnect(self) -> None:
        """断开连接"""
        self._reconnect_enabled = False

        if self._client:
            self._client.loop_stop()
            self._client.disconnect()

        self._connected = False
        logger.info("Disconnected from MQTT broker")

    async def publish(self, topic: str, payload: Any, qos: int = 1) -> bool:
        """发布消息"""
        if not self._client or not self._connected:
            logger.warning("Cannot publish: not connected")
            return False

        try:
            if isinstance(payload, dict):
                message = json.dumps(payload)
            else:
                message = str(payload)

            result = self._client.publish(topic, message, qos)
            success = result.rc == mqtt_client.MQTT_ERR_SUCCESS

            if success:
                logger.debug(f"Published to {topic}")
            else:
                logger.warning(f"Failed to publish to {topic}: {result.rc}")

            return success

        except Exception as e:
            logger.error(f"Publish error: {e}")
            return False

    async def subscribe(self, topic: str, handler: Callable,
                       qos: int = 1) -> None:
        """订阅主题"""
        if topic in self._message_handlers:
            logger.warning(f"Topic {topic} already has a handler")
            return

        self._message_handlers[topic] = handler

        if self._client and self._connected:
            self._client.subscribe(topic, qos)

    def _on_connect(self, client, userdata, flags, rc) -> None:
        """连接回调"""
        if rc == 0:
            self._connected = True
            self._reconnect_delay = self._reconnect_base_delay
            logger.info("MQTT connection established")

            # 重新订阅主题
            for topic in self.config.topics.values():
                client.subscribe(topic, self.config.qos)
        else:
            logger.warning(f"MQTT connection failed with code: {rc}")

    def _on_disconnect(self, client, userdata, rc) -> None:
        """断开连接回调"""
        self._connected = False

        if rc != 0:
            logger.warning(f"MQTT disconnected unexpectedly, rc: {rc}")
            if self._reconnect_enabled:
                asyncio.create_task(self._schedule_reconnect())

    def _on_message(self, client, userdata, message) -> None:
        """消息回调"""
        topic = message.topic
        payload = message.payload.decode("utf-8")

        try:
            data = json.loads(payload)
        except json.JSONDecodeError:
            data = payload

        handler = self._message_handlers.get(topic)
        if handler:
            asyncio.create_task(self._call_handler(handler, data))
        else:
            logger.debug(f"No handler for topic: {topic}")

    async def _call_handler(self, handler: Callable, data: Any) -> None:
        """调用消息处理器"""
        try:
            if asyncio.iscoroutinefunction(handler):
                await handler(data)
            else:
                handler(data)
        except Exception as e:
            logger.error(f"Handler error: {e}")

    async def _schedule_reconnect(self) -> None:
        """调度重连"""
        await asyncio.sleep(self._reconnect_delay)
        self._reconnect_delay = min(
            self._reconnect_delay * 2,
            self._reconnect_max_delay
        )

        logger.info(f"Attempting to reconnect to MQTT broker...")
        await self.connect()

    @property
    def is_connected(self) -> bool:
        return self._connected
```

### 3.3 WebSocket客户端实现

```python
# picoclaw/websocket_client.py

import asyncio
import websockets
from typing import Dict, Any, Optional, Callable
from dataclasses import dataclass
import json
import logging
from datetime import datetime

logger = logging.getLogger(__name__)

@dataclass
class WebSocketConfig:
    """WebSocket配置"""
    url: str
    headers: Optional[Dict[str, str]] = None
    ping_interval: int = 30
    ping_timeout: int = 10
    close_timeout: int = 10
    max_message_size: int = 1048576  # 1MB

class WebSocketClient:
    """WebSocket客户端"""

    def __init__(self, config: WebSocketConfig):
        self.config = config
        self._websocket: Optional[websockets.WebSocketClientProtocol] = None
        self._connected = False
        self._message_handlers: Dict[str, Callable] = {}
        self._receive_task: Optional[asyncio.Task] = None
        self._running = False

        # 重连配置
        self._reconnect_enabled = True
        self._reconnect_base_delay = 1.0
        self._reconnect_max_delay = 30.0
        self._reconnect_delay = self._reconnect_base_delay

    async def connect(self) -> None:
        """连接到WebSocket服务器"""
        try:
            self._websocket = await websockets.connect(
                self.config.url,
                extra_headers=self.config.headers,
                ping_interval=self.config.ping_interval,
                ping_timeout=self.config.ping_timeout,
                close_timeout=self.config.close_timeout,
                max_size=self.config.max_message_size
            )

            self._connected = True
            self._reconnect_delay = self._reconnect_base_delay
            self._running = True

            # 启动接收循环
            self._receive_task = asyncio.create_task(self._receive_loop())

            logger.info(f"Connected to WebSocket: {self.config.url}")

        except Exception as e:
            logger.error(f"Failed to connect to WebSocket: {e}")
            raise

    async def disconnect(self) -> None:
        """断开连接"""
        self._reconnect_enabled = False
        self._running = False

        if self._receive_task:
            self._receive_task.cancel()
            try:
                await self._receive_task
            except asyncio.CancelledError:
                pass

        if self._websocket:
            await self._websocket.close()
            self._websocket = None

        self._connected = False
        logger.info("Disconnected from WebSocket")

    async def send(self, message: Dict[str, Any]) -> bool:
        """发送消息"""
        if not self._websocket or not self._connected:
            logger.warning("Cannot send: not connected")
            return False

        try:
            data = json.dumps(message, default=str)
            await self._websocket.send(data)
            logger.debug(f"Sent message: {message.get('type', 'unknown')}")
            return True

        except Exception as e:
            logger.error(f"Send error: {e}")
            return False

    async def send_raw(self, data: str) -> bool:
        """发送原始数据"""
        if not self._websocket or not self._connected:
            return False

        try:
            await self._websocket.send(data)
            return True
        except Exception as e:
            logger.error(f"Send raw error: {e}")
            return False

    async def register_handler(self, message_type: str, handler: Callable) -> None:
        """注册消息处理器"""
        self._message_handlers[message_type] = handler

    async def _receive_loop(self) -> None:
        """接收循环"""
        while self._running:
            try:
                message = await self._websocket.recv()
                await self._handle_message(message)

            except asyncio.CancelledError:
                break
            except websockets.ConnectionClosed:
                logger.warning("WebSocket connection closed")
                if self._reconnect_enabled:
                    await self._schedule_reconnect()
                break
            except Exception as e:
                logger.error(f"Receive error: {e}")
                if self._reconnect_enabled:
                    await self._schedule_reconnect()
                break

    async def _handle_message(self, message: str) -> None:
        """处理消息"""
        try:
            data = json.loads(message)
            message_type = data.get("type", "")

            handler = self._message_handlers.get(message_type)
            if handler:
                if asyncio.iscoroutinefunction(handler):
                    await handler(data)
                else:
                    handler(data)
            else:
                logger.debug(f"No handler for message type: {message_type}")

        except json.JSONDecodeError:
            logger.warning(f"Invalid JSON message: {message[:100]}")
        except Exception as e:
            logger.error(f"Message handling error: {e}")

    async def _schedule_reconnect(self) -> None:
        """调度重连"""
        await asyncio.sleep(self._reconnect_delay)
        self._reconnect_delay = min(
            self._reconnect_delay * 2,
            self._reconnect_max_delay
        )

        logger.info("Attempting to reconnect to WebSocket...")
        try:
            await self.connect()
        except Exception as e:
            logger.error(f"Reconnect failed: {e}")

    @property
    def is_connected(self) -> bool:
        return self._connected
```

### 3.4 消息格式

```python
# picoclaw/message_format.py

from dataclasses import dataclass, field
from typing import Dict, Any, Optional
from datetime import datetime
import uuid

@dataclass
class MessageHeader:
    """消息头"""
    message_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    timestamp: str = field(default_factory=lambda: datetime.now().isoformat())
    version: str = "1.0"

@dataclass
class MessageEnvelope:
    """消息信封"""
    message_type: str
    priority: str = "NORMAL"  # CRITICAL, HIGH, NORMAL, LOW
    ttl_seconds: Optional[int] = None
    correlation_id: Optional[str] = None
    reply_to: Optional[str] = None

@dataclass
class MessageSource:
    """消息源"""
    agent_id: str
    agent_type: str
    province: str
    city: str
    district: Optional[str] = None
    location: Optional[str] = None

@dataclass
class MessageTarget:
    """消息目标"""
    agent_id: Optional[str] = None
    tier: Optional[int] = None
    province: Optional[str] = None
    city: Optional[str] = None
    type: Optional[str] = None  # broadcast, multicast

class MessageBuilder:
    """消息构建器"""

    @staticmethod
    def build_telemetry(agent_id: str, agent_type: str,
                        province: str, city: str,
                        data: list) -> Dict[str, Any]:
        """构建遥测消息"""
        return {
            "header": MessageHeader(),
            "source": MessageSource(
                agent_id=agent_id,
                agent_type=agent_type,
                province=province,
                city=city
            ),
            "envelope": MessageEnvelope(
                message_type="TELEMETRY",
                priority="NORMAL"
            ),
            "payload": {
                "data": data
            }
        }

    @staticmethod
    def build_alert(agent_id: str, agent_type: str,
                    province: str, city: str,
                    alert_type: str, severity: str,
                    data: Dict[str, Any]) -> Dict[str, Any]:
        """构建告警消息"""
        return {
            "header": MessageHeader(),
            "source": MessageSource(
                agent_id=agent_id,
                agent_type=agent_type,
                province=province,
                city=city
            ),
            "envelope": MessageEnvelope(
                message_type="ALERT_NOTIFY",
                priority="HIGH" if severity in ["warning", "critical"] else "NORMAL"
            ),
            "payload": {
                "alert_type": alert_type,
                "severity": severity,
                "timestamp": datetime.now().isoformat(),
                "data": data
            }
        }

    @staticmethod
    def build_status(agent_id: str, agent_type: str,
                     province: str, city: str,
                     status: str, metrics: Dict[str, Any]) -> Dict[str, Any]:
        """构建状态消息"""
        return {
            "header": MessageHeader(),
            "source": MessageSource(
                agent_id=agent_id,
                agent_type=agent_type,
                province=province,
                city=city
            ),
            "envelope": MessageEnvelope(
                message_type="STATUS_REPORT",
                priority="NORMAL"
            ),
            "payload": {
                "status": status,
                "timestamp": datetime.now().isoformat(),
                "metrics": metrics
            }
        }

    @staticmethod
    def build_heartbeat(agent_id: str, agent_type: str,
                        province: str, city: str) -> Dict[str, Any]:
        """构建心跳消息"""
        return {
            "header": MessageHeader(),
            "source": MessageSource(
                agent_id=agent_id,
                agent_type=agent_type,
                province=province,
                city=city
            ),
            "envelope": MessageEnvelope(
                message_type="HEARTBEAT",
                priority="HIGH"
            ),
            "payload": {
                "timestamp": datetime.now().isoformat()
            }
        }
```

---

## 4. 任务执行引擎设计

### 4.1 功能概述

任务执行引擎负责：
- 任务接收和解析
- 任务队列管理
- 任务执行调度
- 结果返回

### 4.2 任务队列实现

```python
# picoclaw/task_queue.py

import asyncio
from typing import Dict, List, Optional, Any, Callable
from dataclasses import dataclass, field
from enum import Enum
from heapq import heappush, heappop
import uuid
from datetime import datetime
import logging

logger = logging.getLogger(__name__)

class TaskStatus(Enum):
    """任务状态"""
    PENDING = "pending"
    QUEUED = "queued"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

class TaskPriority(Enum):
    """任务优先级"""
    CRITICAL = 0
    HIGH = 1
    NORMAL = 2
    LOW = 3

@dataclass
class Task:
    """任务"""
    task_id: str
    task_type: str
    priority: TaskPriority
    status: TaskStatus

    # 创建信息
    created_at: datetime
    parameters: Dict[str, Any] = field(default_factory=dict)

    # 执行信息
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None

    # 结果
    result: Optional[Any] = None
    error: Optional[Dict[str, Any]] = None

    # 超时
    timeout_seconds: int = 300

class PriorityTaskQueue:
    """优先级任务队列"""

    def __init__(self):
        self._heap: List[tuple] = []
        self._tasks: Dict[str, Task] = {}
        self._lock = asyncio.Lock()

    async def enqueue(self, task: Task) -> None:
        """入队"""
        async with self._lock:
            priority = task.priority.value
            # 添加到堆
            heappush(self._heap, (priority, task.task_id))
            # 保存任务
            self._tasks[task.task_id] = task
            task.status = TaskStatus.QUEUED

            logger.debug(f"Task {task.task_id} enqueued with priority {priority}")

    async def dequeue(self) -> Optional[Task]:
        """出队"""
        async with self._lock:
            if not self._heap:
                return None

            _, task_id = heappop(self._heap)
            task = self._tasks.get(task_id)

            if task:
                task.status = TaskStatus.RUNNING
                task.started_at = datetime.now()

            return task

    async def get_task(self, task_id: str) -> Optional[Task]:
        """获取任务"""
        return self._tasks.get(task_id)

    async def complete_task(self, task_id: str, result: Any) -> None:
        """完成任务"""
        async with self._lock:
            task = self._tasks.get(task_id)
            if task:
                task.status = TaskStatus.COMPLETED
                task.result = result
                task.completed_at = datetime.now()
                logger.debug(f"Task {task_id} completed")

    async def fail_task(self, task_id: str, error: Dict[str, Any]) -> None:
        """标记任务失败"""
        async with self._lock:
            task = self._tasks.get(task_id)
            if task:
                task.status = TaskStatus.FAILED
                task.error = error
                task.completed_at = datetime.now()
                logger.debug(f"Task {task_id} failed: {error}")

    async def cancel_task(self, task_id: str) -> bool:
        """取消任务"""
        async with self._lock:
            task = self._tasks.get(task_id)
            if task and task.status in [TaskStatus.PENDING, TaskStatus.QUEUED]:
                task.status = TaskStatus.CANCELLED
                task.completed_at = datetime.now()
                logger.info(f"Task {task_id} cancelled")
                return True
            return False

    async def size(self) -> int:
        """获取队列大小"""
        async with self._lock:
            return len(self._heap)

    async def get_pending_tasks(self) -> List[Task]:
        """获取待处理任务"""
        async with self._lock:
            return [
                self._tasks[task_id]
                for _, task_id in self._heap
                if task_id in self._tasks
            ]

class TaskExecutor:
    """任务执行器"""

    def __init__(self, max_concurrent: int = 10):
        self.max_concurrent = max_concurrent
        self._queue = PriorityTaskQueue()
        self._executing: Dict[str, asyncio.Task] = {}
        self._running = False
        self._executor_task: Optional[asyncio.Task] = None
        self._task_handlers: Dict[str, Callable] = {}
        self._lock = asyncio.Lock()

    def register_handler(self, task_type: str, handler: Callable) -> None:
        """注册任务处理器"""
        self._task_handlers[task_type] = handler
        logger.info(f"Registered handler for task type: {task_type}")

    async def submit_task(self, task_type: str, parameters: Dict[str, Any],
                         priority: TaskPriority = TaskPriority.NORMAL,
                         timeout_seconds: int = 300) -> str:
        """提交任务"""
        task_id = str(uuid.uuid4())
        task = Task(
            task_id=task_id,
            task_type=task_type,
            priority=priority,
            status=TaskStatus.PENDING,
            created_at=datetime.now(),
            parameters=parameters,
            timeout_seconds=timeout_seconds
        )

        await self._queue.enqueue(task)
        logger.info(f"Task {task_id} submitted: type={task_type}")

        return task_id

    async def start(self) -> None:
        """启动执行器"""
        self._running = True
        self._executor_task = asyncio.create_task(self._executor_loop())
        logger.info("Task executor started")

    async def stop(self) -> None:
        """停止执行器"""
        self._running = False

        if self._executor_task:
            self._executor_task.cancel()
            try:
                await self._executor_task
            except asyncio.CancelledError:
                pass

        # 取消正在执行的任务
        for task_id, task in list(self._executing.items()):
            task.cancel()
            try:
                await task
            except asyncio.CancelledError:
                pass

        logger.info("Task executor stopped")

    async def _executor_loop(self) -> None:
        """执行循环"""
        while self._running:
            try:
                # 检查并发限制
                if len(self._executing) >= self.max_concurrent:
                    await asyncio.sleep(0.1)
                    continue

                # 获取任务
                task = await self._queue.dequeue()
                if not task:
                    await asyncio.sleep(0.1)
                    continue

                # 启动执行
                exec_task = asyncio.create_task(self._execute_task(task))
                self._executing[task.task_id] = exec_task

                # 添加完成回调
                exec_task.add_done_callback(
                    lambda t, tid=task.task_id: self._on_task_done(tid, t)
                )

            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Executor loop error: {e}")

    async def _execute_task(self, task: Task) -> None:
        """执行任务"""
        handler = self._task_handlers.get(task.task_type)

        if not handler:
            await self._queue.fail_task(
                task.task_id,
                {"code": "NO_HANDLER", "message": f"No handler for task type: {task.task_type}"}
            )
            return

        try:
            # 创建超时任务
            result = await asyncio.wait_for(
                handler(task.parameters),
                timeout=task.timeout_seconds
            )

            await self._queue.complete_task(task.task_id, result)

        except asyncio.TimeoutError:
            await self._queue.fail_task(
                task.task_id,
                {"code": "TIMEOUT", "message": f"Task timed out after {task.timeout_seconds}s"}
            )

        except Exception as e:
            await self._queue.fail_task(
                task.task_id,
                {"code": "EXECUTION_ERROR", "message": str(e)}
            )

    def _on_task_done(self, task_id: str, future: asyncio.Future) -> None:
        """任务完成回调"""
        asyncio.create_task(self._remove_executing(task_id))

    async def _remove_executing(self, task_id: str) -> None:
        """移除执行中的任务"""
        async with self._lock:
            self._executing.pop(task_id, None)

    async def get_task_status(self, task_id: str) -> Optional[TaskStatus]:
        """获取任务状态"""
        task = await self._queue.get_task(task_id)
        return task.status if task else None

    async def get_queue_depth(self) -> int:
        """获取队列深度"""
        return await self._queue.size()
```

---

## 5. 本地状态管理设计

### 5.1 SQLite实现

```python
# picoclaw/local_storage.py

import sqlite3
import asyncio
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from datetime import datetime
import json
import logging
from pathlib import Path

logger = logging.getLogger(__name__)

class LocalStorage:
    """本地存储 (SQLite)"""

    def __init__(self, db_path: str, max_size_mb: int = 100):
        self.db_path = db_path
        self.max_size_bytes = max_size_mb * 1024 * 1024
        self._conn: Optional[sqlite3.Connection] = None
        self._lock = asyncio.Lock()

    async def initialize(self) -> None:
        """初始化数据库"""
        Path(self.db_path).parent.mkdir(parents=True, exist_ok=True)

        self._conn = sqlite3.connect(
            self.db_path,
            check_same_thread=False
        )
        self._conn.row_factory = sqlite3.Row

        await self._create_tables()
        logger.info(f"Local storage initialized: {self.db_path}")

    async def _create_tables(self) -> None:
        """创建表"""
        cursor = self._conn.cursor()

        # 设备状态表
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS device_status (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                device_id TEXT NOT NULL,
                tag TEXT NOT NULL,
                value REAL NOT NULL,
                quality TEXT,
                timestamp DATETIME NOT NULL,
                synced INTEGER DEFAULT 0,
                UNIQUE(device_id, tag, timestamp)
            )
        """)

        # 告警记录表
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS alerts (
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
            )
        """)

        # 命令记录表
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS commands (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                command_id TEXT UNIQUE NOT NULL,
                device_id TEXT NOT NULL,
                command_type TEXT NOT NULL,
                parameters TEXT,
                issued_at DATETIME NOT NULL,
                completed_at DATETIME,
                status TEXT NOT NULL,
                result TEXT,
                error TEXT,
                synced INTEGER DEFAULT 0
            )
        """)

        # 配置缓存表
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS config_cache (
                key TEXT PRIMARY KEY,
                value TEXT NOT NULL,
                updated_at DATETIME NOT NULL
            )
        """)

        # 待同步队列
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS sync_queue (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                table_name TEXT NOT NULL,
                record_id INTEGER NOT NULL,
                operation TEXT NOT NULL,
                created_at DATETIME NOT NULL,
                retry_count INTEGER DEFAULT 0
            )
        """)

        # 索引
        cursor.execute("CREATE INDEX IF NOT EXISTS idx_device_status_synced ON device_status(synced)")
        cursor.execute("CREATE INDEX IF NOT EXISTS idx_device_status_time ON device_status(timestamp)")
        cursor.execute("CREATE INDEX IF NOT EXISTS idx_alerts_synced ON alerts(synced)")
        cursor.execute("CREATE INDEX IF NOT EXISTS idx_commands_synced ON commands(synced)")
        cursor.execute("CREATE INDEX IF NOT EXISTS idx_sync_queue_table ON sync_queue(table_name)")

        self._conn.commit()

    async def store_device_status(self, device_id: str, tag: str, value: float,
                                  quality: str, timestamp: datetime) -> None:
        """存储设备状态"""
        async with self._lock:
            try:
                cursor = self._conn.cursor()
                cursor.execute("""
                    INSERT OR REPLACE INTO device_status
                    (device_id, tag, value, quality, timestamp, synced)
                    VALUES (?, ?, ?, ?, ?, 0)
                """, (device_id, tag, value, quality, timestamp.isoformat()))

                self._conn.commit()
            except Exception as e:
                logger.error(f"Failed to store device status: {e}")

    async def store_alert(self, alert_id: str, severity: str, device_id: str,
                         tag: str, condition: str, value: float,
                         threshold: float, timestamp: datetime) -> None:
        """存储告警"""
        async with self._lock:
            try:
                cursor = self._conn.cursor()
                cursor.execute("""
                    INSERT OR REPLACE INTO alerts
                    (alert_id, severity, device_id, tag, condition, value, threshold, timestamp, synced)
                    VALUES (?, ?, ?, ?, ?, ?, ?, ?, 0)
                """, (alert_id, severity, device_id, tag, condition, value, threshold, timestamp.isoformat()))

                self._conn.commit()
            except Exception as e:
                logger.error(f"Failed to store alert: {e}")

    async def store_command(self, command_id: str, device_id: str,
                           command_type: str, parameters: Dict[str, Any],
                           issued_at: datetime, status: str) -> None:
        """存储命令"""
        async with self._lock:
            try:
                cursor = self._conn.cursor()
                cursor.execute("""
                    INSERT OR REPLACE INTO commands
                    (command_id, device_id, command_type, parameters, issued_at, status, synced)
                    VALUES (?, ?, ?, ?, ?, ?, 0)
                """, (command_id, device_id, command_type, json.dumps(parameters),
                      issued_at.isoformat(), status))

                self._conn.commit()
            except Exception as e:
                logger.error(f"Failed to store command: {e}")

    async def get_unsynced_records(self, table_name: str, limit: int = 100) -> List[Dict]:
        """获取未同步记录"""
        async with self._lock:
            cursor = self._conn.cursor()
            cursor.execute(f"""
                SELECT * FROM {table_name}
                WHERE synced = 0
                ORDER BY id
                LIMIT ?
            """, (limit,))

            rows = cursor.fetchall()
            return [dict(row) for row in rows]

    async def mark_synced(self, table_name: str, record_ids: List[int]) -> None:
        """标记为已同步"""
        if not record_ids:
            return

        async with self._lock:
            placeholders = ",".join(["?" for _ in record_ids])
            cursor = self._conn.cursor()
            cursor.execute(f"""
                UPDATE {table_name}
                SET synced = 1
                WHERE id IN ({placeholders})
            """, record_ids)

            self._conn.commit()

    async def get_storage_size(self) -> int:
        """获取存储大小"""
        path = Path(self.db_path)
        if path.exists():
            return path.stat().st_size
        return 0

    async def close(self) -> None:
        """关闭数据库"""
        if self._conn:
            self._conn.close()
            logger.info("Local storage closed")
```

### 5.2 LevelDB实现 (可选)

```python
# picoclaw/leveldb_storage.py

import leveldb
import asyncio
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from datetime import datetime
import json
import logging

logger = logging.getLogger(__name__)

class LevelDBStorage:
    """LevelDB本地存储"""

    def __init__(self, db_path: str):
        self.db_path = db_path
        self._db: Optional[leveldb.LevelDB] = None

    async def initialize(self) -> None:
        """初始化LevelDB"""
        self._db = leveldb.LevelDB(self.db_path)
        logger.info(f"LevelDB storage initialized: {self.db_path}")

    async def put(self, key: str, value: Dict[str, Any]) -> None:
        """存储键值对"""
        data = json.dumps(value, default=str)
        self._db.Put(key.encode("utf-8"), data.encode("utf-8"))

    async def get(self, key: str) -> Optional[Dict[str, Any]]:
        """获取值"""
        try:
            data = self._db.Get(key.encode("utf-8"))
            return json.loads(data.decode("utf-8"))
        except KeyError:
            return None

    async def delete(self, key: str) -> None:
        """删除键值对"""
        self._db.Delete(key.encode("utf-8"))

    async def put_batch(self, batch: List[tuple]) -> None:
        """批量写入"""
        batch_obj = leveldb.WriteBatch()
        for key, value in batch:
            data = json.dumps(value, default=str)
            batch_obj.Put(key.encode("utf-8"), data.encode("utf-8"))
        self._db.Write(batch_obj)

    async def close(self) -> None:
        """关闭数据库"""
        # LevelDB不需要显式关闭
        logger.info("LevelDB storage closed")
```

---

## 6. 规则引擎设计

### 6.1 功能概述

规则引擎用于边缘实时决策:
- 阈值检测
- 模式匹配
- 复合条件
- 即时响应

### 6.2 规则引擎实现

```python
# picoclaw/rule_engine.py

import re
import operator
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import logging

logger = logging.getLogger(__name__)

class ConditionType(Enum):
    """条件类型"""
    SIMPLE = "simple"
    COMPOUND = "compound"

class ActionType(Enum):
    """动作类型"""
    LOCAL = "local"
    SEND = "send"
    STORE = "store"

@dataclass
class Condition:
    """条件"""
    type: ConditionType
    expression: str
    variables: List[str] = field(default_factory=list)

@dataclass
class Action:
    """动作"""
    type: ActionType
    parameters: Dict[str, Any] = field(default_factory=dict)

@dataclass
class Rule:
    """规则"""
    id: str
    name: str
    priority: int
    condition: Condition
    actions: List[Action]
    enabled: bool = True

class RuleEngine:
    """规则引擎"""

    def __init__(self):
        self._rules: List[Rule] = []
        self._action_handlers: Dict[ActionType, Callable] = {}

    def register_action_handler(self, action_type: ActionType,
                                 handler: Callable) -> None:
        """注册动作处理器"""
        self._action_handlers[action_type] = handler

    def add_rule(self, rule: Rule) -> None:
        """添加规则"""
        self._rules.append(rule)
        self._rules.sort(key=lambda r: r.priority, reverse=True)
        logger.info(f"Rule added: {rule.name}")

    def remove_rule(self, rule_id: str) -> None:
        """移除规则"""
        self._rules = [r for r in self._rules if r.id != rule_id]
        logger.info(f"Rule removed: {rule_id}")

    def get_rule(self, rule_id: str) -> Optional[Rule]:
        """获取规则"""
        for rule in self._rules:
            if rule.id == rule_id:
                return rule
        return None

    def list_rules(self) -> List[Dict[str, Any]]:
        """列出所有规则"""
        return [
            {
                "id": r.id,
                "name": r.name,
                "priority": r.priority,
                "enabled": r.enabled
            }
            for r in self._rules
        ]

    async def evaluate(self, context: Dict[str, Any]) -> List[Action]:
        """评估规则,返回匹配的动作"""
        matched_actions: List[Action] = []

        for rule in self._rules:
            if not rule.enabled:
                continue

            try:
                if await self._evaluate_condition(rule.condition, context):
                    matched_actions.extend(rule.actions)
            except Exception as e:
                logger.error(f"Rule evaluation error for {rule.id}: {e}")

        return matched_actions

    async def _evaluate_condition(self, condition: Condition,
                                   context: Dict[str, Any]) -> bool:
        """评估条件"""
        if condition.type == ConditionType.SIMPLE:
            return await self._evaluate_simple(condition.expression, context)
        elif condition.type == ConditionType.COMPOUND:
            return await self._evaluate_compound(condition.expression, context)
        return False

    async def _evaluate_simple(self, expression: str,
                                context: Dict[str, Any]) -> bool:
        """评估简单条件"""
        try:
            # 替换变量
            expr = expression
            for var in re.findall(r'\w+', expression):
                if var in context:
                    value = context[var]
                    if isinstance(value, str):
                        expr = expr.replace(var, f'"{value}"')
                    else:
                        expr = expr.replace(var, str(value))

            # 使用eval评估
            return eval(expr)
        except Exception as e:
            logger.error(f"Simple condition evaluation error: {e}")
            return False

    async def _evaluate_compound(self, expression: str,
                                  context: Dict[str, Any]) -> bool:
        """评估复合条件"""
        try:
            # 处理OR和AND
            or_parts = expression.split(" OR ")
            if len(or_parts) > 1:
                return any(await self._evaluate_simple(p.strip(), context) for p in or_parts)

            and_parts = expression.split(" AND ")
            if len(and_parts) > 1:
                return all(await self._evaluate_simple(p.strip(), context) for p in and_parts)

            return await self._evaluate_simple(expression, context)
        except Exception as e:
            logger.error(f"Compound condition evaluation error: {e}")
            return False

    async def execute_actions(self, actions: List[Action],
                              context: Dict[str, Any]) -> None:
        """执行动作"""
        for action in actions:
            handler = self._action_handlers.get(action.type)
            if handler:
                try:
                    if asyncio.iscoroutinefunction(handler):
                        await handler(action.parameters, context)
                    else:
                        handler(action.parameters, context)
                except Exception as e:
                    logger.error(f"Action execution error: {e}")
```

### 6.3 决策延迟预算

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
│  总计:                 42ms                                    │
│                                                                 │
│  余量:                 58ms                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. 离线自治设计

### 7.1 功能概述

离线自治能力确保Agent在断网情况下持续运行:
- 离线队列
- 本地决策
- 同步策略

### 7.2 离线队列

```python
# picoclaw/offline_queue.py

import asyncio
from typing import Dict, List, Optional, Any
from dataclasses import dataclass, field
from datetime import datetime, timedelta
import json
import logging

logger = logging.getLogger(__name__)

@dataclass
class QueuedMessage:
    """队列消息"""
    message_id: str
    message_type: str
    payload: Dict[str, Any]
    created_at: datetime
    retry_count: int = 0
    last_retry_at: Optional[datetime] = None

class OfflineQueue:
    """离线队列"""

    def __init__(self, storage: LocalStorage, max_offline_hours: int = 72):
        self.storage = storage
        self.max_offline_hours = max_offline_hours
        self._memory_queue: List[QueuedMessage] = []
        self._lock = asyncio.Lock()
        self._offline_mode = False

    async def initialize(self) -> None:
        """初始化"""
        # 从存储加载离线消息
        await self._load_from_storage()

    async def _load_from_storage(self) -> None:
        """从存储加载"""
        # 实现从SQLite加载未发送的消息
        pass

    async def enqueue(self, message_type: str, payload: Dict[str, Any]) -> str:
        """入队"""
        message_id = f"offline-{datetime.now().timestamp()}"

        async with self._lock:
            message = QueuedMessage(
                message_id=message_id,
                message_type=message_type,
                payload=payload,
                created_at=datetime.now()
            )
            self._memory_queue.append(message)

        # 同时存储到本地SQLite
        await self._persist_message(message)

        logger.debug(f"Message enqueued for offline delivery: {message_id}")
        return message_id

    async def _persist_message(self, message: QueuedMessage) -> None:
        """持久化消息"""
        # 存储到sync_queue表
        pass

    async def dequeue(self, max_count: int = 100) -> List[QueuedMessage]:
        """出队"""
        async with self._lock:
            now = datetime.now()
            cutoff = now - timedelta(hours=self.max_offline_hours)

            # 过滤过期消息
            self._memory_queue = [
                m for m in self._memory_queue
                if m.created_at > cutoff
            ]

            # 获取待发送消息
            messages = self._memory_queue[:max_count]
            return messages

    async def mark_sent(self, message_ids: List[str]) -> None:
        """标记已发送"""
        async with self._lock:
            self._memory_queue = [
                m for m in self._memory_queue
                if m.message_id not in message_ids
            ]

    async def get_queue_depth(self) -> int:
        """获取队列深度"""
        async with self._lock:
            return len(self._memory_queue)

    async def set_offline_mode(self, offline: bool) -> None:
        """设置离线模式"""
        self._offline_mode = offline
        logger.info(f"Offline mode: {offline}")

    @property
    def is_offline(self) -> bool:
        return self._offline_mode
```

### 7.3 同步策略

```python
# picoclaw/sync_strategy.py

import asyncio
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)

@dataclass
class SyncPolicy:
    """同步策略"""
    trigger: str = "interval"  # interval, threshold, manual, reconnect
    interval_minutes: int = 5
    batch_size: int = 1000
    conflict_resolution: str = "server-wins"  # server-wins, client-wins, merge
    retention_days: int = 7

@dataclass
class SyncResult:
    """同步结果"""
    success: bool
    synced_count: int
    failed_count: int
    errors: List[str]

class SyncManager:
    """同步管理器"""

    def __init__(self, storage: LocalStorage, queue: OfflineQueue,
                 mqtt_client: MQTTClient, policy: SyncPolicy):
        self.storage = storage
        self.queue = queue
        self.mqtt_client = mqtt_client
        self.policy = policy
        self._sync_task: Optional[asyncio.Task] = None
        self._running = False

    async def start(self) -> None:
        """启动同步"""
        self._running = True

        if self.policy.trigger == "interval":
            self._sync_task = asyncio.create_task(self._interval_sync_loop())
        elif self.policy.trigger == "reconnect":
            # 监听重连事件
            pass

        logger.info(f"Sync manager started with policy: {self.policy.trigger}")

    async def stop(self) -> None:
        """停止同步"""
        self._running = False

        if self._sync_task:
            self._sync_task.cancel()
            try:
                await self._sync_task
            except asyncio.CancelledError:
                pass

        logger.info("Sync manager stopped")

    async def _interval_sync_loop(self) -> None:
        """间隔同步循环"""
        interval = self.policy.interval_minutes * 60

        while self._running:
            try:
                await asyncio.sleep(interval)
                await self.sync()
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Sync loop error: {e}")

    async def sync(self) -> SyncResult:
        """执行同步"""
        if self.queue.is_offline:
            logger.debug("Skipping sync: offline mode")
            return SyncResult(success=False, synced_count=0, failed_count=0, errors=["Offline"])

        try:
            # 获取未同步记录
            records = []

            for table in ["device_status", "alerts", "commands"]:
                table_records = await self.storage.get_unsynced_records(table, self.policy.batch_size)
                records.extend(table_records)

            if not records:
                logger.debug("No records to sync")
                return SyncResult(success=True, synced_count=0, failed_count=0, errors=[])

            # 批量发送
            synced_ids = []
            failed_count = 0

            for record in records:
                try:
                    # 根据记录类型构建消息
                    message = await self._build_sync_message(record)
                    if await self.mqtt_client.publish(
                        self._get_topic_for_table(record.get("table_name", "")),
                        message
                    ):
                        synced_ids.append(record["id"])
                except Exception as e:
                    logger.error(f"Failed to sync record {record['id']}: {e}")
                    failed_count += 1

            # 标记已同步
            if synced_ids:
                for table in ["device_status", "alerts", "commands"]:
                    table_ids = [r["id"] for r in records
                                 if r.get("table_name") == table and r["id"] in synced_ids]
                    if table_ids:
                        await self.storage.mark_synced(table, table_ids)

            logger.info(f"Sync completed: {len(synced_ids)} synced, {failed_count} failed")

            return SyncResult(
                success=True,
                synced_count=len(synced_ids),
                failed_count=failed_count,
                errors=[]
            )

        except Exception as e:
            logger.error(f"Sync failed: {e}")
            return SyncResult(success=False, synced_count=0, failed_count=0, errors=[str(e)])

    async def _build_sync_message(self, record: Dict[str, Any]) -> Dict[str, Any]:
        """构建同步消息"""
        # 根据表名构建不同类型的消息
        return {
            "record_type": record.get("table_name"),
            "data": record,
            "synced_at": datetime.now().isoformat()
        }

    def _get_topic_for_table(self, table_name: str) -> str:
        """获取表对应的Topic"""
        topics = {
            "device_status": "telemetry",
            "alerts": "alert",
            "commands": "command"
        }
        return topics.get(table_name, "unknown")
```

---

## 8. 设备驱动插件设计

### 8.1 插件接口

```python
# picoclaw/device_plugins.py

from abc import ABC, abstractmethod
from typing import Dict, List, Any, Optional
from dataclasses import dataclass
import asyncio

@dataclass
class DeviceConfig:
    """设备配置"""
    device_id: str
    device_type: str
    address: str
    parameters: Dict[str, Any]

@dataclass
class DataPoint:
    """数据点"""
    tag: str
    value: Any
    quality: str
    timestamp: str
    unit: Optional[str] = None

class DevicePlugin(ABC):
    """设备驱动插件基类"""

    def __init__(self, config: DeviceConfig):
        self.config = config
        self._connected = False

    @abstractmethod
    async def connect(self) -> bool:
        """连接设备"""
        pass

    @abstractmethod
    async def disconnect(self) -> None:
        """断开连接"""
        pass

    @abstractmethod
    async def read(self, tags: List[str]) -> List[DataPoint]:
        """读取数据点"""
        pass

    @abstractmethod
    async def write(self, tag: str, value: Any) -> bool:
        """写入数据点"""
        pass

    @abstractmethod
    async def get_status(self) -> Dict[str, Any]:
        """获取设备状态"""
        pass

    @property
    @abstractmethod
    def supported_tags(self) -> List[str]:
        """支持的标签列表"""
        pass

    @property
    def is_connected(self) -> bool:
        return self._connected
```

### 8.2 IEC61850插件

```python
# picoclaw/plugins/iec61850_plugin.py

import asyncio
from typing import Dict, List, Any
from picoclaw.device_plugins import DevicePlugin, DeviceConfig, DataPoint
import logging

logger = logging.getLogger(__name__)

class IEC61850Plugin(DevicePlugin):
    """IEC61850协议插件"""

    def __init__(self, config: DeviceConfig):
        super().__init__(config)
        self._client = None
        self._data_model: Dict[str, str] = {}  # tag -> IEC61850地址映射

    async def connect(self) -> bool:
        """连接到IEC61850设备"""
        try:
            # 初始化IEC61850客户端
            # 这是一个模拟实现
            host = self.config.address.split(":")[0]
            port = int(self.config.address.split(":")[1]) if ":" in self.config.address else 102

            logger.info(f"Connecting to IEC61850 device at {host}:{port}")

            # 模拟连接成功
            self._connected = True
            return True

        except Exception as e:
            logger.error(f"IEC61850 connection failed: {e}")
            return False

    async def disconnect(self) -> None:
        """断开连接"""
        if self._client:
            # 关闭IEC61850连接
            pass
        self._connected = False
        logger.info("IEC61850 device disconnected")

    async def read(self, tags: List[str]) -> List[DataPoint]:
        """读取数据点"""
        if not self._connected:
            await self.connect()

        results = []
        for tag in tags:
            try:
                # 从IEC61850数据模型读取
                value = await self._read_tag(tag)
                results.append(DataPoint(
                    tag=tag,
                    value=value,
                    quality="GOOD",
                    timestamp=datetime.now().isoformat()
                ))
            except Exception as e:
                logger.error(f"Failed to read tag {tag}: {e}")
                results.append(DataPoint(
                    tag=tag,
                    value=None,
                    quality="BAD",
                    timestamp=datetime.now().isoformat()
                ))

        return results

    async def _read_tag(self, tag: str) -> Any:
        """读取单个标签"""
        # 模拟读取
        return None

    async def write(self, tag: str, value: Any) -> bool:
        """写入数据点"""
        if not self._connected:
            return False

        try:
            # 写入IEC61850数据模型
            logger.info(f"Writing {value} to IEC61850 tag {tag}")
            return True
        except Exception as e:
            logger.error(f"Failed to write tag {tag}: {e}")
            return False

    async def get_status(self) -> Dict[str, Any]:
        """获取设备状态"""
        return {
            "connected": self._connected,
            "device_id": self.config.device_id,
            "device_type": "IEC61850"
        }

    @property
    def supported_tags(self) -> List[str]:
        """支持的标签列表"""
        return [
            "VOLTAGE_A", "VOLTAGE_B", "VOLTAGE_C",
            "CURRENT_A", "CURRENT_B", "CURRENT_C",
            "POWER", "REACTIVE_POWER",
            "STATUS_1", "STATUS_2"
        ]
```

### 8.3 Modbus插件

```python
# picoclaw/plugins/modbus_plugin.py

import asyncio
from typing import Dict, List, Any
from picoclaw.device_plugins import DevicePlugin, DeviceConfig, DataPoint
import logging

logger = logging.getLogger(__name__)

class ModbusPlugin(DevicePlugin):
    """Modbus协议插件"""

    def __init__(self, config: DeviceConfig):
        super().__init__(config)
        self._client = None
        self._slave_id = config.parameters.get("slave_id", 1)

    async def connect(self) -> bool:
        """连接到Modbus设备"""
        try:
            host = self.config.address.split(":")[0]
            port = int(self.config.address.split(":")[1]) if ":" in self.config.address else 502

            logger.info(f"Connecting to Modbus device at {host}:{port}")

            # 模拟连接成功
            self._connected = True
            return True

        except Exception as e:
            logger.error(f"Modbus connection failed: {e}")
            return False

    async def disconnect(self) -> None:
        """断开连接"""
        if self._client:
            # 关闭Modbus连接
            pass
        self._connected = False

    async def read(self, tags: List[str]) -> List[DataPoint]:
        """读取数据点"""
        if not self._connected:
            await self.connect()

        results = []
        for tag in tags:
            try:
                address = self._get_modbus_address(tag)
                if address:
                    value = await self._read_holding_register(address)
                    results.append(DataPoint(
                        tag=tag,
                        value=value,
                        quality="GOOD",
                        timestamp=datetime.now().isoformat()
                    ))
            except Exception as e:
                logger.error(f"Failed to read tag {tag}: {e}")

        return results

    async def _read_holding_register(self, address: int) -> Any:
        """读取保持寄存器"""
        # 模拟读取
        return 0

    async def write(self, tag: str, value: Any) -> bool:
        """写入数据点"""
        if not self._connected:
            return False

        try:
            address = self._get_modbus_address(tag)
            if address:
                logger.info(f"Writing {value} to Modbus address {address}")
                return True
            return False
        except Exception as e:
            logger.error(f"Failed to write tag {tag}: {e}")
            return False

    def _get_modbus_address(self, tag: str) -> Optional[int]:
        """获取Modbus地址"""
        # 标签到地址的映射
        mappings = {
            "VOLTAGE_A": 40001,
            "VOLTAGE_B": 40002,
            "CURRENT_A": 40003,
        }
        return mappings.get(tag)

    async def get_status(self) -> Dict[str, Any]:
        """获取设备状态"""
        return {
            "connected": self._connected,
            "device_id": self.config.device_id,
            "device_type": "Modbus",
            "slave_id": self._slave_id
        }

    @property
    def supported_tags(self) -> List[str]:
        """支持的标签列表"""
        return [
            "VOLTAGE_A", "VOLTAGE_B", "VOLTAGE_C",
            "CURRENT_A", "CURRENT_B", "CURRENT_C"
        ]
```

---

## 9. 资源占用优化

### 9.1 内存优化策略

```python
# picoclaw/optimization.py

import gc
import sys
from typing import Dict, Any

class MemoryOptimizer:
    """内存优化器"""

    def __init__(self, target_max_mb: int = 50):
        self.target_max_bytes = target_max_mb * 1024 * 1024
        self._baseline = self._get_memory_usage()

    def _get_memory_usage(self) -> int:
        """获取内存使用量"""
        import psutil
        process = psutil.Process()
        return process.memory_info().rss

    async def check_memory(self) -> bool:
        """检查内存使用"""
        current = self._get_memory_usage()

        if current > self.target_max_bytes:
            # 触发垃圾回收
            gc.collect()
            await asyncio.sleep(0)

            # 再次检查
            after_gc = self._get_memory_usage()
            if after_gc > self.target_max_bytes:
                return False

        return True

    async def get_memory_info(self) -> Dict[str, Any]:
        """获取内存信息"""
        current = self._get_memory_usage()
        return {
            "current_mb": current / 1024 / 1024,
            "target_mb": self.target_max_bytes / 1024 / 1024,
            "usage_percent": (current / self.target_max_bytes) * 100
        }
```

### 9.2 启动时间优化

```python
# picoclaw/startup.py

import asyncio
import time
from typing import List, Callable, Any

class StartupOptimizer:
    """启动优化器"""

    def __init__(self, target_seconds: float = 3.0):
        self.target_seconds = target_seconds
        self._timing: Dict[str, float] = {}

    async def timed_execute(self, name: str, coro: Callable) -> Any:
        """计时执行"""
        start = time.time()
        result = await coro
        elapsed = time.time() - start

        self._timing[name] = elapsed
        return result

    async def get_timing_report(self) -> Dict[str, float]:
        """获取计时报告"""
        total = sum(self._timing.values())
        return {
            "total_seconds": total,
            "meets_target": total <= self.target_seconds,
            "components": self._timing
        }
```

---

## 10. 启动流程和初始化序列

### 10.1 启动流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      PicoClaw 启动流程                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 加载配置              (<100ms)                               │
│       │                                                          │
│       ▼                                                          │
│  2. 初始化日志            (<50ms)                                 │
│       │                                                          │
│       ▼                                                          │
│  3. 初始化本地存储        (<200ms)                               │
│       │                                                          │
│       ▼                                                          │
│  4. 加载规则引擎          (<100ms)                               │
│       │                                                          │
│       ▼                                                          │
│  5. 初始化设备驱动插件    (<500ms)                               │
│       │                                                          │
│       ▼                                                          │
│  6. 启动消息处理引擎      (<100ms)                               │
│       │                                                          │
│       ▼                                                          │
│  7. 连接Gateway          (<1000ms)                              │
│       │                                                          │
│       ▼                                                          │
│  8. 启动任务执行引擎      (<50ms)                               │
│       │                                                          │
│       ▼                                                          │
│  9. 启动离线同步          (<50ms)                                │
│       │                                                          │
│       ▼                                                          │
│  ─────────────────────────────────────────                       │
│  总计:                 <2秒 ✓                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 10.2 初始化序列实现

```python
# picoclaw/agent.py

import asyncio
import time
import logging
from typing import Optional, Dict, Any
from picoclaw.interfaces import IPicoClawAgent, AgentConfig, AgentStatus, AgentMetrics
from picoclaw.mqtt_client import MQTTClient, MQTTConfig
from picoclaw.websocket_client import WebSocketClient, WebSocketConfig
from picoclaw.local_storage import LocalStorage
from picoclaw.rule_engine import RuleEngine
from picoclaw.task_queue import TaskExecutor
from picoclaw.offline_queue import OfflineQueue
from picoclaw.sync_strategy import SyncManager, SyncPolicy
from picoclaw.plugin_system import PluginLoader
from picoclaw.message_format import MessageBuilder

logger = logging.getLogger(__name__)

class PicoClawAgent(IPicoClawAgent):
    """PicoClaw Agent实现"""

    def __init__(self):
        self._config: Optional[AgentConfig] = None
        self._status = AgentStatus.INITIALIZING

        # 组件
        self._mqtt_client: Optional[MQTTClient] = None
        self._ws_client: Optional[WebSocketClient] = None
        self._storage: Optional[LocalStorage] = None
        self._rule_engine: Optional[RuleEngine] = None
        self._task_executor: Optional[TaskExecutor] = None
        self._offline_queue: Optional[OfflineQueue] = None
        self._sync_manager: Optional[SyncManager] = None
        self._plugin_loader: Optional[PluginLoader] = None

        # 指标
        self._metrics: AgentMetrics = AgentMetrics(
            cpu_usage=0.0,
            memory_usage=0.0,
            uptime_seconds=0,
            messages_sent=0,
            messages_received=0,
            tasks_completed=0,
            tasks_failed=0
        )

        self._start_time: Optional[float] = None

    async def initialize(self, config: AgentConfig) -> None:
        """初始化Agent"""
        self._config = config
        logger.info(f"Initializing PicoClaw Agent: {config.agent_id}")

        try:
            # 初始化本地存储
            storage_config = config.storage
            self._storage = LocalStorage(
                db_path=storage_config.get("path", "/data/picoclaw.db"),
                max_size_mb=storage_config.get("max_size_mb", 100)
            )
            await self._storage.initialize()

            # 初始化规则引擎
            self._rule_engine = RuleEngine()

            # 初始化任务执行器
            self._task_executor = TaskExecutor(max_concurrent=10)
            self._task_executor.register_handler("data_collection", self._handle_data_collection)
            self._task_executor.register_handler("threshold_check", self._handle_threshold_check)
            await self._task_executor.start()

            # 初始化离线队列
            offline_config = config.offline
            self._offline_queue = OfflineQueue(
                storage=self._storage,
                max_offline_hours=offline_config.get("max_offline_hours", 72)
            )
            await self._offline_queue.initialize()

            # 初始化插件加载器
            self._plugin_loader = PluginLoader()

            # 初始化同步管理器
            self._sync_manager = SyncManager(
                storage=self._storage,
                queue=self._offline_queue,
                mqtt_client=self._mqtt_client,  # 稍后设置
                policy=SyncPolicy()
            )

            self._status = AgentStatus.INITIALIZING
            logger.info("PicoClaw Agent initialized successfully")

        except Exception as e:
            logger.error(f"Initialization failed: {e}")
            self._status = AgentStatus.ERROR
            raise

    async def start(self) -> None:
        """启动Agent"""
        if not self._config:
            raise RuntimeError("Agent not initialized")

        logger.info("Starting PicoClaw Agent...")
        self._start_time = time.time()

        try:
            # 初始化通信客户端
            await self._initialize_clients()

            # 连接Gateway
            await self.connect()

            # 启动离线同步
            await self._sync_manager.start()

            self._status = AgentStatus.ONLINE
            self._metrics.uptime_seconds = 0

            logger.info(f"PicoClaw Agent started: {self._config.agent_id}")

        except Exception as e:
            logger.error(f"Start failed: {e}")
            self._status = AgentStatus.ERROR
            raise

    async def stop(self) -> None:
        """停止Agent"""
        logger.info("Stopping PicoClaw Agent...")

        self._status = AgentStatus.OFFLINE

        # 停止各组件
        if self._sync_manager:
            await self._sync_manager.stop()

        if self._task_executor:
            await self._task_executor.stop()

        if self._mqtt_client:
            await self._mqtt_client.disconnect()

        if self._ws_client:
            await self._ws_client.disconnect()

        if self._storage:
            await self._storage.close()

        self._status = AgentStatus.OFFLINE
        logger.info("PicoClaw Agent stopped")

    async def connect(self) -> None:
        """连接到Gateway"""
        if not self._config:
            return

        gateway_config = self._config.gateway

        if gateway_config.get("type") == "mqtt":
            await self._connect_mqtt()
        elif gateway_config.get("type") == "websocket":
            await self._connect_websocket()

    async def _connect_mqtt(self) -> None:
        """连接MQTT"""
        gateway = self._config.gateway
        mqtt_config = MQTTConfig(
            broker=gateway.get("broker", "localhost:1883"),
            client_id=self._config.agent_id,
            topics=gateway.get("topics", {}),
            username=gateway.get("username"),
            password=gateway.get("password"),
            use_tls=gateway.get("use_tls", False)
        )

        self._mqtt_client = MQTTClient(mqtt_config)

        # 注册消息处理器
        self._mqtt_client.register_handler("command", self._handle_command)
        self._mqtt_client.register_handler("task", self._handle_task)

        await self._mqtt_client.connect()

        # 启动离线队列同步
        self._offline_queue.set_offline_mode(not self._mqtt_client.is_connected)

    async def _connect_websocket(self) -> None:
        """连接WebSocket"""
        gateway = self._config.gateway
        ws_config = WebSocketConfig(
            url=gateway.get("url", "ws://localhost:18789/ws")
        )

        self._ws_client = WebSocketClient(ws_config)

        # 注册消息处理器
        self._ws_client.register_handler("TASK_REQUEST", self._handle_task)
        self._ws_client.register_handler("COMMAND_EXECUTE", self._handle_command)

        await self._ws_client.connect()

    async def disconnect(self) -> None:
        """断开连接"""
        if self._mqtt_client:
            await self._mqtt_client.disconnect()

        if self._ws_client:
            await self._ws_client.disconnect()

    async def is_connected(self) -> bool:
        """检查连接状态"""
        if self._mqtt_client:
            return self._mqtt_client.is_connected
        if self._ws_client:
            return self._ws_client.is_connected
        return False

    async def send_message(self, message: Dict[str, Any]) -> None:
        """发送消息"""
        if self._mqtt_client and self._mqtt_client.is_connected:
            topic = message.get("topic", "telemetry")
            await self._mqtt_client.publish(topic, message)
            self._metrics.messages_sent += 1
        elif self._offline_queue:
            # 离线模式,加入队列
            await self._offline_queue.enqueue(message.get("type", "UNKNOWN"), message)

    async def get_status(self) -> AgentStatus:
        """获取状态"""
        return self._status

    async def get_metrics(self) -> AgentMetrics:
        """获取指标"""
        if self._start_time:
            self._metrics.uptime_seconds = int(time.time() - self._start_time)

        return self._metrics

    # 消息处理器

    async def _handle_command(self, message: Dict[str, Any]) -> None:
        """处理命令"""
        command = message.get("payload", {})
        logger.info(f"Handling command: {command}")

    async def _handle_task(self, message: Dict[str, Any]) -> None:
        """处理任务"""
        task_type = message.get("task_type", "")
        parameters = message.get("parameters", {})

        task_id = await self._task_executor.submit_task(
            task_type=task_type,
            parameters=parameters
        )

        logger.info(f"Task submitted: {task_id}")

    async def _handle_data_collection(self, parameters: Dict[str, Any]) -> Dict:
        """数据采集任务处理"""
        # 实现数据采集逻辑
        return {"collected": True}

    async def _handle_threshold_check(self, parameters: Dict[str, Any]) -> Dict:
        """阈值检查任务处理"""
        # 实现阈值检查逻辑
        return {"checked": True}

    async def _initialize_clients(self) -> None:
        """初始化客户端"""
        # 客户端初始化逻辑
        pass
```

---

## 11. 配置示例

```yaml
# agent.yaml - PicoClaw Agent配置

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

---

## 附录

### A. MQTT Topic结构

```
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

### B. 关键类列表

| 模块 | 类名 | 用途 |
|------|------|------|
| interfaces | IPicoClawAgent | Agent接口定义 |
| interfaces | AgentConfig | 配置数据类 |
| interfaces | AgentMetrics | 指标数据类 |
| mqtt_client | MQTTClient | MQTT客户端 |
| websocket_client | WebSocketClient | WebSocket客户端 |
| message_format | MessageBuilder | 消息构建器 |
| task_queue | TaskExecutor | 任务执行器 |
| task_queue | PriorityTaskQueue | 优先级队列 |
| task_queue | Task | 任务数据类 |
| local_storage | LocalStorage | SQLite存储 |
| rule_engine | RuleEngine | 规则引擎 |
| rule_engine | Rule | 规则数据类 |
| offline_queue | OfflineQueue | 离线队列 |
| sync_strategy | SyncManager | 同步管理器 |
| device_plugins | DevicePlugin | 设备插件基类 |
| iec61850_plugin | IEC61850Plugin | IEC61850协议插件 |
| modbus_plugin | ModbusPlugin | Modbus协议插件 |
| plugin_system | PluginLoader | 插件加载器 |

### C. 性能规格

| 规格 | 目标值 | 说明 |
|------|--------|------|
| 内存占用 | <50MB | 完整运行时 |
| 启动时间 | <3秒 | 从冷启动到就绪 |
| CPU 使用 | <10% | 峰值 |
| 离线存储 | 72小时 | 断网持续运行 |
| 决策延迟 | <100ms | 端到端告警 |
| MQTT 延迟 | <20ms | 消息发送 |

# 国网分布式智能体系统部署架构详细设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | 1.0.0 |
| 更新日期 | 2026-04-25 |
| 状态 | 草稿 |

---

## 1. 部署架构概述

### 1.1 部署原则

#### 1.1.1 高可用设计原则

```
┌─────────────────────────────────────────────────────────────────┐
│                      高可用部署原则                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    99.99% 可用性目标                      │   │
│  │                                                          │   │
│  │   • 无单点故障 (SPOF Elimination)                        │   │
│  │   • 故障自动检测与恢复 (< 30秒)                          │   │
│  │   • 优雅降级 (Graceful Degradation)                      │   │
│  │   • 数据零丢失 (Zero Data Loss)                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      容错设计                            │   │
│  │                                                          │   │
│  │   • 主动-被动双活 (Active-Passive HA)                   │   │
│  │   • 负载均衡+健康检查 (Load Balancing + Health Check)    │   │
│  │   • 幂等设计 (Idempotent Design)                        │   │
│  │   • 重试机制 (Retry with Exponential Backoff)           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 1.1.2 弹性伸缩设计原则

| 原则 | 说明 | 实现方式 |
|------|------|---------|
| 水平扩展 | 通过增加节点提升容量 | Kubernetes HPA / DaemonSet |
| 垂直扩展 | 通过增加资源提升性能 | Resource Limit调整 |
| 自动扩缩容 | 根据负载动态调整 | K8s VPA / KEDA |
| 快速扩容 | 新节点启动时间 < 5分钟 | 镜像预热 / 快照 |

#### 1.1.3 安全合规原则

```
┌─────────────────────────────────────────────────────────────────┐
│                      安全合规要求                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   等保 2.0 三级                                                   │
│        │                                                          │
│        ├── 通信安全: TLS 1.3 / mTLS                              │
│        ├── 访问控制: RBAC + OAuth 2.0                           │
│        ├── 审计日志: 完整操作记录, 保留6个月                       │
│        ├── 数据加密: 国密SM2/SM3/SM4                             │
│        └── 入侵检测: 网络流量监控 + 异常行为分析                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 部署层级架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      国网分布式智能体部署层级                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      总部 (Tier-1)                       │   │
│  │                                                          │   │
│  │   • Mission Control Center                              │   │
│  │   • 全国数据汇聚与分析                                   │   │
│  │   • 跨省任务协调与调度                                   │   │
│  │   • 统一认证与权限管理                                   │   │
│  │   • 灾备中心 (华北/华东)                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      省级 (Tier-2)                       │   │
│  │                                                          │   │
│  │   • OpenClaw Gateway (省级核心)                          │   │
│  │   • Domain Expert Agents (专家智能体)                    │   │
│  │   • Kafka + EMQX 集群                                   │   │
│  │   • TDengine + openGauss 集群                          │   │
│  │   • Redis Cluster                                       │   │
│  │   • Milvus 向量数据库                                   │   │
│  │   • 省级监控与分析                                       │   │
│  │   • 500万+ PicoClaw终端连接管理                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    地市级 (Tier-3)                       │   │
│  │                                                          │   │
│  │   • PicoClaw Agents (DaemonSet/裸金属)                  │   │
│  │   • SCADA 协议适配器 (IEC 61850/IEC 104/DLMS)           │   │
│  │   • 本地数据缓存与边缘计算                               │   │
│  │   • 断网自治能力 (72小时)                               │   │
│  │   • 快速决策响应 (< 100ms)                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 部署模式

#### 1.3.1 试点部署模式

```yaml
# 试点模式配置
pilot_mode:
  scope:
    provinces: 1  # 单省试点
    cities: 3      # 3个地市
    agents: 10000  # 1万终端
    scada_points: 100000  # 10万测点

  components:
    gateway:
      instances: 2  # 主备
      resources:
        cpu: "4"
        memory: "8Gi"
    
    kafka:
      brokers: 3
      partitions: 12
    
    redis:
      nodes: 3
    
    picoclaw:
      deployment: DaemonSet

  timeline:
    phase1: "第1-2月 实验室验证"
    phase2: "第3-4月 单站接入"
    phase3: "第5-6月 扩大试点"
```

#### 1.3.2 生产部署模式

```yaml
# 生产模式配置
production_mode:
  scope:
    provinces: 27  # 全国27省
    cities: 350+   # 350+地市
    agents: 10000000+  # 千万级终端
    scada_points: 10000000+  # 千万级测点

  components:
    gateway:
      instances: 6  # 3主3备
      resources:
        cpu: "8"
        memory: "16Gi"
    
    kafka:
      brokers: 9
      partitions: 48
    
    redis:
      nodes: 9
    
    picoclaw:
      deployment: DaemonSet

  ha_features:
    - KeepAlived VIP
    - PodDisruptionBudget
    - HPA Auto-scaling
    - 跨AZ部署
```

#### 1.3.3 灾备部署模式

```yaml
# 灾备模式配置
disaster_recovery:
  architecture: "两地三中心"
  
  primary_site:
    location: "华东数据中心"
    role: "主生产"
  
  secondary_site:
    location: "华北数据中心"
    role: "同城灾备"
  
  tertiary_site:
    location: "西北数据中心"
    role: "异地灾备"

  rpo: 5_minutes   # Recovery Point Objective
  rto: 15_minutes  # Recovery Time Objective
```

---

## 2. Docker容器化部署

### 2.1 镜像仓库设计

#### 2.1.1 Harbor镜像仓库架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      Harbor镜像仓库架构                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Harbor Master                         │   │
│  │              (主镜像仓库 - 华东)                          │   │
│  │                                                          │   │
│  │   • 镜像签名与扫描                                       │   │
│  │   • 镜像同步策略                                         │   │
│  │   • 访问控制 (RBAC)                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                    │                    │                        │
│                    ▼                    ▼                        │
│  ┌──────────────────────────┐  ┌──────────────────────────┐   │
│  │    Harbor Slave (华北)    │  │   Harbor Slave (西部)    │   │
│  │      异步同步              │  │      异步同步             │   │
│  └──────────────────────────┘  └──────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.1.2 镜像分类与命名

```yaml
# 镜像仓库配置
harbor:
  url: "https://harbor.sgcc.com.cn"
  
  projects:
    - name: sgcc/openclaw
      type: application
      images:
        - openclaw-gateway:latest
        - openclaw-gateway:0.9.x
        
    - name: sgcc/picoclaw
      type: application
      images:
        - picoclaw-agent:latest
        - picoclaw-agent:0.9.x
        
    - name: sgcc/middleware
      type: infrastructure
      images:
        - kafka:3.7.x
        - redis:7.2.x
        - tdengine:3.2.x
        - emqx:5.x
        
    - name: sgcc/tools
      type: tools
      images:
        - ansible-deployer:latest
        - prometheus:latest
        - grafana:latest
```

### 2.2 基础镜像规划

#### 2.2.1 Python基础镜像 (OpenClaw Gateway)

```dockerfile
# Dockerfile.openclaw-gateway
FROM python:3.11-slim-bookworm

# 维护者信息
LABEL maintainer="SGCC DevTeam"
LABEL version="1.0.0"

# 安装系统依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    ca-certificates \
    libpq5 \
    libffi7 \
    && rm -rf /var/lib/apt/lists/*

# 设置Python环境
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# 安装Python依赖
COPY requirements.txt /tmp/
RUN pip install --no-cache-dir -r /tmp/requirements.txt

# 应用层
COPY ./app /app
WORKDIR /app

# 运行用户
RUN useradd -m -u 1000 gateway && chown -R gateway:gateway /app
USER gateway

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:18789/health || exit 1

EXPOSE 18789 18790 9090

ENTRYPOINT ["python", "-m", "openclaw.gateway"]
CMD ["--config", "/etc/openclaw/gateway.yaml"]
```

```yaml
# 镜像规格
image_specs:
  openclaw_gateway:
    base: python:3.11-slim-bookworm
    size: "~800MB"
    layers:
      - system_deps: "~150MB"
      - python_pkgs: "~400MB"
      - application: "~250MB"
```

#### 2.2.2 Rust基础镜像 (PicoClaw Agent)

```dockerfile
# Dockerfile.picoclaw-agent
FROM rust:1.75-slim-bookworm AS builder

# 安装编译工具链
RUN apt-get update && apt-get install -y \
    musl-tools \
    && rm -rf /var/lib/apt/lists/*

# 编译PicoClaw
WORKDIR /build
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release --target x86_64-unknown-linux-musl

# 最小运行时镜像
FROM alpine:3.19

# 安装运行时依赖
RUN apk add --no-cache \
    ca-certificates \
    libstdc++ \
    openssl

# 复制编译产物
COPY --from=builder /build/target/x86_64-unknown-linux-musl/release/picoclaw /usr/local/bin/

# 健康检查
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD /usr/local/bin/picoclaw health

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/picoclaw"]
CMD ["agent", "--config", "/etc/picoclaw/agent.yaml"]
```

```yaml
# 镜像规格
image_specs:
  picoclaw_agent:
    base: alpine:3.19
    size: "<50MB"
    target: x86_64 / ARM64
    layers:
      - runtime: "~15MB"
      - application: "~25MB"
      - config: "~5MB"
```

### 2.3 容器网络配置

```yaml
# Docker网络配置
networks:
  # 管理网络 - 内部通信
  management:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
    driver_opts:
      com.docker.network.bridge.name: br-management

  # 业务网络 - Kafka/Redis通信
  backend:
    driver: overlay
    ipam:
      config:
        - subnet: 172.21.0.0/16

  # 存储网络 - 数据库专用
  storage:
    driver: overlay
    ipam:
      config:
        - subnet: 172.22.0.0/16

  # 边缘网络 - PicoClaw通信
  edge:
    driver: macvlan
    ipam:
      config:
        - subnet: 172.23.0.0/24
          gateway: 172.23.0.1
```

### 2.4 存储卷管理

```yaml
# 存储卷配置
volumes:
  # Gateway数据卷
  gateway_data:
    type: persistent_volume_claim
    size: 50Gi
    storage_class: ssd-high-perf
    mount_path: /data/gateway
    backup:
      enabled: true
      schedule: "0 2 * * *"
      retention: 7days

  # Redis数据卷
  redis_data:
    type: persistent_volume_claim
    size: 100Gi
    storage_class: ssd-high-perf
    mount_path: /data/redis
    backup:
      enabled: true
      schedule: "0 */4 * * *"
      retention: 30days

  # Kafka数据卷
  kafka_data:
    type: persistent_volume_claim
    size: 500Gi
    storage_class: ssd-standard
    mount_path: /data/kafka
    backup:
      enabled: false  # Kafka自身 replication

  # TDengine数据卷
  tdengine_data:
    type: persistent_volume_claim
    size: 1Ti
    storage_class: ssd-standard
    mount_path: /var/lib/taos
    backup:
      enabled: true
      schedule: "0 3 * * *"
      retention: 90days

  # PicoClaw数据卷
  picoclaw_data:
    type: host_path
    mount_path: /data/picoclaw
    host_path: /opt/picoclaw/data
    backup:
      enabled: true
      schedule: "0 */6 * * *"
      retention: 7days
```

### 2.5 资源限制配置

```yaml
# 资源限制配置
resource_limits:
  # OpenClaw Gateway
  gateway:
    cpu_request: "2"
    cpu_limit: "8"
    memory_request: "4Gi"
    memory_limit: "16Gi"
    disk_request: "50Gi"
    pids_limit: 1024

  # Kafka Broker
  kafka:
    cpu_request: "4"
    cpu_limit: "8"
    memory_request: "8Gi"
    memory_limit: "16Gi"
    disk_request: "500Gi"

  # Redis
  redis:
    cpu_request: "2"
    cpu_limit: "4"
    memory_request: "16Gi"
    memory_limit: "32Gi"
    disk_request: "100Gi"

  # TDengine
  tdengine:
    cpu_request: "4"
    cpu_limit: "8"
    memory_request: "8Gi"
    memory_limit: "16Gi"
    disk_request: "1Ti"

  # EMQX
  emqx:
    cpu_request: "2"
    cpu_limit: "4"
    memory_request: "4Gi"
    memory_limit: "8Gi"

  # PicoClaw Agent
  picoclaw:
    cpu_request: "0.5"
    cpu_limit: "2"
    memory_request: "50Mi"
    memory_limit: "200Mi"
    disk_request: "1Gi"
```

---

## 3. OpenClaw Gateway部署

### 3.1 Docker Compose部署

```yaml
# docker-compose.gateway.yml
version: '3.8'

services:
  gateway-core:
    image: sgcc/openclaw/gateway:0.9.x
    container_name: openclaw-gateway
    restart: unless-stopped
    
    ports:
      - "18789:18789"  # WebSocket
      - "18790:18790"  # gRPC
      - "9090:9090"    # Metrics
    
    environment:
      - GATEWAY_ID=${GATEWAY_ID}
      - PROVINCE=${PROVINCE}
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - KAFKA_BROKERS=kafka:9092
      - EMQX_URL=emqx:1883
    
    volumes:
      - ./config/gateway.yaml:/etc/openclaw/gateway.yaml:ro
      - ./certs:/etc/openclaw/certs:ro
      - gateway_data:/data/gateway
    
    networks:
      - backend
      - management
    
    depends_on:
      - redis
      - kafka
      - emqx
    
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:18789/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    
    deploy:
      resources:
        limits:
          cpus: '8'
          memory: 16Gi
        reservations:
          cpus: '2'
          memory: 4Gi

  redis:
    image: redis:7.2-alpine
    container_name: openclaw-redis
    restart: unless-stopped
    
    command: redis-server --appendonly yes --appendfsync everysec
    
    volumes:
      - redis_data:/data
      - ./config/redis.conf:/usr/local/etc/redis/redis.conf:ro
    
    networks:
      - backend
    
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3
    
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 32Gi

  kafka:
    image: confluentinc/cp-kafka:7.7.0
    container_name: openclaw-kafka
    restart: unless-stopped
    
    environment:
      KAFKA_BROKER_ID: ${KAFKA_BROKER_ID:-1}
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_NUM_PARTITIONS: 12
      KAFKA_DEFAULT_REPLICATION_FACTOR: 3
      KAFKA_MIN_INSYNC_REPLICAS: 2
      KAFKA_LOG_RETENTION_HOURS: 168
      KAFKA_LOG_SEGMENT_BYTES: 1073741824
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"
    
    volumes:
      - kafka_data:/var/lib/kafka/data
    
    networks:
      - backend
    
    depends_on:
      - zookeeper
    
    healthcheck:
      test: ["CMD", "kafka-broker-api-versions", "--bootstrap-server", "localhost:9092"]
      interval: 30s
      timeout: 10s
      retries: 3

  zookeeper:
    image: confluentinc/cp-zookeeper:7.7.0
    container_name: openclaw-zookeeper
    restart: unless-stopped
    
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    
    volumes:
      - zookeeper_data:/var/lib/zookeeper/data
    
    networks:
      - backend

  emqx:
    image: emqx/emqx:5.3.0
    container_name: openclaw-emqx
    restart: unless-stopped
    
    environment:
      EMQX_NAME: emqx
      EMQX_HOST: 127.0.0.1
      EMQX_Dashboard__port: 18083
      EMQX_API__port: 8081
    
    ports:
      - "1883:1883"   # MQTT
      - "8083:8083"   # MQTT/WS
      - "18083:18083" # Dashboard
      - "8081:8081"   # API
    
    volumes:
      - emqx_data:/opt/emqx/data
      - emqx_log:/opt/emqx/log
    
    networks:
      - backend
    
    healthcheck:
      test: ["CMD", "emqx", "ctl", "status"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  gateway_data:
    driver: local
  redis_data:
    driver: local
  kafka_data:
    driver: local
  zookeeper_data:
    driver: local
  emqx_data:
    driver: local
  emqx_log:
    driver: local

networks:
  backend:
    driver: overlay
  management:
    driver: bridge
```

### 3.2 Kubernetes部署

#### 3.2.1 Gateway Deployment配置

```yaml
# gateway-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openclaw-gateway
  namespace: sgcc-platform
  labels:
    app: openclaw-gateway
    tier: provincial
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  
  selector:
    matchLabels:
      app: openclaw-gateway
  
  template:
    metadata:
      labels:
        app: openclaw-gateway
        tier: provincial
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9090"
        prometheus.io/path: "/metrics"
    
    spec:
      # 亲和性配置
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: openclaw-gateway
                topologyKey: kubernetes.io/hostname
        
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 50
              preference:
                matchExpressions:
                  - key: node-type
                    operator: In
                    values:
                      - compute
                      - general
      
      # 初始化容器 - 等待依赖服务
      initContainers:
        - name: wait-for-redis
          image: busybox:1.36
          command:
            - sh
            - -c
            - |
              echo "Waiting for Redis..."
              until nc -z redis 6379; do echo "Redis not ready"; sleep 5; done
              echo "Redis is ready"
        
        - name: wait-for-kafka
          image: busybox:1.36
          command:
            - sh
            - -c
            - |
              echo "Waiting for Kafka..."
              until nc -z kafka 9092; do echo "Kafka not ready"; sleep 5; done
              echo "Kafka is ready"
      
      containers:
        - name: gateway
          image: sgcc/openclaw/gateway:0.9.x
          imagePullPolicy: Always
          
          ports:
            - name: websocket
              containerPort: 18789
              protocol: TCP
            - name: grpc
              containerPort: 18790
              protocol: TCP
            - name: metrics
              containerPort: 9090
              protocol: TCP
          
          env:
            - name: GATEWAY_ID
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: REDIS_HOST
              value: "redis-cluster.sgcc-platform.svc.cluster.local"
            - name: KAFKA_BROKERS
              value: "kafka-cluster.sgcc-platform.svc.cluster.local:9092"
          
          volumeMounts:
            - name: config
              mountPath: /etc/openclaw
              readOnly: true
            - name: certs
              mountPath: /etc/openclaw/certs
              readOnly: true
            - name: data
              mountPath: /data/gateway
          
          resources:
            requests:
              cpu: "2"
              memory: "4Gi"
            limits:
              cpu: "8"
              memory: "16Gi"
          
          livenessProbe:
            httpGet:
              path: /health/live
              port: 18789
            initialDelaySeconds: 60
            periodSeconds: 30
            timeoutSeconds: 10
            failureThreshold: 3
          
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 18789
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
          
          lifecycle:
            preStop:
              exec:
                command:
                  - /bin/sh
                  - -c
                  - sleep 30 && curl -X POST http://localhost:18789/shutdown
      
      volumes:
        - name: config
          configMap:
            name: gateway-config
            items:
              - key: gateway.yaml
                path: gateway.yaml
        - name: certs
          secret:
            secretName: gateway-certs
        - name: data
          persistentVolumeClaim:
            claimName: gateway-pvc
      
      # 安全上下文
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      
      # 服务账户
      serviceAccountName: gateway-sa
      
      # 终止grace period
      terminationGracePeriodSeconds: 60
```

#### 3.2.2 Gateway Service配置

```yaml
# gateway-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: openclaw-gateway
  namespace: sgcc-platform
  labels:
    app: openclaw-gateway
spec:
  type: ClusterIP
  
  selector:
    app: openclaw-gateway
  
  ports:
    - name: websocket
      port: 18789
      targetPort: 18789
      protocol: TCP
    - name: grpc
      port: 18790
      targetPort: 18790
      protocol: TCP
    - name: metrics
      port: 9090
      targetPort: 9090
      protocol: TCP

---
# Gateway Headless Service (用于有状态服务发现)
apiVersion: v1
kind: Service
metadata:
  name: openclaw-gateway-headless
  namespace: sgcc-platform
  labels:
    app: openclaw-gateway
spec:
  type: ClusterIP
  clusterIP: None
  
  selector:
    app: openclaw-gateway
  
  ports:
    - name: websocket
      port: 18789
      targetPort: 18789
      protocol: TCP
    - name: grpc
      port: 18790
      targetPort: 18790
      protocol: TCP

---
# Gateway LoadBalancer Service (外部访问)
apiVersion: v1
kind: Service
metadata:
  name: openclaw-gateway-lb
  namespace: sgcc-platform
  annotations:
    cloud.google.com/l4-global: "true"
spec:
  type: LoadBalancer
  externalTrafficPolicy: Local
  
  selector:
    app: openclaw-gateway
  
  ports:
    - name: websocket
      port: 18789
      targetPort: 18789
      protocol: TCP
    - name: grpc
      port: 18790
      targetPort: 18790
      protocol: TCP
```

#### 3.2.3 HPA自动扩缩容配置

```yaml
# gateway-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: openclaw-gateway-hpa
  namespace: sgcc-platform
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: openclaw-gateway
  
  minReplicas: 3
  maxReplicas: 10
  
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    
    - type: Pods
      pods:
        metric:
          name: gateway_connected_agents
        target:
          type: AverageValue
          averageValue: 3000  # 每3000连接一个副本
  
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
    
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
```

#### 3.2.4 PodDisruptionBudget配置

```yaml
# gateway-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: openclaw-gateway-pdb
  namespace: sgcc-platform
spec:
  minAvailable: 2  # 至少保持2个可用
  
  selector:
    matchLabels:
      app: openclaw-gateway
```

### 3.3 配置管理

#### 3.3.1 ConfigMap配置

```yaml
# gateway-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: gateway-config
  namespace: sgcc-platform
data:
  gateway.yaml: |
    gateway:
      id: "${GATEWAY_ID}"
      name: "省级网关"
      province: "${PROVINCE}"
      region: "${REGION}"
      
      listen:
        websocket:
          host: "0.0.0.0"
          port: 18789
          path: "/ws"
          max_connections: 10000
          message_size_limit: 1048576
        
        grpc:
          host: "0.0.0.0"
          port: 18790
          max_concurrent_calls: 1000
      
      connection:
        heartbeat_interval_seconds: 30
        disconnect_timeout_seconds: 90
        max_reconnect_attempts: 5
      
      task:
        max_concurrent_tasks: 5000
        queue_depth: 50000
        default_timeout_seconds: 300
      
      message:
        max_size_bytes: 1048576
        compression_enabled: true
      
      redis:
        cluster:
          - host: redis-0.redis
            port: 6379
          - host: redis-1.redis
            port: 6379
          - host: redis-2.redis
            port: 6379
        database: 0
      
      kafka:
        brokers:
          - kafka-0.kafka:9092
          - kafka-1.kafka:9092
          - kafka-2.kafka:9092
        topics:
          tasks: gateway.tasks
          alerts: gateway.alerts
          events: gateway.events
      
      ha:
        enabled: true
        leader_ttl_seconds: 30
```

#### 3.3.2 Secret配置

```yaml
# gateway-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: gateway-secrets
  namespace: sgcc-platform
type: Opaque
stringData:
  redis-password: "changeme"
  kafka-sasl-password: "changeme"
  emqx-password: "changeme"
  jwt-secret: "your-256-bit-secret-key-here"
binaryData:
  tls-cert: <base64-encoded-cert>
  tls-key: <base64-encoded-key>
```

### 3.4 健康检查配置

```yaml
# 健康检查端点配置
health_checks:
  # 存活探针 (Liveness Probe)
  liveness:
    path: /health/live
    port: 18789
    initial_delay_seconds: 60
    period_seconds: 30
    timeout_seconds: 10
    failure_threshold: 3
  
  # 就绪探针 (Readiness Probe)
  readiness:
    path: /health/ready
    port: 18789
    initial_delay_seconds: 30
    period_seconds: 10
    timeout_seconds: 5
    failure_threshold: 3
  
  # 启动探针 (Startup Probe)
  startup:
    path: /health/started
    port: 18789
    initial_delay_seconds: 10
    period_seconds: 10
    failure_threshold: 30

# 健康检查响应格式
health_response:
  healthy:
    status: "healthy"
    uptime: 12345
    connections: 5000
    queue_depth: 100
  
  unhealthy:
    status: "unhealthy"
    error: "dependency_unavailable"
    details:
      - component: "redis"
        status: "down"
      - component: "kafka"
        status: "degraded"
```

---

## 4. PicoClaw Agent部署

### 4.1 容器镜像设计

```yaml
# PicoClaw镜像规格
picoclaw_image:
  name: sgcc/picoclaw/agent
  tag: "0.9.x"
  
  # 多架构支持
  architectures:
    - x86_64
    - aarch64 (ARM64)
  
  # 镜像大小约束
  size_constraints:
    compressed: "< 50MB"
    uncompressed: "< 100MB"
  
  # 分层设计
  layers:
    base:
      image: alpine:3.19
      size: "~15MB"
    
    runtime_deps:
      - ca-certificates
      - libstdc++
      - openssl
      size: "+5MB"
    
    application:
      binary: picoclaw
      size: "+25MB"
    
    config:
      - agent.yaml
      - rules.json
      size: "+5MB"
```

### 4.2 Docker Compose部署

```yaml
# docker-compose.picoclaw.yml
version: '3.8'

services:
  picoclaw-agent:
    image: sgcc/picoclaw/agent:0.9.x
    container_name: picoclaw-agent
    restart: unless-stopped
    
    environment:
      - AGENT_ID=${AGENT_ID}
      - AGENT_TYPE=${AGENT_TYPE:-sensor}
      - PROVINCE=${PROVINCE}
      - CITY=${CITY}
      - GATEWAY_URL=${GATEWAY_URL:-ws://gateway:18789/ws}
      - MQTT_BROKER=${MQTT_BROKER:-mqtt://mqtt:1883}
    
    volumes:
      - ./config/agent.yaml:/etc/picoclaw/agent.yaml:ro
      - ./data:/data/picoclaw
    
    networks:
      - edge
    
    healthcheck:
      test: ["/usr/local/bin/picoclaw", "health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 15s
    
    resources:
      limits:
        cpus: '2'
        memory: 200Mi
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
      reservations:
        cpus: '0.5'
        memory: 50Mi

volumes:
  agent_data:
    driver: local

networks:
  edge:
    driver: macvlan
    enable_ipv6: false
```

### 4.3 Kubernetes DaemonSet部署

```yaml
# picoclaw-daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: picoclaw-agent
  namespace: sgcc-edge
  labels:
    app: picoclaw-agent
spec:
  selector:
    matchLabels:
      app: picoclaw-agent
  
  template:
    metadata:
      labels:
        app: picoclaw-agent
        sgcc.edge/type: picoclaw
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
    
    spec:
      # 亲和性 - 部署到边缘节点
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-type
                    operator: In
                    values:
                      - edge-compute
                      - field-device
      
      # 容忍污点
      tolerations:
        - key: "node-type"
          operator: "Equal"
          value: "edge-compute"
          effect: "NoSchedule"
        - key: "edge-only"
          operator: "Exists"
          effect: "NoSchedule"
      
      # 优先级
      priorityClassName: system-node-critical
      
      # DNS配置
      dnsPolicy: ClusterFirstWithHostNet
      hostNetwork: true
      hostPID: false
      hostIPC: false
      
      containers:
        - name: picoclaw
          image: sgcc/picoclaw/agent:0.9.x
          imagePullPolicy: IfNotPresent
          
          ports:
            - name: health
              containerPort: 8080
              hostPort: 8080
              protocol: TCP
          
          env:
            - name: NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: AGENT_ID
              value: "$(NODE_NAME)-$(POD_NAME)"
          
          securityContext:
            capabilities:
              drop:
                - ALL
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
          
          resources:
            requests:
              cpu: 100m
              memory: 50Mi
            limits:
              cpu: 2000m
              memory: 200Mi
          
          volumeMounts:
            - name: config
              mountPath: /etc/picoclaw
              readOnly: true
            - name: data
              mountPath: /data/picoclaw
            - name: tmp
              mountPath: /tmp
          
          livenessProbe:
            exec:
              command:
                - /usr/local/bin/picoclaw
                - health
            initialDelaySeconds: 15
            periodSeconds: 30
            timeoutSeconds: 5
            failureThreshold: 3
          
          readinessProbe:
            exec:
              command:
                - /usr/local/bin/picoclaw
                - status
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
      
      volumes:
        - name: config
          configMap:
            name: picoclaw-config
        - name: data
          hostPath:
            path: /opt/picoclaw/data
            type: DirectoryOrCreate
        - name: tmp
          emptyDir:
            medium: Memory
            sizeLimit: 50Mi
      
      terminationGracePeriodSeconds: 30
```

### 4.4 宿主机部署 (裸金属)

```bash
# picoclaw-install.sh
#!/bin/bash
set -e

# 安装目录
INSTALL_DIR="/opt/picoclaw"
DATA_DIR="/data/picoclaw"
CONFIG_DIR="/etc/picoclaw"

# 下载二进制
echo "Downloading PicoClaw agent..."
curl -L -o ${INSTALL_DIR}/picoclaw https://harbor.sgcc.com.cn/sgcc/picoclaw/agent:latest

# 设置权限
chmod +x ${INSTALL_DIR}/picoclaw
chown -R picoclaw:picoclaw ${INSTALL_DIR}

# 创建数据目录
mkdir -p ${DATA_DIR}
chown picoclaw:picoclaw ${DATA_DIR}

# 创建systemd服务
cat > /etc/systemd/system/picoclaw.service <<EOF
[Unit]
Description=PicoClaw Agent
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=picoclaw
Group=picoclaw
ExecStart=${INSTALL_DIR}/picoclaw agent --config ${CONFIG_DIR}/agent.yaml
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

# 安全限制
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=${DATA_DIR}
ReadOnlyPaths=${CONFIG_DIR}
ProtectKernelTunables=true
ProtectKernelModules=true

[Install]
WantedBy=multi-user.target
EOF

# 重新加载systemd
systemctl daemon-reload
systemctl enable picoclaw
systemctl start picoclaw

echo "PicoClaw agent installed and started"
```

### 4.5 资源限制配置

```yaml
# PicoClaw资源限制
picoclaw_resources:
  # 最小规格 (传感器节点)
  minimal:
    cpu_request: "100m"
    cpu_limit: "500m"
    memory_request: "30Mi"
    memory_limit: "100Mi"
    disk_request: "500Mi"
  
  # 标准规格 (配电终端)
  standard:
    cpu_request: "200m"
    cpu_limit: "1000m"
    memory_request: "50Mi"
    memory_limit: "200Mi"
    disk_request: "1Gi"
  
  # 增强规格 (变电站在地)
  enhanced:
    cpu_request: "500m"
    cpu_limit: "2000m"
    memory_request: "100Mi"
    memory_limit: "512Mi"
    disk_request: "5Gi"
  
  # 网络限制
  network:
    bandwidth_ingress: "10Mbps"
    bandwidth_egress: "10Mbps"
    connections_max: 100
  
  # 计算限制
  compute:
    max_tasks_concurrent: 10
    max_rules_evaluated_per_second: 1000
    max_offline_queue_size: 10000
```

---

## 5. 消息中间件部署

### 5.1 Kafka集群部署

#### 5.1.1 Broker配置

```yaml
# Kafka Broker配置
kafka_broker:
  #Broker基础配置
  broker_id: 1
  port: 9092
  host_name: kafka-1.sgcc.com.cn
  advertised_listeners: PLAINTEXT://kafka-1.sgcc.com.cn:9092
  
  # 存储配置
  log_dirs: /var/lib/kafka/data
  num_partitions: 12
  default_replication_factor: 3
  min_insync_replicas: 2
  
  # 副本配置
  replica_lag_time_max_ms: 30000
  replica_socket_timeout_ms: 30000
  replica_socket_receive_buffer_bytes: 65536
  replica_fetch_max_bytes: 1048576
  replica_fetch_wait_max_ms: 500
  
  # 网络线程配置
  num_network_threads: 8
  num_io_threads: 16
  background_threads: 10
  
  # Socket配置
  socket_send_buffer_bytes: 102400
  socket_receive_buffer_bytes: 102400
  socket_request_max_bytes: 104857600
  
  # 日志配置
  log_retention_hours: 168
  log_retention_bytes: -1
  log_segment_bytes: 1073741824  # 1GB
  log_cleanup_policy: delete
  log_cleaner_enable: true
  log_cleaner_threads: 4
  log_cleaner_io_max_bytes_per_second: 100MB
  
  # 压缩
  compression_type: lz4
  
  # 分区管理
  auto_create_topics_enable: false
  num_partitions: 12
  
  # 事务配置
  transaction_state_log_min_isr: 2
  transaction_state_log_replication_factor: 3
```

#### 5.1.2 Topic规划

```yaml
# Kafka Topic规划
kafka_topics:
  # 核心业务Topic
  tasks:
    name: gateway.tasks
    partitions: 48
    replication_factor: 3
    retention_hours: 168  # 7天
    cleanup_policy: delete
    config:
      max.message.bytes: 1048576
      flush.messages: 10000
      flush.ms: 1000
  
  alerts:
    name: gateway.alerts
    partitions: 48
    replication_factor: 3
    retention_hours: 720  # 30天
    cleanup_policy: delete
    config:
      max.message.bytes: 1048576
  
  events:
    name: gateway.events
    partitions: 24
    replication_factor: 3
    retention_hours: 168  # 7天
    cleanup_policy: delete
  
  telemetry:
    name: gateway.telemetry
    partitions: 96
    replication_factor: 3
    retention_hours: 24
    cleanup_policy: delete
    config:
      max.message.bytes: 524288
  
  # 控制平面Topic
  control:
    name: gateway.control
    partitions: 12
    replication_factor: 3
    retention_hours: 1
    cleanup_policy: delete
  
  # 死信Topic
  dead_letter:
    name: gateway.dlq
    partitions: 12
    replication_factor: 3
    retention_hours: 168
    cleanup_policy: delete

  # SCADA数据Topic
  scada_telemetry:
    name: scada.telemetry
    partitions: 96
    replication_factor: 3
    retention_hours: 72
    cleanup_policy: delete
  
  scada_commands:
    name: scada.commands
    partitions: 48
    replication_factor: 3
    retention_hours: 24
    cleanup_policy: delete
```

#### 5.1.3 分区副本策略

```yaml
# 分区副本分配策略
partition_assignment:
  # Broker机架感知配置
  rack:
    enabled: true
    topology_strategies:
      - strategy: rackaware
        description: "同一分区的副本分布在不同机架"
  
  # 副本分配规则
  replica_assignment:
    # 正常情况: 3副本,分布在3个不同Broker和机架
    normal:
      replicas_per_partition: 3
      broker_distribution: spread  # 尽量分散到更多Broker
    
    # 高可用情况: 5副本,跨AZ部署
    ha:
      replicas_per_partition: 5
      az_distribution:
        - az: az-1
          replicas: 2
        - az: az-2
          replicas: 2
        - az: az-3
          replicas: 1
  
  # Leader负载均衡
  leader_imbalance:
    threshold: 10  # 10%不平衡阈值
    broker_throttle_bytes: 0  # 不限制throttle
  
  # 自动分区再平衡
  auto_rebalance:
    enabled: true
    interval_hours: 6
    throttle_bytes: 50MB
```

#### 5.1.4 消费者组配置

```yaml
# Kafka消费者组配置
consumer_groups:
  gateway_tasks_consumer:
    group_id: gateway-tasks-consumers
    topics:
      - gateway.tasks
    auto_offset_reset: earliest
    enable_auto_commit: true
    auto_commit_interval_ms: 5000
    max_poll_records: 500
    max_poll_interval_ms: 300000
    session_timeout_ms: 30000
    heartbeat_interval_ms: 10000
  
  gateway_alerts_consumer:
    group_id: gateway-alerts-consumers
    topics:
      - gateway.alerts
    auto_offset_reset: earliest
    enable_auto_commit: true
    max_poll_records: 200
  
  picoclaw_telemetry_consumer:
    group_id: picoclaw-telemetry-consumers
    topics:
      - gateway.telemetry
    auto_offset_reset: latest
    enable_auto_commit: false
    manual_commit: true
    max_poll_records: 1000
  
  scada_consumer:
    group_id: scada-data-consumers
    topics:
      - scada.telemetry
    auto_offset_reset: earliest
    enable_auto_commit: true
    max_poll_records: 5000
```

### 5.2 EMQX集群部署

#### 5.2.1 EMQX节点配置

```yaml
# EMQX节点配置
emqx_nodes:
  - name: emqx-1
    host: emqx-1.sgcc.com.cn
    port: 1883
    dashboard_port: 18083
    grpc_port: 8081
    role: master
  
  - name: emqx-2
    host: emqx-2.sgcc.com.cn
    port: 1883
    dashboard_port: 18083
    grpc_port: 8081
    role: master
  
  - name: emqx-3
    host: emqx-3.sgcc.com.cn
    port: 1883
    dashboard_port: 18083
    grpc_port: 8081
    role: master

# EMQX核心配置
emqx_config:
  node:
    name: emqx@emqx-1.sgcc.com.cn
    cookie: sgcc-emqx-secret
    data_dir: /opt/emqx/data
    
  cluster:
    name: sgcc-emqx-cluster
    discovery_strategy: static
    static_seeds: emqx@emqx-1.sgcc.com.cn,emqx@emqx-2.sgcc.com.cn,emqx@emqx-3.sgcc.com.cn
  
  session:
    max_per_client: 100
    idle_timeout: 7200000  # 2小时
    
  authorization:
    no_match: deny
    cache: true
    cache_ttl: 60000
  
  MQTT:
    max_packet_size: 1048576
    max_clientid_len: 65535
    max_topic_levels: 32
    retain_available: true
    wildcard_subscribe: true
    shared_subscription: true
    
  listeners:
    tcp:
      default:
        bind: 1883
        max_connections: 1000000
        active_n: 1000
    ssl:
      default:
        bind: 8883
        max_connections: 500000
    websocket:
      default:
        bind: 8083
        max_connections: 500000
```

#### 5.2.2 EMQX负载均衡配置

```yaml
# EMQX负载均衡配置
emqx_loadbalancer:
  type: layer4
  health_check:
    interval: 10s
    timeout: 5s
    unhealthy_threshold: 3
    healthy_threshold: 2
  
  backends:
    - host: emqx-1.sgcc.com.cn
      port: 1883
      weight: 100
    - host: emqx-2.sgcc.com.cn
      port: 1883
      weight: 100
    - host: emqx-3.sgcc.com.cn
      port: 1883
      weight: 100
```

#### 5.2.3 MQTT QoS配置

```yaml
# MQTT QoS配置
mqtt_qos:
  # 消息类型与QoS映射
  message_types:
    telemetry:
      qos: 0  # 高速采集,允许丢帧
      topic: "sgcc/+/+/pico/+/telemetry"
    
    status:
      qos: 1  # 状态报告,确保到达
      topic: "sgcc/+/+/pico/+/status"
    
    alert:
      qos: 2  # 告警,必须 Exactly Once
      topic: "sgcc/+/+/pico/+/alert"
    
    command:
      qos: 2  # 控制命令,必须 Exactly Once
      topic: "sgcc/+/+/pico/+/command"
    
    result:
      qos: 1  # 命令结果
      topic: "sgcc/+/+/pico/+/result"
  
  # 离线消息配置
  offline:
    enabled: true
    max_messages: 10000
    expiry_interval: 86400  # 24小时
  
  # 消息重试配置
  retry:
    interval: 30000  # 30秒
    max_retries: 10
```

### 5.3 RabbitMQ部署 (备选)

```yaml
# RabbitMQ配置
rabbitmq:
  cluster:
    name: sgcc-rabbitmq
    nodes:
      - rabbit@rabbitmq-1
      - rabbit@rabbitmq-2
      - rabbit@rabbitmq-3
  
  memory:
    high_watermark: 0.6  # 60% 高水位
    high_watermark_paging_ratio: 0.75
  
  disk:
    high_watermark: 50GB  # 磁盘空间低水位
  
  queues:
    alerts:
      durable: true
      arguments:
        x-message-ttl: 86400000  # 24小时
        x-max-length: 1000000
    
    commands:
      durable: true
      arguments:
        x-message-ttl: 3600000  # 1小时
        x-max-length: 100000
    
    events:
      durable: true
      arguments:
        x-message-ttl: 604800000  # 7天
  
  exchanges:
    sgcc.direct:
      type: direct
      durable: true
    
    sgcc.topic:
      type: topic
      durable: true
    
    sgcc.fanout:
      type: fanout
      durable: true
  
  users:
    gateway:
      password: "${RABBITMQ_GATEWAY_PASSWORD}"
      tags: monitoring
      permissions:
        vhost: /
        configure: "^gateway.*"
        write: "^gateway.*"
        read: "^gateway.*"
    
    picoclaw:
      password: "${RABBITMQ_PICOCLAW_PASSWORD}"
      tags: ""
      permissions:
        vhost: /
        configure: "^picoclaw.*"
        write: "^picoclaw.*"
        read: "^picoclaw.*"
```

---

## 6. 存储组件部署

### 6.1 TDengine集群部署

```yaml
# TDengine集群配置
tdengine:
  cluster:
    name: sgcc-tdengine
    dnodes: 3
    
  dnode_config:
    - dnode_id: 1
      host: tdengine-1.sgcc.com.cn
      port: 6030
      internal_port: 6031
      vnode_sync_port: 6032
      arbitrator_port: 6033
      
    - dnode_id: 2
      host: tdengine-2.sgcc.com.cn
      port: 6030
      internal_port: 6031
      vnode_sync_port: 6032
      arbitrator_port: 6033
      
    - dnode_id: 3
      host: tdengine-3.sgcc.com.cn
      port: 6030
      internal_port: 6031
      vnode_sync_port: 6032
      arbitrator_port: 6033
  
  # 数据库配置
  databases:
    scada:
      name: scada
      vgroups: 6
      replica: 3
      buffer_pages: 4096
      cache_pages: 4096
      days: 90
      keep: 90,90,90
      min_rows: 100
      max_rows: 4096
      watermark: 50
      compression: lz4
    
    iot:
      name: iot
      vgroups: 6
      replica: 3
      days: 30
      keep: 30,30,30
  
  # 超级表设计
  super_tables:
    scada_telemetry:
      stable: scada_telemetry
      columns:
        - name: ts
          type: TIMESTAMP
        - name: device_id
          type: BINARY(32)
        - name: tag
          type: BINARY(64)
        - name: value
          type: DOUBLE
        - name: quality
          type: TINYINT
      tags:
        - name: province
          type: BINARY(16)
        - name: station
          type: BINARY(64)
        - name: device_type
          type: BINARY(32)
      
    alarm_records:
      stable: alarm_records
      columns:
        - name: ts
          type: TIMESTAMP
        - name: alarm_id
          type: BINARY(64)
        - name: severity
          type: TINYINT
        - name: message
          type: NCHAR(256)
      tags:
        - name: province
          type: BINARY(16)
        - name: device_id
          type: BINARY(32)

  # 连接池配置
  connection_pool:
    min_size: 10
    max_size: 100
    idle_timeout: 300000  # 5分钟
```

### 6.2 openGauss主备部署

```yaml
# openGauss主备部署配置
opengauss:
  # 主库配置
  primary:
    host: opengauss-1.sgcc.com.cn
    port: 5432
    database: sgcc_platform
    user: sgcc_app
    role: primary
  
  # 备库配置
  standby:
    - host: opengauss-2.sgcc.com.cn
      port: 5432
      role: standby
      sync_mode: synchronous
      
    - host: opengauss-3.sgcc.com.cn
      port: 5432
      role: standby
      sync_mode: asynchronous
  
  # 高可用配置
  ha:
    type: patroni  # 使用Patroni管理主备切换
    failover_timeout: 30
    retry_timeout: 10
  
  # 资源配置
  resources:
    cpu_request: "4"
    cpu_limit: "8"
    memory_request: "8Gi"
    memory_limit: "16Gi"
    storage_request: "200Gi"
    storage_class: ssd-high-perf
  
  # 连接配置
  connections:
    max_connections: 2000
    shared_buffers: 8GB
    effective_cache_size: 24GB
    maintenance_work_mem: 2GB
    checkpoint_completion_target: 0.9
    wal_buffers: 16MB
    default_statistics_target: 100
  
  # 备份配置
  backup:
    enabled: true
    schedule: "0 2 * * *"  # 每天凌晨2点
    retention: 7days
    type:物理备份
    destination: /backup/opengauss
  
  # 复制配置
  replication:
    slot_name: gateway_replication
    max_replication_slots: 10
    wal_sender_timeout: 60s
    walreceiver_timeout: 60s
```

### 6.3 Milvus集群部署

```yaml
# Milvus集群配置
milvus:
  cluster:
    mode: distributed
    
  components:
    etcd:
      replicas: 3
      resources:
        cpu: "2"
        memory: "8Gi"
      
    minio:
      replicas: 3
      resources:
        cpu: "2"
        memory: "8Gi"
      storage:
        size: 500Gi
        type: SSD
    
    pulsar:
      replicas: 3
      resources:
        cpu: "4"
        memory: "8Gi"
    
    rootcoord:
      replicas: 1
      resources:
        cpu: "2"
        memory: "4Gi"
    
    proxy:
      replicas: 3
      resources:
        cpu: "2"
        memory: "4Gi"
      service:
        type: LoadBalancer
    
    querynode:
      replicas: 3
      resources:
        cpu: "8"
        memory: "32Gi"
      cache:
        size: 32Gi
    
    indexnode:
      replicas: 3
      resources:
        cpu: "8"
        memory: "16Gi"
  
  # Collection配置
  collections:
    knowledge_base:
      shards: 6
      replicas: 3
      index_type: HNSW
      metric_type: IP
      params:
        M: 16
        efConstruction: 256
      
    agent_capabilities:
      shards: 3
      replicas: 3
      index_type: IVF_FLAT
      metric_type: L2
      
  # 资源配额
  resource_quota:
    max_collections: 100
    max_shard_num: 256
    max_topic_num: 1024
```

### 6.4 Redis Cluster部署

```yaml
# Redis Cluster配置
redis_cluster:
  nodes:
    - id: redis-1
      host: redis-1.sgcc.com.cn
      port: 6379
      role: master
      
    - id: redis-2
      host: redis-2.sgcc.com.cn
      port: 6379
      role: master
      
    - id: redis-3
      host: redis-3.sgcc.com.cn
      port: 6379
      role: master
      
    - id: redis-4
      host: redis-1.sgcc.com.cn
      port: 6380
      role: slave
      
    - id: redis-5
      host: redis-2.sgcc.com.cn
      port: 6380
      role: slave
      
    - id: redis-6
      host: redis-3.sgcc.com.cn
      port: 6380
      role: slave
  
  # Redis配置
  redis_config:
    cluster-enabled: yes
    cluster-node-timeout: 15000
    cluster-replica-validity-factor: 10
    cluster-migration-barrier: 1
    cluster-require-full-coverage: yes
    
    # 内存配置
    maxmemory: 24gb
    maxmemory-policy: allkeys-lru
    maxmemory-samples: 5
    
    # 持久化配置
    save: "900 1 300 10 60 10000"
    rdbcompression: yes
    rdbchecksum: yes
    
    # AOF配置
    appendonly: yes
    appendfsync: everysec
    auto-aof-rewrite-percentage: 100
    auto-aof-rewrite-min-size: 10gb
    
    # 网络配置
    tcp-backlog: 511
    timeout: 0
    tcp-keepalive: 300
    
    # 连接配置
    maxclients: 10000
  
  # 密码配置
  auth:
    enabled: true
    password: "${REDIS_PASSWORD}"
  
  # 监控配置
  monitoring:
    slowlog-log-slower-than: 10000
    slowlog-max-len: 128
    latency-monitor-threshold: 100
```

---

## 7. 高可用部署架构

### 7.1 Gateway主备/双活架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      Gateway 高可用架构                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌─────────────────┐                          │
│                    │  KeepAlived VIP │                          │
│                    │   10.100.1.100   │                          │
│                    └────────┬────────┘                          │
│                             │                                    │
│            ┌────────────────┼────────────────┐                │
│            │                 │                 │                │
│            ▼                 ▼                 ▼                │
│     ┌───────────┐     ┌───────────┐     ┌───────────┐         │
│     │ Gateway #1│     │ Gateway #2│     │ Gateway #3│         │
│     │  Active   │     │  Standby  │     │  Standby  │         │
│     │ (Primary) │     │ (Hot)    │     │ (Hot)    │         │
│     └─────┬─────┘     └─────┬─────┘     └─────┬─────┘         │
│           │                 │                 │                 │
│           └─────────────────┼─────────────────┘                 │
│                             │                                    │
│                             ▼                                    │
│                    ┌─────────────────┐                          │
│                    │  Redis Cluster  │                          │
│                    │   (数据同步)     │                          │
│                    └─────────────────┘                          │
│                                                                 │
│   故障检测: 3次 ping 失败触发切换                                  │
│   切换时间: < 5秒                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 KeepAlived VIP配置

```yaml
# keepalived.conf
global_defs {
    router_id gateway_lb_01
    script_user root
    enable_script_security
}

# 健康检查脚本
vrrp_script check_gateway {
    script "/usr/local/bin/check_gateway.sh"
    interval 5
    weight -20
    fall 3
    rise 2
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100
    nopreempt
    
    advert_int 1
    accept
    garp_master_delay 5
    garp_master_refresh 5
    
    virtual_ipaddress {
        10.100.1.100/24 dev eth0
    }
    
    track_script {
        check_gateway
    }
    
    # 通知脚本
    notification_script "/usr/local/bin/notify.sh"
    
    # 单播模式(生产环境推荐)
    unicast_peer {
        10.100.1.11
        10.100.1.12
        10.100.1.13
    }
}
```

```bash
#!/bin/bash
# /usr/local/bin/check_gateway.sh
curl -f -s http://localhost:18789/health > /dev/null
if [ $? -eq 0 ]; then
    exit 0
else
    exit 1
fi
```

### 7.3 数据库主备配置

```yaml
# 数据库高可用配置
database_ha:
  # openGauss Patroni配置
  patroni:
    name: sgcc-opengauss
    scope: sgcc-platform
    
    restapi:
      listen: 0.0.0.0:8008
      connect_address: ${HOSTNAME}:8008
    
    etcd:
      hosts: etcd-1:2379,etcd-2:2379,etcd-3:2379
      keyspace: sgcc/opengauss
    
    postgresql:
      name: ${HOSTNAME}
      listen: 0.0.0.0:5432
      connect_address: ${HOSTNAME}:5432
      data_dir: /var/lib/opengauss/data
      
      authentication:
        replication:
          username: repuser
          password: "${REPL_PASSWORD}"
        superuser:
          username: gaussdb
          password: "${SUPER_PASSWORD}"
      
      create_replica_methods:
        basebackup:
          max_rate: 100MB
      
      parameters:
        max_connections: 2000
        shared_buffers: 8GB
        wal_level: replica
        hot_standby: on
        max_wal_senders: 10
        wal_keep_size: 1GB
      
    tags:
      nofailover: false
      noloadbalance: false
      clonefrom: false
```

### 7.4 消息队列高可用配置

```yaml
# Kafka高可用配置
kafka_ha:
  # 多AZ部署
  availability_zones:
    - az-1:
        brokers:
          - kafka-1 (broker.id=1)
          - kafka-4 (broker.id=4)
    - az-2:
        brokers:
          - kafka-2 (broker.id=2)
          - kafka-5 (broker.id=5)
    - az-3:
        brokers:
          - kafka-3 (broker.id=3)
          - kafka-6 (broker.id=6)
  
  # 副本分配策略
  replica_assignment: |
    partition 0: 1,4,2
    partition 1: 2,5,3
    partition 2: 3,6,1
    partition 3: 4,2,3
    ...
  
  # Leader自动平衡
  leader_imbalance:
    enabled: true
    interval: 300  # 5分钟检查一次
  
  # 故障检测
  fault_detection:
    controller_move_rate: 0.001
    follower_quota_window_size: 30
    leader_quota_window_size: 30

# EMQX高可用配置
emqx_ha:
  # 节点发现
  cluster:
    discovery_strategy: static
    static_seeds:
      - emqx@10.100.1.11
      - emqx@10.100.1.12
      - emqx@10.100.1.13
  
  # 会话复制
  session:
    persistence: clustered
    cross_node: true
  
  # 规则桥接
  bridges:
    - name: kafka_bridge
      type: kafka
      servers: "kafka-1:9092,kafka-2:9092,kafka-3:9092"
```

### 7.5 自动故障切换流程

```yaml
# 故障切换流程配置
failover_flow:
  # 故障检测
  detection:
    method: multi_probe
    probes:
      - type: http
        endpoint: /health/ready
        interval: 5s
        timeout: 3s
      - type: tcp
        port: 18789
        interval: 5s
      - type: process
        name: python
        interval: 10s
    consecutive_failures: 3
  
  # 切换决策
  decision:
    min_quorum: 2  # 至少2个节点同意
    timeout: 10s
    
  # 切换执行
  execution:
    steps:
      - name: notify_dependencies
        action: update_load_balancer
        timeout: 5s
        
      - name: acquire_leadership
        action: redis_set_master
        timeout: 10s
        
      - name: transfer_vip
        action: keepalived_promote
        timeout: 5s
        
      - name: reconnect_agents
        action: broadcast_reconnect
        timeout: 30s
        
      - name: resume_traffic
        action: enable_load_balancer
        timeout: 10s
  
  # 回滚机制
  rollback:
    enabled: true
    trigger: health_check_failed
    window: 60s
  
  # 通知
  notifications:
    - type: webhook
      url: http://alertmanager:9093/api/v1/alerts
    - type: log
      level: critical
```

---

## 8. 灾备部署架构

### 8.1 两地三中心方案

```
┌─────────────────────────────────────────────────────────────────┐
│                      两地三中心架构                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    主数据中心 (华东)                       │   │
│  │                                                          │   │
│  │   ├── OpenClaw Gateway (3主)                            │   │
│  │   ├── Kafka Cluster (9节点)                             │   │
│  │   ├── Redis Cluster (9节点)                             │   │
│  │   ├── TDengine Cluster (6节点)                          │   │
│  │   ├── openGauss Primary                                │   │
│  │   └── Milvus Cluster                                    │   │
│  │                                                          │   │
│  │   容量: 70% 终端                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│              ┌───────────────┴───────────────┐                  │
│              │         同步复制               │                  │
│              ▼                               ▼                  │
│  ┌──────────────────────────┐  ┌──────────────────────────┐   │
│  │    同城灾备 (华北)        │  │    异地灾备 (西北)        │   │
│  │                          │  │                          │   │
│  │   ├── Gateway (3备)      │  │   ├── Gateway (3备)      │   │
│  │   ├── Kafka Mirror       │  │   ├── Kafka Async        │   │
│  │   ├── Redis Replica      │  │   ├── Redis Replica      │   │
│  │   ├── TDengine Replica   │  │   ├── TDengine Replica   │   │
│  │   └── openGauss Standby  │  │   └── openGauss Standby  │   │
│  │                          │  │                          │   │
│  │   容量: 30% 终端          │  │   容量: 降级运行          │   │
│  │   RPO: <1分钟            │  │   RPO: <5分钟            │   │
│  │   RTO: <15分钟           │  │   RTO: <30分钟           │   │
│  └──────────────────────────┘  └──────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 数据复制策略

```yaml
# 数据复制策略
data_replication:
  # Kafka跨站点复制
  kafka:
    mode: mirrorMaker2
    source_cluster: east
    target_clusters:
      - name: north
        brokers:
          - kafka-north-1:9092
          - kafka-north-2:9092
          - kafka-north-3:9092
        replication_factor: 3
        throttle_bytes: 100MB
      
      - name: west
        mode: async
        brokers:
          - kafka-west-1:9092
          - kafka-west-2:9092
          - kafka-west-3:9092
        replication_factor: 3
        throttle_bytes: 50MB
    
    topics:
      replicate:
        - gateway.alerts
        - gateway.events
        - scada.telemetry
      async_only:
        - gateway.telemetry
  
  # Redis跨站点复制
  redis:
    mode: crc (Center Replication Cluster)
    source: east
    targets:
      - site: north
        type: synchronous
        timeout_ms: 1000
      - site: west
        type: asynchronous
        delay_ms: 100
    
    replicated_keys:
      - session:*
      - agent:registry:*
      - gateway:state
  
  # TDengine跨站点复制
  tdengine:
    mode: asynchronous
    targets:
      - site: north
        type: sync
        interval_ms: 1000
      - site: west
        type: async
        interval_ms: 5000
    
    replicated_dbs:
      - scada
      - iot
  
  # openGauss跨站点复制
  opengauss:
    type: streaming_replication
    primary: east
    standbys:
      - site: north
        sync_mode: synchronous
        priority: 1
      - site: west
        sync_mode: asynchronous
        priority: 2
```

### 8.3 灾备切换流程

```yaml
# 灾备切换流程
disaster_recovery:
  # 切换触发条件
  triggers:
    - type: site_failure
      site: primary
      conditions:
        - broker_down: 3
        - gateway_down: 2
        - duration: 10min
    
    - type: manual
      approved_by: disaster_recovery_team
  
  # 切换流程
  failover_process:
    name: DR_Failover
    estimated_duration: 15min
    
    phases:
      - name: 预备阶段
        duration: 2min
        actions:
          - validate_dr_site_readiness
          - stop_traffic_to_primary
          - verify_data_consistency
          - notify_stakeholders
      
      - name: 切换阶段
        duration: 5min
        actions:
          - promote_dr_database
          - activate_dr_gateway
          - switch_kafka_leader
          - update_dns_records
          - activate_vip_on_dr
      
      - name: 恢复阶段
        duration: 8min
        actions:
          - verify_application_health
          - resume_agent_connections
          - validate_data_integrity
          - enable_monitoring
          - send_recovery_notification
  
  # 切回流程 (Failback)
  failback_process:
    name: DR_Failback
    estimated_duration: 30min
    
    prerequisites:
      - primary_site_healthy
      - data_synced
      - approved_by_director
    
    phases:
      - name: 准备阶段
        duration: 10min
        actions:
          - sync_delta_data
          - verify_primary_health
          - stop_dr_traffic
      
      - name: 切换阶段
        duration: 10min
        actions:
          - switch_primary_back
          - update_connections
          - verify_applications
      
      - name: 清理阶段
        duration: 10min
        actions:
          - resume_replication
          - verify_dr_standby_status
          - update_documentation
```

---

## 9. 网络架构部署

### 9.1 VPC/子网划分

```yaml
# VPC网络架构
network_topology:
  # 主站点VPC
  primary_vpc:
    cidr: 10.100.0.0/16
    description: "主数据中心VPC"
    
    subnets:
      # 管理子网 - Kubernetes控制平面
      management:
        cidr: 10.100.1.0/24
        az: az-1
        type: private
        routes:
          - destination: 0.0.0.0/0
            via: nat-gateway
        security_groups:
          - k8s_control_plane
          - monitoring
        
      # 应用子网 - Gateway服务
      application:
        cidr: 10.100.2.0/24
        az: az-1
        type: private
        routes:
          - destination: 0.0.0.0/0
            via: nat-gateway
        security_groups:
          - gateway_sg
          - redis_sg
          - kafka_sg
        
      # 数据子网 - 数据库和存储
      data:
        cidr: 10.100.3.0/24
        az: az-1
        type: private
        routes:
          - destination: 10.100.0.0/16
            via: vpc_internal
        security_groups:
          - database_sg
          - storage_sg
        
      # DMZ子网 - 负载均衡和入口
      dmz:
        cidr: 10.100.4.0/24
        az: az-1
        type: public
        routes:
          - destination: 0.0.0.0/0
            via: internet-gateway
        security_groups:
          - lb_sg
          - waf_sg
        
      # 边缘子网 - PicoClaw通信
      edge:
        cidr: 10.100.5.0/24
        az: az-1
        type: private
        routes:
          - destination: 10.100.0.0/16
            via: vpc_internal
        security_groups:
          - picoclaw_sg
  
  # 灾备站点VPC
  dr_vpc:
    cidr: 10.200.0.0/16
    description: "灾备数据中心VPC"
    # 子网配置类似...
```

### 9.2 负载均衡器配置

```yaml
# 负载均衡配置
load_balancers:
  # 公网负载均衡器 - Gateway入口
  gateway-public:
    type: network
    scheme: internet-facing
    cross_zone: true
    
    listeners:
      - port: 18789
        protocol: TCP
        target: gateway_websocket
      
      - port: 18790
        protocol: TCP
        target: gateway_grpc
    
    health_check:
      protocol: TCP
      port: 18789
      interval: 10s
      timeout: 5s
      unhealthy_threshold: 3
      healthy_threshold: 2
    
    targets:
      - openclaw-gateway-1:18789
      - openclaw-gateway-2:18789
      - openclaw-gateway-3:18789
  
  # 内部负载均衡器 - 服务间通信
  gateway-internal:
    type: network
    scheme: internal
    cross_zone: true
    
    listeners:
      - port: 18789
        protocol: TCP
    
    health_check:
      protocol: HTTP
      path: /health/ready
      interval: 10s
      timeout: 5s
    
    targets:
      - openclaw-gateway:18789
  
  # Kafka负载均衡器
  kafka-lb:
    type: network
    scheme: internal
    cross_zone: true
    
    port: 9092
    protocol: TCP
    
    health_check:
      protocol: TCP
      interval: 10s
    
    targets:
      - kafka-1:9092
      - kafka-2:9092
      - kafka-3:9092
```

### 9.3 VPN/专线配置

```yaml
# VPN/专线配置
connectivity:
  # 站点间VPN (IPsec)
  site_to_site_vpn:
    - name: primary_to_dr
      type: ipsec
      source: 10.100.0.0/16
      destination: 10.200.0.0/16
      bandwidth: 1Gbps
      tunnels:
        - local_endpoint: 203.0.113.1
          remote_endpoint: 203.0.113.2
          encryption: aes256
          hash: sha256
          dh_group: 14
      
    - name: primary_to_scada
      type: ipsec
      source: 10.100.5.0/24
      destination: 10.50.0.0/16
      bandwidth: 100Mbps
      # SCADA系统专用隧道
  
  # 专线连接 (DCI)
  direct_connect:
    - name: dr_link
      provider: 运营商专线
      bandwidth: 10Gbps
      source_vlan: 100
      dest_vlan: 100
      bgp_asn: 65001
  
  # 远程访问VPN
  remote_access_vpn:
    type: ssl
    vpc: primary_vpc
    subnet: 10.100.10.0/24
    authentication:
      type: ldap
      server: ldap.sgcc.com.cn
    mfa: required
```

---

## 10. 监控组件部署

### 10.1 Prometheus部署

```yaml
# Prometheus配置
prometheus:
  # 全局配置
  global:
    scrape_interval: 15s
    evaluation_interval: 15s
    external_labels:
      cluster: sgcc-production
      region: east
  
  # 告警规则
  alerting:
    alertmanagers:
      - static_configs:
          - targets:
              - alertmanager:9093
  
  # 规则文件
  rule_files:
    - /etc/prometheus/rules/*.yml
  
  # 抓取配置
  scrape_configs:
    # Prometheus自身监控
    - job_name: prometheus
      static_configs:
        - targets: [localhost:9090]
    
    # OpenClaw Gateway监控
    - job_name: openclaw-gateway
      kubernetes_sd_configs:
        - role: pod
          namespaces:
            names:
              - sgcc-platform
      relabel_configs:
        - source_labels: [__meta_kubernetes_pod_label_app]
          regex: openclaw-gateway
          action: keep
        - source_labels: [__meta_kubernetes_pod_container_port_number]
          regex: "9090"
          action: keep
        - source_labels: [__meta_kubernetes_pod_name]
          target_label: pod
    
    # Kafka监控
    - job_name: kafka
      static_configs:
        - targets: [kafka-1:7071, kafka-2:7071, kafka-3:7071]
      metrics_path: /metrics
    
    # Redis监控
    - job_name: redis
      static_configs:
        - targets: [redis-1:9121, redis-2:9121, redis-3:9121]
    
    # PicoClaw监控
    - job_name: picoclaw
      kubernetes_sd_configs:
        - role: pod
          namespaces:
            names:
              - sgcc-edge
      relabel_configs:
        - source_labels: [__meta_kubernetes_pod_label_app]
          regex: picoclaw-agent
          action: keep
        - source_labels: [__meta_kubernetes_pod_container_port_number]
          regex: "8080"
          action: keep

  # 存储配置
  storage:
    tsdb:
      path: /prometheus
      retention: 30d
      compression: snappy
```

### 10.2 Grafana部署

```yaml
# Grafana配置
grafana:
  # 部署配置
  replicas: 2
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
    limits:
      cpu: 2
      memory: 4Gi
  
  # 数据源配置
  datasources:
    - name: Prometheus
      type: prometheus
      url: http://prometheus:9090
      access: proxy
      isDefault: true
    
    - name: Loki
      type: loki
      url: http://loki:3100
      access: proxy
    
    - name: Tempo
      type: tempo
      url: http://tempo:3100
      access: proxy
  
  # 仪表盘配置
  dashboards:
    default:
      - name: SGCC Gateway Overview
        uid: gateway-overview
        url: /dashboards/gateway-overview.json
      
      - name: PicoClaw Agents
        uid: picoclaw-agents
        url: /dashboards/picoclaw.json
      
      - name: Kafka Cluster
        uid: kafka-cluster
        url: /dashboards/kafka.json
      
      - name: Infrastructure
        uid: infrastructure
        url: /dashboards/infra.json
  
  # 用户认证
  auth:
    disable_login_form: false
    disable_signout_menu: false
    
  # 企业功能 (可选)
  enterprise:
    enabled: false
```

### 10.3 ELK日志收集

```yaml
# ELK日志收集配置
elasticsearch:
  cluster: sgcc-logs
  nodes:
    - node-1:9200
    - node-2:9200
    - node-3:9200
  
  indices:
    gateway_logs:
      name: gateway-logs-{DATE}
      shards: 3
      replicas: 1
      retention: 30d
    
    picoclaw_logs:
      name: picoclaw-logs-{DATE}
      shards: 3
      replicas: 1
      retention: 7d
    
    system_logs:
      name: system-logs-{DATE}
      shards: 3
      replicas: 1
      retention: 14d

logstash:
  pipelines:
    - name: gateway
      input:
        beats:
          port: 5044
      filter:
        - json:
            source: message
        - date:
            match: [timestamp, ISO8601]
            target: "@timestamp"
        - geoip:
            source: client_ip
        - mutate:
            add_field:
              cluster: sgcc-production
      
      output:
        elasticsearch:
          hosts: [elasticsearch:9200]
          index: gateway-logs-{DATE}
    
    - name: picoclaw
      input:
        kafka:
          bootstrap_servers: [kafka:9092]
          topics: [gateway.logs]
          group_id: logstash-picoclaw
      
      output:
        elasticsearch:
          hosts: [elasticsearch:9200]
          index: picoclaw-logs-{DATE}

kibana:
  replicas: 2
  elasticsearch_hosts: [elasticsearch:9200]
  
  # 索引模式
  index_patterns:
    - name: gateway-logs
      pattern: gateway-logs-*
    
    - name: picoclaw-logs
      pattern: picoclaw-logs-*
```

### 10.4 告警组件

```yaml
# AlertManager配置
alertmanager:
  config:
    global:
      smtp_smarthost: smtp.sgcc.com.cn:587
      smtp_from: alertmanager@sgcc.com.cn
      smtp_auth_username: alertmanager
      smtp_auth_password: "${SMTP_PASSWORD}"
    
    route:
      group_by: [alertname, cluster, service]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      receiver: default
      routes:
        - match:
            severity: critical
          receiver: critical-alerts
          group_wait: 10s
        
        - match:
            component: gateway
          receiver: gateway-team
          routes:
            - match:
                severity: warning
              receiver: gateway-warning
    
    receivers:
      - name: default
        email_configs:
          - to: platform-team@sgcc.com.cn
      
      - name: critical-alerts
        pagerduty_configs:
          - service_key: "${PAGERDUTY_KEY}"
            severity: critical
      
      - name: gateway-team
        slack_configs:
          - api_url: "${SLACK_WEBHOOK}"
            channel: "#gateway-alerts"

# 告警规则示例
alerting_rules:
  groups:
    - name: gateway
      rules:
        - alert: GatewayDown
          expr: up{job="openclaw-gateway"} == 0
          for: 1m
          labels:
            severity: critical
          annotations:
            summary: "Gateway instance down"
            description: "Gateway {{ $labels.instance }} has been down for 1 minute"
        
        - alert: GatewayHighLatency
          expr: histogram_quantile(0.99, rate(gateway_message_duration_seconds_bucket[5m])) > 0.5
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Gateway high latency detected"
        
        - alert: GatewayConnectionLimit
          expr: gateway_connections / gateway_max_connections > 0.9
          for: 5m
          labels:
            severity: warning
    
    - name: picoclaw
      rules:
        - alert: PicoClawAgentDown
          expr: up{job="picoclaw"} == 0
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "PicoClaw agent down"
        
        - alert: PicoClawHighMemory
          expr: picoclaw_memory_usage_bytes / picoclaw_memory_limit_bytes > 0.9
          for: 5m
          labels:
            severity: warning
```

---

## 11. 部署流程与工具

### 11.1 CI/CD流水线 (GitLab CI)

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - scan
  - publish
  - deploy-staging
  - deploy-production

variables:
  DOCKER_REGISTRY: harbor.sgcc.com.cn
  KUBERNETES_CONTEXT: sgcc-production

# 构建阶段
build:gateway:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - cd openclaw/gateway
    - docker build -t ${DOCKER_REGISTRY}/sgcc/openclaw/gateway:${CI_COMMIT_SHA} .
    - docker tag ${DOCKER_REGISTRY}/sgcc/openclaw/gateway:${CI_COMMIT_SHA} ${DOCKER_REGISTRY}/sgcc/openclaw/gateway:latest
  artifacts:
    paths:
      - openclaw/gateway

build:picoclaw:
  stage: build
  image: rust:1.75
  script:
    - cd picoclaw/agent
    - cargo build --release --target x86_64-unknown-linux-musl
    - docker build -t ${DOCKER_REGISTRY}/sgcc/picoclaw/agent:${CI_COMMIT_SHA} .
  artifacts:
    paths:
      - picoclaw/agent

# 测试阶段
test:unit:
  stage: test
  image: python:3.11
  script:
    - pip install -r requirements.txt
    - pytest tests/unit --junitxml=report.xml
  coverage: '/TOTAL.*\s+(\d+%)$/'
  artifacts:
    reports:
      junit: report.xml

test:integration:
  stage: test
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker-compose -f docker-compose.test.yml up -d
    - sleep 30
    - pytest tests/integration --junitxml=report.xml
    - docker-compose -f docker-compose.test.yml down
  artifacts:
    reports:
      junit: report.xml

# 安全扫描
scan:trivy:
  stage: scan
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL ${DOCKER_REGISTRY}/sgcc/openclaw/gateway:${CI_COMMIT_SHA}

scan:sonarqube:
  stage: scan
  image: sonarsource/sonar-scanner-cli
  script:
    - sonar-scanner -Dsonar.projectKey=sgcc-distributed-agent

# 发布阶段
publish:harbor:
  stage: publish
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker login -u ${HARBOR_USER} -p ${HARBOR_PASSWORD} ${DOCKER_REGISTRY}
    - docker push ${DOCKER_REGISTRY}/sgcc/openclaw/gateway:${CI_COMMIT_SHA}
    - docker push ${DOCKER_REGISTRY}/sgcc/openclaw/gateway:latest
    - docker push ${DOCKER_REGISTRY}/sgcc/picoclaw/agent:${CI_COMMIT_SHA}
    - docker push ${DOCKER_REGISTRY}/sgcc/picoclaw/agent:latest
  only:
    - main
    - tags

# Staging部署
deploy:staging:
  stage: deploy-staging
  image: bitnami/kubectl:latest
  script:
    - kubectl config use-context ${KUBERNETES_CONTEXT_STAGING}
    - sed "s|IMAGE_TAG|${CI_COMMIT_SHA}|g" k8s/gateway-deployment.yaml | kubectl apply -f -
    - kubectl rollout status deployment/openclaw-gateway -n sgcc-staging
    - kubectl apply -f k8s/gateway-service.yaml -n sgcc-staging
  environment:
    name: staging
    url: https://staging.sgcc.com.cn
  only:
    - develop

# 生产部署
deploy:production:
  stage: deploy-production
  image: bitnami/kubectl:latest
  script:
    - echo ${KUBERNETES_CERT} | base64 -d > /tmp/cert
    - kubectl config --kubeconfig=/tmp/kubeconfig set-cluster production --server=${K8S_API} --certificate-authority=/tmp/cert
    - kubectl config --kubeconfig=/tmp/kubeconfig set-credentials deploy --token=${K8S_DEPLOY_TOKEN}
    - kubectl config --kubeconfig=/tmp/kubeconfig set-context production --cluster=production --user=deploy --namespace=sgcc-platform
    - kubectl config use-context production --kubeconfig=/tmp/kubeconfig
    - kubectl --kubeconfig=/tmp/kubeconfig set image deployment/openclaw-gateway gateway=${DOCKER_REGISTRY}/sgcc/openclaw/gateway:${CI_COMMIT_SHA}
    - kubectl --kubeconfig=/tmp/kubeconfig rollout status deployment/openclaw-gateway -n sgcc-platform
    - ./scripts/notify-deployment.sh ${CI_COMMIT_SHA}
  environment:
    name: production
    url: https://gateway.sgcc.com.cn
  when: manual
  only:
    - main
    - tags
```

### 11.2 镜像构建推送

```bash
#!/bin/bash
# build-and-push.sh

set -e

REGISTRY=${DOCKER_REGISTRY:-harbor.sgcc.com.cn}
VERSION=${1:-latest}
PROJECT=${2:-sgcc}

echo "Building images for project: $PROJECT, version: $VERSION"

# 构建Gateway镜像
echo "Building OpenClaw Gateway..."
cd openclaw/gateway
docker build -t ${REGISTRY}/${PROJECT}/openclaw/gateway:${VERSION} .
docker push ${REGISTRY}/${PROJECT}/openclaw/gateway:${VERSION}

# 构建PicoClaw镜像
echo "Building PicoClaw Agent..."
cd ../../picoclaw/agent
docker build -t ${REGISTRY}/${PROJECT}/picoclaw/agent:${VERSION} --platform linux/amd64,linux/arm64 .
docker push ${REGISTRY}/${PROJECT}/picoclaw/agent:${VERSION}

echo "Build and push completed!"
```

### 11.3 部署脚本 (Ansible)

```yaml
# ansible/deploy-gateway.yml
- hosts: gateway_servers
  gather_facts: true
  become: yes
  vars:
    gateway_version: "0.9.x"
    gateway_dir: /opt/openclaw/gateway
    config_dir: /etc/openclaw
  
  tasks:
    - name: Create gateway directories
      file:
        path: "{{ item }}"
        state: directory
        owner: gateway
        group: gateway
        mode: '0755'
      loop:
        - "{{ gateway_dir }}"
        - "{{ config_dir }}"
        - "{{ gateway_dir }}/data"
        - "{{ gateway_dir }}/logs"
    
    - name: Pull gateway image
      docker_image:
        name: harbor.sgcc.com.cn/sgcc/openclaw/gateway
        tag: "{{ gateway_version }}"
        source: pull
        force_source: yes
    
    - name: Stop existing gateway container
      docker_container:
        name: openclaw-gateway
        state: stopped
      ignore_errors: yes
    
    - name: Remove old gateway container
      docker_container:
        name: openclaw-gateway
        state: absent
      ignore_errors: yes
    
    - name: Start gateway container
      docker_container:
        name: openclaw-gateway
        image: harbor.sgcc.com.cn/sgcc/openclaw/gateway:{{ gateway_version }}
        state: started
        restart_policy: always
        ports:
          - "18789:18789"
          - "18790:18790"
          - "9090:9090"
        volumes:
          - "{{ config_dir }}/gateway.yaml:/etc/openclaw/gateway.yaml:ro"
          - "{{ gateway_dir }}/data:/data/gateway"
          - "{{ gateway_dir }}/logs:/var/log/openclaw"
        env:
          GATEWAY_ID: "{{ inventory_hostname }}"
        healthcheck:
          test: ["CMD", "curl", "-f", "http://localhost:18789/health"]
          interval: 30s
          timeout: 10s
          retries: 3
        restart: yes
    
    - name: Wait for gateway to be ready
      uri:
        url: "http://{{ ansible_host }}:18789/health/ready"
        status_code: 200
      register: health_result
      until: health_result.status == 200
      retries: 30
      delay: 5
    
    - name: Verify gateway version
      uri:
        url: "http://{{ ansible_host }}:18789/version"
      register: version_result
    
    - name: Display gateway info
      debug:
        msg: "Gateway {{ ansible_host }} deployed with version {{ version_result.json.version }}"
```

### 11.4 回滚方案

```yaml
# 回滚配置
rollback:
  # 自动回滚触发条件
  auto_rollback:
    enabled: true
    triggers:
      - name: health_check_failed
        type: http
        endpoint: /health/ready
        failures: 5
        window: 60s
      
      - name: high_error_rate
        type: prometheus
        query: rate(gateway_requests_failed_total[5m]) > 0.05
        window: 5m
      
      - name: latency_spike
        type: prometheus
        query: histogram_quantile(0.99, rate(gateway_request_duration_seconds_bucket[5m])) > 2
        window: 5m
  
  # 手动回滚流程
  manual_rollback:
    steps:
      - name: identify_last_stable_version
        action: git_last_stable_tag
        
      - name: stop_current_deployment
        action: kubectl_scale_replicas
        replicas: 0
        
      - name: deploy_previous_version
        action: kubectl_rollback_deployment
        
      - name: verify_rollback
        action: health_check_verification
        
      - name: notify_team
        action: send_notification
  
  # 版本保留策略
  version_retention:
    keep_last_n: 5
    keep_releases_for_days: 30
    keep_tags: [latest, stable]
```

---

## 12. 部署检查清单

### 12.1 部署前检查项

```yaml
# 部署前检查清单
pre_deployment_checks:
  # 环境检查
  environment:
    - name: 环境确认
      items:
        - target: 生产/灾备/试点
          verify: 部署环境正确
        - target: 区域可用性
          verify: AZ配置正确
        - target: 网络连通性
          verify: VPC/子网配置正确
    
    - name: 基础设施
      items:
        - target: Kubernetes集群
          verify: 集群健康,节点足够
          command: kubectl get nodes
        - target: 存储类
          verify: StorageClass可用
          command: kubectl get storageclass
        - target: 镜像仓库
          verify: Harbor可访问
          command: docker login harbor.sgcc.com.cn
    
    - name: 依赖服务
      items:
        - target: Redis集群
          verify: 3主3从健康
          command: redis-cli cluster info
        - target: Kafka集群
          verify: 所有Broker在线
          command: kafka-broker-api-versions
        - target: TDengine集群
          verify: DNode全部在线
          command: taos -c "show dnodes"
        - target: openGauss数据库
          verify: 主库可用
          command: psql -c "SELECT 1"
  
  # 配置检查
  configuration:
    - name: ConfigMap
      items:
        - gateway配置完整性
        - Kafka Broker列表正确
        - Redis节点地址正确
    
    - name: Secret
      items:
        - 密码已设置
        - TLS证书有效
        - JWT密钥足够长
    
    - name: 资源配额
      items:
        - CPU/内存请求限制设置
        - PVC存储大小足够
        - Node Selector正确
  
  # 安全检查
  security:
    - name: 网络策略
      items:
        - NSG规则正确
        - 防火墙端口开放
        - VPN连接正常
    
    - name: 认证授权
      items:
        - ServiceAccount存在
        - RBAC权限正确
        - Pull Secret存在
  
  # 备份检查
  backup:
    - name: 数据备份
      items:
        - 数据库最新备份存在
        - Redis AOF开启
        - Kafka topic配置备份
```

### 12.2 部署验证项

```yaml
# 部署验证清单
post_deployment_verification:
  # Gateway验证
  gateway:
    - name: 健康检查
      checks:
        - curl http://gateway:18789/health/live
        - curl http://gateway:18789/health/ready
        
    - name: 连接验证
      checks:
        - WebSocket连接成功
        - gRPC连接成功
        - MQTT连接成功
        
    - name: 功能验证
      checks:
        - Agent注册成功
        - 消息发送/接收正常
        - 任务提交/完成正常
        
    - name: 性能验证
      checks:
        - 并发连接数达标 (>8000)
        - 消息延迟P99 < 50ms
        - CPU/内存使用正常
  
  # PicoClaw验证
  picoclaw:
    - name: 健康检查
      checks:
        - picoclaw health
        - curl http://localhost:8080/health
        
    - name: 连接验证
      checks:
        - Gateway连接成功
        - MQTT Broker连接成功
        
    - name: 功能验证
      checks:
        - 数据采集正常
        - 告警上报正常
        - 离线存储正常
        
    - name: 资源验证
      checks:
        - 内存占用 < 50MB
        - 启动时间 < 3秒
        - 磁盘使用正常
  
  # 消息中间件验证
  middleware:
    kafka:
      - name: 集群验证
        checks:
          - 所有Broker在线
          - 副本同步正常
          - Topic创建成功
          
      - name: 功能验证
        checks:
          - 生产消息成功
          - 消费消息成功
          - 消费者组正常
    
    emqx:
      - name: 集群验证
        checks:
          - 所有节点在线
          - 会话复制正常
          
      - name: MQTT验证
        checks:
          - 连接数正常
          - QoS配置正确
          - 消息路由正常
  
  # 存储组件验证
  storage:
    tdengine:
      - name: 集群验证
        checks:
          - DNode全部在线
          - VGroup分布均匀
          
      - name: 功能验证
        checks:
          - 插入数据成功
          - 查询数据正常
          - 副本同步正常
    
    redis:
      - name: 集群验证
        checks:
          - 所有节点在线
          - 槽分配正确
          
      - name: 功能验证
        checks:
          - SET/GET正常
          - 集群模式正常
          - 持久化正常
    
    opengauss:
      - name: 主备验证
        checks:
          - 主库可写
          - 备库同步正常
          
      - name: 功能验证
        checks:
          - 连接正常
          - 查询正常
          - 备份正常
```

### 12.3 性能基线验证

```yaml
# 性能基线验证
performance_baseline:
  # Gateway性能基线
  gateway:
    connection_capacity:
      target: 10000
      test_method: "并发建立10000连接,验证全部成功"
      pass_criteria: "连接成功率 > 99.9%"
    
    message_throughput:
      target: 50000msg/s
      test_method: "单Gateway实例持续发送消息1分钟"
      pass_criteria: "平均吞吐量 > 50000msg/s"
    
    message_latency:
      target: P99 < 50ms
      test_method: "发送10000条消息,计算延迟分布"
      pass_criteria: "P99 < 50ms, P999 < 100ms"
    
    task_scheduling:
      target: P99 < 5ms
      test_method: "提交10000个任务,测量调度延迟"
      pass_criteria: "P99 < 5ms"
    
    resource_usage:
      cpu: "< 70% (8核)"
      memory: "< 12Gi (16Gi)"
      network: "< 1Gbps"
  
  # PicoClaw性能基线
  picoclaw:
    memory_footprint:
      target: "< 50MB"
      test_method: "冷启动后测量RSS内存"
      pass_criteria: "RSS < 50MB"
    
    startup_time:
      target: "< 3秒"
      test_method: "从进程启动到健康检查通过"
      pass_criteria: "总时间 < 3秒"
    
    decision_latency:
      target: "< 100ms"
      test_method: "模拟规则触发,测量决策时间"
      pass_criteria: "P99 < 100ms"
    
    mqtt_latency:
      target: "< 20ms"
      test_method: "测量消息发送到确认时间"
      pass_criteria: "P99 < 20ms"
    
    offline_capacity:
      target: "72小时"
      test_method: "断网情况下验证本地存储和决策"
      pass_criteria: "72小时内功能正常"
  
  # Kafka性能基线
  kafka:
    broker_throughput:
      target: "100MB/s per broker"
      test_method: "单Producer持续写入"
      pass_criteria: "吞吐量稳定"
    
    end_to_end_latency:
      target: "< 20ms"
      test_method: "测量Producer发送到Consumer接收"
      pass_criteria: "P99 < 20ms"
    
    replication_latency:
      target: "< 10ms"
      test_method: "测量ISR同步延迟"
      pass_criteria: "Follower同步延迟 < 10ms"
  
  # 端到端性能基线
  end_to_end:
    scada_data_pipeline:
      target: "< 100ms"
      test_method: "SCADA数据采集到Gateway处理"
      pass_criteria: "P99 < 100ms"
    
    control_command:
      target: "< 200ms"
      test_method: "从Gateway下发到SCADA执行的往返时间"
      pass_criteria: "P99 < 200ms"
    
    alert_notification:
      target: "< 500ms"
      test_method: "告警产生到终端接收"
      pass_criteria: "P99 < 500ms"
```

---

## 附录

### 附录A: 端口规划

| 组件 | 端口 | 协议 | 说明 |
|------|------|------|------|
| Gateway WebSocket | 18789 | TCP | PicoClaw连接 |
| Gateway gRPC | 18790 | TCP | 内部通信 |
| Gateway Metrics | 9090 | HTTP | Prometheus抓取 |
| Kafka Broker | 9092 | TCP | Kafka客户端 |
| Kafka JMX | 7071 | JMX | 监控指标 |
| Redis | 6379 | TCP | Redis客户端 |
| EMQX MQTT | 1883 | TCP | MQTT连接 |
| EMQX WS | 8083 | TCP | MQTT/WebSocket |
| EMQX Dashboard | 18083 | HTTP | 管理界面 |
| TDengine | 6030 | TCP | TAOS客户端 |
| openGauss | 5432 | TCP | PSQL客户端 |
| PicoClaw Health | 8080 | HTTP | 健康检查 |

### 附录B: 资源配额汇总

| 组件 | CPU请求 | CPU限制 | 内存请求 | 内存限制 | 磁盘 |
|------|--------|--------|---------|---------|------|
| Gateway | 2核 | 8核 | 4Gi | 16Gi | 50Gi |
| Kafka Broker | 4核 | 8核 | 8Gi | 16Gi | 500Gi |
| Redis | 2核 | 4核 | 16Gi | 32Gi | 100Gi |
| TDengine | 4核 | 8核 | 8Gi | 16Gi | 1Ti |
| EMQX | 2核 | 4核 | 4Gi | 8Gi | 20Gi |
| PicoClaw | 100m | 2核 | 50Mi | 200Mi | 1Gi |

### 附录C: 术语表

| 术语 | 说明 |
|------|------|
| SPOF | Single Point of Failure, 单点故障 |
| HA | High Availability, 高可用性 |
| RPO | Recovery Point Objective, 恢复点目标 |
| RTO | Recovery Time Objective, 恢复时间目标 |
| HPA | Horizontal Pod Autoscaler, 水平Pod自动扩缩容 |
| PDB | PodDisruptionBudget, Pod中断预算 |
| DaemonSet | Kubernetes守护进程集 |
| ISR | In-Sync Replicas, 同步副本 |
| VIP | Virtual IP, 虚拟IP |
| AZ | Availability Zone, 可用区 |
| DCI | Data Center Interconnect, 数据中心互联 |

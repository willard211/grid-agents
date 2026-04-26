# 国网分布式智能体系统安全体系详细设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | 1.0.0 |
| 更新日期 | 2026-04-25 |
| 状态 | 草稿 |
| 保密级别 | 内部资料 |

---

## 1. 安全体系概述

### 1.1 安全目标（等保2.0三级）

本系统安全建设遵循**等级保护2.0三级**（简称等保2.0三级）要求，构建主动防御、纵深防御的安全保障体系。

#### 1.1.1 核心安全目标

```
┌─────────────────────────────────────────────────────────────────┐
│                      安全目标体系                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  机密性 (Confidentiality)                                        │
│  ├── 敏感数据加密存储                                             │
│  ├── 传输通道加密 (国密/TLS)                                     │
│  └── 密钥安全防护 (HSM/KMC)                                      │
│                                                                 │
│  完整性 (Integrity)                                              │
│  ├── 消息验签防篡改                                               │
│  ├── 固件签名验证                                                 │
│  └── 配置完整性检测                                              │
│                                                                 │
│  可用性 (Availability)                                          │
│  ├── 99.99% 系统可用性                                           │
│  ├── 故障快速恢复                                                 │
│  └── 离线自治能力                                                 │
│                                                                 │
│  可审计性 (Accountability)                                       │
│  ├── 全量操作审计                                                 │
│  ├── 安全事件追溯                                                 │
│  └── 合规报告生成                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 1.1.2 安全指标矩阵

| 安全维度 | 指标项 | 目标值 | 测量方法 |
|---------|--------|--------|----------|
| 认证安全 | 认证失败锁定 | 5次后锁定30分钟 | 日志统计 |
| 访问控制 | RBAC违规率 | 0% | 访问审计 |
| 传输安全 | TLS覆盖率 | 100% | 配置检查 |
| 密钥安全 | 密钥轮换周期 | ≤90天 | KMC审计 |
| 数据安全 | 敏感数据脱敏率 | 100% | 数据扫描 |
| 审计安全 | 日志完整性 | 100% | 校验和验证 |
| 入侵检测 | 威胁检测率 | ≥99.9% | SOC告警统计 |
| 应急响应 | MTTR (平均恢复时间) | ≤15分钟 | 事件统计 |

### 1.2 防护范围（终端/传输/平台/应用）

```
┌─────────────────────────────────────────────────────────────────┐
│                      防护范围总览                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    终端层 (PicoClaw)                      │   │
│  │                                                          │   │
│  │   • 设备认证 (双向认证)                                    │   │
│  │   • 固件签名验证                                          │   │
│  │   • 安全启动 (Secure Boot)                                │   │
│  │   • 本地数据加密                                          │   │
│  │   • 离线安全控制                                          │   │
│  │   • 异常行为检测                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      传输层                                │   │
│  │                                                          │   │
│  │   • MQTT+TLS 加密                                        │   │
│  │   • WebSocket+TLS 加密                                  │   │
│  │   • mTLS 双向认证                                        │   │
│  │   • 国密SM2/SM3/SM4                                     │   │
│  │   • 消息防重放                                            │   │
│  │   • 流量完整性校验                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      平台层 (OpenClaw)                     │   │
│  │                                                          │   │
│  │   • OAuth 2.0 / JWT 认证                                 │   │
│  │   • RBAC 访问控制                                        │   │
│  │   • 会话安全管理                                          │   │
│  │   • API 安全 (限流/熔断)                                 │   │
│  │   • 消息验签                                              │   │
│  │   • 审计日志                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      应用层                                │   │
│  │                                                          │   │
│  │   • 指令防重放                                            │   │
│  │   • 异常行为检测                                          │   │
│  │   • 操作审计                                              │   │
│  │   • 数据脱敏                                              │   │
│  │   • 敏感数据加密                                          │   │
│  │   • 合规报告                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 安全架构总览

```
┌─────────────────────────────────────────────────────────────────┐
│                      安全架构总览                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    安全管理中心 (SOC)                       │   │
│  │   ├── 威胁检测引擎                                         │   │
│  │   ├── 安全事件分析                                         │   │
│  │   ├── 应急响应中心                                         │   │
│  │   └── 合规管理平台                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      安全服务层                             │   │
│  │   ├── IAM (身份与访问管理)                                 │   │
│  │   ├── KMC (密钥管理中心)                                   │   │
│  │   ├── CA (证书中心)                                       │   │
│  │   ├── HSM (硬件安全模块)                                   │   │
│  │   └── 审计日志服务                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      网络安全层                             │   │
│  │   ├── 防火墙策略                                          │   │
│  │   ├── IDS/IPS                                            │   │
│  │   ├── 网络分区隔离                                        │   │
│  │   └── 东西向流量防护                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      平台安全层                             │   │
│  │   ├── Gateway 安全                                        │   │
│  │   ├── Agent 安全                                         │   │
│  │   ├── 消息安全                                            │   │
│  │   └── 数据安全                                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 等保2.0合规设计

### 2.1 安全物理环境

#### 2.1.1 物理位置要求

| 保护类别 | 要求项 | 实现措施 |
|---------|--------|----------|
| 物理位置选择 | 机房所在建筑具有抗震设防 | 符合GB 50068-2018 |
| 物理访问控制 | 进出分区管理 | 门禁系统 + 人脸识别 |
| 环境控制 | 温湿度监控 | 24×7 环境监控 |
| 电力供应 | 不间断电源 | UPS + 柴油发电机 |
| 电磁防护 | 电磁屏蔽 | 屏蔽机房/屏蔽机柜 |

#### 2.1.2 物理安全措施

```yaml
# 物理安全配置

physical_security:
  # 机房分级
  data_center:
    level: Tier III (等保要求)
    location: "省级数据中心"
    backup_site: "异地灾备中心"

  # 访问控制
  access_control:
    method: "门禁 + 人脸识别 + 指纹"
    zones:
      - name: "核心区"
        auth_level: 5 (最高)
        personnel: "授权人员"
      - name: "设备区"
        auth_level: 3
        personnel: "运维人员"
      - name: "办公区"
        auth_level: 1
        personnel: "普通员工"

  # 环境监控
  environmental:
    temperature:
      range: "18-25°C"
      alert_threshold: "26°C"
    humidity:
      range: "40-60%"
      alert_threshold: "65%"
    fire:
      detection: "烟雾探测 + 温感"
      suppression: "气体灭火 (IG541)"
    power:
      ups_runtime: "30分钟"
      generator_runtime: "72小时"
```

### 2.2 安全通信网络

#### 2.2.1 网络架构安全

```
┌─────────────────────────────────────────────────────────────────┐
│                    安全通信网络架构                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    MANAGEMENT_ZONE                        │   │
│  │                     管理区 (安全区)                        │   │
│  │   • SOC 运营中心                                          │   │
│  │   • 运维管理终端                                          │   │
│  │   • 安全设备管理                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      DMZ_ZONE                            │   │
│  │                     非军事化区                             │   │
│  │   • API 网关                                             │   │
│  │   • 反向代理                                             │   │
│  │   • WAF                                                 │   │
│  │   • 负载均衡器                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      AGENT_ZONE                         │   │
│  │                      智能体区                             │   │
│  │   • OpenClaw Gateway 集群                               │   │
│  │   • Expert Agents                                       │   │
│  │   • Kafka 集群                                          │   │
│  │   • Redis 集群                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     SCADA_ZONE                           │   │
│  │                      SCADA 区                            │   │
│  │   • PicoClaw Agents                                     │   │
│  │   • 现场设备 (DTU/FTU/TTU)                              │   │
│  │   • IEC 61850 / IEC 104                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.2.2 通信安全要求

| 安全项 | 等保2.0三级要求 | 实现措施 |
|--------|---------------|----------|
| 通信保密性 | 敏感数据加密传输 | TLS 1.3 + 国密SM4 |
| 通信完整性 | 防止数据篡改 | 消息MAC/SM3 |
| 通信真实性 | 身份认证 | 证书 + 签名 |
| 可用性保障 | 冗余链路 | 双线接入 + BFD |

### 2.3 安全区域边界

#### 2.3.1 区域边界防护

```yaml
# 区域边界安全配置

zone_boundary:
  # SCADA_ZONE -> AGENT_ZONE
  scada_to_agent:
    direction: "单向 (数据流入)"
    protocol: "IEC 61850 / MQTT+TLS"
    port: "1883 (MQTT)"
    control: "只允许注册过的 PicoClaw 连接"

  # AGENT_ZONE -> DMZ_ZONE
  agent_to_dmz:
    direction: "双向"
    protocol: "REST API / WebSocket+TLS"
    port: "18789, 443"
    control: "API 限流 + JWT 验证"

  # DMZ_ZONE -> EXTERNAL
  dmz_to_external:
    direction: "出站控制"
    protocol: "HTTPS"
    port: "443"
    control: "白名单 URL"

  # MANAGEMENT_ZONE 访问控制
  management_access:
    protocol: "SSH / RDP / HTTPS"
    port: "22, 3389, 443"
    control: "双因素认证 + 操作审计"
```

#### 2.3.2 防火墙策略矩阵

| 源区域 | 目标区域 | 允许的流量 | 默认动作 |
|--------|---------|-----------|---------|
| MANAGEMENT | ALL | 管理流量 | 拒绝 |
| DMZ | AGENT | API 请求 | 拒绝 |
| AGENT | DMZ | API 响应 | 拒绝 |
| AGENT | SCADA | 遥测数据 | 拒绝 |
| SCADA | AGENT | 设备上报 | 拒绝 |
| ANY | ANY | 审计日志 | 允许 |

### 2.4 安全计算环境

#### 2.4.1 主机安全要求

| 安全项 | 等保2.0三级要求 | 实现措施 |
|--------|---------------|----------|
| 身份鉴别 | 三因素认证 | 密码+证书+生物识别 |
| 访问控制 | 基于角色的访问控制 | RBAC + sudo 最小权限 |
| 安全审计 | 主机操作审计 | Syslog + Auditd |
| 入侵防范 | 主机入侵检测 | HIDS (OSSEC) |
| 恶意代码防范 | 防病毒/白名单 | ClamAV + AppArmor |
| 系统保护 | 安全启动 | UEFI Secure Boot |

#### 2.4.2 终端安全配置

```yaml
# 终端安全配置

endpoint_security:
  # PicoClaw Agent
  picoclaw:
    secure_boot: true
    tpm_required: true
    data_encryption: "AES-256-GCM"
    local_storage_encrypt: true
    firmware_signature_verify: true

  # OpenClaw Gateway
  gateway:
    os: "Ubuntu 22.04 LTS"
    selinux: "enforcing"
    apparmor: "enabled"
    kernel_hardening: true
    containers: "rootless mode"

  # 数据库服务器
  database:
    type: "openGauss 6.0"
    encryption_at_rest: true
    encryption_transport: "SSL"
    audit_logging: true
    connection_pooling: true
```

### 2.5 安全管理中心

#### 2.5.1 安全管理中心架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    安全管理中心 (SOC)                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    安全态势感知层                         │   │
│  │   ├── 安全仪表盘                                          │   │
│  │   ├── 威胁可视化                                          │   │
│  │   ├── 风险评估                                           │   │
│  │   └── 合规态势                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    安全分析层                             │   │
│  │   ├── SIEM (安全信息与事件管理)                           │   │
│  │   ├── UEBA (用户实体行为分析)                             │   │
│  │   ├── 威胁情报平台                                        │   │
│  │   └── 机器学习异常检测                                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    安全响应层                             │   │
│  │   ├── SOAR (安全编排自动化响应)                           │   │
│  │   ├── 工单系统                                           │   │
│  │   ├── 应急响应流程                                        │   │
│  │   └── 通报预警                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.5.2 安全管理功能要求

| 功能域 | 要求项 | 实现措施 |
|--------|--------|----------|
| 集中管理 | 策略统一配置 | 安全管理平台 |
| 集中监控 | 状态实时监控 | Prometheus + Grafana |
| 集中审计 | 日志集中分析 | ELK Stack |
| 集中运维 | 配置集中管理 | Ansible + Vault |
| 集中容灾 | 备份恢复中心 | 异地灾备 |

### 2.6 等级保护测评要点

#### 2.6.1 测评指标映射

| 等保2.0维度 | 测评要点 | 系统实现对应 |
|------------|---------|------------|
| 安全物理环境 | 机房物理访问 | 门禁 + 视频监控 |
| 安全通信网络 | 网络层加密 | TLS + 国密 |
| 安全区域边界 | 边界防护 | 防火墙 + IDS |
| 安全计算环境 | 主机安全 | HIDS + 安全加固 |
| 安全管理中心 | 集中管控 | SOC 平台 |
| 安全管理制度 | 制度文档 | 完善的安全制度体系 |
| 安全管理机构 | 职责分工 | 安全运营团队 |
| 安全管理人员 | 培训考核 | 安全培训计划 |
| 安全建设管理 | 建设规范 | 安全开发规范 |
| 安全运维管理 | 运维规范 | 安全运维流程 |

#### 2.6.2 测评时间表

```yaml
# 等保2.0测评计划

compliance_schedule:
  # 第一阶段: 建设整改 (Month 1-3)
  phase1:
    name: "安全建设整改"
    activities:
      - "安全差距分析"
      - "安全策略配置"
      - "安全加固实施"
      - "管理制度编制"
    milestone: "完成安全建设报告"

  # 第二阶段: 测评准备 (Month 4-5)
  phase2:
    name: "测评准备"
    activities:
      - "测评文档准备"
      - "系统配置验证"
      - "漏洞扫描整改"
      - "渗透测试"
    milestone: "提交测评申请"

  # 第三阶段: 正式测评 (Month 6-7)
  phase3:
    name: "等级测评"
    activities:
      - "现场测评"
      - "文档审核"
      - "技术测试"
      - "管理层访谈"
    milestone: "获取测评报告"

  # 第四阶段: 备案整改 (Month 8)
  phase4:
    name: "备案与整改"
    activities:
      - "向公安机关备案"
      - "高风险项整改"
      - "获取备案证明"
    milestone: "完成等保认证"
```

---

## 3. 网络安全设计

### 3.1 网络分区架构（SCADA_ZONE/DMZ/AGENT_ZONE/MANAGEMENT_ZONE）

#### 3.1.1 网络分区详细设计

```
┌─────────────────────────────────────────────────────────────────┐
│                    网络分区架构详图                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              MANAGEMENT_ZONE (管理区)                      │   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │   │
│  │   │ SOC     │  │ 运维    │  │ 安全   │  │ 配置    │  │   │
│  │   │ 终端    │  │ 终端    │  │ 设备   │  │ 管理器  │  │   │
│  │   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  │   │
│  │        │             │             │             │        │   │
│  │        └─────────────┴─────────────┴─────────────┘        │   │
│  │                          │                                  │   │
│  │                          ▼                                  │   │
│  │                   ┌───────────┐                            │   │
│  │                   │  防火墙   │                            │   │
│  │                   │  (FW-1)  │                            │   │
│  │                   └─────┬─────┘                            │   │
│  └────────────────────────┼────────────────────────────────────┘   │
│                           │                                       │
│                           ▼                                       │
│  ┌────────────────────────┼────────────────────────────────────┐  │
│  │                        │         DMZ_ZONE (非军事化区)       │  │
│  │   ┌─────────┐  ┌─────────┐  │  ┌─────────┐  ┌─────────┐   │  │
│  │   │ API    │  │  WAF    │  │  │ 反向   │  │ 负载   │   │  │
│  │   │ 网关    │  │        │  │  │ 代理    │  │ 均衡器  │   │  │
│  │   └────┬────┘  └────┬────┘  │  └────┬────┘  └────┬────┘   │  │
│  │        │             │         │        │             │        │  │
│  │        └─────────────┴─────────┴────────┴─────────────┘        │  │
│  │                          │                                  │   │
│  │                          ▼                                  │   │
│  │                   ┌───────────┐                            │   │
│  │                   │  防火墙   │                            │   │
│  │                   │  (FW-2)  │                            │   │
│  │                   └─────┬─────┘                            │   │
│  └────────────────────────┼────────────────────────────────────┘   │
│                           │                                       │
│                           ▼                                       │
│  ┌────────────────────────┼────────────────────────────────────┐  │
│  │                        │        AGENT_ZONE (智能体区)        │  │
│  │   ┌─────────┐  ┌─────────┐ │  ┌─────────┐  ┌─────────┐   │  │
│  │   │Gateway  │  │ Expert  │ │  │ Kafka  │  │ Redis  │   │  │
│  │   │集群 #1  │  │ Agent   │ │  │ 集群   │  │ 集群   │   │  │
│  │   └────┬────┘  └────┬────┘ │  └────┬────┘  └────┬────┘   │  │
│  │        │             │         │        │             │        │  │
│  │        └─────────────┴─────────┴────────┴─────────────┘        │  │
│  │                          │                                  │   │
│  │                          ▼                                  │   │
│  │                   ┌───────────┐                            │   │
│  │                   │  防火墙   │                            │   │
│  │                   │  (FW-3)  │                            │   │
│  │                   └─────┬─────┘                            │   │
│  └────────────────────────┼────────────────────────────────────┘   │
│                           │                                       │
│                           ▼                                       │
│  ┌────────────────────────┼────────────────────────────────────┐  │
│  │                        │       SCADA_ZONE (SCADA区)          │  │
│  │   ┌─────────┐  ┌─────────┐ │  ┌─────────┐  ┌─────────┐   │  │
│  │   │PicoClaw│  │  IEC    │ │  │ 现场   │  │ 采集   │   │  │
│  │   │Agent   │  │ 61850   │ │  │ 设备   │  │ 网关   │   │  │
│  │   └─────────┘  └─────────┘ │  └─────────┘  └─────────┘   │  │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 分区安全策略

```yaml
# 网络分区策略配置

network_zones:
  MANAGEMENT_ZONE:
    security_level: 5 (最高)
    cidr: "10.0.0.0/24"
    allowed_services:
      - SSH (22)
      - RDP (3389)
      - HTTPS (443)
      - Syslog (514)
      - NTP (123)
    authentication: "双因素 + 证书"
    audit: "全程录屏 + 日志"

  DMZ_ZONE:
    security_level: 4
    cidr: "10.0.1.0/24"
    allowed_services:
      - HTTPS (443)
      - WAF (8443)
      - Load Balancer (8444)
    authentication: "证书 + JWT"
    rate_limit: "10000 req/min"

  AGENT_ZONE:
    security_level: 4
    cidr: "10.0.2.0/24"
    allowed_services:
      - MQTT (1883, 8883)
      - WebSocket (18789)
      - gRPC (18790)
      - Kafka (9092)
      - Redis (6379, 6380)
    authentication: "mTLS + JWT"

  SCADA_ZONE:
    security_level: 3
    cidr: "10.0.3.0/24"
    allowed_services:
      - IEC 61850 (102)
      - IEC 104 (2404)
      - MQTT (1883)
      - Modbus (502)
    authentication: "设备证书 + 固件签名"
```

### 3.2 防火墙策略

#### 3.2.1 防火墙规则配置

```yaml
# 防火墙策略配置

firewall_rules:
  # 边界防火墙 FW-1 (Management -> 其他区域)
  fw_management:
    inbound:
      - rule_id: "MGMT-001"
        action: "allow"
        src: "MANAGEMENT_ZONE"
        dst: "ANY"
        proto: "SSH/HTTPS"
        comment: "管理访问"

    outbound:
      - rule_id: "MGMT-OUT-001"
        action: "allow"
        src: "MANAGEMENT_ZONE"
        dst: "ALL"
        proto: "ALL"
        comment: "管理流量"

  # 边界防火墙 FW-2 (DMZ <-> Agent)
  fw_dmz_agent:
    inbound:
      - rule_id: "DMZ-001"
        action: "allow"
        src: "DMZ_ZONE"
        dst: "AGENT_ZONE"
        proto: "TCP"
        port: "18789"
        comment: "API请求"

      - rule_id: "DMZ-002"
        action: "allow"
        src: "DMZ_ZONE"
        dst: "AGENT_ZONE"
        proto: "TCP"
        port: "8883"
        comment: "MQTT over TLS"

      - rule_id: "DMZ-003"
        action: "deny"
        src: "ANY"
        dst: "AGENT_ZONE"
        proto: "ALL"
        comment: "默认拒绝"

    outbound:
      - rule_id: "AGENT-001"
        action: "allow"
        src: "AGENT_ZONE"
        dst: "DMZ_ZONE"
        proto: "TCP"
        port: "443"
        comment: "API响应"

  # 边界防火墙 FW-3 (Agent <-> SCADA)
  fw_agent_scada:
    inbound:
      - rule_id: "SCADA-001"
        action: "allow"
        src: "SCADA_ZONE"
        dst: "AGENT_ZONE"
        proto: "MQTT"
        port: "1883"
        comment: "设备遥测上报"

      - rule_id: "SCADA-002"
        action: "allow"
        src: "SCADA_ZONE"
        dst: "AGENT_ZONE"
        proto: "TCP"
        port: "18789"
        comment: "WebSocket连接"

    outbound:
      - rule_id: "SCADA-OUT-001"
        action: "allow"
        src: "AGENT_ZONE"
        dst: "SCADA_ZONE"
        proto: "MQTT"
        port: "1883"
        comment: "下发控制指令"

      - rule_id: "SCADA-OUT-002"
        action: "deny"
        src: "AGENT_ZONE"
        dst: "SCADA_ZONE"
        proto: "ALL"
        comment: "默认拒绝"
```

### 3.3 网络入侵检测

#### 3.3.1 IDS/IPS 部署架构

```yaml
# IDS/IPS 配置

ids_ips:
  # 入侵检测系统部署
  deployment:
    mode: "旁路检测 + 串联阻断"
    zones:
      - zone: "DMZ_ZONE"
        sensor: "IDS-01"
        action: "monitor"
      - zone: "AGENT_ZONE"
        sensor: "IDS-02"
        action: "inline"
      - zone: "SCADA_ZONE"
        sensor: "IDS-03"
        action: "monitor"

  # 威胁检测规则
  detection_rules:
    # 高危告警
    high_severity:
      - name: "恶意软件通信"
        pattern: ".*C2.*"
        action: "block + alert"
      - name: "暴力破解"
        pattern: ".*Failed.*auth.*"
        threshold: "10/min"
        action: "block + alert"
      - name: "异常SCADA协议"
        pattern: ".*invalid.*IEC.*"
        action: "alert"

    # 中危告警
    medium_severity:
      - name: "端口扫描"
        pattern: ".*SYN.*port.*"
        action: "alert"
      - name: "异常流量"
        pattern: ".*bandwidth.*threshold.*"
        action: "alert"
      - name: "未授权访问"
        pattern: ".*401.*unauthorized.*"
        threshold: "50/min"
        action: "alert"

  # 威胁情报
  threat_intelligence:
    enabled: true
    sources:
      - "国网威胁情报中心"
      - "CNCERT/CC"
      - "AlienVault OTX"
    update_interval: "1小时"
```

### 3.4 东西向流量防护

#### 3.4.1 东西向流量安全策略

```yaml
# 东西向流量防护配置

east_west_protection:
  # 微隔离策略
  microsegmentation:
    enabled: true
    default_policy: "deny-all"

    # 应用组定义
    application_groups:
      - name: "gateway_cluster"
        members: ["gateway-1", "gateway-2", "gateway-3"]
        allowed_communication:
          - to: "kafka_cluster"
            ports: [9092]
          - to: "redis_cluster"
            ports: [6379, 6380]
          - to: "expert_agents"
            ports: [18790]

      - name: "kafka_cluster"
        members: ["kafka-1", "kafka-2", "kafka-3"]
        allowed_communication:
          - to: "gateway_cluster"
            ports: [9092]

      - name: "picoclaw_agents"
        members: ["pico-*"]  # 通配符匹配
        allowed_communication:
          - to: "gateway_cluster"
            ports: [1883, 18789]
          - to: "scada_devices"
            ports: [102, 2404]

  # 流量监控
  traffic_monitoring:
    enabled: true
    sampling_rate: "1.0"  # 100% 采样
    metrics:
      - "bytes_in/out"
      - "packets_in/out"
      - "connections"
    anomaly_detection:
      enabled: true
      baseline_window: "7天"
      deviation_threshold: "3σ"
```

---

## 4. 传输安全设计

### 4.1 国密SM2/SM3/SM4算法集成

#### 4.1.1 国密算法配置

```yaml
# 国密算法配置

national_crypto:
  # SM2 椭圆曲线公钥密码算法
  sm2:
    curve: "sm2p256v1"
    key_size: 256
    usage:
      - "数字签名"
      - "密钥交换"
      - "身份认证"

  # SM3 密码杂凑算法
  sm3:
    output_size: 256
    usage:
      - "消息完整性"
      - "数字签名"
      - "随机数生成"

  # SM4 分组密码算法
  sm4:
    key_size: 128
    block_size: 128
    mode: "GCM"
    usage:
      - "数据加密"
      - "文件加密"
      - "数据库加密"

  # 算法实现
  provider:
    type: "gmssl"  # 国密SSL库
    version: "3.1.0+"
    fips_mode: false
```

#### 4.1.2 国密API接口

```python
# national_crypto.py - 国密算法封装

from gmssl import sm2, sm3, sm4
from typing import Dict, Any, Optional
import base64

class NationalCryptoService:
    """国密算法服务"""

    def __init__(self, config: Dict[str, Any]):
        self.sm2_crypt = sm2.CryptSM2(
            private_key=config['sm2_private_key'],
            public_key=config['sm2_public_key']
        )
        self.sm4_key = config['sm4_key']

    def sm2_sign(self, data: str) -> str:
        """SM2签名"""
        hash_value = sm3.sm3_hash(list(data.encode('utf-8')))
        signature = self.sm2_crypt.sign(hash_value.encode('utf-8'))
        return base64.b64encode(signature).decode()

    def sm2_verify(self, data: str, signature: str) -> bool:
        """SM2验签"""
        hash_value = sm3.sm3_hash(list(data.encode('utf-8')))
        sig_bytes = base64.b64decode(signature)
        return self.sm2_crypt.verify(hash_value.encode('utf-8'), sig_bytes)

    def sm4_encrypt(self, plaintext: str) -> str:
        """SM4加密"""
        crypt = sm4.CryptSM4()
        crypt.set_key(self.sm4_key.encode('utf-8'), sm4.SM4_ENCRYPT)
        encrypted = crypt.crypt_ecb(plaintext.encode('utf-8'))
        return base64.b64encode(encrypted).decode()

    def sm4_decrypt(self, ciphertext: str) -> str:
        """SM4解密"""
        crypt = sm4.CryptSM4()
        crypt.set_key(self.sm4_key.encode('utf-8'), sm4.SM4_DECRYPT)
        decrypted = crypt.crypt_ecb(base64.b64decode(ciphertext))
        return decrypted.decode('utf-8')

    def sm3_hash(self, data: str) -> str:
        """SM3哈希"""
        hash_bytes = sm3.sm3_hash(list(data.encode('utf-8')))
        return hash_bytes
```

### 4.2 TLS/SSL加密

#### 4.2.1 TLS配置

```yaml
# TLS 配置

tls_config:
  version: "TLS 1.3"  # 优先使用 TLS 1.3
  fallback_versions: ["TLS 1.2"]

  # 密码套件配置
  cipher_suites:
    # TLS 1.3
    tls13_suites:
      - "TLS_AES_256_GCM_SHA384"
      - "TLS_AES_128_GCM_SHA256"
      - "TLS_CHACHA20_POLY1305_SHA256"

    # TLS 1.2 (兼容)
    tls12_suites:
      - "ECDHE-RSA-AES256-GCM-SHA384"
      - "ECDHE-RSA-AES128-GCM-SHA256"
      - "ECDHE-RSA-CHACHA20-POLY1305"

  # 证书配置
  certificates:
    server_cert: "/etc/ssl/certs/server.crt"
    server_key: "/etc/ssl/private/server.key"
    ca_cert: "/etc/ssl/certs/ca.crt"

    # 证书参数
    cert_params:
      key_size: 4096
      hash_algorithm: "sha256"
      validity_days: 365

  # HSTS 配置
  hsts:
    enabled: true
    max_age: 31536000  # 1年
    include_subdomains: true
```

### 4.3 MQTT+TLS配置

#### 4.3.1 MQTT TLS配置

```yaml
# MQTT TLS 配置

mqtt_tls:
  # Broker TLS 配置
  broker:
    port: 8883  # MQTT over TLS
    protocol: "TLS 1.3"

    # 认证配置
    require_client_cert: true  # 双向认证

    # 密码套件
    cipher_suites:
      - "TLS_AES_256_GCM_SHA384"
      - "TLS_AES_128_GCM_SHA256"

    # 会话配置
    session:
      persistence: true
      timeout: 3600  # 1小时

  # 客户端配置
  client:
    tls_enabled: true
    tls_version: "TLS 1.3"
    cert_path: "/etc/picoclaw/certs/client.crt"
    key_path: "/etc/picoclaw/certs/client.key"
    ca_path: "/etc/picoclaw/certs/ca.crt"

    # 认证方式
    auth_method: "certificate"
```

#### 4.3.2 MQTT安全配置代码

```python
# mqtt_security.py - MQTT安全实现

import ssl
import paho.mqtt.client as mqtt
from typing import Dict, Any

class MQTTSecurityConfig:
    """MQTT安全配置"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self._ssl_context = self._create_ssl_context()

    def _create_ssl_context(self) -> ssl.SSLContext:
        """创建SSL上下文"""
        ssl_context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
        ssl_context.minimum_version = ssl.TLSVersion.TLSv1_3

        # 加载证书
        ssl_context.load_cert_chain(
            certfile=self.config['cert_path'],
            keyfile=self.config['key_path']
        )
        ssl_context.load_verify_locations(self.config['ca_path'])

        # 验证模式
        ssl_context.verify_mode = ssl.CERT_REQUIRED
        ssl_context.check_hostname = True

        # 密码套件
        ssl_context.set_ciphers(
            'TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256'
        )

        return ssl_context

    def get_mqtt_client_config(self) -> Dict[str, Any]:
        """获取MQTT客户端配置"""
        return {
            'protocol': mqtt.MQTTv5,
            'transport': 'tcp',
            'tls': self._ssl_context,
            'keepalive': 60,
            'clean_session': False,
            ' reconnect_when_disconnected': True
        }
```

### 4.4 WebSocket+TLS配置

#### 4.4.1 WebSocket TLS配置

```yaml
# WebSocket TLS 配置

websocket_tls:
  # 服务器配置
  server:
    port: 18789
    protocol: "TLS 1.3"

    # 证书配置
    cert_file: "/etc/gateway/certs/server.crt"
    key_file: "/etc/gateway/certs/server.key"
    ca_file: "/etc/gateway/certs/ca.crt"

    # 安全头
    security_headers:
      Strict-Transport-Security: "max-age=31536000; includeSubDomains"
      X-Content-Type-Options: "nosniff"
      X-Frame-Options: "DENY"
      X-XSS-Protection: "1; mode=block"
      Content-Security-Policy: "default-src 'self'"

    # 子协议
    subprotocols:
      - "mqtt"
      - "wamp"

  # 客户端配置
  client:
    tls_enabled: true
    verify_server_cert: true
    hostname_verification: true
```

### 4.5 mTLS双向认证

#### 4.5.1 mTLS配置

```yaml
# mTLS 双向认证配置

mtls:
  enabled: true

  # 证书颁发机构
  ca:
    root_ca:
      cert: "/etc/ssl/ca/root-ca.crt"
      key: "/etc/ssl/ca/root-ca.key"
      type: "RSA 4096"

    intermediate_ca:
      cert: "/etc/ssl/ca/intermediate-ca.crt"
      key: "/etc/ssl/ca/intermediate-ca.key"
      type: "RSA 4096"

  # 证书生命周期
  certificate_lifecycle:
    server_cert_validity: 365  # 天
    client_cert_validity: 365  # 天
    ca_cert_validity: 3650     # 天 (10年)
    automatic_renewal: true
    renewal_threshold_days: 30

  # 证书撤销列表
  crl:
    enabled: true
    url: "http://crl.sgcc.com.cn/ca.crl"
    update_interval: 3600  # 秒

  # OCSP 配置
  ocsp:
    enabled: true
    responder_url: "http://ocsp.sgcc.com.cn"
    must_staple: true
```

#### 4.5.2 mTLS实现代码

```python
# mtls_handler.py - mTLS双向认证实现

import ssl
from typing import Dict, Any, Optional, Callable
from dataclasses import dataclass

@dataclass
class MTLSConfig:
    """mTLS配置"""
    ca_cert_path: str
    server_cert_path: str
    server_key_path: str
    verify_client_cert: bool = True
    check_hostname: bool = True
    cert_revocations: Optional[str] = None

class MTLSContextFactory:
    """mTLS上下文工厂"""

    def __init__(self, config: MTLSConfig):
        self.config = config
        self._server_context: Optional[ssl.SSLContext] = None
        self._client_context: Optional[ssl.SSLContext] = None

    def create_server_context(self) -> ssl.SSLContext:
        """创建服务器SSL上下文"""
        context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)

        # 加载服务器证书
        context.load_cert_chain(
            certfile=self.config.server_cert_path,
            keyfile=self.config.server_key_path
        )

        # 要求客户端证书
        if self.config.verify_client_cert:
            context.verify_mode = ssl.CERT_REQUIRED
            context.load_verify_locations(self.config.ca_cert_path)

            # 检查证书吊销
            if self.config.cert_revocations:
                context.load_verify_locations(self.config.cert_revocations)

        # hostname检查
        if self.config.check_hostname:
            context.check_hostname = True

        # TLS 1.3
        context.minimum_version = ssl.TLSVersion.TLSv1_3

        # 密码套件
        context.set_ciphers(
            'TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256'
        )

        return context

    def create_client_context(self) -> ssl.SSLContext:
        """创建客户端SSL上下文"""
        context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)

        # 加载客户端证书
        context.load_cert_chain(
            certfile=self.config.server_cert_path,
            keyfile=self.config.server_key_path
        )

        # 验证服务器证书
        context.verify_mode = ssl.CERT_REQUIRED
        context.load_verify_locations(self.config.ca_cert_path)

        context.check_hostname = True
        context.minimum_version = ssl.TLSVersion.TLSv1_3

        return context

@dataclass
class CertificateInfo:
    """证书信息"""
    subject: str
    issuer: str
    serial_number: str
    not_before: str
    not_after: str
    san: list  # Subject Alternative Names

def verify_peer_certificate(ssl_socket) -> Optional[CertificateInfo]:
    """验证对等方证书"""
    cert = ssl_socket.getpeercert()
    if not cert:
        return None

    return CertificateInfo(
        subject=cert['subject'],
        issuer=cert['issuer'],
        serial_number=cert['serialNumber'],
        not_before=cert['notBefore'],
        not_after=cert['notAfter'],
        san=cert.get('subjectAltName', [])
    )
```

---

## 5. 平台安全设计

### 5.1 OpenClaw Gateway安全

#### 5.1.1 认证授权（OAuth 2.0 / JWT）

```yaml
# OpenClaw Gateway 安全配置

gateway_security:
  # OAuth 2.0 配置
  oauth2:
    enabled: true
    issuer: "https://auth.sgcc.com.cn"
    client_id: "openclaw-gateway"
    client_secret: "${OAUTH_CLIENT_SECRET}"

    # 授权类型
    grant_types:
      - "client_credentials"
      - "authorization_code"
      - "refresh_token"

    # Token 配置
    token:
      access_token_ttl: 3600  # 1小时
      refresh_token_ttl: 86400  # 24小时
      algorithm: "RS256"

  # JWT 配置
  jwt:
    enabled: true
    algorithm: "RS256"
    issuer: "https://auth.sgcc.com.cn"
    audience: "openclaw-gateway"

    # Claims
    claims:
      required:
        - "sub"
        - "iat"
        - "exp"
        - "scope"
      custom:
        - "province"
        - "agent_type"
        - "permissions"

    # 验证规则
    validation:
      verify_signature: true
      verify_exp: true
      verify_iat: true
      verify_nbf: true
      clock_skew: 30  # 秒
```

```python
# auth_service.py - 认证授权服务

from datetime import datetime, timedelta
from typing import Dict, Any, Optional, List
from dataclasses import dataclass
import jwt
from enum import Enum

class AuthResult(Enum):
    SUCCESS = "success"
    INVALID_TOKEN = "invalid_token"
    TOKEN_EXPIRED = "token_expired"
    INSUFFICIENT_PERMISSIONS = "insufficient_permissions"
    INVALID_SCOPE = "invalid_scope"

@dataclass
class AuthContext:
    """认证上下文"""
    user_id: str
    agent_id: Optional[str]
    province: str
    scopes: List[str]
    permissions: List[str]
    authenticated_at: datetime

class AuthService:
    """认证授权服务"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self.jwt_public_key = self._load_public_key()

    def verify_token(self, token: str) -> AuthResult:
        """验证Token"""
        try:
            payload = jwt.decode(
                token,
                self.jwt_public_key,
                algorithms=['RS256'],
                audience=self.config['jwt']['audience'],
                issuer=self.config['jwt']['issuer']
            )
            return AuthResult.SUCCESS

        except jwt.ExpiredSignatureError:
            return AuthResult.TOKEN_EXPIRED
        except jwt.InvalidTokenError:
            return AuthResult.INVALID_TOKEN

    def extract_auth_context(self, token: str) -> Optional[AuthContext]:
        """提取认证上下文"""
        try:
            payload = jwt.decode(
                token,
                self.jwt_public_key,
                algorithms=['RS256']
            )

            return AuthContext(
                user_id=payload['sub'],
                agent_id=payload.get('agent_id'),
                province=payload.get('province', 'unknown'),
                scopes=payload.get('scope', '').split(),
                permissions=payload.get('permissions', []),
                authenticated_at=datetime.fromtimestamp(payload['iat'])
            )

        except jwt.InvalidTokenError:
            return None

    def check_permission(self, auth_context: AuthContext,
                        required_permission: str) -> bool:
        """检查权限"""
        return required_permission in auth_context.permissions

    def check_scope(self, auth_context: AuthContext,
                   required_scope: str) -> bool:
        """检查Scope"""
        return required_scope in auth_context.scopes
```

#### 5.1.2 访问控制（RBAC）

```yaml
# RBAC 配置

rbac:
  # 角色定义
  roles:
    - name: "system_admin"
      description: "系统管理员"
      permissions:
        - "*:*"  # 所有权限
      level: 100

    - name: "security_admin"
      description: "安全管理员"
      permissions:
        - "user:manage"
        - "role:manage"
        - "audit:read"
        - "security:*"
      level: 90

    - name: "province_admin"
      description: "省级管理员"
      permissions:
        - "agent:manage:*"
        - "task:manage:*"
        - "province:*:read"
      level: 70
      scope: "province"

    - name: "operator"
      description: "运维人员"
      permissions:
        - "agent:read:*"
        - "task:read:*"
        - "task:execute:*"
      level: 50

    - name: "picoclaw_agent"
      description: "PicoClaw智能体"
      permissions:
        - "telemetry:write"
        - "alert:write"
        - "status:write"
        - "task:read:own"
      level: 30
      scope: "agent"

  # 权限定义
  permissions:
    # Agent管理
    - name: "agent:read"
      description: "读取Agent信息"
      resource: "agent"
      action: "read"

    - name: "agent:manage"
      description: "管理Agent"
      resource: "agent"
      action: "write"

    - name: "task:execute"
      description: "执行任务"
      resource: "task"
      action: "execute"

    # 数据访问
    - name: "data:read:sensitive"
      description: "读取敏感数据"
      resource: "data"
      action: "read"
      sensitivity: "high"
```

```python
# rbac_service.py - RBAC服务实现

from typing import Dict, Any, List, Optional, Set
from dataclasses import dataclass, field
from datetime import datetime
import json

@dataclass
class Role:
    """角色"""
    name: str
    description: str
    permissions: Set[str]
    level: int
    scope: Optional[str] = None

@dataclass
class Permission:
    """权限"""
    name: str
    description: str
    resource: str
    action: str
    sensitivity: str = "normal"

@dataclass
class AccessDecision:
    """访问决策"""
    allowed: bool
    reason: str
    matched_permissions: List[str] = field(default_factory=list)

class RBACService:
    """基于角色的访问控制服务"""

    def __init__(self):
        self._roles: Dict[str, Role] = {}
        self._permissions: Dict[str, Permission] = {}

    def load_roles(self, roles_config: List[Dict]) -> None:
        """加载角色配置"""
        for role_data in roles_config:
            role = Role(
                name=role_data['name'],
                description=role_data['description'],
                permissions=set(role_data['permissions']),
                level=role_data['level'],
                scope=role_data.get('scope')
            )
            self._roles[role.name] = role

    def check_permission(self, user_roles: List[str],
                        required_permission: str,
                        context: Optional[Dict] = None) -> AccessDecision:
        """检查权限"""

        # 收集所有角色权限
        all_permissions = set()
        matched_roles = []

        for role_name in user_roles:
            role = self._roles.get(role_name)
            if role:
                all_permissions.update(role.permissions)
                matched_roles.append(role.name)

        # 检查是否有所需权限
        if required_permission in all_permissions:
            return AccessDecision(
                allowed=True,
                reason="Permission granted",
                matched_permissions=[required_permission]
            )

        # 检查通配符权限
        resource_action = required_permission.split(':')
        if len(resource_action) == 2:
            wildcard = f"{resource_action[0]}:*"
            if wildcard in all_permissions:
                return AccessDecision(
                    allowed=True,
                    reason="Wildcard permission granted",
                    matched_permissions=[wildcard]
                )

            all_wildcard = "*:*"
            if all_wildcard in all_permissions:
                return AccessDecision(
                    allowed=True,
                    reason="Full access granted",
                    matched_permissions=[all_wildcard]
                )

        return AccessDecision(
            allowed=False,
            reason=f"Permission denied: {required_permission}",
            matched_permissions=[]
        )

    def check_resource_scope(self, user_roles: List[str],
                           resource_province: str,
                           user_province: str) -> bool:
        """检查资源范围"""
        for role_name in user_roles:
            role = self._roles.get(role_name)
            if role and role.scope == "province":
                # 省级管理员只能访问本省资源
                return resource_province == user_province

        # 非省级管理员可以访问所有省份
        return True
```

#### 5.1.3 会话管理

```yaml
# 会话管理配置

session_management:
  # 会话存储
  storage:
    type: "redis"
    redis:
      host: "redis.sgcc.com.cn"
      port: 6379
      db: 1
      password: "${REDIS_SESSION_PASSWORD}"
      ssl: true

  # 会话参数
  session:
    lifetime: 3600  # 1小时
    absolute_timeout: 28800  # 8小时
    cookie_name: "SGCC_SESSION"
    cookie_secure: true
    cookie_httponly: true
    cookie_samesite: "Strict"

  # 并发控制
  concurrency:
    max_sessions_per_user: 5
    max_sessions_per_agent: 3
    session_lock_enabled: true

  # 会话威胁防护
  threat_protection:
    csrf_protection: true
    clickjacking_protection: true
    session_fixation_protection: true
    session_regeneration_on_login: true

  # 异常检测
  anomaly_detection:
    ip_change_threshold: 3  # 允许IP变更次数
    user_agent_change_detection: true
    impossible_travel_detection: true
    time_based_anomaly_detection: true
```

#### 5.1.4 API安全（限流/熔断）

```yaml
# API安全配置

api_security:
  # 限流配置
  rate_limiting:
    enabled: true

    # 全局限流
    global:
      requests_per_minute: 100000
      burst_size: 1000

    # 每IP限流
    per_ip:
      requests_per_minute: 1000
      burst_size: 100

    # 每用户限流
    per_user:
      requests_per_minute: 5000
      burst_size: 500

    # 每Agent限流
    per_agent:
      requests_per_minute: 10000
      burst_size: 1000

    # 限流策略
    strategy: "token_bucket"
    retry_after: 60

  # 熔断配置
  circuit_breaker:
    enabled: true

    # 熔断规则
    rules:
      - name: "backend_service"
        failure_threshold: 50  # 失败率50%触发
        timeout_seconds: 30    # 30秒后尝试恢复
        half_open_requests: 3 # 半开状态允许3个请求
        call_timeout: 5000    # 调用超时5秒

      - name: "external_api"
        failure_threshold: 30
        timeout_seconds: 60
        half_open_requests: 1

  # API认证
  api_auth:
    require_api_key: true
    api_key_header: "X-API-Key"
    api_key_rotation_days: 90

    # 签名验证
    signature_required: true
    signature_algorithms: ["HMAC-SHA256", "SM2"]
    signature_header: "X-Signature"
    timestamp_header: "X-Timestamp"
    timestamp_tolerance: 300  # 5分钟容差
```

```python
# api_security.py - API安全服务

from typing import Dict, Any, Optional
from dataclasses import dataclass
from enum import Enum
import time
import hashlib
import hmac

class RateLimitResult(Enum):
    ALLOWED = "allowed"
    RATE_LIMITED = "rate_limited"
    BLOCKED = "blocked"

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

@dataclass
class RateLimitInfo:
    allowed: bool
    remaining: int
    reset_at: int
    retry_after: Optional[int]

class RateLimiter:
    """限流器"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self._buckets: Dict[str, Dict] = {}

    def check_rate_limit(self, key: str, limit: int,
                        window: int) -> RateLimitInfo:
        """检查限流"""
        now = int(time.time())

        if key not in self._buckets:
            self._buckets[key] = {
                'tokens': limit,
                'last_update': now
            }

        bucket = self._buckets[key]

        # 补充token
        elapsed = now - bucket['last_update']
        bucket['tokens'] = min(
            limit,
            bucket['tokens'] + elapsed * (limit / window)
        )
        bucket['last_update'] = now

        # 检查是否允许
        if bucket['tokens'] >= 1:
            bucket['tokens'] -= 1
            return RateLimitInfo(
                allowed=True,
                remaining=int(bucket['tokens']),
                reset_at=now + window
            )
        else:
            return RateLimitInfo(
                allowed=False,
                remaining=0,
                reset_at=now + window,
                retry_after=int(1 / (limit / window))
            )

class CircuitBreaker:
    """熔断器"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time: Optional[int] = None

    def call(self, func, *args, **kwargs):
        """执行调用"""
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
            else:
                raise CircuitOpenError("Circuit is open")

        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise

    def _should_attempt_reset(self) -> bool:
        """检查是否应该尝试恢复"""
        if not self.last_failure_time:
            return True

        timeout = self.config['timeout_seconds']
        return int(time.time()) - self.last_failure_time >= timeout

    def _on_success(self):
        """成功回调"""
        self.failure_count = 0
        self.state = CircuitState.CLOSED

    def _on_failure(self):
        """失败回调"""
        self.failure_count += 1
        self.last_failure_time = int(time.time())

        threshold = self.config['failure_threshold']
        if self.failure_count >= threshold:
            self.state = CircuitState.OPEN

class SignatureValidator:
    """签名验证器"""

    def __init__(self, secret_key: str):
        self.secret_key = secret_key

    def generate_signature(self, data: str, timestamp: str) -> str:
        """生成签名"""
        message = f"{timestamp}:{data}"
        signature = hmac.new(
            self.secret_key.encode(),
            message.encode(),
            hashlib.sha256
        ).hexdigest()
        return signature

    def verify_signature(self, data: str, timestamp: str,
                       signature: str) -> bool:
        """验证签名"""
        # 检查时间戳容差
        ts_int = int(timestamp)
        now = int(time.time())
        tolerance = 300  # 5分钟

        if abs(now - ts_int) > tolerance:
            return False

        expected = self.generate_signature(data, timestamp)
        return hmac.compare_digest(expected, signature)
```

### 5.2 PicoClaw Agent安全

#### 5.2.1 设备认证

```yaml
# PicoClaw 设备认证配置

device_authentication:
  # 认证方式
  auth_method: "certificate + jwt"

  # 证书认证
  certificate:
    enabled: true
    cert_type: "X.509"
    cert_storage: "TPM 2.0"
    cert_path: "/etc/picoclaw/certs/device.crt"
    key_path: "/etc/picoclaw/certs/device.key"

    # 证书生命周期
    cert_validity_days: 365
    auto_renewal: true
    renewal_threshold_days: 30

  # JWT认证
  jwt:
    enabled: true
    issuer: "https://auth.sgcc.com.cn"
    audience: "openclaw-gateway"
    token_ttl: 3600  # 1小时

  # 设备注册
  registration:
    enabled: true
    require_approval: true
    first_auth_grace_period: 300  # 5分钟

  # 认证失败处理
  failure_handling:
    max_attempts: 5
    lockout_duration: 1800  # 30分钟
    progressive_lockout: true
```

```python
# device_auth.py - 设备认证实现

from typing import Dict, Any, Optional
from dataclasses import dataclass
from datetime import datetime, timedelta
import jwt
import hashlib

@dataclass
class DeviceCredential:
    """设备凭证"""
    device_id: str
    certificate_sn: str
    public_key: str
    registered_at: datetime
    last_auth_at: Optional[datetime]
    status: str  # active, suspended, revoked

class DeviceAuthenticator:
    """设备认证器"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self._device_registry: Dict[str, DeviceCredential] = {}
        self._failed_attempts: Dict[str, int] = {}
        self._lockout_until: Dict[str, datetime] = {}

    def authenticate_device(self, device_id: str,
                          certificate: str,
                          signature: str,
                          challenge: str) -> Optional[str]:
        """设备认证"""

        # 检查是否被锁定
        if self._is_locked(device_id):
            return None

        # 验证证书
        if not self._verify_certificate(device_id, certificate):
            self._record_failure(device_id)
            return None

        # 验证签名
        if not self._verify_signature(device_id, signature, challenge):
            self._record_failure(device_id)
            return None

        # 生成JWT token
        token = self._generate_jwt(device_id)

        # 更新认证时间
        self._update_auth_time(device_id)

        # 重置失败计数
        self._reset_failures(device_id)

        return token

    def _is_locked(self, device_id: str) -> bool:
        """检查是否被锁定"""
        if device_id not in self._lockout_until:
            return False

        if datetime.now() < self._lockout_until[device_id]:
            return True

        # 锁定已过期
        del self._lockout_until[device_id]
        return False

    def _record_failure(self, device_id: str) -> None:
        """记录认证失败"""
        attempts = self._failed_attempts.get(device_id, 0) + 1
        self._failed_attempts[device_id] = attempts

        max_attempts = self.config['failure_handling']['max_attempts']
        if attempts >= max_attempts:
            lockout_duration = self.config['failure_handling']['lockout_duration']
            self._lockout_until[device_id] = datetime.now() + timedelta(
                seconds=lockout_duration
            )

    def _verify_certificate(self, device_id: str, certificate: str) -> bool:
        """验证设备证书"""
        # 实际实现应调用PKI验证
        device = self._device_registry.get(device_id)
        if not device:
            return False

        # 验证证书序列号
        cert_sn = self._extract_certificate_sn(certificate)
        return cert_sn == device.certificate_sn

    def _verify_signature(self, device_id: str, signature: str,
                         challenge: str) -> bool:
        """验证设备签名"""
        # 使用设备公钥验证签名
        device = self._device_registry.get(device_id)
        if not device:
            return False

        # 实际实现应使用SM2/RSA验证
        expected = hashlib.sha256(
            f"{device_id}:{challenge}".encode()
        ).hexdigest()

        return signature == expected

    def _generate_jwt(self, device_id: str) -> str:
        """生成JWT"""
        now = datetime.now()
        payload = {
            'sub': device_id,
            'iat': now,
            'exp': now + timedelta(hours=1),
            'type': 'device_token',
            'province': self._get_device_province(device_id)
        }

        return jwt.encode(
            payload,
            self.config['jwt']['signing_key'],
            algorithm='RS256'
        )
```

#### 5.2.2 固件签名验证

```yaml
# 固件签名验证配置

firmware_security:
  # 签名验证
  signature_verification:
    enabled: true
    required: true

    # 签名算法
    algorithms:
      - "SM2withSM3"
      - "RSA-4096-SHA256"
      - "ECDSA-SHA384"

    # 签名证书
    signing_cert:
      ca_cert: "/etc/picoclaw/certs/firmware-ca.crt"
      intermediate_cert: "/etc/picoclaw/certs/firmware-intermediate.crt"

    # 验签策略
    verification_policy:
      verify_chain: true
      verify_timestamp: true
      verify_against_approved_list: true

  # 安全启动
  secure_boot:
    enabled: true
    boot_chain:
      - "BL0 (ROM Bootloader)"
      - "BL1 (Flash Loader)"
      - "BL2 (Trusted Boot)"
      - "Firmware"

    # 信任锚
    trust_anchors:
      - type: "RSA 4096"
        public_key_hash: "${ROOT_KEY_HASH}"

  # 固件完整性
  integrity:
    hash_algorithm: "SM3"
    stored_hash_location: "RPMB / OTP"
```

```python
# firmware_verification.py - 固件签名验证

from typing import Dict, Any, Optional, List
from dataclasses import dataclass
import hashlib

@dataclass
class FirmwareInfo:
    """固件信息"""
    version: str
    device_type: str
    build_timestamp: int
    signature: str
    signer: str

class FirmwareVerifier:
    """固件签名验证器"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self.approved_signers = self._load_approved_signers()

    def verify_firmware(self, firmware_data: bytes,
                       firmware_info: FirmwareInfo) -> bool:
        """验证固件"""

        # 1. 验证签名
        if not self._verify_signature(firmware_data, firmware_info):
            return False

        # 2. 验证签名者授权
        if not self._verify_signer_authorized(firmware_info.signer):
            return False

        # 3. 验证固件哈希
        if not self._verify_firmware_hash(firmware_data, firmware_info):
            return False

        # 4. 验证版本兼容性
        if not self._verify_version_compatible(firmware_info):
            return False

        return True

    def _verify_signature(self, firmware_data: bytes,
                        firmware_info: FirmwareInfo) -> bool:
        """验证签名"""
        # 计算固件哈希
        firmware_hash = self._compute_firmware_hash(firmware_data)

        # 验证签名
        # 实际实现应调用SM2或RSA验签
        return True

    def _verify_signer_authorized(self, signer: str) -> bool:
        """验证签名者授权"""
        return signer in self.approved_signers

    def _verify_firmware_hash(self, firmware_data: bytes,
                            firmware_info: FirmwareInfo) -> bool:
        """验证固件哈希"""
        expected_hash = firmware_info.signature
        actual_hash = hashlib.sha256(firmware_data).hexdigest()
        return actual_hash == expected_hash

    def _compute_firmware_hash(self, data: bytes) -> str:
        """计算固件哈希"""
        return hashlib.sha256(data).hexdigest()

    def _verify_version_compatible(self, firmware_info: FirmwareInfo) -> bool:
        """验证版本兼容性"""
        # 检查固件版本是否在允许范围内
        return True
```

#### 5.2.3 安全启动

```yaml
# 安全启动配置

secure_boot:
  enabled: true

  # 启动阶段
  boot_stages:
    - name: "ROM Bootloader"
      trust_level: 0
      immutable: true
      hash_verification: true

    - name: "Flash Loader"
      trust_level: 1
      signature_required: true
      rollback_protection: true

    - name: "Trusted OS"
      trust_level: 2
      measured_boot: true
      attestation: true

    - name: "PicoClaw Firmware"
      trust_level: 3
      signature_required: true
      integrity_checked: true

  # 信任锚
  trust_anchors:
    - name: "root_of_trust"
      type: "SHA256"
      value: "${ROOT_KEY_HASH}"
      location: "SoC eFuse"

  # 测量和证明
  measurement:
    event_log: true
    event_log_location: "RPMB"
    remote_attestation: true
    attestation_service: "https://attestation.sgcc.com.cn"
```

---

## 6. 数据安全设计

### 6.1 数据分类分级

#### 6.1.1 数据分类分级标准

```yaml
# 数据分类分级配置

data_classification:
  # 分类维度
  categories:
    - name: "业务数据"
      description: "与电网业务相关的数据"
      examples:
        - "SCADA遥测数据"
        - "设备台账"
        - "检修记录"

    - name: "用户数据"
      description: "用户相关信息"
      examples:
        - "客户档案"
        - "95598工单"
        - "缴费记录"

    - name: "系统数据"
      description: "系统运行数据"
      examples:
        - "Agent状态"
        - "任务记录"
        - "审计日志"

    - name: "密钥数据"
      description: "密钥和凭证"
      examples:
        - "私钥"
        - "会话Token"
        - "API密钥"

  # 分级标准
  levels:
    - name: "公开"
      level: 1
      color: "green"
      protection: "无特殊要求"

    - name: "内部"
      level: 2
      color: "blue"
      protection: "防止未授权泄露"

    - name: "敏感"
      level: 3
      color: "yellow"
      protection: "严格访问控制"

    - name: "机密"
      level: 4
      color: "orange"
      protection: "加密存储,严格审计"

    - name: "绝密"
      level: 5
      color: "red"
      protection: "最高级别保护"
```

#### 6.1.2 数据分级映射

| 数据类型 | 示例 | 级别 | 保护要求 |
|---------|------|------|---------|
| 公开信息 | 停电公告 | 公开 | 无 |
| 内部数据 | 组织架构 | 内部 | 访问控制 |
| 业务数据 | 实时遥测 | 敏感 | 加密+审计 |
| 用户数据 | 客户档案 | 机密 | 加密+脱敏+审计 |
| 密钥数据 | 私钥/Token | 绝密 | HSM+多重保护 |
| 控制指令 | 调度命令 | 绝密 | 加密+验签+审计 |

### 6.2 敏感数据加密存储

```yaml
# 数据加密配置

data_encryption:
  # 存储加密
  at_rest:
    enabled: true

    # 数据库加密
    database:
      engine: "openGauss 6.0"
      transparent_encryption: true
      encryption_algorithm: "SM4-GCM"

      # 列级加密
      column_encryption:
        - table: "customer_info"
          columns: ["id_card", "phone", "address"]
          algorithm: "SM4"

        - table: "agent_credentials"
          columns: ["secret_key", "private_key"]
          algorithm: "SM2"

    # 文件加密
    file:
      algorithm: "SM4-GCM"
      key_derivation: "SM3-KDF"

    # 磁盘加密
    disk:
      type: "LUKS"
      algorithm: "SM4-XTS"
      key_file: "/etc/luks/keyfile"

  # 密钥管理
  key_management:
    kms_type: "KMC"
    kms_endpoint: "https://kmc.sgcc.com.cn"
    master_key_id: "mk-sgcc-master-001"

    # 密钥轮换
    rotation:
      enabled: true
      data_encryption_key_rotation_days: 90
      master_key_rotation_days: 365
```

### 6.3 数据脱敏方案

```yaml
# 数据脱敏配置

data_masking:
  enabled: true

  # 脱敏规则
  rules:
    # 身份信息
    - name: "身份证号"
      field_type: "id_card"
      pattern: "^(\d{6})\d{8}(\d{4})$"
      mask_format: "$1**********$2"

    - name: "手机号"
      field_type: "phone"
      pattern: "^(\d{3})\d{4}(\d{4})$"
      mask_format: "$1****$2"

    # 账户信息
    - name: "银行账号"
      field_type: "bank_account"
      pattern: "^\d{16}(\d{4})$"
      mask_format: "****$1"

    # 地址信息
    - name: "家庭地址"
      field_type: "address"
      mask_type: "partial"
      preserve_length: true

    # 电力数据
    - name: "用电地址"
      field_type: "electricity_address"
      mask_type: "hash"
      hash_algorithm: "SM3"

  # 脱敏场景
  scenarios:
    - name: "客服查询"
      rules:
        - "身份证号: full_mask"
        - "手机号: partial_mask"
        - "地址: partial_mask"

    - name: "数据统计"
      rules:
        - "身份证号: hash"
        - "手机号: hash"
        - "客户名: pseudonymize"

    - name: "运维审计"
      rules:
        - "全部显示"
        - "记录完整审计"
```

### 6.4 数据生命周期管理

```yaml
# 数据生命周期配置

data_lifecycle:
  # 阶段定义
  stages:
    - name: "采集"
      phase: "creation"
      duration: "实时"
      operations:
        - "加密传输"
        - "完整性校验"

    - name: "存储"
      phase: "storage"
      operations:
        - "分类分级标记"
        - "加密存储"
        - "访问控制"

    - name: "使用"
      phase: "processing"
      operations:
        - "脱敏处理"
        - "访问审计"
        - "输出控制"

    - name: "归档"
      phase: "archival"
      duration: "根据数据类型"
      operations:
        - "格式转换"
        - "降级加密"
        - "索引保留"

    - name: "销毁"
      phase: "disposal"
      operations:
        - "数据覆写"
        - "物理销毁"
        - "销毁证明"

  # 保留期策略
  retention:
    # SCADA数据
    scada_telemetry:
      hot_storage: "30天"
      warm_storage: "1年"
      cold_archive: "7年"
      disposal: "焚毁"

    # 审计日志
    audit_logs:
      hot_storage: "90天"
      warm_storage: "1年"
      cold_archive: "10年"
      disposal: "焚毁"

    # 用户数据
    customer_data:
      hot_storage: "永久"
      warm_storage: "永久"
      cold_archive: "永久"
      disposal: "用户请求删除"

  # 数据销毁
  disposal:
    methods:
      - name: "覆写"
        standard: "DoD 5220.22-M"
        passes: 7

      - name: "加密擦除"
        algorithm: "AES-256"
        key_destruction: "HSM"

    verification:
      certificate: true
      audit_trail: true
```

### 6.5 GDPR/数据本地化要求

```yaml
# 合规配置

compliance:
  # 数据本地化
  data_localization:
    enabled: true
    requirement: "数据不出省"

    # 数据驻留要求
    residency_rules:
      - data_type: "SCADA数据"
        must_reside_in: "省级数据中心"
        can_cross_border: false

      - data_type: "用户个人信息"
        must_reside_in: "国内"
        can_cross_border: false

      - data_type: "营销数据"
        must_reside_in: "国内"
        can_cross_border: false

  # 隐私保护 (类GDPR)
  privacy:
    # 知情权
    right_to_inform:
      enabled: true
      notice_required: true

    # 访问权
    right_to_access:
      enabled: true
      response_time: "30天"

    # 删除权
    right_to_erasure:
      enabled: true
      conditions:
        - "用户撤回同意"
        - "目的已实现"
        - "合法利益消除"

    # 数据可携权
    right_to_portability:
      enabled: true
      format: "JSON"
```

---

## 7. 应用安全设计

### 7.1 消息验签

```yaml
# 消息验签配置

message_signature:
  # 签名算法
  algorithms:
    primary: "SM2withSM3"
    fallback: "RSA-4096-SHA256"
    ecdsa: "ECDSA-SHA384"

  # 签名范围
  sign_scope:
    # 必须签名
    required:
      - "COMMAND_EXECUTE"
      - "TASK_REQUEST"
      - "CONFIG_UPDATE"
      - "FIRMWARE_UPGRADE"

    # 可选签名
    optional:
      - "STATUS_REPORT"
      - "TELEMETRY"
      - "ALERT_NOTIFY"

  # 验签策略
  verification_policy:
    reject_unsigned: true  # 拒绝无签名消息
    reject_invalid: true    # 拒绝无效签名
    log_unsigned: true     # 记录无签名消息
    timestamp_tolerance: 300  # 5分钟时间容差
```

```python
# message_signature.py - 消息签名验证

from typing import Dict, Any, Optional
from dataclasses import dataclass
from datetime import datetime
import hashlib
import json

@dataclass
class SignatureInfo:
    """签名信息"""
    algorithm: str
    signature: str
    timestamp: int
    signer_id: str
    sequence_number: int

class MessageSignatureService:
    """消息签名服务"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self._sequence_numbers: Dict[str, int] = {}

    def sign_message(self, message: Dict[str, Any],
                    private_key: str) -> Dict[str, Any]:
        """签名消息"""
        # 添加签名信息
        signature_info = SignatureInfo(
            algorithm="SM2withSM3",
            signature=self._compute_signature(message, private_key),
            timestamp=int(datetime.now().timestamp()),
            signer_id=message.get('source', {}).get('agent_id', 'unknown'),
            sequence_number=self._get_next_sequence(message.get('source', {}).get('agent_id'))
        )

        # 将签名信息添加到消息
        message['signature'] = {
            'algorithm': signature_info.algorithm,
            'signature': signature_info.signature,
            'timestamp': signature_info.timestamp,
            'signer_id': signature_info.signer_id,
            'sequence_number': signature_info.sequence_number
        }

        return message

    def verify_message(self, message: Dict[str, Any],
                     public_key: str) -> bool:
        """验证消息签名"""
        signature_info = message.get('signature')
        if not signature_info:
            return not self.config['verification_policy']['reject_unsigned']

        # 验证时间戳
        if not self._verify_timestamp(signature_info['timestamp']):
            return False

        # 验证序列号
        if not self._verify_sequence(signature_info):
            return False

        # 验证签名
        return self._verify_signature(message, public_key, signature_info)

    def _compute_signature(self, message: Dict, private_key: str) -> str:
        """计算签名"""
        # 构建签名内容
        sign_content = self._build_sign_content(message)

        # 使用SM2计算签名
        # 实际实现应调用gmssl库
        hash_value = hashlib.sm3(sign_content.encode())
        signature = self._sm2_sign(hash_value, private_key)

        return signature

    def _build_sign_content(self, message: Dict) -> str:
        """构建签名内容"""
        # 排除signature字段本身
        content = {k: v for k, v in message.items() if k != 'signature'}
        return json.dumps(content, sort_keys=True, default=str)

    def _verify_timestamp(self, timestamp: int) -> bool:
        """验证时间戳"""
        now = int(datetime.now().timestamp())
        tolerance = self.config['verification_policy']['timestamp_tolerance']
        return abs(now - timestamp) <= tolerance

    def _verify_sequence(self, signature_info: Dict) -> bool:
        """验证序列号 (防重放)"""
        signer_id = signature_info['signer_id']
        current_seq = signature_info['sequence_number']

        if signer_id in self._sequence_numbers:
            last_seq = self._sequence_numbers[signer_id]
            if current_seq <= last_seq:
                return False  # 序列号不递增,可能是重放攻击

        self._sequence_numbers[signer_id] = current_seq
        return True

    def _get_next_sequence(self, agent_id: str) -> int:
        """获取下一序列号"""
        if agent_id not in self._sequence_numbers:
            self._sequence_numbers[agent_id] = 0
        return self._sequence_numbers[agent_id] + 1
```

### 7.2 指令防重放

```yaml
# 防重放配置

anti_replay:
  enabled: true

  # 序列号机制
  sequence:
    window_size: 1000  # 窗口大小
    max_gap: 100       # 最大允许间隔

  # 时间戳机制
  timestamp:
    enabled: true
    tolerance_seconds: 300  # 5分钟

  # Nonce机制
  nonce:
    enabled: true
    cache_size: 100000
    ttl_seconds: 600

  # 重放检测
  replay_detection:
    action: "reject"
    log_level: "WARNING"
    alert_on_repeat: true
    alert_threshold: 5  # 5次重复后告警
```

```python
# anti_replay.py - 防重放攻击

from typing import Dict, Any, Optional, Set
from datetime import datetime, timedelta
from dataclasses import dataclass
import threading

@dataclass
class ReplayCheckResult:
    """重放检查结果"""
    allowed: bool
    reason: str
    details: Optional[Dict] = None

class AntiReplayService:
    """防重放服务"""

    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self._sequence_cache: Dict[str, int] = {}
        self._nonce_cache: Dict[str, datetime] = {}
        self._lock = threading.Lock()

        # 滑动窗口
        self._sequence_windows: Dict[str, Set[int]] = {}

    def check_message(self, message: Dict[str, Any]) -> ReplayCheckResult:
        """检查消息是否为重放"""

        source = message.get('source', {})
        agent_id = source.get('agent_id', 'unknown')

        # 1. 检查序列号
        if self.config.get('sequence', {}).get('enabled'):
            result = self._check_sequence(message, agent_id)
            if not result.allowed:
                return result

        # 2. 检查时间戳
        if self.config.get('timestamp', {}).get('enabled'):
            result = self._check_timestamp(message)
            if not result.allowed:
                return result

        # 3. 检查Nonce
        if self.config.get('nonce', {}).get('enabled'):
            result = self._check_nonce(message)
            if not result.allowed:
                return result

        return ReplayCheckResult(allowed=True, reason="Message is valid")

    def _check_sequence(self, message: Dict, agent_id: str) -> ReplayCheckResult:
        """检查序列号"""
        header = message.get('header', {})
        sequence = header.get('sequence_number')

        if not sequence:
            return ReplayCheckResult(
                allowed=False,
                reason="Missing sequence number"
            )

        with self._lock:
            if agent_id not in self._sequence_cache:
                self._sequence_cache[agent_id] = 0
                self._sequence_windows[agent_id] = set()

            last_sequence = self._sequence_cache[agent_id]

            # 检查是否在窗口内
            window_size = self.config['sequence'].get('window_size', 1000)

            # 序列号必须递增
            if sequence <= last_sequence:
                return ReplayCheckResult(
                    allowed=False,
                    reason="Sequence number not递增",
                    details={'last': last_sequence, 'current': sequence}
                )

            # 更新窗口
            self._sequence_windows[agent_id].add(sequence)
            if len(self._sequence_windows[agent_id]) > window_size:
                # 清理旧序列号
                min_seq = min(self._sequence_windows[agent_id])
                self._sequence_windows[agent_id].discard(min_seq)

            self._sequence_cache[agent_id] = sequence

        return ReplayCheckResult(allowed=True, reason="Sequence valid")

    def _check_timestamp(self, message: Dict) -> ReplayCheckResult:
        """检查时间戳"""
        header = message.get('header', {})
        timestamp = header.get('timestamp')

        if not timestamp:
            return ReplayCheckResult(
                allowed=False,
                reason="Missing timestamp"
            )

        now = int(datetime.now().timestamp())
        tolerance = self.config['timestamp'].get('tolerance_seconds', 300)

        if abs(now - timestamp) > tolerance:
            return ReplayCheckResult(
                allowed=False,
                reason="Timestamp out of tolerance",
                details={'tolerance': tolerance, 'diff': abs(now - timestamp)}
            )

        return ReplayCheckResult(allowed=True, reason="Timestamp valid")

    def _check_nonce(self, message: Dict) -> ReplayCheckResult:
        """检查Nonce"""
        header = message.get('header', {})
        nonce = header.get('nonce')

        if not nonce:
            return ReplayCheckResult(
                allowed=False,
                reason="Missing nonce"
            )

        with self._lock:
            # 清理过期nonce
            now = datetime.now()
            ttl = timedelta(seconds=self.config['nonce'].get('ttl_seconds', 600))

            expired = [
                n for n, t in self._nonce_cache.items()
                if now - t > ttl
            ]
            for n in expired:
                del self._nonce_cache[n]

            # 检查nonce是否已使用
            if nonce in self._nonce_cache:
                return ReplayCheckResult(
                    allowed=False,
                    reason="Nonce already used (replay attack)"
                )

            # 缓存nonce
            self._nonce_cache[nonce] = now

            # 限制缓存大小
            cache_size = self.config['nonce'].get('cache_size', 100000)
            if len(self._nonce_cache) > cache_size:
                # 清理最老的
                oldest = min(self._nonce_cache.items(), key=lambda x: x[1])
                del self._nonce_cache[oldest[0]]

        return ReplayCheckResult(allowed=True, reason="Nonce valid")
```

### 7.3 异常行为检测

```yaml
# 异常行为检测配置

anomaly_detection:
  enabled: true

  # 检测规则
  rules:
    # 流量异常
    - name: "流量突增"
      type: "rate_anomaly"
      condition: "requests_per_minute > 10 * baseline"
      severity: "HIGH"

    - name: "异常时间访问"
      type: "time_anomaly"
      condition: "hour < 2 OR hour > 5"
      severity: "MEDIUM"

    # 行为异常
    - name: "高频错误登录"
      type: "auth_anomaly"
      condition: "failed_auth > 10 in 5min"
      severity: "HIGH"

    - name: "异常命令序列"
      type: "command_anomaly"
      condition: "unusual_command_pattern"
      severity: "CRITICAL"

    - name: "数据批量下载"
      type: "data_anomaly"
      condition: "download_size > 100MB in 1min"
      severity: "HIGH"

    - name: "端口扫描行为"
      type: "scan_anomaly"
      condition: "port_connect_attempts > 50 in 1min"
      severity: "HIGH"

  # 机器学习模型
  ml_models:
    - name: "时序异常检测"
      type: "isolation_forest"
      features:
        - "request_count"
        - "error_rate"
        - "response_time"
        - "data_volume"
      update_interval: "1小时"

    - name: "用户行为分析"
      type: "behavioral_profile"
      baseline_window: "7天"
      deviation_threshold: "3σ"

  # 响应动作
  response:
    alert:
      enabled: true
      channels: ["soc", "dingtalk", "email"]

    block:
      enabled: true
      duration_seconds: 300

    capture:
      enabled: true
      capture_full_session: true
```

### 7.4 安全审计日志

```yaml
# 安全审计配置

security_audit:
  enabled: true

  # 审计范围
  scope:
    # 必须审计
    required:
      - "authentication"
      - "authorization"
      - "data_access"
      - "data_modification"
      - "configuration_change"
      - "security_event"

    # 记录内容
    capture:
      - "user_id"
      - "session_id"
      - "source_ip"
      - "action"
      - "resource"
      - "result"
      - "timestamp"
      - "request_context"

  # 审计存储
  storage:
    destination: "elasticsearch"
    index_prefix: "sgcc-audit"
    retention_days: 1825  # 5年

    # 传输安全
    transport:
      protocol: "TLS"
      batch_size: 100
      flush_interval: 5

  # 审计保护
  protection:
    # 防篡改
    tamper_proof:
      enabled: true
      hash_chain: true
      algorithm: "SM3"

    # 可用性
    availability:
      local_cache: true
      cache_size: "10000"
      failover: true

  # 审计合规
  compliance:
    standard: "等保2.0三级"
    sox_compliant: false
    gdpr_compliant: true
```

---

## 8. 密钥管理设计

### 8.1 国密密钥体系

```yaml
# 国密密钥体系配置

national_key_system:
  # 密钥类型
  key_types:
    - name: "SM2签名密钥"
      usage: "数字签名"
      length: 256
      algorithm: "SM2"

    - name: "SM2加密密钥"
      usage: "密钥交换"
      length: 256
      algorithm: "SM2"

    - name: "SM3哈希密钥"
      usage: "消息认证"
      length: 256
      algorithm: "SM3"

    - name: "SM4数据加密密钥"
      usage: "数据加密"
      length: 128
      algorithm: "SM4"

    - name: "SM9密钥"
      usage: "身份认证"
      length: 256
      algorithm: "SM9"

  # 密钥层次结构
  key_hierarchy:
    - level: 1
      name: "主密钥 (Master Key)"
      usage: "加密下层密钥"
      storage: "HSM"
      lifetime: "10年"

    - level: 2
      name: "密钥加密密钥 (KEK)"
      usage: "加密数据密钥"
      storage: "HSM"
      lifetime: "1年"

    - level: 3
      name: "数据加密密钥 (DEK)"
      usage: "加密业务数据"
      storage: "软件/HSM"
      lifetime: "90天"
```

### 8.2 KMC密钥管理中心

```yaml
# KMC配置

kmc:
  enabled: true

  # KMC服务
  service:
    host: "kmc.sgcc.com.cn"
    port: 8443
    protocol: "gRPC+TLS"
    replicas: 3

  # 密钥生命周期
  lifecycle:
    master_key_rotation: 365  # 天
    kek_rotation: 90           # 天
    dek_rotation: 90           # 天

    # 自动轮换
    auto_rotation:
      enabled: true
      threshold_days: 7  # 提前7天开始轮换

  # 密钥分发
  distribution:
    protocol: "SM4 encrypted"
    channel: "dedicated network"
    verification: "MAC + signature"

  # 密钥备份
  backup:
    enabled: true
    method: "M-of-N (3-of-5)"
    storage: "异地HSM"
    recovery_time: "< 4小时"
```

### 8.3 密钥轮换策略

```yaml
# 密钥轮换策略配置

key_rotation:
  # 轮换规则
  rules:
    - key_type: "master_key"
      rotation_days: 365
      grace_period_days: 30
      rotation_method: "同步双活"

    - key_type: "kek"
      rotation_days: 90
      grace_period_days: 7
      rotation_method: "渐进式"

    - key_type: "dek"
      rotation_days: 90
      grace_period_days: 7
      rotation_method: "即时"

    - key_type: "session_key"
      rotation_hours: 24
      rotation_method: "按需"

  # 轮换过程
  process:
    # 准备阶段
    pre_rotation:
      - "生成新密钥"
      - "分发到备用位置"
      - "验证新密钥"

    # 执行阶段
    execution:
      - "激活新密钥"
      - "保持旧密钥可用"
      - "验证加密操作"

    # 完成阶段
    post_rotation:
      - "撤销旧密钥"
      - "安全删除旧密钥"
      - "更新审计记录"
```

### 8.4 HSM硬件安全模块

```yaml
# HSM配置

hsm:
  enabled: true
  type: "PKCS#11"

  # HSM设备
  devices:
    - name: "HSM-Primary"
      location: "主数据中心"
      model: "Thales Luna Network HSM"
      slots: 10

    - name: "HSM-Backup"
      location: "灾备中心"
      model: "Thales Luna Network HSM"
      slots: 10

  # 密钥存储
  key_storage:
    # 存储区域
    partitions:
      - name: "RootCA"
        keys: ["root_ca_key"]
        access: "admin_only"

      - name: "SigningCA"
        keys: ["signing_ca_key"]
        access: "ca_service"

      - name: "Application"
        keys: ["app_master_key", "kms_key"]
        access: "application_service"

  # 访问控制
  access_control:
    authentication: "双因素"
    session_timeout: 300  # 秒
    max_sessions: 100

  # 高可用
  ha:
    enabled: true
    replication: "同步"
    failover: "自动"
    failover_time: "< 1秒"
```

---

## 9. 安全监控与响应

### 9.1 SOC安全运营中心

```yaml
# SOC配置

soc:
  enabled: true

  # SOC架构
  architecture:
    # 数据采集层
    collection:
      - name: "日志采集"
        agent: "Filebeat/Logstash"
        count: 100

      - name: "流量采集"
        agent: "Zeek/Suricata"
        count: 20

      - name: "主机采集"
        agent: "Wazuh/OSSEC"
        count: 1000

    # 分析层
    analysis:
      - name: "SIEM"
        type: "Elastic SIEM"
        capacity: "100K events/sec"

      - name: "威胁情报"
        type: "MISP"
        integration: "国网TI平台"

      - name: "行为分析"
        type: "UEBA"
        models: ["anomaly_detection", "behavioral_profile"]

    # 响应层
    response:
      - name: "SOAR"
        type: "Splunk SOAR"
        playbooks: 50

      - name: "工单系统"
        type: "ServiceNow"
        integration: true

  # 运营时间
  operations:
    mode: "24x7"
    team_size: "10人"
    shifts: 3
    on_call: true
```

### 9.2 威胁检测规则

```yaml
# 威胁检测规则

threat_detection:
  # 规则类别
  rule_categories:
    - name: "认证威胁"
      severity: "HIGH"
      rules:
        - name: "暴力破解"
          condition: "failed_login > 5 in 1min"
          action: ["block_ip", "alert"]

        - name: "凭证填充"
          condition: "multi_account_same_ip"
          action: ["alert", "capture"]

        - name: "异常登录"
          condition: "login_from_new_location"
          action: ["alert", "require_mfa"]

    - name: "网络威胁"
      severity: "HIGH"
      rules:
        - name: "端口扫描"
          condition: "port_connect > 50 in 1min"
          action: ["block_ip", "alert"]

        - name: "DDoS攻击"
          condition: "requests > 10000 in 1min"
          action: ["rate_limit", "alert"]

        - name: "恶意软件通信"
          condition: "c2_communication_signature"
          action: ["block", "alert", "isolate"]

    - name: "数据威胁"
      severity: "CRITICAL"
      rules:
        - name: "数据批量导出"
          condition: "download > 1GB in 10min"
          action: ["alert", "block"]

        - name: "未授权数据访问"
          condition: "access_outside_permissions"
          action: ["block", "alert", "audit"]

    - name: "SCADA威胁"
      severity: "CRITICAL"
      rules:
        - name: "异常控制指令"
          condition: "command_outside_baseline"
          action: ["block", "alert", "capture"]

        - name: "协议异常"
          condition: "iec104_anomaly"
          action: ["alert"]

        - name: "设备失联"
          condition: "device_offline > 30min"
          action: ["alert"]
```

### 9.3 应急响应流程

```yaml
# 应急响应流程配置

incident_response:
  # 响应阶段
  phases:
    - name: "准备"
      activities:
        - "建立响应团队"
        - "制定响应预案"
        - "演练和培训"

    - name: "检测"
      activities:
        - "安全监控"
        - "告警分析"
        - "事件确认"

    - name: "遏制"
      activities:
        - "隔离受感染系统"
        - "阻断攻击路径"
        - "保护证据"

    - name: "根除"
      activities:
        - "清除恶意软件"
        - "修复漏洞"
        - "加强防御"

    - name: "恢复"
      activities:
        - "系统恢复"
        - "数据恢复"
        - "业务恢复"

    - name: "总结"
      activities:
        - "事件复盘"
        - "经验教训"
        - "更新预案"

  # 事件分级
  severity_levels:
    - name: "紧急"
      level: 1
      response_time: "15分钟"
      escalation: "立即上报"
      examples: ["大规模数据泄露", "核心系统瘫痪"]

    - name: "严重"
      level: 2
      response_time: "1小时"
      escalation: "4小时上报"
      examples: ["重要系统入侵", "敏感数据泄露"]

    - name: "中等"
      level: 3
      response_time: "4小时"
      escalation: "24小时上报"
      examples: ["普通安全事件", "可疑行为"]

    - name: "低"
      level: 4
      response_time: "24小时"
      escalation: "周报"
      examples: ["轻微违规", "日志异常"]

  # 沟通计划
  communication:
    - name: "内部通报"
      stakeholders: ["安全团队", "IT运维", "管理层"]
      template: "incident_template_v1"

    - name: "外部通报"
      stakeholders: ["监管机构", "受影响用户"]
      template: "breach_notification_template"
```

### 9.4 安全事件处置

```yaml
# 安全事件处置配置

security_incident_handling:
  # 事件类型定义
  incident_types:
    - type: "数据泄露"
      category: "数据安全"
      severity: "CRITICAL"
      playbook: "data_breach_response"

    - type: "恶意软件感染"
      category: "恶意软件"
      severity: "HIGH"
      playbook: "malware_response"

    - type: "未授权访问"
      category: "访问控制"
      severity: "HIGH"
      playbook: "unauthorized_access_response"

    - type: "DDoS攻击"
      category: "网络攻击"
      severity: "HIGH"
      playbook: "ddos_response"

    - type: "内部威胁"
      category: "内部安全"
      severity: "CRITICAL"
      playbook: "insider_threat_response"

  # 处置流程
  procedures:
    data_breach_response:
      steps:
        - "确认泄露范围"
        - "遏制数据外泄"
        - "评估影响"
        - "通知相关方"
        - "收集证据"
        - "修复漏洞"
        - "恢复系统"
        - "总结报告"

    malware_response:
      steps:
        - "隔离受感染主机"
        - "收集恶意软件样本"
        - "分析恶意行为"
        - "清除恶意软件"
        - "恢复系统"
        - "加强防护"
```

---

## 10. 安全部署方案

### 10.1 安全组件清单

| 组件类别 | 组件名称 | 版本 | 功能说明 | 部署位置 |
|---------|---------|------|---------|---------|
| 身份认证 | OpenIAM | 5.0 | 统一身份认证 | Management |
| 密钥管理 | KMC | 3.0 | 密钥生命周期管理 | Management |
| 证书管理 | EJBCA | 7.8 | 证书颁发管理 | Management |
| 硬件安全 | Thales Luna HSM | 7.4 | 密钥硬件存储 | Management |
| 防火墙 | iptables/nftables | - | 网络访问控制 | All Zones |
| IDS/IPS | Suricata | 7.0 | 入侵检测/防御 | DMZ/Agent |
| WAF | ModSecurity | 3.0 | Web应用防火墙 | DMZ |
| SIEM | Elastic SIEM | 8.x | 安全日志分析 | Management |
| 主机安全 | Wazuh | 4.6 | 主机入侵检测 | All Hosts |
| 堡垒机 | JumpServer | 4.0 | 运维审计 | Management |
| 配置管理 | Ansible Vault | 2.15 | 密钥安全管理 | Management |
| 证书扫描 | OpenSCAP | 1.3 | 合规扫描 | Management |

### 10.2 部署架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                    安全组件部署架构                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  MANAGEMENT_ZONE                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │   │  IAM   │  │  KMC    │  │  CA     │  │  HSM    │   │   │
│  │   │ OpenIAM│  │ 密钥中心│  │ EJBCA   │  │ Luna    │   │   │
│  │   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘   │   │
│  │        │            │            │            │         │   │
│  │        └────────────┴────────────┴────────────┘         │   │
│  │                          │                               │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐                   │   │
│  │   │  SIEM   │  │ SOC     │  │ 堡垒机  │                   │   │
│  │   │Elastic  │  │ 运营平台│  │ JumpSrv │                   │   │
│  │   └─────────┘  └─────────┘  └─────────┘                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  DMZ_ZONE                    │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │   │  WAF    │  │ API     │  │ 反向   │  │  IDS    │   │   │
│  │   │ModSec  │  │ Gateway │  │ 代理   │  │Suricata │   │   │
│  │   └─────────┘  └─────────┘  └─────────┘  └─────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  AGENT_ZONE                  │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │   │Gateway  │  │ Kafka   │  │ Redis   │  │  IDS    │   │   │
│  │   │集群     │  │ 集群    │  │ 集群    │  │Suricata │   │   │
│  │   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘   │   │
│  │        │            │            │            │         │   │
│  │        └────────────┴────────────┴────────────┘         │   │
│  │                          │                              │   │
│  │   ┌─────────────────────────────────────────────────┐  │   │
│  │   │              Wazuh Agent (HIDS)                   │  │   │
│  │   └─────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  SCADA_ZONE                  │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐                  │   │
│  │   │PicoClaw│  │ IEC     │  │  IDS    │                  │   │
│  │   │Agent   │  │ 61850   │  │Suricata │                  │   │
│  │   └─────────┘  └─────────┘  └─────────┘                  │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 10.3 配置基线

```yaml
# 安全配置基线

security_baseline:
  # 操作系统安全基线 (Ubuntu 22.04)
  os_hardening:
    # 用户认证
    authentication:
      password_policy:
        min_length: 12
        complexity: true
        max_age: 90
        min_age: 1
        history: 5

      sudo_config:
        require_password: true
        timeout: 300
        allowed_groups: ["sudo", "wheel"]

    # 网络安全
    network:
      ip_forwarding: false
      icmp_redirects: false
      source_routing: false
      syn_cookies: true

      # 防火墙
      firewall:
        type: "ufw"
        default_policy: "deny incoming"
        allowed_services:
          - "ssh"
          - "https"

    # 系统服务
    services:
      disabled:
        - "telnet"
        - "ftp"
        - "rsh"
        - "rlogin"
        - "tftp"

      enabled:
        - "auditd"
        - "fail2ban"
        - "update-motd"
        - "apparmor"

    # 文件系统
    filesystem:
      tmp:
        options: "rw,noexec,nosuid,nodev"
      var:
        options: "rw,nosuid,nodev"
      var_log:
        options: "rw,nosuid,nodev,noexec"

  # 数据库安全基线 (openGauss)
  database_security:
    # 认证
    authentication:
      method: "sm3"
      password_policy: true
      max_connections: 1000

    # 加密
    encryption:
      at_rest: true
      algorithm: "SM4"
      ssl_required: true
      ssl_verify_client: true

    # 审计
    audit:
      enabled: true
      level: "ALL"
      destination: "table,xmlfile"

  # 应用安全基线
  application_security:
    # Gateway
    gateway:
      tls_version: "1.3"
      cipher_suites: "TLS_AES_*_GCM_*"
      require_mtls: true
      jwt_algorithm: "RS256"
      token_expiry: 3600

    # PicoClaw
    picoclaw:
      secure_boot: true
      data_encryption: "SM4"
      require_signed_firmware: true
      offline_mode_secure: true
```

---

## 11. 合规认证计划

### 11.1 等保2.0测评时间表

```yaml
# 等保2.0认证计划

certification_plan:
  # 等保2.0三级认证
  等保2.0:
    target_completion: "2027-06-30"

    # 阶段1: 建设整改 (Month 1-3)
    phase1:
      start: "2026-04-01"
      end: "2026-06-30"
      activities:
        - "安全差距分析"
        - "安全策略制定"
        - "安全加固实施"
        - "管理制度编制"
        - "安全培训完成"
      deliverables:
        - "差距分析报告"
        - "安全加固方案"
        - "管理制度文件"

    # 阶段2: 测评准备 (Month 4-5)
    phase2:
      start: "2026-07-01"
      end: "2026-08-31"
      activities:
        - "技术测试整改"
        - "管理文档完善"
        - "漏洞扫描修复"
        - "渗透测试"
      deliverables:
        - "整改验证报告"
        - "渗透测试报告"
        - "测评申请材料"

    # 阶段3: 正式测评 (Month 6-7)
    phase3:
      start: "2026-09-01"
      end: "2026-10-31"
      activities:
        - "测评机构进场"
        - "现场测评"
        - "文档审核"
        - "技术测试"
        - "管理层访谈"
      deliverables:
        - "测评报告"

    # 阶段4: 备案整改 (Month 8)
    phase4:
      start: "2026-11-01"
      end: "2026-12-31"
      activities:
        - "高风险项整改"
        - "公安机关备案"
        - "获取备案证明"
      deliverables:
        - "整改报告"
        - "备案证明"

  # 责任人
  responsible:
    项目负责人: "安全负责人"
    技术负责人: "技术架构师"
    协调人: "项目经理"
```

### 11.2 密评认证计划

```yaml
# 密评认证计划

crypto_certification:
  # 商用密码应用安全性评估
  target: "四级"

  timeline:
    # 准备阶段 (Month 1-2)
    preparation:
      start: "2026-04-01"
      end: "2026-05-31"
      activities:
        - "密码应用现状分析"
        - "密码应用方案设计"
        - "密码产品选型"
      deliverables:
        - "密码应用现状评估报告"
        - "密码应用方案"

    # 建设阶段 (Month 3-5)
    implementation:
      start: "2026-06-01"
      end: "2026-08-31"
      activities:
        - "国密算法集成"
        - "KMC部署"
        - "HSM部署"
        - "应用系统改造"
      deliverables:
        - "密码应用系统"
        - "密钥管理方案"

    # 评估阶段 (Month 6-7)
    evaluation:
      start: "2026-09-01"
      end: "2026-10-31"
      activities:
        - "自评估"
        - "密评机构测评"
      deliverables:
        - "自评估报告"
        - "密评报告"

    # 认证阶段 (Month 8)
    certification:
      start: "2026-11-01"
      end: "2026-12-31"
      activities:
        - "问题整改"
        - "获取认证证书"
      deliverables:
        - "密评证书"

  # 密码产品清单
  crypto_products:
    - name: "KMC密钥管理系统"
      type: "密钥管理"
      certification: "一级"

    - name: "HSM硬件安全模块"
      type: "密码设备"
      certification: "二级"

    - name: "SSL VPN网关"
      type: "密码产品"
      certification: "二级"

    - name: "智能密码钥匙"
      type: "密码设备"
      certification: "一级"
```

### 11.3 其他合规认证

```yaml
# 其他合规认证

other_certifications:
  # ISO 27001 信息安全管理体系
  iso27001:
    target: "认证通过"
    timeline: "2027-03-31"
    scope: "分布式智能体系统"

  # ISO 22301 业务连续性
  iso22301:
    target: "认证通过"
    timeline: "2027-06-30"
    scope: "核心业务系统"

  # 中央企业网络安全等级保护
  cybersecurity:
    target: "三级认证"
    timeline: "与等保2.0同步"

  # 电力行业合规
  power_industry:
    - name: "电力监控系统安全防护"
      standard: "电监安全[2006]34号"
      compliance: "必须"
      timeline: "2026-12-31"

    - name: "电力信息系统安全检查"
      standard: "国网安质"
      compliance: "年度检查"
```

---

## 附录

### A. 参考标准

| 标准类别 | 标准名称 | 说明 |
|---------|---------|------|
| 等保2.0 | GB/T 22239-2019 | 网络安全等级保护基本要求 |
| 等保2.0 | GB/T 28448-2019 | 网络安全等级保护测评要求 |
| 国密 | GM/T 0005-2012 | 国产密码算法术语 |
| 国密 | GM/T 0002-2012 | SM4分组密码算法 |
| 国密 | GM/T 0003-2012 | SM2椭圆曲线公钥密码算法 |
| 国密 | GM/T 0004-2012 | SM3密码杂凑算法 |
| 电力 | 电监安全[2006]34号 | 电力监控系统安全防护规定 |
| ISO | ISO 27001:2022 | 信息安全管理体系 |
| ISO | ISO 22301:2019 | 业务连续性管理 |

### B. 术语表

| 术语 | 说明 |
|------|------|
| 等保2.0 | 网络安全等级保护2.0制度 |
| 国密 | 国家密码管理局发布的国产密码算法 |
| SM2/SM3/SM4 | 国密非对称/哈希/对称加密算法 |
| PicoClaw | 部署在边缘的轻量级智能体 |
| OpenClaw | 省级智能体编排网关 |
| SOC | 安全运营中心 |
| KMC | 密钥管理中心 |
| HSM | 硬件安全模块 |
| mTLS | 双向传输层安全 |
| RBAC | 基于角色的访问控制 |
| SOC | 安全运营中心 |

### C. 文档版本

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| 1.0.0 | 2026-04-25 | 安全架构组 | 初始版本 |

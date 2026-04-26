# Domain Expert Agent 详细设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 版本 | 1.0.0 |
| 更新日期 | 2026-04-25 |
| 状态 | 草稿 |

---

## 1. 领域专家Agent体系概述

### 1.1 6类专家Agent定位

Domain Expert Agent是部署在省级的专业领域智能体，负责电网运营各细分领域的智能化处理。

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                      DOMAIN EXPERT AGENTS 体系                                   │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                     省级 Gateway (OpenClaw)                               │   │
│  │                                                                          │   │
│  │   ┌─────────────────┐  ┌─────────────────────────────┐                 │   │
│  │   │ Provincial      │  │   Domain Expert Agents       │                 │   │
│  │   │ Tactical        │  │                             │                 │   │
│  │   │ Coordinator     │  │  ┌─────┐ ┌─────┐ ┌─────┐   │                 │   │
│  │   └─────────────────┘  │  │ Grid│ │Cust-│ │Data │   │                 │   │
│  │                        │  │ Ops │ │omer │ │Analy│   │                 │   │
│  │                        │  └─────┘ └─────┘ └─────┘   │                 │   │
│  │                        │                             │                 │   │
│  │                        │  ┌─────┐ ┌─────┐ ┌─────┐   │                 │   │
│  │                        │  │Know-│ │Dis- │ │Sched│   │                 │   │
│  │                        │  │ledge│ │patch│ │uler │   │                 │   │
│  │                        │  └─────┘ └─────┘ └─────┘   │                 │   │
│  │                        └─────────────────────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      │                                            │
│                                      ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                    PicoClaw Layer (地市/县级)                            │   │
│  │   Sensor Agent │ Terminal Agent │ Field Worker Agent │ Customer Agent    │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 6类专家Agent

| Agent类型 | 职责 | 部署位置 | 核心能力 |
|-----------|------|----------|----------|
| 故障诊断专家 | 故障检测、定位、抢修策略 | 省级 | AI诊断 |
| 负荷预测专家 | 短期/超短期负荷预测 | 省级 | 时序预测 |
| 设备健康评估专家 | 设备寿命、健康度评估 | 省级 | 机器学习 |
| 智能客服专家 | 95598工单处理、投诉预判 | 省级 | NLP |
| 调度优化专家 | 发电/输电/运行优化 | 省级 | 优化算法 |
| 知识库管理专家 | 知识检索、知识图谱 | 省级 | RAG |

### 1.3 与Gateway的协作关系

```python
# 专家Agent与Gateway协作接口

class ExpertAgentProtocol:
    """专家Agent通信协议"""

    # 注册
    REGISTER = "expert.register"
    UNREGISTER = "expert.unregister"
    HEARTBEAT = "expert.heartbeat"

    # 任务处理
    DIAGNOSIS_REQUEST = "fault.diagnosis.request"
    DIAGNOSIS_RESULT = "fault.diagnosis.result"
    FORECAST_REQUEST = "load.forecast.request"
    FORECAST_RESULT = "load.forecast.result"

    # 结果上报
    ALERT = "expert.alert"
    STATUS_UPDATE = "expert.status"
    RESULT_REPORT = "expert.result"
```

### 1.4 Agent间协作流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    专家Agent协作流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  场景: 故障诊断与负荷预测联动                                      │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ 故障诊断    │                                                │
│  │ 专家Agent   │                                                │
│  └──────┬───────┘                                                │
│         │                                                        │
│         │ 检测到故障                                             │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 负荷预测    │◄──────── 请求负荷预测                            │
│  │ 专家Agent   │                                                 │
│  └──────┬───────┘                                                │
│         │                                                        │
│         │ 预测结果                                               │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 调度优化    │◄──────── 请求运行优化                            │
│  │ 专家Agent   │                                                 │
│  └──────┬───────┘                                                │
│         │                                                        │
│         │ 优化建议                                               │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 知识库管理  │◄──────── 请求相关知识                            │
│  │ 专家Agent   │                                                 │
│  └──────┬───────┘                                                │
│         │                                                        │
│         │ 知识检索结果                                           │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 省级Gateway │                                                 │
│  └──────────────┘                                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 故障诊断专家Agent

### 2.1 故障检测算法

**检测方法**：
| 方法 | 适用场景 | 检测率 | 误报率 |
|------|----------|--------|--------|
| 阈值检测 | 越限告警 | 99% | <1% |
| 模式识别 | 典型故障 | 95% | <5% |
| 机器学习 | 异常检测 | 90% | <10% |
| 深度学习 | 复杂故障 | 85% | <15% |

**故障检测模型**：
```python
class FaultDetectionModel:
    """故障检测模型"""

    def __init__(self):
        self.threshold_model = ThresholdDetector()
        self.pattern_model = PatternRecognizer()
        self.anomaly_model = AnomalyDetector()
        self.deep_model = DeepFaultClassifier()

    async def detect(self, telemetry_data: List[DataPoint]) -> List[FaultAlert]:
        """故障检测"""
        alerts = []

        # 1. 阈值检测（毫秒级）
        threshold_alerts = await self.threshold_model.detect(telemetry_data)
        alerts.extend(threshold_alerts)

        # 2. 模式识别
        pattern_alerts = await self.pattern_model.detect(telemetry_data)
        alerts.extend(pattern_alerts)

        # 3. 异常检测
        anomaly_alerts = await self.anomaly_model.detect(telemetry_data)
        alerts.extend(anomaly_alerts)

        # 4. 深度学习分类
        if alerts:
            deep_alerts = await self.deep_model.classify(alerts)
            alerts.extend(deep_alerts)

        # 5. 去重和融合
        return self.fuse_alerts(alerts)
```

**告警判定逻辑**：
```python
# 告警等级判定
def determine_alert_level(
    voltage_anomaly: bool,
    current_anomaly: bool,
    frequency_anomaly: bool,
    protection_event: bool
) -> AlertLevel:

    if protection_event and (voltage_anomaly or current_anomaly):
        return AlertLevel.CRITICAL  # 重大故障

    if voltage_anomaly and current_anomaly:
        return AlertLevel.HIGH  # 重要告警

    if voltage_anomaly or current_anomaly:
        return AlertLevel.MEDIUM  # 中等告警

    if frequency_anomaly:
        return AlertLevel.LOW  # 轻微告警

    return AlertLevel.INFO  # 信息
```

### 2.2 故障定位逻辑

**定位算法**：
| 算法 | 适用场景 | 定位精度 | 计算时间 |
|------|----------|----------|----------|
| 行波定位 | 输电线路 | <100m | <1s |
| 阻抗定位 | 配电网 | <500m | <3s |
| 专家系统 | 复杂网络 | 区域级 | <5s |
| 贝叶斯定位 | 多故障 | 概率级 | <10s |

**故障定位流程**：
```
故障告警
    │
    ▼
获取告警详细信息
    │
    ├──► 时间同步
    │
    ├──► 保护事件采集
    │
    ├──► 量测量采集
    │
    ▼
故障类型识别
    │
    ├──► 单相接地
    ├──► 两相短路
    ├──► 三相短路
    └──► 断线故障
    │
    ▼
故障区段定位
    │
    ├──► 拓扑分析
    │
    ├──► 告警传播分析
    │
    └──► 阻抗/行波计算
    │
    ▼
故障定位结果
```

**定位实现**：
```python
class FaultLocator:
    """故障定位器"""

    async def locate(
        self,
        alert: FaultAlert,
        network_topology: NetworkTopology,
        measurements: List[Measurement]
    ) -> FaultLocation:
        """故障定位"""

        # 1. 确定故障类型
        fault_type = await self.identify_fault_type(measurements)

        # 2. 获取相关保护事件
        protection_events = await self.get_protection_events(
            alert.timestamp,
            alert.location
        )

        # 3. 计算故障位置
        if fault_type in ["single_phase_ground", "phase_to_phase"]:
            location = await self.impedance_method(
                measurements,
                network_topology
            )
        elif fault_type == "transmission_line":
            location = await self.traveling_wave_method(
                measurements,
                network_topology
            )
        else:
            location = await self.expert_system_method(
                measurements,
                protection_events,
                network_topology
            )

        # 4. 计算置信度
        confidence = self.calculate_confidence(
            fault_type,
            measurements,
            protection_events
        )

        return FaultLocation(
            location=location,
            fault_type=fault_type,
            confidence=confidence,
            timestamp=datetime.now()
        )
```

### 2.3 抢修策略推荐

**抢修策略生成**：
```python
class RepairStrategyGenerator:
    """抢修策略生成器"""

    async def generate(
        self,
        fault_location: FaultLocation,
        available_resources: List[RepairResource],
        weather_condition: WeatherCondition
    ) -> RepairStrategy:
        """生成抢修策略"""

        # 1. 获取故障设备信息
        equipment = await self.get_equipment_info(fault_location)

        # 2. 评估故障严重程度
        severity = self.assess_severity(
            fault_location,
            equipment,
            weather_condition
        )

        # 3. 生成抢修方案
        strategy = RepairStrategy(
            fault_id=fault_location.fault_id,
            severity=severity,
            estimated_duration=self.estimate_duration(equipment),
            required_resources=self.select_resources(
                equipment,
                available_resources
            ),
            safety_measures=self.generate_safety_measures(equipment),
            alternative_approaches=self.generate_alternatives(
                equipment,
                available_resources
            ),
            priority=self.calculate_priority(severity)
        )

        # 4. 考虑天气影响
        if weather_condition.is_adverse():
            strategy.add_warning(
                f"天气条件:{weather_condition.description}"
            )
            strategy.extend_duration(
                weather_condition.delay_factor()
            )

        return strategy
```

**策略输出格式**：
```json
{
    "strategy_id": "repair-strategy-uuid",
    "fault_id": "fault-uuid",
    "severity": "HIGH",
    "estimated_duration_minutes": 120,
    "required_resources": [
        {
            "type": "crew",
            "quantity": 2,
            "skills": ["high_voltage", "line_repair"]
        },
        {
            "type": "vehicle",
            "quantity": 2,
            "type": "line_maintenance_car"
        },
        {
            "type": "material",
            "items": ["cable_240mm", "insulator", "arrester"]
        }
    ],
    "steps": [
        {
            "step": 1,
            "description": "停电隔离故障区段",
            "duration_minutes": 15,
            "safety_requirement": "验电接地"
        },
        {
            "step": 2,
            "description": "现场勘查确认故障",
            "duration_minutes": 20
        },
        {
            "step": 3,
            "description": "更换损坏设备",
            "duration_minutes": 60
        },
        {
            "step": 4,
            "description": "测试与验收",
            "duration_minutes": 25
        }
    ],
    "alternative_approaches": [
        {
            "approach": "带电作业",
            "conditions": ["气温<35度", "风速<5级"],
            "duration_minutes": 180
        }
    ]
}
```

### 2.4 与SCADA数据交互

**SCADA接口**：
```python
class SCADAInterface:
    """SCADA系统接口"""

    def __init__(self, config: SCADAConfig):
        self.protocol = config.protocol  # IEC61850/IEC104
        self.host = config.host
        self.port = config.port

    async def get_realtime_data(
        self,
        point_ids: List[str]
    ) -> List[DataPoint]:
        """获取实时数据"""
        pass

    async def get_historical_data(
        self,
        point_id: str,
        start_time: datetime,
        end_time: datetime
    ) -> List[DataPoint]:
        """获取历史数据"""
        pass

    async def get_alarm_events(
        self,
        start_time: datetime,
        end_time: datetime,
        alarm_types: List[str]
    ) -> List[AlarmEvent]:
        """获取告警事件"""
        pass

    async def get_protection_events(
        self,
        start_time: datetime,
        end_time: datetime
    ) -> List[ProtectionEvent]:
        """获取保护事件"""
        pass

    async def send_control_command(
        self,
        point_id: str,
        command: ControlCommand
    ) -> CommandResult:
        """发送控制命令"""
        pass
```

**数据映射**：
```yaml
# SCADA点表映射
scada_mapping:
  # 遥测量
  telemetry:
    VOLTAGE_A: "MMXU_1.VolA.phsA"      # A相电压
    VOLTAGE_B: "MMXU_1.VolB.phsB"      # B相电压
    VOLTAGE_C: "MMXU_1.VolC.phsC"      # C相电压
    CURRENT_A: "MMXU_1.A.phsA"         # A相电流
    CURRENT_B: "MMXU_1.A.phsB"         # B相电流
    CURRENT_C: "MMXU_1.A.phsC"         # C相电流
    ACTIVE_POWER: "MMXU_1.TotW"        # 总有功功率
    REACTIVE_POWER: "MMXU_1.TotVar"   # 总无功功率

  # 遥信量
  status:
    BREAKER_1: "XSWI_1.Pos.stVal"      # 开关1状态
    BREAKER_2: "XSWI_2.Pos.stVal"      # 开关2状态
    DISCONNECTOR_1: "DS_1.Pos.stVal"  # 刀闸1状态

  # 告警量
  alarms:
    OVERVOLTAGE: "MMXU_1.OverVolt.alarm"
    UNDERVOLTAGE: "MMXU_1.UnderVolt.alarm"
    OVERCURRENT: "PIOC_1.OverCurrent.alarm"
```

---

## 3. 负荷预测专家Agent

### 3.1 预测模型

**模型架构**：
```python
class LoadForecastingModel:
    """负荷预测模型"""

    def __init__(self):
        # 短期预测模型
        self.short_term_model = LSTMModel(
            input_window=168,  # 7天×24小时
            output_window=24,
            hidden_size=256,
            layers=3
        )

        # 超短期预测模型
        self.very_short_term_model = TransformerModel(
            input_window=288,  # 12小时×60分钟
            output_window=60,
            heads=8,
            hidden_size=512
        )

        # 节假日模型
        self.holiday_model = HolidayNet(
            embedding_size=64,
            categories=100
        )

        # 集成模型
        self.ensemble_model = EnsembleModel(
            models=[
                self.short_term_model,
                self.holiday_model
            ],
            strategy="weighted_average"
        )
```

**预测方法对比**：
| 方法 | 数据需求 | 精度 | 计算时间 | 适用场景 |
|------|----------|------|----------|----------|
| ARIMA | 历史负荷 | 90% | 快 | 日预测 |
| LSTM | 历史负荷+特征 | 95% | 中 | 周预测 |
| Transformer | 多源数据 | 97% | 慢 | 短期预测 |
| Prophet | 节假日+趋势 | 93% | 快 | 中期预测 |
| 集成学习 | 多源数据 | 98% | 中 | 综合预测 |

### 3.2 多周期预测

**预测周期定义**：
```python
class PredictionCycle:
    """预测周期"""

    # 超短期预测 (15分钟-4小时)
    VERY_SHORT_TERM = "very_short_term"

    # 短期预测 (次日-7天)
    SHORT_TERM = "short_term"

    # 中期预测 (8天-30天)
    MEDIUM_TERM = "medium_term"

    # 长期预测 (1年+)
    LONG_TERM = "long_term"
```

**多周期预测流程**：
```
负荷预测请求
    │
    ▼
┌─────────────────┐
│ 超短期预测      │  ◄── 15分钟粒度
│ (15分钟-4小时)  │
└────────┬────────┘
         │ 结果输出
         │
         ▼
┌─────────────────┐
│ 短期预测        │  ◄── 小时粒度
│ (次日-7天)      │
└────────┬────────┘
         │ 结果输出
         │
         ▼
┌─────────────────┐
│ 中期预测        │  ◄── 日粒度
│ (8天-30天)      │
└────────┬────────┘
         │ 结果输出
         │
         ▼
┌─────────────────┐
│ 长期预测        │  ◄── 月粒度
│ (1年+)          │
└─────────────────┘
```

### 3.3 负荷曲线优化

**优化目标**：
- 峰谷差最小化
- 负荷波动最小化
- 新能源消纳最大化
- 运行成本最小化

**优化算法**：
```python
class LoadCurveOptimizer:
    """负荷曲线优化器"""

    async def optimize(
        self,
        forecast: LoadForecast,
        constraints: OptimizationConstraints
    ) -> OptimizedLoadCurve:
        """优化负荷曲线"""

        # 1. 峰谷差分析
        peak_valley_analysis = self.analyze_peak_valley(forecast)

        # 2. 新能源消纳评估
        renewable_assessment = self.assess_renewable_consumption(
            forecast,
            constraints
        )

        # 3. 生成优化目标函数
        objective = self.build_objective_function(
            peak_valley_analysis,
            renewable_assessment,
            constraints
        )

        # 4. 约束条件
        constraints_list = [
            Constraints.peak_load <= constraints.max_peak,
            Constraints.valley_load >= constraints.min_valley,
            Constraints.ramp_rate <= constraints.max_ramp,
        ]

        # 5. 求解优化问题
        optimized = self.solve(
            objective=objective,
            constraints=constraints_list
        )

        return optimized
```

### 3.4 与调度系统集成

**调度系统接口**：
```python
class DispatchSystemInterface:
    """调度系统接口"""

    def __init__(self, config: DispatchConfig):
        self.api_url = config.api_url
        self.auth_token = config.auth_token

    async def submit_load_forecast(
        self,
        forecast: LoadForecast,
        submission_time: datetime
    ) -> SubmissionResult:
        """提交负荷预测"""

        payload = {
            "province": forecast.province,
            "forecast_time": submission_time.isoformat(),
            "curves": [
                {
                    "timestamp": point.timestamp.isoformat(),
                    "load_mw": point.load_mw,
                    "confidence": point.confidence
                }
                for point in forecast.points
            ],
            "model_info": {
                "model_name": forecast.model_name,
                "accuracy": forecast.accuracy
            }
        }

        response = await self.post(
            f"{self.api_url}/api/v1/forecast/load",
            payload
        )

        return SubmissionResult(**response)

    async def get_dispatch_plan(
        self,
        plan_date: date
    ) -> DispatchPlan:
        """获取调度计划"""
        pass

    async def report_forecast_accuracy(
        self,
        forecast_id: str,
        actual_load: List[LoadPoint]
    ) -> AccuracyReport:
        """上报预测准确率"""
        pass
```

---

## 4. 设备健康评估Agent

### 4.1 设备寿命预测

**预测模型**：
```python
class EquipmentLifePredictor:
    """设备寿命预测器"""

    def __init__(self):
        self.models = {
            "transformer": TransformerLifeModel(),
            "circuit_breaker": BreakerLifeModel(),
            "cable": CableLifeModel(),
            "overhead_line": LineLifeModel(),
        }

    async def predict_life(
        self,
        equipment_id: str,
        equipment_type: str,
        operational_data: OperationalData,
        ambient_data: AmbientData
    ) -> LifePrediction:
        """预测设备剩余寿命"""

        model = self.models.get(equipment_type)
        if not model:
            raise ValueError(f"Unknown equipment type: {equipment_type}")

        # 计算健康指数
        health_index = await model.calculate_health_index(
            operational_data,
            ambient_data
        )

        # 预测剩余寿命
        remaining_life = await model.predict_remaining_life(
            health_index
        )

        # 计算置信区间
        confidence = model.calculate_confidence(
            health_index,
            operational_data.quality
        )

        return LifePrediction(
            equipment_id=equipment_id,
            health_index=health_index,
            remaining_life_years=remaining_life,
            confidence_interval=confidence,
            next_maintenance_date=self.calculate_next_maintenance(
                remaining_life
            )
        )
```

**设备寿命损耗因素**：
| 因素 | 影响权重 | 监测方式 |
|------|----------|----------|
| 热老化 | 35% | 温度监测 |
| 机械磨损 | 25% | 振动监测 |
| 绝缘老化 | 20% | 绝缘测试 |
| 腐蚀 | 10% | 目视检查 |
| 其他 | 10% | 综合评估 |

### 4.2 健康度评分模型

**健康度评分体系**：
```python
class HealthScoreCalculator:
    """健康度评分计算器"""

    SCORE_LEVELS = {
        "excellent": (90, 100),    # 优秀
        "good": (75, 90),          # 良好
        "fair": (60, 75),         # 一般
        "poor": (40, 60),         # 较差
        "critical": (0, 40),      # 危险
    }

    def calculate(
        self,
        equipment_id: str,
        metrics: EquipmentMetrics
    ) -> HealthScore:
        """计算健康度评分"""

        # 1. 单项指标评分
        scores = {}
        scores["temperature"] = self.score_temperature(metrics.temperature)
        scores["load"] = self.score_load(metrics.load_factor)
        scores["vibration"] = self.score_vibration(metrics.vibration)
        scores["insulation"] = self.score_insulation(metrics.insulation_resistance)
        scores["partial_discharge] = self.score_partial_discharge(
            metrics.partial_discharge
        )

        # 2. 权重计算
        weights = self.get_weights(equipment_id)

        # 3. 加权得分
        weighted_score = sum(
            scores[key] * weights[key]
            for key in scores
        )

        # 4. 趋势调整
        trend = await self.calculate_trend(equipment_id)
        adjusted_score = self.adjust_for_trend(weighted_score, trend)

        # 5. 确定等级
        level = self.determine_level(adjusted_score)

        return HealthScore(
            equipment_id=equipment_id,
            score=adjusted_score,
            level=level,
            component_scores=scores,
            assessment_time=datetime.now()
        )
```

**健康度评分输出**：
```json
{
    "equipment_id": "transformer-220kv-nj-001",
    "equipment_type": "power_transformer",
    "score": 78.5,
    "level": "good",
    "component_scores": {
        "temperature": 82,
        "load": 75,
        "vibration": 80,
        "insulation": 85,
        "partial_discharge": 70
    },
    "weights": {
        "temperature": 0.25,
        "load": 0.20,
        "vibration": 0.15,
        "insulation": 0.25,
        "partial_discharge": 0.15
    },
    "trend": "declining",
    "trend_rate_per_year": -2.3,
    "assessment_time": "2026-04-25T10:30:00Z",
    "next_assessment_time": "2026-04-26T10:30:00Z"
}
```

### 4.3 维护建议生成

**维护策略**：
```python
class MaintenanceRecommendationEngine:
    """维护建议生成引擎"""

    async def generate(
        self,
        health_score: HealthScore,
        life_prediction: LifePrediction,
        operational_history: OperationalHistory
    ) -> MaintenanceRecommendation:
        """生成维护建议"""

        # 1. 确定维护策略
        strategy = self.determine_strategy(health_score)

        # 2. 具体维护项目
        if strategy == "immediate":
            items = await self.generate_immediate_maintenance(
                health_score,
                life_prediction
            )
        elif strategy == "scheduled":
            items = await self.generate_scheduled_maintenance(
                health_score,
                life_prediction
            )
        else:
            items = await self.generate_观察维护(
                health_score
            )

        # 3. 资源需求
        resources = self.estimate_resources(items)

        # 4. 风险评估
        risk = self.assess_risk(items, operational_history)

        return MaintenanceRecommendation(
            equipment_id=health_score.equipment_id,
            strategy=strategy,
            priority=self.calculate_priority(health_score, risk),
            items=items,
            recommended_date=self.calculate_date(
                strategy,
                health_score,
                life_prediction
            ),
            resources=resources,
            risk_assessment=risk,
            alternatives=self.generate_alternatives(items)
        )
```

**维护建议输出**：
```json
{
    "recommendation_id": "maint-rec-uuid",
    "equipment_id": "transformer-220kv-nj-001",
    "strategy": "scheduled",
    "priority": "medium",
    "recommended_date": "2026-05-15",
    "items": [
        {
            "item": "绝缘油化验",
            "description": "检测油中溶解气体",
            "duration_hours": 4,
            "skills_required": ["electrical_test"]
        },
        {
            "item": "红外测温",
            "description": "检测热点",
            "duration_hours": 2,
            "skills_required": ["thermal_imaging"]
        },
        {
            "item": "振动测试",
            "description": "检测绕组松动",
            "duration_hours": 3,
            "skills_required": ["vibration_analysis"]
        }
    ],
    "resources": {
        "crew": 2,
        "test_equipment": ["oil_tester", "thermal_camera", "vibration_analyzer"],
        "estimated_cost_cny": 50000
    },
    "risk_assessment": {
        "failure_probability_if_deferred": 0.15,
        "consequence_severity": "high",
        "risk_level": "medium"
    },
    "alternatives": [
        {
            "approach": "带电检测",
            "description": "减少停电时间",
            "cost_cny": 80000
        }
    ]
}
```

### 4.4 与PMS系统集成

**PMS接口**：
```python
class PMSInterface:
    """PMS(生产管理系统)接口"""

    def __init__(self, config: PMSConfig):
        self.api_url = config.api_url

    async def get_equipment_info(
        self,
        equipment_id: str
    ) -> EquipmentInfo:
        """获取设备信息"""
        response = await self.get(
            f"{self.api_url}/api/v1/equipment/{equipment_id}"
        )
        return EquipmentInfo(**response)

    async def get_maintenance_history(
        self,
        equipment_id: str,
        years: int = 5
    ) -> MaintenanceHistory:
        """获取维护历史"""
        pass

    async def create_work_order(
        self,
        work_order: WorkOrder
    ) -> str:
        """创建工单"""
        response = await self.post(
            f"{self.api_url}/api/v1/work_orders",
            work_order.dict()
        )
        return response["work_order_id"]

    async def upload_test_result(
        self,
        equipment_id: str,
        test_result: TestResult
    ) -> UploadResult:
        """上传检测结果"""
        pass
```

---

## 5. 智能客服专家Agent（95598）

### 5.1 工单智能分类

**分类体系**：
```python
class WorkOrderClassifier:
    """工单分类器"""

    # 一级分类
    PRIMARY_CATEGORIES = [
        "停电报修",
        "用电咨询",
        "账单投诉",
        "电能质量",
        "设施故障",
        "服务投诉",
        "其他"
    ]

    # 二级分类示例
    SECONDARY_CATEGORIES = {
        "停电报修": [
            "计划停电",
            "故障停电",
            "欠费停电",
            "窃电停电"
        ],
        "电能质量": [
            "电压过高",
            "电压过低",
            "频繁停电",
            "谐波问题"
        ]
    }

    async def classify(
        self,
        work_order: WorkOrder
    ) -> ClassificationResult:
        """工单分类"""

        # 1. 文本预处理
        text = self.preprocess(work_order.description)

        # 2. 意图识别
        intent = await self.recognize_intent(text)

        # 3. 实体抽取
        entities = await self.extract_entities(text)

        # 4. 分类决策
        category = self.make_classification_decision(
            intent,
            entities,
            work_order
        )

        # 5. 紧急度评估
        urgency = await self.assess_urgency(
            category,
            entities,
            work_order
        )

        return ClassificationResult(
            work_order_id=work_order.id,
            primary_category=category.primary,
            secondary_category=category.secondary,
            urgency_level=urgency,
            confidence=category.confidence,
            entities=entities
        )
```

**分类准确率目标**：
| 指标 | 目标值 |
|------|--------|
| 一级分类准确率 | >98% |
| 二级分类准确率 | >95% |
| 意图识别准确率 | >96% |
| 实体抽取准确率 | >94% |

### 5.2 投诉预判分析

**预判模型**：
```python
class ComplaintPredictor:
    """投诉预判模型"""

    async def predict(
        self,
        customer: Customer,
        service_record: ServiceRecord,
        current_complaint: WorkOrder
    ) -> ComplaintPrediction:
        """预判投诉升级风险"""

        # 1. 客户画像
        customer_profile = self.build_customer_profile(customer)

        # 2. 历史服务分析
        service_analysis = self.analyze_service_history(
            customer.customer_id
        )

        # 3. 情感分析
        sentiment = await self.analyze_sentiment(
            current_complaint.description
        )

        # 4. 升级风险评分
        risk_score = self.calculate_risk_score(
            customer_profile,
            service_analysis,
            sentiment,
            current_complaint
        )

        # 5. 预判结果
        will_escalate = risk_score > 0.7
        likely_reason = self.predict_escalation_reason(
            risk_score,
            customer_profile,
            service_analysis
        )

        return ComplaintPrediction(
            work_order_id=current_complaint.id,
            will_escalate=will_escalate,
            risk_score=risk_score,
            likely_reason=likely_reason,
            suggested_handling=self.suggest_handling(risk_score),
            priority_override=self.should_override_priority(
                risk_score
            )
        )
```

### 5.3 自动化回复

**回复生成**：
```python
class AutoReplyGenerator:
    """自动回复生成器"""

    def __init__(self):
        self.template_engine = TemplateEngine()
        self.llm = ClaudeModel()

    async def generate_reply(
        self,
        work_order: WorkOrder,
        classification: ClassificationResult,
        knowledge_base: KnowledgeBase
    ) -> GeneratedReply:
        """生成自动回复"""

        # 1. 检索相关知识
        relevant_knowledge = await knowledge_base.search(
            query=work_order.description,
            category=classification.primary_category,
            limit=3
        )

        # 2. 选择回复模板
        template = self.template_engine.select_template(
            classification.primary_category,
            classification.secondary_category
        )

        # 3. 生成个性化回复
        if template.requires_ai_generation():
            reply = await self.llm.generate(
                prompt=self.build_prompt(
                    work_order,
                    template,
                    relevant_knowledge
                )
            )
        else:
            reply = template.fill(
                work_order=work_order,
                knowledge=relevant_knowledge
            )

        # 4. 评估回复质量
        quality = await self.evaluate_quality(reply)

        return GeneratedReply(
            content=reply,
            quality_score=quality,
            confidence=template.confidence,
            requires_human_review=quality < 0.8
        )
```

**回复模板示例**：
```yaml
templates:
  停电报修:
    standard:
      - template_id: "outage_001"
        content: |
          尊敬的客户，您好！
          您反映的停电问题我们已经收到，编号{work_order_id}。
          {if planned_outage}
          预计恢复时间：{expected_restore_time}
          停电原因：{outage_reason}
          {else}
          我们的抢修人员已赶往现场，预计{estimated_restore_time}恢复供电。
          如有疑问请拨打95598。
          {/if}
    ai_generation:
      enabled: true
      min_quality_score: 0.8

  用电咨询:
    standard:
      - template_id: "inquiry_001"
        content: |
          尊敬的客户，您好！
          关于您咨询的{consultation_topic}，请参考以下信息：
          {knowledge_content}
          如需进一步帮助，请回复本消息。
```

### 5.4 人工坐席辅助

**坐席辅助系统**：
```python
class AgentAssistSystem:
    """坐席辅助系统"""

    async def assist(
        self,
        agent_id: str,
        work_order: WorkOrder,
        customer_context: CustomerContext
    ) -> AgentAssistOutput:
        """坐席辅助"""

        # 1. 实时建议
        suggestions = await self.get_suggestions(
            work_order,
            customer_context
        )

        # 2. 知识推荐
        knowledge = await self.recommend_knowledge(
            work_order
        )

        # 3. 相似案例
        similar_cases = await self.find_similar_cases(
            work_order,
            limit=5
        )

        # 4. 情绪识别
        emotion = await self.recognize_emotion(
            customer_context.current_message
        )

        # 5. 响应建议
        response_suggestion = await self.suggest_response(
            emotion=emotion,
            work_order=work_order,
            knowledge=knowledge
        )

        return AgentAssistOutput(
            suggestions=suggestions,
            recommended_knowledge=knowledge,
            similar_cases=similar_cases,
            customer_emotion=emotion,
            response_suggestion=response_suggestion,
            alert_level=self.calculate_alert_level(
                emotion,
                similar_cases
            )
        )
```

---

## 6. 调度优化专家Agent

### 6.1 发电调度优化

**优化模型**：
```python
class GenerationDispatchOptimizer:
    """发电调度优化器"""

    async def optimize(
        self,
        load_forecast: LoadForecast,
        available_units: List[GenerationUnit],
        constraints: DispatchConstraints
    ) -> GenerationDispatchPlan:
        """发电调度优化"""

        # 1. 机组组合(UC)
        unit_commitment = await self.solve_unit_commitment(
            load_forecast=load_forecast,
            units=available_units,
            horizon=24  # 24小时
        )

        # 2. 经济调度(ED)
        economic_dispatch = await self.solve_economic_dispatch(
            load_forecast=load_forecast,
            committed_units=unit_commitment.committed_units,
            horizon=1  # 1小时
        )

        # 3. 备用计算
        reserve_requirement = self.calculate_reserves(
            load_forecast,
            constraints
        )

        # 4. 新能源消纳
        renewable_dispatch = await self.optimize_renewable(
            load_forecast=load_forecast,
            renewable_units=available_units.renewable,
            curtailment_limit=constraints.curtailment_limit
        )

        return GenerationDispatchPlan(
            unit_commitment=unit_commitment,
            economic_dispatch=economic_dispatch,
            reserve_plan=reserve_requirement,
            renewable_dispatch=renewable_dispatch,
            total_cost=self.calculate_total_cost(
                unit_commitment,
                economic_dispatch
            )
        )
```

### 6.2 输电路径优化

**优化目标**：
- 输电损耗最小化
- 输电能力最大化
- 运行成本最小化
- 安全裕度最大化

**优化算法**：
```python
class TransmissionPathOptimizer:
    """输电路径优化器"""

    async def optimize(
        self,
        network_state: NetworkState,
        power_flows: List[PowerFlow],
        constraints: TransmissionConstraints
    ) -> TransmissionOptimizationResult:
        """输电路径优化"""

        # 1. 潮流计算
        current_flows = await self.calculate_power_flow(
            network_state
        )

        # 2. 瓶颈识别
        bottlenecks = self.identify_bottlenecks(
            current_flows,
            constraints.thermal_limits
        )

        # 3. 路径优化
        if bottlenecks:
            optimized_paths = await self.optimize_paths(
                bottlenecks,
                network_state
            )
        else:
            optimized_paths = []

        # 4. 网损优化
        loss_optimization = await self.optimize_losses(
            network_state,
            power_flows
        )

        return TransmissionOptimizationResult(
            original_losses=current_flows.total_losses,
            optimized_losses=loss_optimization.losses,
            savings_mw=loss_optimization.savings,
            optimized_paths=optimized_paths,
            bottlenecks_addressed=len(bottlenecks)
        )
```

### 6.3 电网运行优化

**运行优化场景**：
| 场景 | 优化目标 | 时效 |
|------|----------|------|
| 日前调度 | 成本最小化 | 15min |
| 小时调度 | 偏差最小化 | 5min |
| 实时调度 | 安全稳定 | 1min |
| 调峰调度 | 负荷平衡 | 15min |

---

## 7. 知识库管理Agent

### 7.1 RAG知识检索

**RAG架构**：
```python
class RAGKnowledgeRetrieval:
    """RAG知识检索"""

    def __init__(self):
        self.embedder = SentenceEmbedder()
        self.vector_store = VectorStore()
        self.llm = ClaudeModel()

    async def retrieve_and_generate(
        self,
        query: str,
        context: Dict[str, Any]
    ) -> RAGResult:
        """检索并生成"""

        # 1. 查询向量化
        query_embedding = await self.embedder.embed(query)

        # 2. 相似度检索
        relevant_docs = await self.vector_store.search(
            embedding=query_embedding,
            top_k=10,
            filters=self.build_filters(context)
        )

        # 3. 重排序
        reranked_docs = await self.rerank(
            query=query,
            documents=relevant_docs
        )

        # 4. 生成答案
        answer = await self.llm.generate(
            prompt=self.build_prompt(
                query=query,
                context=context,
                retrieved_docs=reranked_docs[:5]
            )
        )

        # 5. 引用标注
        citations = self.extract_citations(
            answer,
            reranked_docs
        )

        return RAGResult(
            answer=answer,
            citations=citations,
            retrieved_count=len(relevant_docs),
            confidence=self.calculate_confidence(answer)
        )
```

### 7.2 知识图谱构建

**知识图谱结构**：
```python
class KnowledgeGraphBuilder:
    """知识图谱构建器"""

    def __init__(self):
        self.graph_db = Neo4jGraph()

    async def build_equipment_graph(
        self,
        equipment_data: List[Equipment]
    ) -> GraphBuildResult:
        """构建设备知识图谱"""

        # 1. 实体抽取
        entities = await self.extract_entities(equipment_data)

        # 2. 关系抽取
        relationships = await self.extract_relationships(
            equipment_data
        )

        # 3. 图谱构建
        graph = await self.graph_db.build(
            entities=entities,
            relationships=relationships
        )

        return GraphBuildResult(
            node_count=len(entities),
            relationship_count=len(relationships),
            graph_quality=self.evaluate_quality(graph)
        )
```

**知识图谱示例**：
```
(变压器:设备)-[:额定电压]->(220kV:参数)
(变压器:设备)-[:位于]->(变电站A:地点)
(变压器:设备)-[:属于]->(班组B:运维单位)
(变压器:设备)-[:故障类型]->(过热:故障)
(过热:故障)-[:原因]->(负载过重:原因)
```

### 7.3 语义理解能力

**语义理解模型**：
```python
class SemanticUnderstanding:
    """语义理解"""

    async def understand(
        self,
        text: str,
        domain: str = "power_grid"
    ) -> Semantic理解Result:
        """语义理解"""

        # 1. 分词与词性标注
        tokens = await self.tokenize(text)

        # 2. 命名实体识别
        entities = await self.recognize_entities(
            text,
            domain=domain
        )

        # 3. 关系抽取
        relations = await self.extract_relations(
            text,
            entities
        )

        # 4. 语义角色标注
        roles = await self.semantic_role_labeling(text)

        # 5. 意图识别
        intent = await self.recognize_intent(text)

        # 6. 槽位填充
        slots = await self.fill_slots(text, intent)

        return Semantic理解Result(
            tokens=tokens,
            entities=entities,
            relations=relations,
            roles=roles,
            intent=intent,
            slots=slots
        )
```

---

## 8. 专家Agent协作机制

### 8.1 消息传递协议

**消息格式**：
```json
{
    "header": {
        "message_id": "msg-uuid",
        "timestamp": "2026-04-25T10:30:00.123Z",
        "source": {
            "agent_id": "expert-fault-js-001",
            "agent_type": "fault_diagnosis",
            "province": "江苏"
        },
        "target": {
            "agent_id": "expert-load-js-001",
            "agent_type": "load_forecasting"
        }
    },
    "envelope": {
        "message_type": "COLLABORATION_REQUEST",
        "priority": "HIGH",
        "conversation_id": "conv-uuid",
        "reply_to": "reply-queue"
    },
    "payload": {
        "action": "REQUEST_FORECAST",
        "task_id": "task-uuid",
        "parameters": {
            "location": "南京地区",
            "time_range": "2026-04-26T00:00:00Z - 2026-04-26T23:59:59Z",
            "granularity": "hourly"
        },
        "expected_response_time": 60
    }
}
```

**消息类型**：
| 类型 | 方向 | 说明 |
|------|------|------|
| COLLABORATION_REQUEST | 请求方→响应方 | 协作请求 |
| COLLABORATION_RESPONSE | 响应方→请求方 | 协作响应 |
| RESULT_SHARING | 任意 | 结果共享 |
| STATUS_UPDATE | 任意 | 状态更新 |
| CONFLICT_RESOLUTION | 协调者→各方 | 冲突解决 |

### 8.2 协作流程设计

**标准协作流程**：
```
发起方                    协调方                    响应方
   │                         │                         │
   │──COLLABORATION_REQUEST─►│                         │
   │                         │──FORWARD_REQUEST───────►│
   │                         │                         │
   │                         │◄──COLLABORATION_RESPONSE│
   │◄──COLLABORATION_RESPONSE│                         │
   │                         │                         │
   │──RESULT_SHARING────────►│                         │
   │                         │──RESULT_SHARING────────►│
   │                         │                         │
```

### 8.3 结果聚合策略

**聚合算法**：
```python
class ResultAggregator:
    """结果聚合器"""

    async def aggregate(
        self,
        results: List[ExpertResult],
        aggregation_method: str
    ) -> AggregatedResult:
        """聚合多个专家结果"""

        if aggregation_method == "weighted_voting":
            return await self.weighted_voting_aggregate(results)
        elif aggregation_method == "bayesian":
            return await self.bayesian_aggregate(results)
        elif aggregation_method == "dlm":
            return await self.dempster_shafer_aggregate(results)
        elif aggregation_method == "neural":
            return await self.neural_aggregate(results)
        else:
            raise ValueError(f"Unknown method: {aggregation_method}")

    async def weighted_voting_aggregate(
        self,
        results: List[ExpertResult]
    ) -> AggregatedResult:
        """加权投票聚合"""

        # 1. 计算权重
        weights = {
            r.agent_id: self.get_agent_weight(r.agent_id)
            for r in results
        }

        # 2. 加权投票
        votes = {}
        for result in results:
            for item in result.items:
                if item not in votes:
                    votes[item] = 0
                votes[item] += weights[result.agent_id] * result.confidence

        # 3. 选择最优
        best = max(votes.items(), key=lambda x: x[1])

        return AggregatedResult(
            aggregated_value=best[0],
            confidence=best[1] / sum(weights.values()),
            method="weighted_voting"
        )
```

### 8.4 冲突解决机制

**冲突解决策略**：
```python
class ConflictResolver:
    """冲突解决器"""

    async def resolve(
        self,
        conflicts: List[Conflict],
        context: Dict[str, Any]
    ) -> ResolutionResult:
        """解决冲突"""

        for conflict in conflicts:
            # 1. 冲突分类
            conflict_type = self.classify_conflict(conflict)

            # 2. 选择解决策略
            if conflict_type == "data_conflict":
                resolution = await self.resolve_data_conflict(conflict)
            elif conflict_type == "decision_conflict":
                resolution = await self.resolve_decision_conflict(conflict)
            elif conflict_type == "priority_conflict":
                resolution = await self.resolve_priority_conflict(conflict)
            else:
                resolution = await self.resolve_unknown_conflict(conflict)

            # 3. 记录解决过程
            self.log_resolution(conflict, resolution)

        return ResolutionResult(
            resolved_count=len(conflicts),
            pending_count=0
        )

    async def resolve_data_conflict(
        self,
        conflict: Conflict
    ) -> Resolution:
        """数据冲突解决"""

        # 1. 时效性优先
        if conflict.data_freshness:
            return Resolution(
                selected_value=conflict.newer_value,
                reason="数据时效性更高"
            )

        # 2. 精度优先
        if conflict.precision_diff:
            return Resolution(
                selected_value=conflict.higher_precision_value,
                reason="数据精度更高"
            )

        # 3. 多数共识
        return Resolution(
            selected_value=self.majority_vote(conflict.values),
            reason="多数专家共识"
        )
```

**冲突类型与解决策略**：
| 冲突类型 | 描述 | 解决策略 |
|----------|------|----------|
| 数据冲突 | 多个数据源数据不一致 | 时效性+精度 |
| 决策冲突 | 多个Agent决策不一致 | 优先级+置信度 |
| 时序冲突 | 并发操作时序不确定 | 时间戳排序 |
| 资源冲突 | 多个Agent竞争同一资源 | 分配策略 |

---

## 附录

### A. 专家Agent能力矩阵

| Agent | 核心能力 | 输入数据 | 输出产物 |
|-------|----------|----------|----------|
| 故障诊断 | 故障检测、定位、抢修策略 | SCADA、PMU、保护事件 | 故障报告、抢修方案 |
| 负荷预测 | 多周期负荷预测、曲线优化 | 历史负荷、天气、节假日 | 预测曲线、优化建议 |
| 设备健康 | 寿命预测、健康度评估 | 运维数据、在线监测 | 健康报告、维护建议 |
| 智能客服 | 工单分类、投诉预判、回复生成 | 工单文本、客户画像 | 分类结果、回复内容 |
| 调度优化 | 发电调度、输电优化 | 负荷预测、机组信息、网络拓扑 | 调度计划、优化方案 |
| 知识库 | 知识检索、知识图谱、语义理解 | 查询请求、上下文 | 检索结果、答案 |

### B. 性能指标

| Agent | 响应延迟 | 并发处理 | 准确率 |
|-------|----------|----------|--------|
| 故障诊断 | <5秒 | 100/分钟 | 95% |
| 负荷预测 | <30秒 | 10/分钟 | 97% |
| 设备健康 | <60秒 | 10/分钟 | 90% |
| 智能客服 | <2秒 | 1000/分钟 | 98% |
| 调度优化 | <60秒 | 10/分钟 | 95% |
| 知识库 | <1秒 | 500/分钟 | 92% |

### C. 集成接口

| 系统 | 接口类型 | 数据内容 |
|------|----------|----------|
| SCADA | IEC61850/IEC104 | 实时数据、告警 |
| PMS | REST API | 设备台账、维护历史 |
| OMS | REST API | 工单流转 |
| TMS | REST API | 交易数据 |
| GIS | REST API/GIS服务 | 电网拓扑、地理信息 |
| 95598 | REST API | 工单、客户信息 |

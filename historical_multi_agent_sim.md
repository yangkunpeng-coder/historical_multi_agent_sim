# 系统架构与实现说明

> 本文描述仓库当前代码中的实现边界。规划接口、可复用模块与已经接入 County Exam 场景的能力会分别说明，避免将扩展入口误写成已经完成的仿真功能。

## 1. 设计原则

1. **状态由 Python 持有。** Agent、World、地点、活动与社会关系状态由 Python 数据模型和事件处理器管理。
2. **模型只提出行为。** LLM 返回结构化 Decision，不直接写入角色、空间或关系状态。
3. **行为必须经过工具与事件。** 工具负责参数验证和事件调度；事件处理器执行实际状态变更。
4. **仿真时间由事件驱动。** 引擎推进到下一条事件的触发时间，不依赖固定时间步长轮询。
5. **事件结果可追踪。** 已执行、失败和取消的事件可写入内存存储或 JSONL 文件。

## 2. 系统总览

```mermaid
flowchart TD
    A[Environment Event] --> B[World Recipient Resolver]
    B --> C[Perception Event]
    C --> D[Agent Memory]
    C --> E[Context Builder]
    D --> E
    E --> F[DeepSeek Client / Offline Policy]
    F --> G[Pydantic Decision]
    G --> H[Tool Registry]
    H --> I[Scheduler]
    I --> J[Event Queue]
    J --> K[Simulation Engine]
    K --> L[Python Event Handler]
    L --> M[Agent / World / Social State]
    K --> N[Event Store]
    M -. new perception or follow-up .-> C
```

系统按职责划分为事件引擎、世界与角色模型、ReAct 决策、工具接口、社会关系、活动空间和事件存储。场景负责组装这些组件并注册事件处理器。

## 3. 离散事件引擎

### 3.1 SimulationClock

`SimulationClock` 维护当前仿真时间：

- 初始化时间必须带时区信息；
- `advance_to()` 不允许将时钟回拨；
- `after()` 不允许负时间间隔。

County Exam 场景使用 UTC+08:00 时区，起始时间为 1850-03-10 08:00。

### 3.2 Event 数据结构

每条 `Event` 包含：

- `event_id`、`event_type`、`trigger_time`、`priority`；
- 可选的 `sender_id` 与 `receiver_id`；
- `payload`；
- `status` 与可选错误信息 `error`。

状态枚举为 `PENDING`、`EXECUTED`、`FAILED` 和 `CANCELLED`。优先级字段限制在 0–100。

### 3.3 EventQueue 与 Scheduler

事件队列使用堆结构，排序键为：

```text
(trigger_time.timestamp(), priority, insertion_sequence)
```

先按触发时间排序，再按优先级排序；**优先级数值越小，执行顺序越靠前**。若时间与优先级相同，则以单调递增的插入序号保证稳定顺序。

`Scheduler.schedule()` 是项目约定的唯一公开事件调度入口，负责：

- 生成 UUID 事件 ID；
- 接受绝对触发时间或相对延迟（二者不能同时提供）；
- 拒绝早于当前仿真时间的事件；
- 将事件交给队列内部的 `_push()` 方法。

### 3.4 SimulationEngine

`SimulationEngine.run(max_events)` 从队列中取出事件，将仿真时钟推进到事件触发时间，再调用对应处理器。

- 找不到处理器或处理器抛出异常时，事件标记为 `FAILED` 并记录错误；
- 已取消事件会被记录，但不会执行处理器；
- 单个事件失败不会终止整个事件循环；
- 每条实际处理的事件都会写入 Event Store。

## 4. World 与事件传播

`World` 持有 AgentRegistry 和离散地点集合。环境事件通过 `resolve_recipients()` 解析接收者，支持四种受众范围：

| 受众 | 解析方式 |
| --- | --- |
| `GLOBAL` | 全部角色 |
| `ROLE` | 指定社会角色 |
| `LOCATION` | 指定地点中的角色 |
| `DIRECT` | 指定角色 ID |

环境事件本身不直接让 LLM 执行动作，而是为接收者安排 Perception Event。感知处理器将观察内容写入角色记忆，再安排 Agent Decision Event。

## 5. HistoricalAgent 与规划

每个 `HistoricalAgent` 由以下组件组成：

- **AgentProfile：** ID、姓名、年龄、角色、背景和性格特征；
- **AgentState：** 位置、健康、精力、金钱、知识、当前活动和可用状态；
- **Memory：** 时间戳、内容、重要性和元数据；默认容量 200；
- **GoalManager：** 管理目标状态、优先级和长期标记；
- **PlanManager：** 管理计划及其任务；
- **RelationshipManager：** 保存该角色指向其他角色的有向关系；
- **ActivityManager：** 管理活动日程与活动效果。

规划数据结构支持 Goal、Plan 和 Task。Task 可以声明依赖任务、动作名称、动作参数、优先级和状态；`Plan.ready_tasks()` 只返回依赖均已完成的待执行任务。当前 `Planner` 是规则式基线实现，尚不是自主的 LLM 规划器。

## 6. ReAct 决策流程

### 6.1 上下文构建

`build_prompt()` 当前包含：

1. Agent Profile；
2. Agent State；
3. 当前 Perception；
4. 最近 5 条 Memory；
5. 活跃 Goal；
6. 可用 Tool 名称。

### 6.2 Decision Schema

模型输出由 Pydantic `Decision` 校验，字段包括：

| 字段 | 含义 |
| --- | --- |
| `thought_summary` | 简短决策摘要，最多 500 个字符 |
| `action_name` | 工具名称，可为空 |
| `action_arguments` | 工具参数字典 |
| `finish` | 是否结束本轮决策 |

提示词明确要求只输出简短决策依据，不要求输出详细思维过程。若 `finish=true` 或 `action_name` 为空，本轮不会调用工具。

### 6.3 LLM 与离线回退

`DeepSeekClient` 通过 Chat Completions 接口发送请求，使用 JSON Object 响应格式。模型、API Base URL 和 API Key 由 Settings 提供。

当前 ReAct Engine 在以下情况使用离线策略：

- 未配置 API Key；
- 捕获到 DeepSeek 请求错误；
- JSON 解析失败；
- Decision Schema 校验失败。

当前离线策略是 County Exam 演示专用规则：收到 `exam_announced` 感知时选择学习；学习完成且知识值达到阈值时选择前往考院。它不是面向任意历史情境的通用规划算法。

## 7. Tool 与状态更新边界

工具通过 `ToolContext` 获得执行角色、World、Scheduler 和 MovementService。每个工具返回 `ToolResult`，包含成功标记、消息和关联事件 ID。

| 工具 | 参数检查与调度行为 |
| --- | --- |
| `send_letter` | 检查收件角色和书信内容，安排书信创建事件；处理器再安排延迟送达事件 |
| `move_to` | 检查目的地和路线，安排移动开始事件；到达事件触发位置更新 |
| `study` | 检查学习时长和描述，安排活动开始事件；活动完成时更新知识与精力 |
| `socialize` | 检查双方角色及同地条件，安排社会交互事件 |

工具不会直接调用 `World.move_agent()` 或直接修改 AgentState。移动、活动、书信送达和社会关系变化都由 Python 事件处理器完成。

## 8. 社会关系、活动与空间

### 8.1 社会关系

关系是有向的五维向量：

```text
(trust, affinity, familiarity, cooperation, conflict)
```

Trust 和 Affinity 范围为 -100 到 100；Familiarity、Cooperation 和 Conflict 范围为 0 到 100。RelationshipUpdatePolicy 根据交互类型选择固定增量，并将更新结果裁剪到合法范围。

这些数值是当前演示规则，不是从历史或社会科学数据拟合得到的参数。

### 8.2 活动系统

活动类型包括 REST、WORK、STUDY、OFFICIAL_DUTY、SOCIAL、TRAVEL 和 SPECIAL_TASK。ActivityManager 提供活动调度、日程槽位安排和按类型计算状态效果的接口。

当前 County Exam 场景使用学习活动和移动事件；DailyRoutine 与 InterruptPolicy 已有模块实现，但没有在该演示场景中自动构建完整的日常作息循环。

### 8.3 离散空间

Location 包含 ID、名称、地点类型和容量。MovementService 根据地点对查询移动耗时；若正向路线不存在，会尝试反向路线。到达处理器通过 World 检查目标地点容量，再更新 AgentState.location_id。

## 9. County Exam 场景

当前完整组装的演示场景为 `CountyExamScenario`：

- 起始时间：1850-03-10 08:00（UTC+08:00）；
- 角色：李明（19 岁士子）与王先生（52 岁塾师）；
- 地点：李家、王氏私塾、江宁县考院；
- 初始知识值：李明 6，王先生 80；
- 李明的计划：先温习经义，再前往考院；
- 离线策略：收到县试告示后安排 180 分钟学习，学习完成且知识值达到阈值后前往考院。

在当前规则下，学习完成时知识值由 6 增至 10；从李家前往考院的移动耗时为 90 分钟。场景测试验证角色最终抵达考院、知识值为 10、计划完成且事件无失败。

此时间线是程序内的演示设定，不是县试历史记录，也不意味着角色已通过考试。

## 10. 运行与测试

安装：

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\Activate.ps1
# Linux / WSL: source .venv/bin/activate
python -m pip install -e .
```

离线演示：

```bash
python main.py --offline --max-events 100 --event-log demo_offline.jsonl
```

测试：

```bash
python -m unittest discover -s tests -v
```

仓库当前有 4 个测试模块、7 个测试用例，覆盖事件队列、异常恢复、调度限制、任务依赖、工具边界和县试场景。

## 11. 当前范围与扩展边界

- `scenarios/county_exam.py` 是完整组装的演示场景。
- `scenarios/taxation.py` 与 `scenarios/court_case.py` 提供环境事件辅助函数，不是完整的征税或司法仿真系统。
- 离线策略只覆盖县试演示中的少数感知类型。
- 当前仓库没有批量实验管理、结果统计或史料参数校准流程。
- 若用于研究，应补充可追溯史料来源、参数依据、实验设计、结果记录和校准方法。

扩展时应继续遵守三条边界：模型输出结构化 Decision；工具把行为转换为事件；Python 事件处理器负责状态更新。

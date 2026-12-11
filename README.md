<div align="center">

# Historical Multi-Agent Simulation

**事件驱动的 LLM 历史社会多智能体仿真框架**

Discrete-Event Simulation · LLM Agents · Social Modeling · ReAct

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063)
![LLM](https://img.shields.io/badge/LLM-DeepSeek%20%7C%20Offline-4D6BFE)
![Version](https://img.shields.io/badge/Version-0.1.0-64748B)

[项目定位](#项目定位) · [系统架构](#系统架构) · [智能体建模](#智能体建模) · [仿真案例](#仿真案例) · [快速开始](#快速开始)

</div>

<div align="center">
  <img src="docs/readme-tables/01-project-metrics.svg" alt="项目核心模块指标" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 行为工具 | 事件传播范围 | 活动类型 | 社会关系维度 |
| :--- | :--- | :--- | :--- |
| 4 | 4 | 7 | 5 |

</details>

## 项目定位

本项目是一个将大语言模型（LLM）决策与 Python 离散事件仿真结合的历史社会多智能体框架。它关注具有身份、状态、记忆、目标和社会关系的角色，如何在共享的历史情境中感知事件、选择行动，并通过规则约束影响世界状态。

**核心原则是决策与执行分离：**

- **LLM / 离线策略负责决策：** 理解角色当前情境，从可用行为工具中选择动作并生成结构化参数。
- **Python 仿真引擎负责执行：** 管理仿真时间、事件顺序、工具校验、空间约束、关系规则和状态更新。
- **事件系统负责连接两者：** 行为意图先转换为事件，再由注册的事件处理器执行，形成可追踪的状态变化。

当前仓库提供可运行的 County Exam（晚清县试准备）MVP：支持 DeepSeek 决策，也支持无需 API Key 的离线确定性策略。项目定位是可扩展的仿真原型，不是已经完成史料校准的历史重建系统。

## 系统架构

### 端到端事件流

```mermaid
flowchart TD
    A[环境事件 Environment] --> B[受众解析 Recipient Resolver]
    B --> C[角色感知 Perception]
    C --> D[上下文构建 Context Builder]
    D --> E[DeepSeek / Offline Policy]
    E --> F[Pydantic Decision 校验]
    F --> G[Tool Registry]
    G --> H[Scheduler]
    H --> I[Priority Event Queue]
    I --> J[Python Event Handler]
    J --> K[Agent / World / Social State]
    J --> L[Event Store]
    K -. 后续事件触发新的感知 .-> C
```

### 核心模块分工

<div align="center">
  <img src="docs/readme-tables/02-system-components.svg" alt="系统核心组件与职责" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 模块 | 主要职责 | 执行边界 |
| :--- | :--- | :--- |
| Event Engine | 维护仿真时钟、事件队列、调度器与处理器注册 | 按事件时间推进；Python 处理器执行状态变更 |
| Historical Agent | 保存身份、状态、记忆、目标、计划、关系与活动 | 为每个角色维护独立上下文与状态 |
| ReAct Engine | 组织上下文、请求 LLM 或调用离线策略、校验 Decision | 只输出结构化行为决策，不直接写入世界状态 |
| Tool Registry | 按动作名称分发工具并验证参数 | 把行为意图转换为待处理事件 |
| World & Social | 管理角色、地点、受众解析与关系更新规则 | 通过事件处理器执行空间和关系变化 |
| Event Store | 提供内存事件记录与 JSONL 持久化 | 保存事件执行状态与错误信息 |

</details>

### 1. 离散事件引擎

仿真不是按固定时间步长遍历所有角色，而是直接推进到事件队列中下一条事件的触发时间。队列的排序键为：

```text
(trigger_time, priority, insertion_sequence)
```

先比较触发时间；同一时刻按优先级排序，**数值越小越先执行**；时间和优先级都相同时，按稳定插入顺序执行。

<div align="center">
  <img src="docs/readme-tables/03-event-engine.svg" alt="离散事件引擎组件" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 组件 | 核心职责 | 实现要点 |
| :--- | :--- | :--- |
| SimulationClock | 维护当前仿真时间 | 要求时区感知时间；禁止时间倒退 |
| EventQueue | 按触发时间和优先级取出事件 | 堆结构；稳定插入序号作为第三排序键 |
| Scheduler | 创建并安排事件 | 生成 UUID；支持指定时间或延迟；拒绝过去事件 |
| SimulationEngine | 推进时钟并分发事件 | 执行已注册处理器；单个事件失败后继续循环 |
| EventStore | 记录事件结果 | 支持 InMemoryEventStore 与 JsonlEventStore |

</details>

`SimulationClock` 使用带时区的 `datetime`，拒绝时间倒退；`Scheduler.schedule()` 支持指定触发时间或相对延迟，并拒绝将事件安排到过去。事件状态包括 `PENDING`、`EXECUTED`、`FAILED` 和 `CANCELLED`。处理器发生异常时，引擎会记录失败事件并继续处理后续事件。

事件传播支持四种受众：`GLOBAL`、`ROLE`、`LOCATION` 和 `DIRECT`。`World.resolve_recipients()` 根据受众范围解析接收角色，再为其安排感知事件。

源码：[SimulationClock](core/clock.py) · [EventQueue](core/event_queue.py) · [Scheduler](core/scheduler.py) · [SimulationEngine](core/simulation_engine.py) · [World](core/world.py)

### 2. ReAct 决策与工具边界

感知事件触发决策。Context Builder 当前将以下信息组织为模型输入：

- 角色档案与当前状态；
- 当前感知事件；
- 最近 5 条记忆；
- 活跃目标；
- 当前可用工具名称。

模型需要输出 `Decision`，包括 `thought_summary`、`action_name`、`action_arguments` 和 `finish`。`thought_summary` 用于保存简短决策摘要，不要求输出详细思维过程。Decision 通过 Pydantic 校验后，ReAct Engine 才会按动作名称查询 Tool Registry。

两种决策模式：

- **LLM Mode：** 调用 DeepSeek Chat Completions 接口，请求 JSON Object 格式的结果。
- **Offline Mode：** 使用县试场景的确定性规则，不依赖外部模型服务。

当未配置 API Key，或发生代码中已捕获的请求、JSON 解析及 Decision 校验异常时，ReAct Engine 使用离线策略回退。工具执行结果会返回成功状态、消息和关联事件 ID。

<div align="center">
  <img src="docs/readme-tables/05-tools-events.svg" alt="行为工具与事件映射" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 工具 | 前置检查 | 事件与结果 |
| :--- | :--- | :--- |
| send_letter | 校验目标角色与书信内容 | 1 分钟后创建书信事件；处理器再安排 2 小时后的送达事件 |
| move_to | 校验目的地、角色和路线 | 调度移动开始事件；按路线耗时安排到达事件 |
| study | 校验学习时长与活动描述 | 调度活动开始与结束；完成后按规则增加知识、消耗精力 |
| socialize | 检查目标角色存在且双方同处一地 | 调度社会交互事件；由 Python 规则更新双方关系 |

</details>

工具只负责参数检查和事件调度，不直接修改 Agent 或 World 状态。具体状态变更由 `SimulationEngine` 中注册的 Python 事件处理器完成。

源码：[ReActEngine](reasoning/react_engine.py) · [Decision](reasoning/decision_schema.py) · [Prompt Builder](reasoning/prompts.py) · [Tool Registry](tools/registry.py) · [Tools](tools/social_tools.py)

## 智能体建模

### 角色、记忆与规划

每个 `HistoricalAgent` 组合身份档案、动态状态、记忆、目标、计划、关系管理器和活动管理器。ReAct Engine 在场景构建时注入。

<div align="center">
  <img src="docs/readme-tables/04-agent-model.svg" alt="智能体内部建模" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 组成 | 保存内容 | 关键机制 |
| :--- | :--- | :--- |
| Profile | 姓名、年龄、社会角色、背景与性格特征 | Pydantic 数据模型 |
| State | 位置、健康、精力、金钱、知识、当前活动与可用状态 | 字段范围校验 |
| Memory | 时间戳、内容、重要性与元数据 | 默认容量 200；超容量时按重要性和时间淘汰 |
| Goal | 目标描述、优先级、长期标记与状态 | 按优先级返回活跃目标 |
| Plan & Task | 动作、参数、依赖任务、优先级与完成状态 | 依赖未完成时任务不会进入 ready 队列 |
| Relationship | 角色对其他角色的有向关系 | 信任、亲近度、熟悉度、合作、冲突五维 |
| Activity | 当前活动、日程槽位与活动效果 | 活动开始和结束由事件调度 |

</details>

规划系统以 Goal、Plan 和 Task 表示目标分解。Task 可声明依赖任务、优先级和状态；只有依赖任务全部完成的待执行任务才会进入 ready 列表。当前 `Planner` 是规则式基线接口，便于后续替换或扩展规划策略。

记忆默认容量为 200 条。新增记忆超过容量时，当前实现按重要性和时间排序后淘汰优先级较低、时间较早的记录；上下文构建只取最近 5 条记忆。

源码：[HistoricalAgent](agents/agent.py) · [Memory](agents/memory.py) · [Goal](planning/goal.py) · [Plan / Task](planning/plan.py) · [Planner](planning/planner.py)

### 社会关系建模

社会关系是有向关系：`i → j` 与 `j → i` 分别存储。每个方向包含五个维度：

<div align="center">
  <img src="docs/readme-tables/06-relationship-dimensions.svg" alt="社会关系五维结构" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 维度 | 英文名称 | 取值范围 | 解释 |
| :--- | :--- | :--- | :--- |
| T | Trust | -100 ～ 100 | 信任程度 |
| A | Affinity | -100 ～ 100 | 亲近程度 |
| F | Familiarity | 0 ～ 100 | 熟悉程度 |
| C | Cooperation | 0 ～ 100 | 合作倾向 |
| D | Conflict | 0 ～ 100 | 冲突程度 |

</details>

交互事件触发 `RelationshipUpdatePolicy`。当前规则增量如下：

<div align="center">
  <img src="docs/readme-tables/07-relationship-rules.svg" alt="关系更新规则增量" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 交互类型 | 信任 | 亲近度 | 熟悉度 | 合作 | 冲突 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 帮助（help） | +8 | +5 | +3 | +5 | 0 |
| 交谈（conversation） | +1 | +2 | +4 | 0 | 0 |
| 冲突（conflict） | -8 | -5 | +2 | 0 | +10 |
| 书信（letter） | +1 | 0 | +2 | 0 | 0 |

</details>

每个维度更新后都会被限制在模型定义的合法范围内。对于未显式配置的交互类型，当前策略默认只增加 1 点熟悉度。上述数值属于演示规则，不应解读为经过经验数据估计的社会科学参数。

源码：[Relationship](social/relationship.py) · [RelationshipManager](social/relationship_manager.py) · [RelationshipUpdatePolicy](social/update_policy.py)

### 日常活动与离散空间

活动系统使用粗粒度类别表示角色的日常行为，活动结束时由 Python 规则更新角色状态：

<div align="center">
  <img src="docs/readme-tables/08-activity-effects.svg" alt="活动类型与状态效果" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 活动类型 | 精力变化 | 其他状态变化 |
| :--- | :--- | :--- |
| 休息（REST） | +25 | — |
| 工作（WORK） | -15 | 金钱 +2 |
| 学习（STUDY） | -10 | 知识 +4 |
| 公务（OFFICIAL_DUTY） | -12 | — |
| 社交（SOCIAL） | -5 | — |
| 移动（TRAVEL） | -10 | — |
| 特殊任务（SPECIAL_TASK） | -15 | — |

</details>

活动模块还提供日程槽位、按日安排活动和中断策略接口；当前 County Exam 演示主要使用学习与移动事件，并未自动运行完整日常作息模拟。

空间系统使用离散地点，不使用连续 GPS 坐标。地点包含类型与容量；移动服务根据起点和终点查询耗时，若未配置正向路线，会尝试查询反向路线。角色到达时由 World 检查地点容量并更新位置。

源码：[Activity System](activity/) · [Location](spatial/location.py) · [MovementService](spatial/movement.py)

## 仿真案例：County Exam

### 场景设定

场景时间从 **1850 年 3 月 10 日 08:00（UTC+08:00）** 开始。开场环境事件向 `scholar` 角色发布“三日后举行县试”的告示。世界中包含两名角色：

<div align="center">
  <img src="docs/readme-tables/10-scenario-agents.svg" alt="县试演示角色初始状态" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 角色 | 身份与特征 | 初始知识 | 初始金钱 | 初始地点 |
| :--- | :--- | :--- | :--- | :--- |
| 李明 | 19 岁士子；勤勉、谨慎 | 6 | 8 | 李家 |
| 王先生 | 52 岁塾师；严谨 | 80 | 30 | 王氏私塾 |

</details>

李明的长期目标是通过本年度县试。预设备考计划包含两个有依赖关系的任务：先温习经义，再前往考院。场景中的地点和移动耗时为演示参数：

<div align="center">
  <img src="docs/readme-tables/09-spatial-routes.svg" alt="县试场景离散空间与路线" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 起点 | 终点 | 移动耗时 | 地点容量 |
| :--- | :--- | :--- | :--- |
| 李家（li_home） | 王氏私塾（academy） | 30 分钟 | 李家：8；私塾：30 |
| 李家（li_home） | 江宁县考院（exam_hall） | 90 分钟 | 考院：500 |
| 王氏私塾（academy） | 江宁县考院（exam_hall） | 60 分钟 | — |

</details>

### 离线策略演示时间线

在离线策略下，告示触发学习行为；学习完成后，策略根据知识状态选择前往考院。场景测试断言李明最终位于考院、知识值达到 10、计划完成且事件没有失败。

<div align="center">
  <img src="docs/readme-tables/11-scenario-timeline.svg" alt="离线县试演示事件时间线" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 仿真时间 | 事件阶段 | 状态变化 |
| :--- | :--- | :--- |
| 08:00 | 县衙张榜 | 士子收到县试告示并形成感知记忆 |
| 08:00 | 决策与学习开始 | 离线策略选择 study，安排 180 分钟温习经义 |
| 11:00 | 学习完成 | 知识值由 6 增至 10，学习任务标记完成 |
| 11:00 | 启程前往考院 | 离线策略选择 move_to，安排 90 分钟移动 |
| 12:30 | 抵达考院 | 更新角色位置，备考计划中的任务全部完成 |

</details>

以上是当前场景配置与离线策略下的演示轨迹，不表示角色通过了县试，也不构成历史事件考证。

运行结束后，程序输出处理事件数、仿真时间、角色位置、角色状态、近期记忆、计划完成情况和事件日志路径。JSONL 文件采用追加写入方式。

源码：[CountyExamScenario](scenarios/county_exam.py) · [Scenario Test](tests/test_scenario.py)

## 快速开始

### 环境要求

- Python 3.11 或更高版本
- Pydantic 2（由 `pyproject.toml` 声明安装）

### 安装

Windows PowerShell：

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e .
```

Linux / WSL：

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

### 运行离线演示

无需 API Key：

```bash
python main.py --offline --max-events 100 --event-log demo_offline.jsonl
```

### 运行测试

```bash
python -m unittest discover -s tests -v
```

当前测试套件包含 4 个测试模块、7 个测试用例，覆盖事件排序与异常恢复、过去时间调度限制、任务依赖、工具不直接修改世界状态，以及县试离线场景。

## DeepSeek 接入

设置 API Key 后运行：

Windows PowerShell：

```powershell
$env:DEEPSEEK_API_KEY = "你的密钥"
python main.py --event-log demo_llm.jsonl
```

Linux / WSL：

```bash
export DEEPSEEK_API_KEY="你的密钥"
python main.py --event-log demo_llm.jsonl
```

<div align="center">
  <img src="docs/readme-tables/12-environment-config.svg" alt="DeepSeek 与运行环境配置" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 环境变量 | 默认值 | 用途 |
| :--- | :--- | :--- |
| DEEPSEEK_API_KEY | 未设置 | DeepSeek API 密钥；未设置时使用离线策略 |
| DEEPSEEK_BASE_URL | https://api.deepseek.com | 模型服务 API 基础地址 |
| DEEPSEEK_MODEL | deepseek-v4-flash | 模型标识，可按服务端支持情况覆盖 |
| LOG_LEVEL | INFO | Python 日志级别 |

</details>

模型请求使用 JSON Object 输出格式，并在请求参数中关闭 thinking。默认请求超时时间为 30 秒。若未配置 API Key，程序使用离线策略；模型请求、JSON 解析或 Decision 校验发生已捕获异常时，也会回退到离线策略。

### 命令行参数

<div align="center">
  <img src="docs/readme-tables/13-cli-options.svg" alt="命令行参数" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| --offline | 关闭 LLM | 强制使用县试离线确定性策略 |
| --max-events | 100 | 单次运行最多处理的事件数 |
| --event-log | simulation_events.jsonl | JSONL 事件日志路径；以追加方式写入 |

</details>

## 项目结构

<div align="center">
  <img src="docs/readme-tables/14-project-structure.svg" alt="项目目录结构与职责" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 目录 / 文件 | 职责 |
| :--- | :--- |
| core/ | 仿真时钟、事件、优先队列、调度器、引擎与世界模型 |
| agents/ | 角色身份、状态、感知、记忆与注册表 |
| planning/ | 目标、计划、任务依赖与规划触发接口 |
| reasoning/ | ReAct 决策、Prompt、Decision Schema 与 DeepSeek 客户端 |
| tools/ | 工具接口、注册表与书信/移动/学习/社交工具 |
| social/ | 有向社会关系、关系管理与更新策略 |
| activity/ | 活动类型、日程、活动管理与中断策略 |
| spatial/ | 离散地点与移动耗时查询 |
| scenarios/ | 县试场景，以及征税告示/案件传票事件辅助函数 |
| storage/ | 内存事件存储与 JSONL 持久化 |
| config/ · tests/ | 运行配置与单元测试 |
| main.py · pyproject.toml | 命令行入口、项目元数据与依赖 |

</details>

## 扩展方式

<div align="center">
  <img src="docs/readme-tables/15-extension-points.svg" alt="框架扩展入口" width="100%" />
</div>

<details>
<summary><strong>查看原始表格（可复制、可检索）</strong></summary>

| 扩展方向 | 接入位置 | 约束 |
| :--- | :--- | :--- |
| 新增行为工具 | tools/ + ToolRegistry | 校验参数并调度事件，不直接修改世界状态 |
| 新增事件类型 | config/constants.py + SimulationEngine | 定义事件类型并注册 Python 处理器 |
| 新增历史场景 | scenarios/ + Scenario | 组装角色、地点、工具、规则和初始事件 |
| 替换模型服务 | reasoning/DeepSeekClient 适配接口 | 保持 complete(prompt) -> str，再经 Decision 校验 |
| 调整社会规则 | social/RelationshipUpdatePolicy | 关系变化由 Python 规则计算并裁剪到合法范围 |

</details>

## 当前实现范围与注意事项

- **历史真实性：** 县试时间、角色属性、路线耗时、知识增量和关系变化均为演示参数，尚未经过史料校准。
- **离线策略范围：** 当前确定性回退策略围绕县试演示中的告示与学习完成事件编写，不是通用的历史角色规划器。
- **场景完成度：** `CountyExamScenario` 是当前完整组装的演示场景；征税告示与案件传票模块提供事件辅助函数，不等同于完整的征税或司法仿真场景。
- **实验能力：** 当前仓库提供单次事件驱动演示和基础单元测试，尚未包含批量实验管理、统计分析或史料参数校准流程。

## 技术设计文档

更细致的模块边界、事件生命周期、决策流程和当前实现范围见 [系统架构与实现说明](historical_multi_agent_sim.md)。

---

<div align="center">

**Historical Multi-Agent Simulation · Python 3.11+ · Pydantic 2**

</div>

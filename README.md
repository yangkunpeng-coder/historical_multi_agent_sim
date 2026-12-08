<div align="center">

# Historical Multi-Agent Simulation

**事件驱动的 LLM 多智能体历史社会仿真框架**

Discrete-Event Simulation · LLM Agents · Social Modeling · ReAct

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-4D6BFE)
![Version](https://img.shields.io/badge/Version-0.1.0-64748B)

[项目概述](#项目概述) · [核心设计](#核心设计) · [多智能体建模](#多智能体建模) · [仿真案例](#仿真案例) · [快速开始](#快速开始)

</div>

| 行为工具 | 事件传播范围 | 活动类型 | 社会关系维度 |
| :---: | :---: | :---: | :---: |
| **4** | **4** | **7** | **5** |

## 项目概述

本项目是一个结合大语言模型（LLM）与离散事件仿真的历史社会模拟框架，探索具有身份、目标、记忆、社会关系和行为约束的智能体如何在共享环境中进行决策与交互。

核心设计是 **LLM 决策与 Python 仿真执行分离**：模型负责理解情境与选择行为，Python 负责全局时间、事件调度、规则执行和世界状态更新。智能体通过结构化决策与工具接口参与仿真，行为产生的状态变化由事件处理器按规则执行。

框架集成事件引擎、自研 ReAct 决策接口、目标与计划管理、角色记忆、社会关系、粗粒度活动、离散空间及事件日志，支持 DeepSeek 在线决策和无需模型 API 的离线确定性策略。

当前版本以晚清县试准备场景作为 MVP 演示，为进一步研究多智能体行为与历史社会仿真提供模块化基础。

## 核心设计

### 1. 决策与执行分离

| LLM Decision · 行为决策层 | Python Engine · 仿真执行层 |
| --- | --- |
| 理解角色身份与当前情境 | 管理全局仿真时钟 |
| 结合近期记忆与活跃目标 | 调度事件并执行处理器 |
| 选择行为工具及参数 | 校验工具参数与行为条件 |
| 输出结构化行为决策 | 更新角色、空间和社会关系状态 |

LLM 不直接修改世界状态。行为决策通过 Pydantic 校验后交由工具执行，工具负责调度事件，具体的状态更新由 Python 事件处理器完成。

```text
Environment Event → Perception → Agent Context
                                      ↓
                             LLM / Offline Policy
                                      ↓
                             Structured Decision
                                      ↓
                          Tool Validation & Dispatch
                                      ↓
                              Event Scheduling
                                      ↓
                            Python Event Handler
                                      ↓
                        Agent / World / Social State
```

### 2. 离散事件仿真引擎

仿真按照事件的触发时间推进，不需要以固定时间步长反复遍历所有智能体。

事件队列采用堆结构，排序键为：

$$
K(e_i)=(t_i,p_i,s_i)
$$

其中，$t_i$ 为触发时间，$p_i$ 为事件优先级（数值越小越优先），$s_i$ 为稳定插入序号。相同时间和优先级的事件保持插入顺序。

| 组件 | 核心职责 |
| --- | --- |
| [SimulationClock](core/clock.py) | 管理仿真时间与时间推进 |
| [EventQueue](core/event_queue.py) | 按触发时间、优先级及稳定序号管理事件 |
| [Scheduler](core/scheduler.py) | 统一事件创建和调度入口，拒绝过去时间的事件 |
| [SimulationEngine](core/simulation_engine.py) | 推进时钟、分发事件、执行注册的处理器 |
| [EventStore](storage/event_store.py) | 提供内存和 JSONL 事件记录接口 |

环境事件支持四种传播范围：全局（Global）、角色（Role）、位置（Location）和指定对象（Direct）。世界对象根据传播规则解析接收者，再为对应智能体调度感知事件。

源码：[事件传播与世界模型](core/world.py)

### 3. 自研 ReAct 决策接口

由感知事件触发角色决策。Context Builder 将角色身份、当前状态、感知内容、近期记忆、活跃目标及可用工具组织为模型输入。

模型输出采用结构化 `Decision`：

```json
{
  "thought_summary": "县试将近，应先温习经义。",
  "action_name": "study",
  "action_arguments": {
    "duration_minutes": 180,
    "description": "温习经义"
  },
  "finish": false
}
```

决策经 Pydantic 校验后，ReAct Engine 根据动作名称从 Tool Registry 获取工具，执行相应参数检查和事件调度。后续感知事件可以再次触发决策，形成事件驱动的行为反馈链。

支持两种决策模式：

- **LLM Mode：** 通过 DeepSeek 接口生成情境相关的行为决策。
- **Offline Mode：** 使用确定性规则完成县试演示，无需 API Key。

源码：[ReAct Engine](reasoning/react_engine.py) · [Decision Schema](reasoning/decision_schema.py) · [Context Builder](reasoning/prompts.py)

### 4. Tool 与 Event 执行边界

| 行为工具 | 事件机制 |
| --- | --- |
| `send_letter` | 调度书信创建事件，由处理器安排延迟送达 |
| `move_to` | 根据离散位置与移动耗时，调度出发和到达事件 |
| `study` | 调度学习活动，完成时按规则更新角色状态 |
| `socialize` | 检查双方位置，调度社会交互与关系更新事件 |

工具负责将行为意图转化为结构化事件；`Scheduler.schedule()` 是统一的公开调度入口。事件处理结果保存至 Event Store，便于追踪仿真过程。

源码：[Tool Registry](tools/registry.py) · [行为工具](tools/social_tools.py)

## 多智能体建模

### 角色、记忆与规划

| 模块 | 建模机制 |
| --- | --- |
| [Agent Profile & State](agents/) | 角色身份、年龄、社会角色、背景、性格特征及当前位置、精力、金钱和知识状态 |
| [Memory](agents/memory.py) | 带时间戳、重要性和元数据的记忆；默认容量 200，支持近期记忆检索和基于重要性、时间的淘汰 |
| [Goal & Planning](planning/) | 目标与计划管理、长短期标记、任务依赖、优先级、就绪任务查询及完成状态 |

智能体以独立的数据结构保存自身状态与记忆，感知事件可以更新记忆并触发新的行为决策。

### 社会关系建模

社会关系采用有向的五维关系模型。对于智能体 $i$ 到智能体 $j$ 的关系，记为：

$$
\mathbf r_{ij}=(T_{ij},A_{ij},F_{ij},C_{ij},D_{ij})^{\mathsf T}
$$

| 维度 | 含义 | 规则取值范围 |
| --- | --- | :---: |
| $T$ · Trust | 信任 | -100 ～ 100 |
| $A$ · Affinity | 亲近度 | -100 ～ 100 |
| $F$ · Familiarity | 熟悉度 | 0 ～ 100 |
| $C$ · Cooperation | 合作 | 0 ～ 100 |
| $D$ · Conflict | 冲突 | 0 ～ 100 |

社会交互触发由 Python 定义的关系更新规则：

$$
\mathbf r'_{ij}=\operatorname{clip}(\mathbf r_{ij}+\Delta\mathbf r_{\mathrm{event}})
$$

其中，$\Delta\mathbf r_{\mathrm{event}}$ 为交互类型对应的规则增量，$\operatorname{clip}$ 将各维度限制在相应范围内。

| 交互类型 | 信任 | 亲近度 | 熟悉度 | 合作 | 冲突 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 帮助 | +8 | +5 | +3 | +5 | 0 |
| 交谈 | +1 | +2 | +4 | 0 | 0 |
| 冲突 | -8 | -5 | +2 | 0 | +10 |
| 书信 | +1 | 0 | +2 | 0 | 0 |

这些增量是当前演示模型的规则设定，可通过扩展 RelationshipUpdatePolicy 调整。

源码：[关系模型](social/relationship.py) · [关系更新策略](social/update_policy.py)

### 日常活动与离散空间

**Activity System** 采用粗粒度活动建模，支持休息、工作、学习、公务、社交、移动和特殊任务七类活动，以及日程与活动调度接口。活动完成时由事件处理器按规则更新角色状态。

**Spatial System** 采用离散位置而非连续地理坐标，支持地点容量、角色位置查询、地点之间的移动耗时及到达事件，为角色行为和社会交互提供空间约束。

源码：[Activity System](activity/) · [Spatial System](spatial/)

## 仿真案例

### County Exam · 晚清县试准备

演示场景设定于 1850 年 3 月 10 日，包含两个智能体、三个离散地点和一条预设备考计划。

| 角色 | 身份 | 初始知识值 | 初始金钱 | 初始地点 |
| --- | --- | ---: | ---: | --- |
| 李明 | 19 岁士子，勤勉、谨慎 | 6 | 8 | 李家 |
| 王先生 | 52 岁塾师，严谨 | 80 | 30 | 王氏私塾 |

李明的长期目标为通过本年度县试，备考计划包括温习经义和前往考院两个任务。离散空间设定中，李家至私塾耗时 30 分钟，李家至考院耗时 90 分钟，私塾至考院耗时 60 分钟。

### 离线确定性策略的预期时间线

| 仿真时间 | 事件阶段 | 状态变化 |
| :---: | --- | --- |
| 08:00 | 县衙张榜 | 士子感知县试告示并记录记忆 |
| 08:00 | 行为决策与活动开始 | 调度 180 分钟的温习经义活动 |
| 11:00 | 学习完成 | 知识值由 6 增至 10，学习任务完成 |
| 11:00 | 启程前往考院 | 调度 90 分钟后的到达事件 |
| 12:30 | 抵达考院 | 更新所在位置，备考计划完成 |

上述时间线根据场景配置和离线确定性策略推导，展示从环境事件、角色感知、行为决策到世界状态更新的完整机制，不代表县试已通过。

运行后，程序打印处理事件数、仿真时间、角色位置、当前状态、近期记忆和计划完成情况，并将事件处理记录保存为 JSONL 文件。

源码：[CountyExamScenario](scenarios/county_exam.py) · [离线场景测试](tests/test_scenario.py)

## 快速开始

需要 Python 3.11+，项目主要依赖 Pydantic 2。

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e .
```

### Linux / WSL

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

### 运行离线演示

在仓库根目录执行，无需配置模型 API Key：

```bash
python main.py --offline --max-events 100 --event-log demo_offline.jsonl
```

JSONL 日志采用追加写入方式；如需独立记录一次仿真，请使用新的日志路径。

### 运行测试

```bash
python -m unittest discover -s tests -v
```

仓库包含事件调度、异常处理、任务依赖、工具执行边界和县试场景等测试。

## DeepSeek 接入

配置 API Key 后即可运行模型驱动的演示。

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

| 环境变量 | 用途 |
| --- | --- |
| `DEEPSEEK_API_KEY` | 模型 API 密钥 |
| `DEEPSEEK_BASE_URL` | 模型服务地址，默认 `https://api.deepseek.com` |
| `DEEPSEEK_MODEL` | 模型标识，当前配置默认 `deepseek-v4-flash` |
| `LOG_LEVEL` | 日志级别，默认 `INFO` |

决策请求采用 JSON Object 输出格式并关闭 thinking。未配置 API Key 时使用离线策略；发生已捕获的模型请求异常、JSON 解析错误或 Decision 校验错误时，回退至确定性策略。

常用命令行参数：

| 参数 | 用途 |
| --- | --- |
| `--offline` | 强制使用离线决策策略 |
| `--max-events` | 本次事件处理上限，默认 100 |
| `--event-log` | 事件日志路径，默认 `simulation_events.jsonl` |

配置与实现：[Settings](config/settings.py) · [DeepSeek Client](reasoning/deepseek_client.py) · [运行入口](main.py)

## 项目结构

| 路径 | 职责 |
| --- | --- |
| [core/](core/) | 仿真时钟、事件队列、调度器、事件引擎与世界模型 |
| [agents/](agents/) | 智能体、身份、状态、感知、记忆与角色注册 |
| [planning/](planning/) | 目标、计划、任务依赖与规则规划接口 |
| [reasoning/](reasoning/) | ReAct 决策、上下文构建、Decision Schema 与模型适配 |
| [tools/](tools/) | 行为工具、注册与调用接口 |
| [social/](social/) | 社会关系及规则驱动的关系更新 |
| [activity/](activity/) | 粗粒度活动、日程与活动调度 |
| [spatial/](spatial/) | 离散位置与移动耗时 |
| [scenarios/](scenarios/) | 县试场景及征税、案件事件扩展入口 |
| [storage/](storage/) | 内存与 JSONL 事件存储 |
| [config/](config/) · [tests/](tests/) | 配置管理与测试 |
| [main.py](main.py) · [pyproject.toml](pyproject.toml) | 运行入口与项目依赖 |

## 框架扩展

| 扩展方向 | 接入方式 |
| --- | --- |
| 新行为工具 | 实现 `Tool` 接口并注册工具，将行为转换为事件 |
| 新事件 | 在 `SimulationEngine` 注册相应处理器 |
| 新历史场景 | 实现 `Scenario`，组装角色、世界、依赖与初始事件 |
| 新模型 | 保持 `complete(prompt) -> str` 接口和结构化 Decision 校验 |
| 新社会规则 | 扩展 `RelationshipUpdatePolicy`，保持关系更新由 Python 规则负责 |

## 技术设计文档

[Event-Driven LLM Multi-Agent Historical Simulation Framework](historical_multi_agent_sim.md) 记录项目的整体设计思路及各模块规划。

本项目用于探索 LLM 多智能体与事件驱动社会仿真的结合方式。当前历史情境与数值规则为演示性设定，并非经过史料校准的精确历史重建。

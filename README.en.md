<div align="center">

# Historical Multi-Agent Simulation

**An event-driven LLM framework for historical social multi-agent simulation**

[简体中文](README.md) | [English](README.en.md)

Discrete-Event Simulation · LLM Agents · Social Modeling · ReAct

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063)
![LLM](https://img.shields.io/badge/LLM-DeepSeek%20%7C%20Offline-4D6BFE)
![Version](https://img.shields.io/badge/Version-0.1.0-64748B)

[Overview](#project-overview) · [Agent Modeling](#agent-modeling) · [Case Study](#simulation-case-county-exam) · [Quick Start](#quick-start)

</div>

<div align="center">
  <img src="docs/readme-tables/en/01-project-metrics.svg" alt="Project at a glance" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Behavior Tools | Event Audience Scopes | Activity Types | Relationship Dimensions |
| :--- | :--- | :--- | :--- |
| 4 | 4 | 7 | 5 |

</details>

## Project Overview

This project combines large language model (LLM) decision-making with a Python discrete-event simulation engine to model agents in historical social settings. Each agent has an identity, state, memory, goals, plans, and social relationships. Agents perceive events in a shared environment, select actions, and affect the simulated world through rule-constrained execution.

**The key design principle is to separate decision-making from execution:**

- **LLM / offline policy for decisions:** Interprets an agent's current context, selects an available behavior tool, and produces structured arguments.
- **Python simulation engine for execution:** Manages simulation time, event ordering, tool validation, spatial constraints, relationship rules, and state updates.
- **Event system as the bridge:** Converts an intended action into scheduled events, which are executed by registered Python handlers and recorded for inspection.

The repository currently provides a runnable County Exam preparation MVP. It supports DeepSeek-based decisions and a deterministic offline policy that does not require an API key. It is an extensible simulation prototype, not a historically calibrated reconstruction system.

## Agent Modeling

### Agent Profile, Memory, and Planning

Each `HistoricalAgent` combines an identity profile, dynamic state, memory, goals, plans, a relationship manager, and an activity manager. These components are assembled when a scenario is initialized.

<div align="center">
  <img src="docs/readme-tables/en/04-agent-model.svg" alt="Agent model" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Component | Stored Information | Key Mechanism |
| :--- | :--- | :--- |
| Profile | Name, age, social role, background, and personality traits | Pydantic data model |
| State | Location, health, energy, money, knowledge, current activity, and availability | Field-range validation |
| Memory | Timestamp, content, importance, and metadata | Capacity 200 by default; evicts by importance and time when full |
| Goal | Description, priority, long-term flag, and status | Returns active goals by priority |
| Plan & Task | Action, arguments, dependencies, priority, and completion status | Tasks are not ready until dependencies are complete |
| Relationship | Directed relationships from one agent to another | Five dimensions: trust, affinity, familiarity, cooperation, and conflict |
| Activity | Current activity, schedule slots, and activity effects | Start and end are event-scheduled |

</details>

The planning system represents goal decomposition with Goal, Plan, and Task. A task can declare dependencies, priority, and status. A pending task becomes ready only after all of its dependencies are complete. The current `Planner` is a rule-based baseline interface intended to be replaced or extended by future planning strategies.

Memory has a default capacity of 200 entries. When the capacity is exceeded, the current implementation evicts lower-priority and older entries based on importance and time. The context builder includes only the five most recent memories.

Source: [HistoricalAgent](agents/agent.py) · [Memory](agents/memory.py) · [Goal](planning/goal.py) · [Plan / Task](planning/plan.py) · [Planner](planning/planner.py)

### Social Relationship Modeling

Relationships are directed: `i → j` and `j → i` are stored separately. Each direction contains five dimensions:

<div align="center">
  <img src="docs/readme-tables/en/06-relationship-dimensions.svg" alt="Five dimensions of social relationships" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Code | Dimension | Range | Meaning |
| :--- | :--- | :--- | :--- |
| T | Trust | -100 to 100 | Level of trust |
| A | Affinity | -100 to 100 | Degree of affinity |
| F | Familiarity | 0 to 100 | How familiar the agents are |
| C | Cooperation | 0 to 100 | Tendency to cooperate |
| D | Conflict | 0 to 100 | Level of conflict |

</details>

Interaction events trigger the `RelationshipUpdatePolicy`. The current rule increments are:

<div align="center">
  <img src="docs/readme-tables/en/07-relationship-rules.svg" alt="Relationship update increments" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Interaction | Trust | Affinity | Familiarity | Cooperation | Conflict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Help | +8 | +5 | +3 | +5 | 0 |
| Conversation | +1 | +2 | +4 | 0 | 0 |
| Conflict | -8 | -5 | +2 | 0 | +10 |
| Letter | +1 | 0 | +2 | 0 | 0 |

</details>

Each dimension is clamped to the valid range defined by the model. For interaction types without an explicit rule, the current policy increases familiarity by one point by default. These values are demonstration parameters, not empirically estimated social-science coefficients.

Source: [Relationship](social/relationship.py) · [RelationshipManager](social/relationship_manager.py) · [RelationshipUpdatePolicy](social/update_policy.py)

### Daily Activities and Discrete Locations

The activity system uses coarse-grained categories to represent agents' daily behavior. Python rules update agent state when an activity ends:

<div align="center">
  <img src="docs/readme-tables/en/08-activity-effects.svg" alt="Activity types and state effects" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Activity Type | Energy Change | Other State Changes |
| :--- | :--- | :--- |
| Rest (REST) | +25 | — |
| Work (WORK) | -15 | Money +2 |
| Study (STUDY) | -10 | Knowledge +4 |
| Official duty (OFFICIAL_DUTY) | -12 | — |
| Social (SOCIAL) | -5 | — |
| Travel (TRAVEL) | -10 | — |
| Special task (SPECIAL_TASK) | -15 | — |

</details>

The activity package also provides schedule slots, daily scheduling, and interruption-policy interfaces. The current County Exam demo primarily uses study and travel events; it does not automatically run a complete daily-routine simulation.

The spatial system uses discrete locations rather than continuous GPS coordinates. A location has a type and capacity. The movement service looks up travel time between an origin and destination and tries the reverse route if a forward route is not configured. On arrival, the World checks the destination capacity and updates the agent's location.

Source: [Activity System](activity/) · [Location](spatial/location.py) · [MovementService](spatial/movement.py)

## Simulation Case: County Exam

### Scenario Setup

The simulation starts at **08:00 on March 10, 1850 (UTC+08:00)**. An opening environment event announces that the County Exam will take place in three days to agents with the `scholar` role. The world contains two agents:

<div align="center">
  <img src="docs/readme-tables/en/10-scenario-agents.svg" alt="Initial agents in the County Exam demo" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Agent | Identity & Traits | Initial Knowledge | Initial Money | Starting Location |
| :--- | :--- | :--- | :--- | :--- |
| Li Ming | 19-year-old scholar; diligent and cautious | 6 | 8 | Li Residence |
| Mr. Wang | 52-year-old tutor; rigorous | 80 | 30 | Wang's Private School |

</details>

Li Ming's long-term goal is to pass the county examination that year. His predefined preparation plan contains two dependent tasks: review the classics first, then travel to the exam hall. Locations and travel times in this scenario are demonstration parameters:

<div align="center">
  <img src="docs/readme-tables/en/09-spatial-routes.svg" alt="County Exam locations and routes" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Origin | Destination | Travel Time | Location Capacity |
| :--- | :--- | :--- | :--- |
| Li Residence (li_home) | Wang's Private School (academy) | 30 min | Li Residence: 8; School: 30 |
| Li Residence (li_home) | Jiangning County Exam Hall (exam_hall) | 90 min | Exam Hall: 500 |
| Wang's Private School (academy) | Jiangning County Exam Hall (exam_hall) | 60 min | — |

</details>

### Offline Policy Demonstration Timeline

Under the offline policy, the announcement triggers a study action. After study is completed, the policy selects travel to the exam hall based on the agent's knowledge state. The scenario test asserts that Li Ming ends at the exam hall, reaches a knowledge value of 10, completes the plan, and has no failed events.

<div align="center">
  <img src="docs/readme-tables/en/11-scenario-timeline.svg" alt="Offline County Exam demo timeline" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Simulation Time | Event Stage | State Change |
| :--- | :--- | :--- |
| 08:00 | County notice posted | The scholar receives the County Exam announcement and forms a perception memory |
| 08:00 | Decision and study begin | Offline policy selects study and schedules 180 minutes of classics review |
| 11:00 | Study completed | Knowledge increases from 6 to 10; the study task is marked complete |
| 11:00 | Departure for the exam hall | Offline policy selects move_to and schedules a 90-minute journey |
| 12:30 | Arrival at the exam hall | Agent location is updated; all preparation-plan tasks are complete |

</details>

This is a demonstration trace generated from the current scenario configuration and offline policy. It does not mean that the character passed the examination, nor should it be treated as a documented historical event.

At the end of a run, the program reports the number of processed events, simulation time, agent locations and states, recent memories, plan completion, and the event-log path. The JSONL event log is opened in append mode.

Source: [CountyExamScenario](scenarios/county_exam.py) · [Scenario Test](tests/test_scenario.py)

## Quick Start

### Requirements

- Python 3.11 or later
- Pydantic 2 (declared in `pyproject.toml`)

### Installation

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e .
```

Linux / WSL:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

### Run the Offline Demo

No API key is required:

```bash
python main.py --offline --max-events 100 --event-log demo_offline.jsonl
```

### Run Tests

```bash
python -m unittest discover -s tests -v
```

The current test suite contains four test modules and seven test cases. It covers event ordering and exception recovery, rejection of past-time scheduling, task dependencies, the rule that tools do not directly mutate world state, and the offline County Exam scenario.

## DeepSeek Integration

Set an API key to enable model-backed decisions.

Windows PowerShell:

```powershell
$env:DEEPSEEK_API_KEY = "YOUR_API_KEY"
python main.py --event-log demo_llm.jsonl
```

Linux / WSL:

```bash
export DEEPSEEK_API_KEY="YOUR_API_KEY"
python main.py --event-log demo_llm.jsonl
```

<div align="center">
  <img src="docs/readme-tables/en/12-environment-config.svg" alt="DeepSeek and runtime configuration" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Environment Variable | Default | Purpose |
| :--- | :--- | :--- |
| DEEPSEEK_API_KEY | Not set | DeepSeek API key; offline policy is used when unset |
| DEEPSEEK_BASE_URL | https://api.deepseek.com | Base URL for the model service API |
| DEEPSEEK_MODEL | deepseek-v4-flash | Model identifier; override according to server support |
| LOG_LEVEL | INFO | Python logging level |

</details>

Model requests use JSON Object response formatting and disable thinking in the request parameters. The default request timeout is 30 seconds. If no API key is configured, the offline policy is used. The engine also falls back to the offline policy for request, JSON parsing, or Decision validation exceptions that are caught by the current implementation.

### Command-Line Options

<div align="center">
  <img src="docs/readme-tables/en/13-cli-options.svg" alt="Command-line options" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Option | Default | Description |
| :--- | :--- | :--- |
| --offline | LLM enabled by default | Force the deterministic offline County Exam policy |
| --max-events | 100 | Maximum number of events processed in one run |
| --event-log | simulation_events.jsonl | JSONL event-log path; opened in append mode |

</details>

## Project Structure

<div align="center">
  <img src="docs/readme-tables/en/14-project-structure.svg" alt="Project structure and responsibilities" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Directory / File | Responsibility |
| :--- | :--- |
| core/ | Simulation clock, events, priority queue, scheduler, engine, and world model |
| agents/ | Agent identity, state, perception, memory, and registry |
| planning/ | Goals, plans, task dependencies, and planning trigger interfaces |
| reasoning/ | ReAct decisions, prompts, Decision Schema, and DeepSeek client |
| tools/ | Tool interfaces, registry, and letter / movement / study / social tools |
| social/ | Directed social relationships, relationship manager, and update policy |
| activity/ | Activity types, schedules, activity manager, and interruption policy |
| spatial/ | Discrete locations and travel-time lookup |
| scenarios/ | County Exam scenario plus event helpers for tax notices and court summons |
| storage/ | In-memory event store and JSONL persistence |
| config/ · tests/ | Runtime configuration and unit tests |
| main.py · pyproject.toml | CLI entry point, project metadata, and dependencies |

</details>

## Extensibility

<div align="center">
  <img src="docs/readme-tables/en/15-extension-points.svg" alt="Framework extension points" width="100%" />
</div>

<details>
<summary><strong>View the source table (copyable and searchable)</strong></summary>

| Extension | Integration Point | Constraint |
| :--- | :--- | :--- |
| Add a behavior tool | tools/ + ToolRegistry | Validate arguments and schedule events; do not mutate world state directly |
| Add an event type | config/constants.py + SimulationEngine | Define the event type and register a Python handler |
| Add a historical scenario | scenarios/ + Scenario | Assemble agents, locations, tools, rules, and initial events |
| Replace the model service | reasoning/DeepSeekClient adapter interface | Preserve complete(prompt) -> str, then validate through Decision |
| Adjust social rules | social/RelationshipUpdatePolicy | Compute relationship changes in Python and clamp values to valid ranges |

</details>

## Current Scope and Limitations

- **Historical validity:** The examination date, agent attributes, travel times, knowledge increments, and relationship changes are demonstration parameters and have not been calibrated against historical sources.
- **Offline policy scope:** The current deterministic fallback covers the announcement and study-completion events used in the County Exam demo. It is not a general-purpose historical-agent planner.
- **Scenario coverage:** `CountyExamScenario` is the fully assembled demonstration scenario. The tax-notice and court-summons modules provide event helper functions; they are not complete taxation or judicial simulation scenarios.
- **Experiment support:** The repository currently provides a single event-driven demo and basic unit tests. It does not yet include batch experiment management, statistical analysis, or historical parameter calibration.

## Technical Implementation Notes

More detailed implementation boundaries, event lifecycle notes, decision flow, and current scope are documented in [the implementation notes (Chinese)](historical_multi_agent_sim.md).

---

<div align="center">

**Historical Multi-Agent Simulation · Python 3.11+ · Pydantic 2**

</div>

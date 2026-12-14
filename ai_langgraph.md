# LangGraph 框架完整教程

> 🕸️ 从零掌握 LangGraph——构建复杂多步骤 AI Agent 的图编排框架

---

## 目录

1. LangGraph 简介与核心概念
2. State 状态定义
3. Node 节点
4. Edge 边与条件路由
5. 构建第一个 Graph
6. 人在回路（Human-in-the-Loop）
7. 持久化与检查点
8. 多 Agent 协作
9. 子图与模块化
10. 实战：雪崩应急决策系统
11. 总结与对比

---

## 第一部分：LangGraph 简介与核心概念

### 1.1 什么是 LangGraph

LangGraph 是 LangChain 团队推出的**图编排框架**，专门用于构建有状态的、多步骤的 AI Agent 工作流。它解决了 LangChain Agent 的局限性：

```
LangChain Agent 的局限：
  ✗ 线性流程，难以实现复杂分支
  ✗ 无法循环回退
  ✗ 难以在中间步骤插入人工审批
  ✗ 多 Agent 协作不方便

LangGraph 的优势：
  ✓ 图结构——节点+边，支持任意复杂流程
  ✓ 状态管理——全局 State 在节点间传递
  ✓ 条件路由——根据状态动态决定下一步
  ✓ 循环支持——Agent 可以反复推理
  ✓ 人在回路——中间暂停等待人工确认
  ✓ 持久化——检查点+恢复
  ✓ 多 Agent——多个 Agent 组成协作图
```

### 1.2 核心概念

```
State（状态）：全局数据容器，在节点间传递
  - 用 TypedDict 或 Pydantic 定义
  - 每个节点接收 State，返回 State 的更新部分

Node（节点）：执行具体任务的函数
  - 接收当前 State
  - 执行逻辑（调 LLM、调工具、计算...）
  - 返回 State 更新

Edge（边）：连接节点的路径
  - 普通边：A → B（固定执行 B）
  - 条件边：A → 判断函数 → B 或 C（动态路由）

Graph（图）：节点和边的组合
  - 有入口节点（START）
  - 有出口节点（END）
  - 支持循环
```

### 1.3 架构图

```
          START
            │
            ↓
    ┌───────────────┐
    │  数据收集节点  │
    └───────┬───────┘
            │
            ↓
    ┌───────────────┐     条件边
    │  风险评估节点  │──────────────┐
    └───────┬───────┘              │
            │                      ↓
     ┌──────┴──────┐       ┌────────────┐
     ↓             ↓       │ 人工审核点  │
┌─────────┐  ┌─────────┐  └─────┬──────┘
│ 高风险   │  │ 低风险   │        │
│ 预警节点 │  │ 记录节点 │        ↓
└────┬────┘  └────┬────┘  ┌──────────┐
     │            │       │ 执行节点  │
     ↓            ↓       └────┬─────┘
     └─────┬──────┘            │
           ↓                   │
         END ←─────────────────┘
```

### 1.4 安装

```bash
pip install langgraph langchain-openai
```

---

## 第二部分：State 状态定义

### 2.1 使用 TypedDict

```python
from typing import TypedDict, List, Annotated
from langgraph.graph import MessagesState
import operator

# 基础 State 定义
class AvalancheState(TypedDict):
    location: str              # 地点
    slope_angle: float         # 坡度
    snow_depth: float          # 积雪深度
    temperature: float         # 温度
    risk_level: str            # 风险等级
    risk_score: int            # 风险评分
    analysis: str              # 分析报告
    actions: List[str]         # 建议措施
    messages: Annotated[list, operator.add]  # 消息列表（累加）
```

### 2.2 使用 Pydantic

```python
from pydantic import BaseModel, Field
from typing import List

class AvalancheStatePydantic(BaseModel):
    location: str = ""
    slope_angle: float = 0.0
    snow_depth: float = 0.0
    temperature: float = 0.0
    risk_level: str = ""
    risk_score: int = 0
    analysis: str = ""
    actions: List[str] = Field(default_factory=list)
```

### 2.3 内置 MessagesState

```python
from langgraph.graph import MessagesState

# MessagesState 自带 messages 字段
# 等价于：
# class MessagesState(TypedDict):
#     messages: Annotated[list, add_messages]
#     # 你可以添加更多字段

class ChatState(MessagesState):
    # 继承 MessagesState，自动有 messages 字段
    user_id: str
    context: str
```

### 2.4 State 的合并策略

```python
from typing import Annotated
from langgraph.graph import add_messages

# Annotated 定义字段的合并策略
# - add_messages：消息追加（不会覆盖）
# - operator.add：列表追加
# - 默认：覆盖（新值替换旧值）

class State(TypedDict):
    messages: Annotated[list, add_messages]  # 追加
    history: Annotated[list, operator.add]   # 追加

---

## 第三部分：Node 节点

### 3.1 什么是节点

节点是一个**普通 Python 函数**，接收当前 State，返回 State 的更新部分。

```python
# 节点就是普通函数
def collect_data(state: AvalancheState) -> dict:
    """数据收集节点：模拟从传感器获取数据"""
    return {
        "location": state.get("location", "天山"),
        "slope_angle": 42.0,
        "snow_depth": 35.0,
        "temperature": -3.0,
    }

def assess_risk(state: AvalancheState) -> dict:
    """风险评估节点：根据数据计算风险"""
    score = 0
    if state["slope_angle"] > 38: score += 40
    if state["snow_depth"] > 30: score += 30
    if state["temperature"] > -5: score += 30
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return {"risk_score": score, "risk_level": level}

def generate_report(state: AvalancheState) -> dict:
    """生成报告节点"""
    report = f"地点:{state['location']} 风险:{state['risk_level']}({state['risk_score']}/100)"
    return {"analysis": report}

def high_risk_action(state: AvalancheState) -> dict:
    """高风险处理节点"""
    return {"actions": ["发布红色预警", "封锁区域", "通知应急部门"]}

def low_risk_action(state: AvalancheState) -> dict:
    """低风险处理节点"""
    return {"actions": ["持续监测", "记录数据"]}
```

### 3.2 在节点中使用 LLM

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage

chat = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def llm_analyze(state: AvalancheState) -> dict:
    """用 LLM 分析雪崩风险"""
    response = chat.invoke([
        SystemMessage(content="你是雪崩防御专家。给出简洁的风险分析。"),
        HumanMessage(content=f"坡度:{state['slope_angle']}度 积雪:{state['snow_depth']}cm 温度:{state['temperature']}°C"),
    ])
    return {"analysis": response.content}
```

---

## 第四部分：Edge 边与条件路由

### 4.1 普通边

```python
# A → B：执行完 A 后必定执行 B
graph.add_edge("collect_data", "assess_risk")
```

### 4.2 条件边

条件边根据当前 State **动态决定下一个节点**：

```python
def route_by_risk(state: AvalancheState) -> str:
    """根据风险等级路由"""
    if state["risk_level"] == "高风险":
        return "high_risk_action"
    elif state["risk_level"] == "中风险":
        return "medium_risk_action"
    else:
        return "low_risk_action"

# 添加条件边
graph.add_conditional_edges(
    "assess_risk",        # 源节点
    route_by_risk,        # 路由函数
    {                     # 路由映射（可选）
        "high_risk_action": "high_risk_action",
        "medium_risk_action": "medium_risk_action",
        "low_risk_action": "low_risk_action",
    }
)
```

### 4.3 路由函数

```python
# 路由函数接收 State，返回字符串（下一节点名）
def route(state: AvalancheState) -> str:
    if state["risk_score"] >= 70: return "emergency"
    elif state["risk_score"] >= 40: return "caution"
    else: return "normal"


---

## 第五部分：构建第一个 Graph

### 5.1 完整示例：雪崩风险评估流程

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class AvalancheState(TypedDict):
    location: str
    slope_angle: float
    snow_depth: float
    temperature: float
    risk_level: str
    risk_score: int
    analysis: str
    actions: list

def collect_data(state: AvalancheState) -> dict:
    return {"location": state.get("location", "天山"),
            "slope_angle": 42.0, "snow_depth": 35.0, "temperature": -3.0}

def assess_risk(state: AvalancheState) -> dict:
    score = 0
    if state["slope_angle"] > 38: score += 40
    if state["snow_depth"] > 30: score += 30
    if state["temperature"] > -5: score += 30
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return {"risk_score": score, "risk_level": level}

def generate_report(state: AvalancheState) -> dict:
    return {"analysis": f"地点:{state['location']} 风险:{state['risk_level']}({state['risk_score']}/100)"}

def high_risk_action(state: AvalancheState) -> dict:
    return {"actions": ["发布红色预警", "封锁区域", "通知应急部门"]}

def low_risk_action(state: AvalancheState) -> dict:
    return {"actions": ["持续监测", "记录数据"]}

def route_by_risk(state: AvalancheState) -> str:
    return "high_risk" if state["risk_level"] == "高风险" else "low_risk"

# 构建图
builder = StateGraph(AvalancheState)
builder.add_node("collect_data", collect_data)
builder.add_node("assess_risk", assess_risk)
builder.add_node("generate_report", generate_report)
builder.add_node("high_risk_action", high_risk_action)
builder.add_node("low_risk_action", low_risk_action)

builder.add_edge(START, "collect_data")
builder.add_edge("collect_data", "assess_risk")
builder.add_edge("assess_risk", "generate_report")
builder.add_conditional_edges("generate_report", route_by_risk,
    {"high_risk": "high_risk_action", "low_risk": "low_risk_action"})
builder.add_edge("high_risk_action", END)
builder.add_edge("low_risk_action", END)

graph = builder.compile()
result = graph.invoke({"location": "天山"})
print(result["analysis"])
print(f"采取措施: {result['actions']}")
```

### 5.2 流式执行

```python
for event in graph.stream({"location": "天山"}):
    for node_name, node_output in event.items():
        print(f"节点 [{node_name}] 输出: {node_output}")
    print("---")
```

### 5.3 循环 Agent（反复推理）

```python
from langgraph.graph import MessagesState
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage, ToolMessage

@tool
def get_weather(location: str) -> str:
    """获取天气"""
    return f"{location}：温度-3°C，风速15m/s，降雪20mm"

tools = [get_weather]
chat = ChatOpenAI(model="gpt-4o-mini", temperature=0)
chat_with_tools = chat.bind_tools(tools)

class AgentState(MessagesState):
    pass

def agent_node(state: AgentState) -> dict:
    response = chat_with_tools.invoke(state["messages"])
    return {"messages": [response]}

def should_continue(state: AgentState) -> str:
    return "tools" if state["messages"][-1].tool_calls else END

def tool_node(state: AgentState) -> dict:
    last_msg = state["messages"][-1]
    results = []
    for tc in last_msg.tool_calls:
        result = get_weather.invoke(tc["args"])
        results.append(ToolMessage(content=result, tool_call_id=tc["id"]))
    return {"messages": results}

builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("tools", tool_node)
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {"tools": "tools", END: END})
builder.add_edge("tools", "agent")  # 循环回 agent

agent_graph = builder.compile()
result = agent_graph.invoke({"messages": [HumanMessage(content="查天山的天气")]})

---

## 第六部分：人在回路（Human-in-the-Loop）

### 6.1 为什么需要人在回路

某些关键决策（如发布雪崩预警）需要**人工确认**后才能执行。

```python
from langgraph.checkpoint.memory import MemorySaver

class AvalancheState(TypedDict):
    risk_level: str
    actions: list
    approved: bool

def assess(state: AvalancheState) -> dict:
    return {"risk_level": "高风险", "actions": ["发布红色预警", "封锁区域"]}

def execute_action(state: AvalancheState) -> dict:
    if state.get("approved"):
        return {"actions": state["actions"] + ["✅ 已执行"]}
    return {"actions": state["actions"] + ["❌ 未批准，取消"]}

builder = StateGraph(AvalancheState)
builder.add_node("assess", assess)
builder.add_node("execute", execute_action)
builder.add_edge(START, "assess")
builder.add_edge("assess", "execute")
builder.add_edge("execute", END)

# 在 execute 前暂停等待人工确认
checkpointer = MemorySaver()
graph = builder.compile(checkpointer=checkpointer, interrupt_before=["execute"])

# 第一次运行（在 execute 前暂停）
config = {"configurable": {"thread_id": "thread-1"}}
result = graph.invoke({"risk_level": ""}, config=config)
print(f"暂停状态: {result}")

# 人工确认后恢复
result = graph.invoke({"approved": True}, config=config)
print(f"最终: {result['actions']}")  # ['发布红色预警', '封锁区域', '✅ 已执行']
```

---

## 第七部分：持久化与检查点

```python
from langgraph.checkpoint.memory import MemorySaver
# pip install langgraph-checkpoint-sqlite
from langgraph.checkpoint.sqlite import SqliteSaver

# 内存检查点（开发用）
checkpointer = MemorySaver()
# SQLite 持久化
checkpointer = SqliteSaver.from_conn_string("checkpoints.db")

graph = builder.compile(checkpointer=checkpointer)

# thread_id 区分不同对话
config = {"configurable": {"thread_id": "user-001"}}
result = graph.invoke({"location": "天山"}, config=config)

# 查看历史状态
for state in graph.get_state_history(config):
    print(state)
```

---

## 第八部分：多 Agent 协作

```python
class TeamState(TypedDict):
    location: str
    weather_report: str
    risk_report: str
    final_decision: str

def weather_agent(state: TeamState) -> dict:
    """气象分析师 Agent"""
    response = chat.invoke([
        SystemMessage(content="你是气象分析师。简短分析天气。"),
        HumanMessage(content=f"分析{state['location']}的天气。"),
    ])
    return {"weather_report": response.content}

def risk_agent(state: TeamState) -> dict:
    """风险评估师 Agent"""
    response = chat.invoke([
        SystemMessage(content="你是雪崩风险评估师。根据气象报告评估风险。"),
        HumanMessage(content=f"气象：{state['weather_report']}\n评估雪崩风险。"),
    ])
    return {"risk_report": response.content}

def commander_agent(state: TeamState) -> dict:
    """应急指挥官 Agent"""
    response = chat.invoke([
        SystemMessage(content="你是应急指挥官。制定行动计划。"),
        HumanMessage(content=f"气象：{state['weather_report']}\n风险：{state['risk_report']}\n制定方案。"),
    ])
    return {"final_decision": response.content}

builder = StateGraph(TeamState)
builder.add_node("weather_agent", weather_agent)
builder.add_node("risk_agent", risk_agent)
builder.add_node("commander", commander_agent)
builder.add_edge(START, "weather_agent")
builder.add_edge("weather_agent", "risk_agent")
builder.add_edge("risk_agent", "commander")
builder.add_edge("commander", END)

team_graph = builder.compile()
result = team_graph.invoke({"location": "天山滑雪场"})
print(result["final_decision"])
```

---

## 第九部分：子图与模块化

```python
# 子图：风险评估子流程
risk_builder = StateGraph(AvalancheState)
risk_builder.add_node("collect", collect_data)
risk_builder.add_node("assess", assess_risk)
risk_builder.add_edge(START, "collect")
risk_builder.add_edge("collect", "assess")
risk_builder.add_edge("assess", END)
risk_subgraph = risk_builder.compile()

# 主图中引用子图
def risk_subgraph_node(state: AvalancheState) -> dict:
    result = risk_subgraph.invoke(state)
    return {"risk_score": result["risk_score"], "risk_level": result["risk_level"]}

main_builder = StateGraph(AvalancheState)
main_builder.add_node("risk_assessment", risk_subgraph_node)
main_builder.add_node("action", high_risk_action)
main_builder.add_edge(START, "risk_assessment")
main_builder.add_edge("risk_assessment", "action")
main_builder.add_edge("action", END)

---

## 第十部分：实战——雪崩应急决策系统

完整整合 State + Node + 条件路由 + 人在回路 + 多 Agent：

```python
"""雪崩应急决策系统 - LangGraph 完整实战"""
from dotenv import load_dotenv
load_dotenv()

from typing import TypedDict, Annotated
import operator
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage

class EmergencyState(TypedDict):
    location: str
    sensor_data: dict
    weather_analysis: str
    risk_level: str
    risk_score: int
    evacuation_plan: str
    approved: bool
    final_report: str
    log: Annotated[list, operator.add]

chat = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def sensor_node(state: EmergencyState) -> dict:
    """传感器数据采集"""
    data = {"slope_angle": 42, "snow_depth": 35, "temperature": -3, "wind_speed": 15}
    return {"sensor_data": data, "log": [f"📡 采集: {data}"]}

def weather_node(state: EmergencyState) -> dict:
    """气象分析"""
    data = state["sensor_data"]
    response = chat.invoke([
        SystemMessage(content="你是气象分析师，用2句话分析天气对雪崩的影响。"),
        HumanMessage(content=f"温度:{data['temperature']}°C 风速:{data['wind_speed']}m/s 积雪:{data['snow_depth']}cm"),
    ])
    return {"weather_analysis": response.content, "log": ["🌤️ 气象分析完成"]}

def risk_node(state: EmergencyState) -> dict:
    """风险评估"""
    data = state["sensor_data"]
    score = 0
    if data["slope_angle"] > 38: score += 40
    if data["snow_depth"] > 30: score += 30
    if data["temperature"] > -5: score += 30
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return {"risk_score": score, "risk_level": level,
            "log": [f"⚠️ 风险: {level} ({score}/100)"]}

def evacuation_node(state: EmergencyState) -> dict:
    """疏散方案"""
    response = chat.invoke([
        SystemMessage(content="你是应急指挥官，制定简短疏散方案。"),
        HumanMessage(content=f"地点:{state['location']} 风险:{state['risk_level']}"),
    ])
    return {"evacuation_plan": response.content, "log": ["📋 疏散方案已制定"]}

def human_review_node(state: EmergencyState) -> dict:
    """人工审核"""
    return {"log": ["👁️ 等待人工审核..."]}

def execute_node(state: EmergencyState) -> dict:
    """执行决策"""
    if state["risk_level"] == "高风险":
        report = f"🔴 高风险预警已发布！\n{state['evacuation_plan']}"
    else:
        report = f"🟢 风险可控。\n{state['evacuation_plan']}"
    return {"final_report": report, "log": ["✅ 决策已执行"]}

def route_after_risk(state: EmergencyState) -> str:
    if state["risk_level"] == "高风险":
        return "human_review"
    return "execute"

# 构建图
builder = StateGraph(EmergencyState)
builder.add_node("sensor", sensor_node)
builder.add_node("weather", weather_node)
builder.add_node("risk", risk_node)
builder.add_node("evacuation", evacuation_node)
builder.add_node("human_review", human_review_node)
builder.add_node("execute", execute_node)

builder.add_edge(START, "sensor")
builder.add_edge("sensor", "weather")
builder.add_edge("weather", "risk")
builder.add_edge("risk", "evacuation")
builder.add_conditional_edges("evacuation", route_after_risk,
    {"human_review": "human_review", "execute": "execute"})
builder.add_edge("human_review", "execute")
builder.add_edge("execute", END)

checkpointer = MemorySaver()
graph = builder.compile(checkpointer=checkpointer, interrupt_before=["human_review"])

# 运行
config = {"configurable": {"thread_id": "emergency-001"}}
result = graph.invoke({"location": "天山滑雪场", "log": []}, config=config)

for entry in result.get("log", []):
    print(entry)

if "final_report" not in result:
    print("\n⏸️ 暂停等待人工审批...")
    result = graph.invoke({"approved": True}, config=config)

print("\n--- 最终报告 ---")
print(result.get("final_report"))
```

---

## 第十一部分：总结与对比

### LangGraph vs LangChain Agent

```
LangChain Agent：简单快速，线性任务，内置 ReAct
  ✗ 难以复杂分支/暂停/多Agent

LangGraph：图结构，条件路由，循环，人在回路，持久化，多Agent
  ✗ 学习曲线略陡
```

### 核心知识图谱

```
LangGraph
├── State（TypedDict / Pydantic / MessagesState）
├── Node（普通函数 / LLM / 工具）
├── Edge（普通边 / 条件边）
├── Graph（StateGraph / compile / stream / invoke）
├── 高级（循环 / 人在回路 / 检查点 / 子图）
└── 多 Agent（顺序 / 并行协作）
```

### 安装

```bash
pip install langgraph langgraph-checkpoint-sqlite langchain-openai
```
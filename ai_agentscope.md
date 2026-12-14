# AgentScope 框架完整教程

> 🔧 从零掌握 AgentScope——阿里开源的多 Agent 框架，简洁易用的 Agent 开发体验

---

## 目录

1. AgentScope 简介与环境搭建
2. Agent 基础
3. ReActAgent 智能体
4. Service 工具服务
5. Pipeline 流水线
6. 消息与对话管理
7. 多 Agent 对话
8. 记忆与持久化
9. 实战：雪崩监测多 Agent 系统
10. 总结与框架对比

---

## 第一部分：AgentScope 简介与环境搭建

### 1.1 什么是 AgentScope

AgentScope 是**阿里巴巴开源**的多 Agent 框架，专注于让 Agent 开发更简洁、更直观：

```
AgentScope 核心特点：
  ✓ 极简 API——几行代码创建 Agent
  ✓ 内置 ReActAgent——开箱即用的推理智能体
  ✓ 灵活的 Pipeline——顺序/条件/循环流水线
  ✓ 多 Agent 对话——轻松构建多角色协作
  ✓ 分布式支持——从单机到分布式无缝切换
  ✓ 丰富的 Service——搜索、代码执行、文件操作等
  ✓ 国产模型友好——通义千问、文心一言等
```

### 1.2 与 LangChain/LangGraph 的区别

```
LangChain：组件丰富，生态最大，但 API 较复杂
LangGraph：图编排，复杂流程，学习曲线陡
AgentScope：极简API，快速上手，多Agent对话直觉化
```

### 1.3 安装

```bash
# 安装 AgentScope
pip install agentscope

# 安装模型 SDK（按需选择）
pip install dashscope    # 通义千问
pip install openai       # OpenAI

# 完整安装
pip install agentscope dashscope openai python-dotenv
```

### 1.4 配置模型

```python
# .env
DASHSCOPE_API_KEY=sk-your-dashscope-key
OPENAI_API_KEY=sk-your-openai-key
```

```python
import agentscope
from dotenv import load_dotenv
load_dotenv()

# 方式1：使用通义千问（国产）
agentscope.init(
    model_configs={
        "config_name": "qwen",
        "model_type": "dashscope_chat",
        "model_name": "qwen-plus",
        "api_key": os.getenv("DASHSCOPE_API_KEY"),
    }
)

# 方式2：使用 OpenAI
agentscope.init(
    model_configs={
        "config_name": "gpt",
        "model_type": "openai_chat",
        "model_name": "gpt-4o-mini",
        "api_key": os.getenv("OPENAI_API_KEY"),
    }
)

# 方式3：多个模型配置
agentscope.init(
    model_configs=[
        {
            "config_name": "qwen",
            "model_type": "dashscope_chat",
            "model_name": "qwen-plus",
            "api_key": os.getenv("DASHSCOPE_API_KEY"),
        },
        {
            "config_name": "gpt",
            "model_type": "openai_chat",
            "model_name": "gpt-4o-mini",
            "api_key": os.getenv("OPENAI_API_KEY"),
        },
    ]
)
```

---

## 第二部分：Agent 基础

### 2.1 创建简单 Agent

```python
import agentscope
from agentscope.agents import ReActAgent
from agentscope.message import Msg

# 初始化模型配置
agentscope.init(
    model_configs={
        "config_name": "qwen",
        "model_type": "dashscope_chat",
        "model_name": "qwen-plus",
    }
)

# 创建 Agent
avalanche_expert = ReActAgent(
    name="雪崩专家",
    model_config_name="qwen",
    sys_prompt="你是一个雪崩灾害防御专家，用专业但通俗的语言回答问题。",
)

# 对话
user_msg = Msg("user", "什么是雪崩？有哪些类型？", "user")
reply = avalanche_expert.reply(user_msg)
print(reply.content)
```

### 2.2 Msg 消息对象

```python
from agentscope.message import Msg

# Msg 是 AgentScope 的消息对象
# 参数：name（发送者名）, content（内容）, role（角色）

msg = Msg("user", "雪崩的形成条件是什么？", "user")
print(msg.name)      # user
print(msg.content)   # 雪崩的形成条件是什么？
print(msg.role)      # user

# AI 回复也是 Msg
ai_reply = Msg("assistant", "雪崩需要陡坡、积雪和触发因素。", "assistant")
```

### 2.3 多轮对话

```python
expert = ReActAgent(
    name="雪崩专家",
    model_config_name="qwen",
    sys_prompt="你是雪崩防御专家，简洁回答。",
)

# 多轮对话
questions = [
    "什么是雪崩？",
    "它有哪些类型？",
    "最危险的类型是什么？",
]

for q in questions:
    msg = Msg("user", q, "user")
    reply = expert.reply(msg)
    print(f"用户: {q}")
    print(f"专家: {reply.content}\n")

---

## 第三部分：ReActAgent 智能体

### 3.1 ReActAgent 原理

ReActAgent 内置 **ReAct（推理+行动）** 循环：

```
Thought: 思考下一步
Action: 选择工具
Observation: 观察工具结果
→ 循环直到得出最终答案
```

### 3.2 带工具的 ReActAgent

```python
from agentscope.agents import ReActAgent
from agentscope.service import ServiceToolkit, ServiceResponse, service_tool

# 定义工具函数
@service_tool
def get_weather(location: str) -> ServiceResponse:
    """获取指定地点的天气信息
    
    Args:
        location: 地点名称
    """
    # 模拟天气API
    weather_data = {
        "天山": "温度-3°C，风速15m/s，降雪20mm",
        "阿勒泰": "温度-8°C，风速8m/s，小雪",
    }
    info = weather_data.get(location, f"{location}：温度-5°C，风速10m/s")
    return ServiceResponse(info=info)

@service_tool
def calculate_risk(slope: float, snow_depth: float, temperature: float) -> ServiceResponse:
    """计算雪崩风险评分
    
    Args:
        slope: 坡度角度
        snow_depth: 积雪深度cm
        temperature: 温度°C
    """
    score = 0
    if slope > 38: score += 40
    if snow_depth > 30: score += 30
    if temperature > -5: score += 30
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return ServiceResponse(info=f"风险等级：{level}，评分：{score}/100")

# 创建工具包
toolkit = ServiceToolkit()
toolkit.register(get_weather)
toolkit.register(calculate_risk)

# 创建带工具的 Agent
agent = ReActAgent(
    name="雪崩预警AI",
    model_config_name="qwen",
    sys_prompt="你是雪崩预警AI助手。可以使用工具查天气和计算风险。请一步步分析。",
    service_toolkit=toolkit,
)

# 调用
reply = agent.reply(Msg("user", "查一下天山的天气，坡度42度、积雪35cm，评估风险", "user"))
print(reply.content)
```

---

## 第四部分：Service 工具服务

### 4.1 内置 Service

```python
from agentscope.service import (
    ServiceToolkit, ServiceResponse, service_tool,
    execute_python_code,  # 执行Python代码
    fetch_web_text,       # 获取网页内容
    query_sqlite,         # 查询SQLite
    file_read,            # 读文件
    file_write,           # 写文件
)

# 注册内置工具
toolkit = ServiceToolkit()
toolkit.register(file_read)
toolkit.register(file_write)

# 使用
result = file_read("data/avalanche_report.txt")
print(result.info)
```

### 4.2 自定义 Service

```python
@service_tool
def search_avalanche_knowledge(query: str) -> ServiceResponse:
    """搜索雪崩知识库
    
    Args:
        query: 搜索关键词
    """
    knowledge = {
        "雪崩类型": "湿雪崩、干雪崩、板雪崩",
        "预防措施": "监测、控制积雪、防护网、限制通行",
        "触发因素": "新雪、温度骤升、风力、人为扰动",
    }
    results = []
    for key, val in knowledge.items():
        if query in key or any(c in val for c in query):
            results.append(f"{key}: {val}")
    if not results:
        return ServiceResponse(info="未找到相关信息")
    return ServiceResponse(info="\n".join(results))

@service_tool
def send_alert(level: str, location: str, message: str) -> ServiceResponse:
    """发送预警通知
    
    Args:
        level: 预警等级（红色/橙色/黄色）
        location: 地点
        message: 预警内容
    """
    print(f"🚨 [{level}预警] {location}: {message}")
    return ServiceResponse(info=f"预警已发送：{level}级，{location}")

toolkit = ServiceToolkit()
toolkit.register(search_avalanche_knowledge)
toolkit.register(send_alert)
```

---

## 第五部分：Pipeline 流水线

### 5.1 什么是 Pipeline

Pipeline 将多个 Agent **按顺序串联**，前一个 Agent 的输出作为后一个的输入：

```python
from agentscope.pipelines import SequentialPipeline, Msg

# 创建多个 Agent
data_collector = ReActAgent(
    name="数据收集员",
    model_config_name="qwen",
    sys_prompt="你是数据收集员，模拟采集雪崩相关传感器数据，简洁输出。",
)

analyst = ReActAgent(
    name="风险分析师",
    model_config_name="qwen",
    sys_prompt="你是风险分析师，根据数据评估雪崩风险，给出等级和建议。",
)

commander = ReActAgent(
    name="应急指挥官",
    model_config_name="qwen",
    sys_prompt="你是应急指挥官，根据分析结果制定行动计划。",
)

# 串联成流水线
pipeline = SequentialPipeline([data_collector, analyst, commander])

# 运行
result = pipeline(Msg("user", "请分析天山滑雪场的雪崩风险", "user"))
print(result.content)
```

### 5.2 条件 Pipeline

```python
from agentscope.pipelines import IfElsePipeline

# 根据条件选择不同 Agent 处理
def is_high_risk(msg: Msg) -> bool:
    """判断是否高风险"""
    return "高风险" in msg.content

high_risk_handler = ReActAgent(
    name="紧急处理官",
    model_config_name="qwen",
    sys_prompt="你是紧急处理官，针对高风险雪崩制定紧急方案。",
)

normal_handler = ReActAgent(
    name="常规监测员",
    model_config_name="qwen",
    sys_prompt="你是常规监测员，针对低风险情况制定监测方案。",
)

# 条件流水线
pipeline = IfElsePipeline(
    condition=is_high_risk,
    true_pipeline=high_risk_handler,
    false_pipeline=normal_handler,
)

result = pipeline(Msg("user", "高风险，坡度42度", "user"))
```

---

## 第六部分：多 Agent 对话

### 6.1 圆桌讨论模式

```python
from agentscope.agents import ReActAgent
from agentscope.message import Msg

# 创建多个专家 Agent
meteorologist = ReActAgent(
    name="气象专家",
    model_config_name="qwen",
    sys_prompt="你是气象专家，从气象角度分析问题，2-3句话。",
)

geologist = ReActAgent(
    name="地质专家",
    model_config_name="qwen",
    sys_prompt="你是地质专家，从地形地质角度分析，2-3句话。",
)

rescue_expert = ReActAgent(
    name="救援专家",
    model_config_name="qwen",
    sys_prompt="你是救援专家，从应急抢险角度分析，2-3句话。",
)

# 模拟圆桌讨论
topic = Msg("user", "天山某区域坡度40度，近期持续降雪且温度骤升，请分析雪崩风险", "user")

print("=" * 60)
print("雪崩风险圆桌讨论")
print("=" * 60)

# 气象专家先发言
print("\n【气象专家】")
reply1 = meteorologist.reply(topic)
print(reply1.content)

# 地质专家接力
print("\n【地质专家】")
reply2 = geologist.reply(reply1)
print(reply2.content)

# 救援专家总结
print("\n【救援专家】")
reply3 = rescue_expert.reply(reply2)
print(reply3.content)
```

### 6.2 使用 DialogContainer 管理对话

```python
from agentscope.agents import ReActAgent
from agentscope.message import Msg

# 创建一个总结者 Agent
summarizer = ReActAgent(
    name="总结官",
    model_config_name="qwen",
    sys_prompt="你是总结官，汇总各专家意见，给出最终结论和建议。3-5句话。",
)

# 将各专家发言汇总给总结官
discussion = f"""
气象专家意见：{reply1.content}
地质专家意见：{reply2.content}
救援专家意见：{reply3.content}
请汇总并给出最终结论。
"""

final = summarizer.reply(Msg("user", discussion, "user"))
print("\n" + "=" * 60)
print("【最终结论】")

---

## 第七部分：记忆与持久化

### 7.1 Agent 内置记忆

ReActAgent 自带对话记忆，默认保存所有历史消息：

```python
agent = ReActAgent(
    name="雪崩专家",
    model_config_name="qwen",
    sys_prompt="你是雪崩防御专家。",
)

# 多轮对话自动记忆
agent.reply(Msg("user", "雪崩有哪些类型？", "user"))
agent.reply(Msg("user", "第一种详细说说？", "user"))  # 知道"第一种"

# 查看记忆
for msg in agent.memory.get():
    print(f"[{msg.role}] {msg.content[:50]}")
```

### 7.2 自定义记忆

```python
from agentscope.memory import InMemoryMemory

# 使用内存记忆
agent = ReActAgent(
    name="雪崩专家",
    model_config_name="qwen",
    sys_prompt="你是雪崩防御专家。",
    memory=InMemoryMemory(),  # 默认就是内存记忆
)

# 清空记忆（开启新对话）
agent.memory.clear()
```

---

## 第八部分：实战——雪崩监测多 Agent 系统

```python
"""雪崩监测多 Agent 系统 - AgentScope 完整实战"""
import os
from dotenv import load_dotenv
load_dotenv()

import agentscope
from agentscope.agents import ReActAgent
from agentscope.message import Msg
from agentscope.service import ServiceToolkit, ServiceResponse, service_tool
from agentscope.pipelines import SequentialPipeline

# ========== 1. 初始化 ==========
agentscope.init(
    model_configs={
        "config_name": "qwen",
        "model_type": "dashscope_chat",
        "model_name": "qwen-plus",
        "api_key": os.getenv("DASHSCOPE_API_KEY"),
    }
)

# ========== 2. 定义工具 ==========
@service_tool
def get_sensor_data(location: str) -> ServiceResponse:
    """获取传感器数据
    
    Args:
        location: 地点名称
    """
    data = {
        "天山": {"slope": 42, "snow_depth": 35, "temp": -3, "wind": 15},
        "阿勒泰": {"slope": 35, "snow_depth": 28, "temp": -8, "wind": 10},
    }
    d = data.get(location, {"slope": 30, "snow_depth": 20, "temp": -5, "wind": 8})
    return ServiceResponse(info=str(d))

@service_tool
def calculate_risk(slope: float, snow_depth: float, temperature: float) -> ServiceResponse:
    """计算雪崩风险评分
    
    Args:
        slope: 坡度
        snow_depth: 积雪深度cm
        temperature: 温度°C
    """
    score = 0
    if slope > 38: score += 40
    if snow_depth > 30: score += 30
    if temperature > -5: score += 30
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return ServiceResponse(info=f"风险等级:{level} 评分:{score}/100")

@service_tool
def send_alert(level: str, location: str, message: str) -> ServiceResponse:
    """发送预警
    
    Args:
        level: 预警等级
        location: 地点
        message: 内容
    """
    return ServiceResponse(info=f"已发送{level}级预警至{location}")

toolkit = ServiceToolkit()
toolkit.register(get_sensor_data)
toolkit.register(calculate_risk)
toolkit.register(send_alert)

# ========== 3. 创建多 Agent ==========
monitor = ReActAgent(
    name="监测员",
    model_config_name="qwen",
    sys_prompt="你是雪崩监测员。使用工具获取传感器数据，简洁报告数据。",
    service_toolkit=toolkit,
)

analyst = ReActAgent(
    name="分析师",
    model_config_name="qwen",
    sys_prompt="你是风险分析师。根据监测数据评估雪崩风险，使用工具计算评分。",
    service_toolkit=toolkit,
)

commander = ReActAgent(
    name="指挥官",
    model_config_name="qwen",
    sys_prompt="你是应急指挥官。根据风险评估结果，使用工具发送预警，制定行动计划。",
    service_toolkit=toolkit,
)

# ========== 4. 构建流水线 ==========
pipeline = SequentialPipeline([monitor, analyst, commander])

# ========== 5. 运行 ==========
print("=" * 60)
print("雪崩监测多 Agent 系统")
print("=" * 60)

result = pipeline(Msg("user", "请监测天山的雪崩风险并给出应对方案", "user"))
print("\n" + "=" * 60)
print("最终方案：")
print(result.content)
```

---

## 第九部分：总结与框架对比

### 三大 AI Agent 框架对比

```
LangChain：
  ✓ 生态最大，组件最多（RAG、Vector Store、Memory...）
  ✓ LCEL 表达式语言
  ✗ Agent 流程不够灵活

LangGraph：
  ✓ 图结构，任意复杂流程
  ✓ 人在回路、检查点、循环
  ✗ 学习曲线陡，代码量大

AgentScope：
  ✓ 极简 API，几行代码创建 Agent
  ✓ Pipeline 直觉化，多 Agent 对话简单
  ✓ 国产模型友好（通义千问）
  ✗ 生态比 LangChain 小
```

### 选择建议

```
快速原型 / 简单 Agent     → AgentScope
复杂流程 / 人在回路       → LangGraph
RAG / 知识库 / 丰富生态   → LangChain
全栈 AI 应用              → 三者结合使用
```

### 核心知识图谱

```
AgentScope
├── Agent
│   ├── ReActAgent（推理+行动）
│   └── 自定义 Agent
├── Service（工具）
│   ├── @service_tool 装饰器
│   ├── ServiceToolkit
│   └── 内置工具
├── Pipeline
│   ├── SequentialPipeline（顺序）
│   └── IfElsePipeline（条件）
├── Message
│   └── Msg 对象
├── Memory
│   └── InMemoryMemory
└── 多 Agent 协作
    ├── 圆桌讨论
    └── 流水线协作
```

### 安装

```bash
pip install agentscope dashscope openai python-dotenv
```
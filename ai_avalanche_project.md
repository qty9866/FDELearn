# 雪崩灾害 AI 预警系统——毕业项目

> 🏔️ 综合运用 LangChain + LangGraph + AgentScope，构建完整的雪崩灾害 AI 预警系统

---

## 项目概述

### 背景

雪崩灾害威胁山区人民生命财产安全。传统预警依赖人工经验判断，时效性不足。本项目构建一套 **AI 驱动的雪崩灾害预警系统**，整合三大 AI 框架：

```
系统架构：
┌─────────────────────────────────────────────────────────┐
│                    雪崩灾害 AI 预警系统                    │
├─────────────┬───────────────┬───────────────────────────┤
│  LangChain  │   LangGraph   │      AgentScope           │
│  RAG知识库   │   决策流程图   │    多Agent协作             │
│  雪崩知识问答 │   人在回路审批  │    监测-分析-指挥          │
│  工具调用     │   条件路由     │    Pipeline流水线          │
├─────────────┴───────────────┴───────────────────────────┤
│                      共享数据层                           │
│  传感器数据 / 向量知识库 / 预警记录 / 对话历史              │
└─────────────────────────────────────────────────────────┘
```

### 功能模块

```
1. 数据采集模块    — 模拟传感器数据（坡度、积雪、温度、风速）
2. RAG 知识库模块  — 雪崩专业知识检索（LangChain）
3. 风险评估模块    — 基于规则+AI 的风险评分
4. 决策流程模块    — 图编排，人在回路审批（LangGraph）
5. 多 Agent 协作   — 监测员→分析师→指挥官（AgentScope）
6. 预警通知模块    — 多渠道预警发送
7. 交互问答模块    — 用户与 AI 专家对话
8. Web 界面        — FastAPI 提供 REST API
```

---

## 目录

1. 项目结构与环境准备
2. 数据模型与传感器模拟
3. RAG 知识库（LangChain）
4. 风险评估引擎
5. 决策流程图（LangGraph）
6. 多 Agent 协作（AgentScope）
7. Web API 接口（FastAPI）
8. 完整运行流程
9. 扩展方向与总结

---

## 第一部分：项目结构与环境准备

### 1.1 项目结构

```
avalanche_ai_system/
├── main.py                 # 主入口
├── config.py               # 配置
├── .env                    # 环境变量
├── requirements.txt        # 依赖
├── data/
│   └── knowledge.txt       # 雪崩知识文档
├── modules/
│   ├── __init__.py
│   ├── sensor.py           # 传感器数据模拟
│   ├── rag_engine.py       # RAG 知识库引擎
│   ├── risk_engine.py      # 风险评估引擎
│   ├── decision_graph.py   # LangGraph 决策流程
│   ├── multi_agent.py      # AgentScope 多 Agent
│   └── alert_system.py     # 预警通知
└── api/
    └── server.py           # FastAPI 接口
```

### 1.2 requirements.txt

```txt
langchain>=0.3.0
langchain-community>=0.3.0
langchain-openai>=0.2.0
langchain-core>=0.3.0
langgraph>=0.2.0
agentscope>=0.1.0
dashscope>=1.20.0
chromadb>=0.5.0
fastapi>=0.115.0
uvicorn>=0.30.0
python-dotenv>=1.0.0
pydantic>=2.0.0
numpy>=1.24.0
```

### 1.3 .env

```env
OPENAI_API_KEY=sk-your-key
DASHSCOPE_API_KEY=sk-your-key
```

### 1.4 config.py

```python
"""全局配置"""
import os
from dotenv import load_dotenv

load_dotenv()

# 模型配置
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
DASHSCOPE_API_KEY = os.getenv("DASHSCOPE_API_KEY")
LLM_MODEL = "gpt-4o-mini"
EMBEDDING_MODEL = "text-embedding-3-small"

# 向量数据库
VECTORSTORE_PATH = "./vectorstore"

# 预警阈值
RISK_HIGH_THRESHOLD = 70
RISK_MEDIUM_THRESHOLD = 40

# 监测站点

---

## 第二部分：数据模型与传感器模拟

### modules/sensor.py

```python
"""传感器数据采集模块"""
import random
from datetime import datetime
from dataclasses import dataclass, asdict
from config import MONITOR_STATIONS


@dataclass
class SensorData:
    """传感器数据模型"""
    station: str
    timestamp: str
    slope_angle: float     # 坡度（度）
    snow_depth: float      # 积雪深度（cm）
    temperature: float     # 温度（°C）
    wind_speed: float      # 风速（m/s）
    snow_load: float       # 雪负荷（kg/m²）
    humidity: float        # 湿度（%）

    def to_dict(self) -> dict:
        return asdict(self)


class SensorSimulator:
    """传感器数据模拟器"""
    
    def __init__(self):
        self.stations = MONITOR_STATIONS
    
    def read(self, station: str) -> SensorData:
        """读取指定站点的传感器数据"""
        if station not in self.stations:
            raise ValueError(f"未知站点: {station}")
        return SensorData(
            station=station,
            timestamp=datetime.now().isoformat(),
            slope_angle=round(random.uniform(25, 50), 1),
            snow_depth=round(random.uniform(10, 60), 1),
            temperature=round(random.uniform(-25, 5), 1),
            wind_speed=round(random.uniform(2, 25), 1),
            snow_load=round(random.uniform(20, 120), 1),
            humidity=round(random.uniform(40, 95), 1),
        )
    
    def read_all(self) -> list:
        """读取所有站点数据"""
        return [self.read(s) for s in self.stations]


if __name__ == "__main__":
    sim = SensorSimulator()
    data = sim.read("天山滑雪场")
    print(f"站点:{data.station} 坡度:{data.slope_angle}° 积雪:{data.snow_depth}cm 温度:{data.temperature}°C")
```

---

## 第三部分：RAG 知识库引擎（LangChain）

### data/knowledge.txt

```
雪崩是山坡积雪在重力作用下大规模崩塌的自然现象。常发生于30-45度陡坡，速度可达200km/h。

雪崩类型：
1. 湿雪崩：春季升温时发生，雪层含水量高，速度慢但破坏力大。
2. 干雪崩：冬季发生，干燥松散雪粉状崩塌，速度极快，最危险类型。
3. 板雪崩：雪层整体断裂滑落，常因滑雪者触发，最常见致死原因。

雪崩触发因素：新雪负荷、温度骤升、风力搬运、降雨、人为扰动、地震。

雪崩预防措施：部署监测站、人工控制积雪、设置防护网、限制通行、公众教育。

雪崩预警等级：
- 红色预警（高风险）：立即疏散，封锁区域
- 橙色预警（中风险）：限制通行，加强监测
- 黄色预警（低风险）：持续监测，告知公众
```

### modules/rag_engine.py

```python
"""RAG 知识库引擎 - 使用 LangChain"""
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from config import EMBEDDING_MODEL, LLM_MODEL, VECTORSTORE_PATH


class RAGEngine:
    """雪崩知识 RAG 引擎"""
    
    def __init__(self):
        self.embeddings = OpenAIEmbeddings(model=EMBEDDING_MODEL)
        self.chat = ChatOpenAI(model=LLM_MODEL, temperature=0)
        try:
            self.vectorstore = Chroma(
                persist_directory=VECTORSTORE_PATH,
                embedding_function=self.embeddings,
            )
        except Exception:
            self._build_vectorstore()
        self.retriever = self.vectorstore.as_retriever(search_kwargs={"k": 3})
    
    def _build_vectorstore(self):
        """从知识文件构建向量数据库"""
        loader = TextLoader("./data/knowledge.txt")
        docs = loader.load()
        splitter = RecursiveCharacterTextSplitter(
            chunk_size=500, chunk_overlap=100,
            separators=["\n\n", "\n", "。", "，", " ", ""],
        )
        chunks = splitter.split_documents(docs)
        self.vectorstore = Chroma.from_documents(
            chunks, self.embeddings, persist_directory=VECTORSTORE_PATH
        )
    
    def query(self, question: str) -> dict:
        """查询知识库"""
        docs = self.retriever.invoke(question)
        context = "\n\n".join(d.page_content for d in docs)
        
        prompt = ChatPromptTemplate.from_template("""
你是雪崩灾害防御专家。根据参考文档回答问题。
参考文档：{context}
问题：{question}
回答：""")
        
        answer = (prompt | self.chat | StrOutputParser()).invoke({
            "context": context, "question": question
        })
        return {"answer": answer,
                "sources": [{"content": d.page_content[:100]} for d in docs]}
```

---

## 第四部分：风险评估引擎

### modules/risk_engine.py

```python
"""风险评估引擎"""
from dataclasses import dataclass
from modules.sensor import SensorData
from config import RISK_HIGH_THRESHOLD, RISK_MEDIUM_THRESHOLD


@dataclass
class RiskAssessment:
    score: int
    level: str
    factors: list
    recommendation: str
    
    def to_dict(self) -> dict:
        return {"score": self.score, "level": self.level,
                "factors": self.factors, "recommendation": self.recommendation}


class RiskEngine:
    """雪崩风险评估引擎"""
    
    def assess(self, data: SensorData) -> RiskAssessment:
        score = 0
        factors = []
        
        if data.slope_angle > 38:
            score += 40
            factors.append(f"坡度过陡({data.slope_angle}°)")
        elif data.slope_angle > 30:
            score += 20
            factors.append(f"坡度适中({data.slope_angle}°)")
        
        if data.snow_depth > 30:
            score += 30
            factors.append(f"积雪较深({data.snow_depth}cm)")
        elif data.snow_depth > 15:
            score += 15
            factors.append(f"积雪适中({data.snow_depth}cm)")
        
        if data.temperature > -5:
            score += 30
            factors.append(f"温度偏高({data.temperature}°C)")
        elif data.temperature > -15:
            score += 10
            factors.append(f"温度较低({data.temperature}°C)")
        
        if data.wind_speed > 15:
            score += 10
            factors.append(f"风速大({data.wind_speed}m/s)")
        
        if data.snow_load > 80:
            score += 10
            factors.append(f"雪负荷高({data.snow_load}kg/m²)")
        
        if score >= RISK_HIGH_THRESHOLD:
            level, rec = "高风险", "立即发布红色预警，疏散人员，封锁区域"
        elif score >= RISK_MEDIUM_THRESHOLD:
            level, rec = "中风险", "发布橙色预警，限制通行，加强监测"
        else:
            level, rec = "低风险", "发布黄色提示，持续监测"
        

---

## 第五部分：决策流程图（LangGraph）

### modules/decision_graph.py

```python
"""雪崩预警决策流程图 - 使用 LangGraph"""
from typing import TypedDict, Annotated
import operator
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
from modules.sensor import SensorSimulator
from modules.risk_engine import RiskEngine
from config import LLM_MODEL


class DecisionState(TypedDict):
    station: str
    sensor_data: dict
    risk_assessment: dict
    rag_context: str
    ai_analysis: str
    approved: bool
    alert_sent: bool
    final_report: str
    log: Annotated[list, operator.add]


class DecisionGraph:
    """雪崩预警决策流程"""
    
    def __init__(self, rag_engine=None):
        self.sensor = SensorSimulator()
        self.risk_engine = RiskEngine()
        self.rag = rag_engine
        self.llm = ChatOpenAI(model=LLM_MODEL, temperature=0)
        self.graph = self._build()
    
    def _collect_node(self, state: DecisionState) -> dict:
        """节点1：采集传感器数据"""
        data = self.sensor.read(state["station"])
        return {
            "sensor_data": data.to_dict(),
            "log": [f"📡 {state['station']} 采集完成: 坡度{data.slope_angle}° 积雪{data.snow_depth}cm"],
        }
    
    def _assess_node(self, state: DecisionState) -> dict:
        """节点2：风险评估"""
        from modules.sensor import SensorData
        data = SensorData(**state["sensor_data"])
        result = self.risk_engine.assess(data)
        return {
            "risk_assessment": result.to_dict(),
            "log": [f"⚠️ 风险评估: {result.level} ({result.score}/100)"],
        }
    
    def _rag_node(self, state: DecisionState) -> dict:
        """节点3：知识库检索"""
        if self.rag:
            level = state["risk_assessment"]["level"]
            result = self.rag.query(f"{level}雪崩的预防措施和应对方案")
            return {"rag_context": result["answer"],
                    "log": ["📚 知识库检索完成"]}
        return {"rag_context": "", "log": ["📚 知识库未配置"]}
    
    def _ai_node(self, state: DecisionState) -> dict:
        """节点4：AI 综合分析"""
        risk = state["risk_assessment"]
        sensor = state["sensor_data"]
        context = state.get("rag_context", "")
        
        response = self.llm.invoke([
            SystemMessage(content="你是雪崩防御AI专家。综合传感器数据、风险评估和知识库信息，给出简短分析。"),
            HumanMessage(content=f"""
传感器数据：{sensor}
风险评估：{risk}
知识库参考：{context}
请给出综合分析和建议（3-5句话）。"""),
        ])
        return {"ai_analysis": response.content,
                "log": ["🤖 AI分析完成"]}
    
    def _human_review_node(self, state: DecisionState) -> dict:
        """节点5：人工审核（高风险时触发）"""
        return {"log": ["👁️ 等待人工审核..."]}
    
    def _alert_node(self, state: DecisionState) -> dict:
        """节点6：发送预警"""
        risk = state["risk_assessment"]
        level_map = {"高风险": "红色", "中风险": "橙色", "低风险": "黄色"}
        alert_level = level_map.get(risk["level"], "黄色")
        
        report = f"""
{'='*50}
🏔️ 雪崩预警报告
{'='*50}
站点：{state['station']}
时间：{state['sensor_data']['timestamp']}
预警等级：{alert_level}预警
风险评分：{risk['score']}/100
风险等级：{risk['level']}
风险因素：{', '.join(risk['factors'])}
建议措施：{risk['recommendation']}
AI分析：{state['ai_analysis']}
{'='*50}"""
        
        return {"alert_sent": True, "final_report": report,
                "log": [f"🚨 {alert_level}预警已发送"]}
    
    def _route(self, state: DecisionState) -> str:
        """条件路由：高风险需人工审核"""
        if state["risk_assessment"]["level"] == "高风险":
            return "human_review"
        return "send_alert"
    
    def _build(self):
        builder = StateGraph(DecisionState)
        builder.add_node("collect", self._collect_node)
        builder.add_node("assess", self._assess_node)
        builder.add_node("rag", self._rag_node)
        builder.add_node("ai_analysis", self._ai_node)
        builder.add_node("human_review", self._human_review_node)
        builder.add_node("send_alert", self._alert_node)
        
        builder.add_edge(START, "collect")
        builder.add_edge("collect", "assess")
        builder.add_edge("assess", "rag")
        builder.add_edge("rag", "ai_analysis")
        builder.add_conditional_edges("ai_analysis", self._route,
            {"human_review": "human_review", "send_alert": "send_alert"})
        builder.add_edge("human_review", "send_alert")
        builder.add_edge("send_alert", END)
        
        checkpointer = MemorySaver()
        return builder.compile(
            checkpointer=checkpointer,
            interrupt_before=["human_review"],
        )
    
    def run(self, station: str, thread_id: str = None) -> dict:
        """运行决策流程"""
        import uuid
        config = {"configurable": {"thread_id": thread_id or str(uuid.uuid4())}}
        result = self.graph.invoke({"station": station, "log": []}, config=config)
        
        # 如果暂停（高风险等待审核），自动批准继续
        if "final_report" not in result:
            result = self.graph.invoke({"approved": True}, config=config)
        

---

## 第六部分：多 Agent 协作（AgentScope）

### modules/multi_agent.py

```python
"""多 Agent 协作模块 - 使用 AgentScope"""
import agentscope
from agentscope.agents import ReActAgent
from agentscope.message import Msg
from agentscope.service import ServiceToolkit, ServiceResponse, service_tool
from agentscope.pipelines import SequentialPipeline
from config import DASHSCOPE_API_KEY


class MultiAgentSystem:
    """雪崩监测多 Agent 系统"""
    
    def __init__(self):
        agentscope.init(
            model_configs={
                "config_name": "qwen",
                "model_type": "dashscope_chat",
                "model_name": "qwen-plus",
                "api_key": DASHSCOPE_API_KEY,
            }
        )
        self.toolkit = self._build_toolkit()
        self.pipeline = self._build_pipeline()
    
    def _build_toolkit(self) -> ServiceToolkit:
        @service_tool
        def get_sensor(station: str) -> ServiceResponse:
            """获取传感器数据"""
            from modules.sensor import SensorSimulator
            data = SensorSimulator().read(station)
            return ServiceResponse(info=data.to_dict())
        
        @service_tool
        def assess_risk(slope: float, snow_depth: float, temperature: float) -> ServiceResponse:
            """评估雪崩风险"""
            score = 0
            if slope > 38: score += 40
            if snow_depth > 30: score += 30
            if temperature > -5: score += 30
            level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
            return ServiceResponse(info=f"风险:{level} 评分:{score}/100")
        
        @service_tool
        def search_knowledge(query: str) -> ServiceResponse:
            """搜索雪崩知识库"""
            from modules.rag_engine import RAGEngine
            result = RAGEngine().query(query)
            return ServiceResponse(info=result["answer"])
        
        toolkit = ServiceToolkit()
        toolkit.register(get_sensor)
        toolkit.register(assess_risk)
        toolkit.register(search_knowledge)
        return toolkit
    
    def _build_pipeline(self) -> SequentialPipeline:
        monitor = ReActAgent(
            name="监测员", model_config_name="qwen",
            sys_prompt="你是雪崩监测员。使用工具获取传感器数据并简洁报告。",
            service_toolkit=self.toolkit,
        )
        analyst = ReActAgent(
            name="分析师", model_config_name="qwen",
            sys_prompt="你是风险分析师。根据数据评估风险，使用工具计算评分。",
            service_toolkit=self.toolkit,
        )
        commander = ReActAgent(
            name="指挥官", model_config_name="qwen",
            sys_prompt="你是应急指挥官。根据评估结果制定行动计划，可搜索知识库。",
            service_toolkit=self.toolkit,
        )
        return SequentialPipeline([monitor, analyst, commander])
    
    def run(self, station: str) -> str:
        result = self.pipeline(Msg("user", f"请监测{station}的雪崩风险并给出方案", "user"))
        return result.content
```

---

## 第七部分：Web API 接口（FastAPI）

### api/server.py

```python
"""雪崩预警系统 Web API - FastAPI"""
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from modules.sensor import SensorSimulator
from modules.risk_engine import RiskEngine
from modules.rag_engine import RAGEngine
from modules.decision_graph import DecisionGraph
from config import MONITOR_STATIONS

app = FastAPI(title="雪崩灾害AI预警系统", version="1.0.0")

simulator = SensorSimulator()
risk_engine = RiskEngine()
rag_engine = RAGEngine()
decision_graph = DecisionGraph(rag_engine=rag_engine)

class StationRequest(BaseModel):
    station: str

class QuestionRequest(BaseModel):
    question: str

@app.get("/")
async def root():
    return {"system": "雪崩灾害AI预警系统", "status": "运行中"}

@app.get("/stations")
async def list_stations():
    return {"stations": list(MONITOR_STATIONS.keys())}

@app.post("/sensor/read")
async def read_sensor(req: StationRequest):
    try:
        data = simulator.read(req.station)
        return data.to_dict()
    except ValueError as e:
        raise HTTPException(status_code=404, detail=str(e))

@app.post("/risk/assess")
async def assess_risk(req: StationRequest):
    data = simulator.read(req.station)
    result = risk_engine.assess(data)
    return {"station": req.station, "sensor_data": data.to_dict(),
            "risk_assessment": result.to_dict()}

@app.post("/knowledge/query")
async def query_knowledge(req: QuestionRequest):
    return rag_engine.query(req.question)

@app.post("/decision/run")
async def run_decision(req: StationRequest):
    result = decision_graph.run(req.station)
    return {"station": result.get("station"),
            "risk_assessment": result.get("risk_assessment"),
            "ai_analysis": result.get("ai_analysis"),
            "final_report": result.get("final_report"),
            "log": result.get("log")}


---

## 第八部分：完整运行流程

### main.py

```python
"""雪崩灾害AI预警系统 - 主入口"""
from dotenv import load_dotenv
load_dotenv()

from modules.sensor import SensorSimulator
from modules.risk_engine import RiskEngine
from modules.rag_engine import RAGEngine
from modules.decision_graph import DecisionGraph


def demo_sensor():
    print("\n" + "=" * 60)
    print("📡 演示1：传感器数据采集")
    print("=" * 60)
    sim = SensorSimulator()
    for data in sim.read_all():
        print(f"{data.station}: 坡度{data.slope_angle}° 积雪{data.snow_depth}cm 温度{data.temperature}°C")


def demo_risk():
    print("\n" + "=" * 60)
    print("⚠️ 演示2：风险评估")
    print("=" * 60)
    sim = SensorSimulator()
    engine = RiskEngine()
    data = sim.read("天山滑雪场")
    result = engine.assess(data)
    print(f"站点:{data.station} 风险:{result.level}({result.score}/100)")
    for f in result.factors:
        print(f"  - {f}")
    print(f"建议: {result.recommendation}")


def demo_rag():
    print("\n" + "=" * 60)
    print("📚 演示3：知识库问答")
    print("=" * 60)
    engine = RAGEngine()
    for q in ["雪崩有哪些类型？", "如何预防雪崩？"]:
        result = engine.query(q)
        print(f"问: {q}\n答: {result['answer'][:150]}...\n")


def demo_decision():
    print("\n" + "=" * 60)
    print("🕸️ 演示4：完整决策流程（LangGraph）")
    print("=" * 60)
    rag = RAGEngine()
    graph = DecisionGraph(rag_engine=rag)
    result = graph.run("天山滑雪场")
    for entry in result.get("log", []):
        print(f"  {entry}")
    print(result.get("final_report", "无报告"))


def demo_multi_agent():
    print("\n" + "=" * 60)
    print("🤖 演示5：多 Agent 协作（AgentScope）")
    print("=" * 60)
    try:
        from modules.multi_agent import MultiAgentSystem
        system = MultiAgentSystem()
        print(system.run("天山滑雪场"))
    except Exception as e:
        print(f"需要DashScope API Key: {e}")


if __name__ == "__main__":
    demo_sensor()
    demo_risk()
    demo_rag()
    demo_decision()
    demo_multi_agent()
    print("\n✅ 完成！启动API: uvicorn api.server:app --reload --port 8000")
```

### 运行

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量
cp .env.example .env  # 填入 API Key

# 3. 运行完整演示
python main.py

# 4. 启动 Web API
uvicorn api.server:app --reload --port 8000

# 5. 访问 http://localhost:8000/docs 查看 API 文档
```

---

## 第九部分：扩展方向与总结

### 扩展方向

```
1. 真实传感器：对接 IoT 设备（MQTT），实时数据流
2. 模型增强：接入通义千问/DeepSeek，微调领域模型
3. 预警渠道：短信、微信推送、邮件、大屏展示
4. 历史分析：时序数据库，趋势预测，可视化图表
5. 分布式部署：Docker + K8s，AgentScope 分布式模式
```

### 三框架协作总结

```
LangChain（知识层）→ RAG知识库 + Embedding + 向量存储
LangGraph（决策层）→ 传感器→评估→RAG→AI分析→人工审核→预警
AgentScope（协作层）→ 监测员→分析师→指挥官 Pipeline

整合：
  LangChain RAG → LangGraph 调用
  LangGraph 决策 → 触发 AgentScope 讨论
  AgentScope Agent → 使用 LangChain 工具
```

### 项目知识点回顾

```
本毕业项目综合运用了 FDE 全栈技能：

  Git       → 版本管理
  HTTP/API  → FastAPI REST 接口
  Database  → Chroma 向量数据库
  DevOps    → Docker 部署
  FullStack → Python + API + Web
  AI 框架   → LangChain + LangGraph + AgentScope
  业务领域  → 雪崩灾害预警
```

🎉 **恭喜完成 FDE 全栈学习路径！**

从 Git 基础到 AI 框架，从 HTTP/SQL 到雪崩灾害预警系统——你已经掌握了全栈开发工程师需要的所有核心技能。
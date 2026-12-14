# LangChain 框架完整教程

> 🤖 从零掌握 LangChain——大语言模型应用开发的核心框架

---

## 目录

1. LangChain 简介与环境搭建
2. LLM 模型调用
3. Prompt 模板
4. Output Parser 输出解析器
5. Chain 链
6. Memory 记忆机制
7. Embedding 向量嵌入
8. Vector Store 向量数据库
9. RAG 检索增强生成
10. Tool 工具与函数调用
11. Agent 智能体
12. LCEL 表达式语言
13. 实战：智能问答机器人
14. 总结与最佳实践

---

## 第一部分：LangChain 简介与环境搭建

### 1.1 什么是 LangChain

LangChain 是一个用于开发**大语言模型（LLM）驱动应用**的开源框架。它提供了一套标准化的接口和丰富的组件，帮助开发者快速构建：

```
聊天机器人（Chatbot）
问答系统（QA System，基于RAG）
文档总结与摘要
数据提取与结构化
代码分析与生成
多步骤推理任务（Agent）
多 Agent 协作系统
```

### 1.2 核心概念

```
LangChain 的六大核心组件：

1. Model I/O       — 与 LLM 交互的接口（LLM、Chat Model、Prompt、Parser）
2. Retrieval       — 外部数据检索（Embedding、Vector Store、Retriever）
3. Chains          — 将多个组件串联成流水线
4. Memory          — 让链/Agent 记住上下文
5. Agents          — 让 LLM 自主决策调用工具
6. Callbacks       — 监控和日志
```

### 1.3 架构图

```
用户输入 → Prompt模板 → LLM模型 → OutputParser → 结构化结果
               ↑           ↑          ↓
            Memory      Retrieval   Tools
           (上下文)    (RAG检索)  (函数调用)
                          ↑
                   Vector Store
                  (向量数据库)
```

### 1.4 安装

```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # macOS/Linux

# 安装核心包
pip install langchain langchain-community langchain-openai langchain-core

# 安装向量数据库和工具
pip install chromadb faiss-cpu python-dotenv pydantic
```

### 1.5 配置 API Key

创建 `.env` 文件：

```bash
# .env
OPENAI_API_KEY=sk-your-openai-api-key
OPENAI_API_BASE=https://api.openai.com/v1

# 国产模型（通义千问）
DASHSCOPE_API_KEY=sk-your-dashscope-key
```

Python 中加载：

```python
from dotenv import load_dotenv
load_dotenv()  # 加载 .env 文件中的环境变量
import os
api_key = os.getenv("OPENAI_API_KEY")
```

---

## 第二部分：LLM 模型调用

### 2.1 LLM vs Chat Model

```
LLM（普通文本模型）：输入字符串，输出字符串
Chat Model（对话模型）：输入消息列表，输出AI消息（推荐）
```

### 2.2 使用 Chat Model

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage

# 初始化对话模型
chat = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)

# 构建消息列表
messages = [
    SystemMessage(content="你是一个雪崩灾害防御专家。"),
    HumanMessage(content="什么是雪崩？有哪些类型？"),
]

# 调用
response = chat.invoke(messages)
print(response.content)
```

### 2.3 消息类型

```python
from langchain_core.messages import (
    SystemMessage,   # 系统消息：设定角色
    HumanMessage,    # 人类消息：用户输入
    AIMessage,       # AI 消息：模型回复
    ToolMessage,     # 工具消息：工具返回结果
)

# 多轮对话
conversation = [
    SystemMessage(content="你是气象灾害分析助手。"),
    HumanMessage(content="雪崩的形成条件是什么？"),
    AIMessage(content="雪崩需要陡峭山坡、积雪、触发因素..."),
    HumanMessage(content="那如何预防呢？"),
]
response = chat.invoke(conversation)
```

### 2.4 使用国产模型（通义千问）

```python
from langchain_community.chat_models.tongyi import ChatTongyi
import os
os.environ["DASHSCOPE_API_KEY"] = "sk-your-key"

chat = ChatTongyi(model="qwen-plus", temperature=0.7)
response = chat.invoke([HumanMessage(content="分析温度骤升对雪层的影响。")])
print(response.content)
```

### 2.5 批量调用与流式输出

```python
# 批量调用
results = chat.batch([
    [HumanMessage(content="什么是湿雪崩？")],
    [HumanMessage(content="什么是干雪崩？")],
])

# 流式输出（逐字返回）
for chunk in chat.stream([HumanMessage(content="详细介绍雪崩的危害。")]):
    print(chunk.content, end="", flush=True)

# 异步调用
import asyncio
async def async_chat():
    response = await chat.ainvoke([HumanMessage(content="什么是雪崩？")])
    print(response.content)
asyncio.run(async_chat())
```

---

## 第三部分：Prompt 模板

### 3.1 为什么需要 Prompt 模板

```python
# 不用模板：硬编码，难以复用
prompt = "请把以下文本翻译成英文：雪崩是一种自然灾害"

# 用模板：参数化，可复用
from langchain_core.prompts import ChatPromptTemplate
template = ChatPromptTemplate.from_template("请把以下文本翻译成{language}：{text}")
prompt = template.invoke({"language": "英文", "text": "雪崩是一种自然灾害"})
response = chat.invoke(prompt)
```

### 3.2 ChatPromptTemplate

```python
from langchain_core.prompts import ChatPromptTemplate

chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个{role}。回答应该{style}。"),
    ("human", "{question}"),
])

messages = chat_prompt.invoke({
    "role": "雪崩预警专家",
    "style": "简洁专业，不超过3句话",
    "question": "气温骤升10度，雪崩风险如何变化？",
})
response = chat.invoke(messages)
```

### 3.3 MessagesPlaceholder（历史对话占位符）

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.messages import HumanMessage, AIMessage

chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个雪崩专家。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{question}"),
])

history = [
    HumanMessage(content="什么是雪崩？"),
    AIMessage(content="雪崩是山坡积雪大规模崩塌的现象。"),
]

messages = chat_prompt.invoke({
    "history": history,
    "question": "它有哪些类型？",  # AI能理解"它"指雪崩
})
```

### 3.4 Few-Shot Prompt（少样本提示）

```python
from langchain_core.prompts import FewShotChatMessagePromptTemplate

examples = [
    {"input": "坡度45度，新雪30cm，有风", "output": "高风险"},
    {"input": "坡度20度，积雪稳定，无风", "output": "低风险"},
    {"input": "坡度35度，温度骤升，融雪", "output": "高风险"},
]

example_prompt = ChatPromptTemplate.from_messages([
    ("human", "{input}"), ("ai", "{output}")
])

few_shot_prompt = FewShotChatMessagePromptTemplate(
    example_prompt=example_prompt, examples=examples,
)

final_prompt = ChatPromptTemplate.from_messages([
    ("system", "根据条件判断雪崩风险等级。"),
    few_shot_prompt,
    ("human", "{input}"),
])

response = chat.invoke(final_prompt.invoke({
    "input": "坡度38度，新雪20cm，强风，温度上升"
}))

---

## 第四部分：Output Parser 输出解析器

### 4.1 为什么需要输出解析器

LLM 输出是自然语言文本，但应用通常需要**结构化数据**。输出解析器负责将文本转换为结构化格式。

### 4.2 StrOutputParser

```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()
chain = chat_prompt | chat | StrOutputParser()
result = chain.invoke({"question": "什么是雪崩？"})
print(type(result))  # <class 'str'>
```

### 4.3 JSON 输出解析器（Pydantic）

```python
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field
from typing import List

# 定义输出结构
class AvalancheAssessment(BaseModel):
    risk_level: str = Field(description="风险等级：高风险/中风险/低风险")
    confidence: float = Field(description="置信度，0-1之间")
    reasons: List[str] = Field(description="判断原因列表")
    suggestions: List[str] = Field(description="建议措施列表")

parser = PydanticOutputParser(pydantic_object=AvalancheAssessment)

prompt = ChatPromptTemplate.from_template(
    "你是雪崩风险评估专家。根据条件评估雪崩风险。\n"
    "条件：{condition}\n\n{format_instructions}"
).partial(format_instructions=parser.get_format_instructions())

chain = prompt | chat | parser

result = chain.invoke({
    "condition": "坡度40度，新雪25cm，温度骤升8度，强风"
})
print(result.risk_level)     # 高风险
print(result.confidence)     # 0.85
print(result.reasons)        # ['坡度陡峭', '新雪负荷大', '温度骤升']
print(result.suggestions)    # ['禁止通行', '启动预警系统']
```

### 4.4 列表解析器与自定义解析器

```python
from langchain_core.output_parsers import CommaSeparatedListOutputParser

parser = CommaSeparatedListOutputParser()
prompt = ChatPromptTemplate.from_template(
    "列出{topic}的{n}个要点。\n{format_instructions}"
).partial(format_instructions=parser.get_format_instructions())
chain = prompt | chat | parser
result = chain.invoke({"topic": "雪崩预防措施", "n": 5})
print(result)  # ['加强监测预警', '控制积雪', '设置防护设施', ...]

# 自定义解析器
from langchain_core.output_parsers import BaseOutputParser
class RiskLevelParser(BaseOutputParser):
    def parse(self, text: str) -> str:
        if "高" in text: return "HIGH"
        elif "中" in text: return "MEDIUM"
        elif "低" in text: return "LOW"
        return "UNKNOWN"

print(RiskLevelParser().parse("雪崩风险为高风险"))  # HIGH
```

---

## 第五部分：Chain 链

### 5.1 什么是链（Chain）

链是 LangChain 的核心概念——将多个组件**串联成流水线**，前一步的输出作为后一步的输入。

### 5.2 LCEL 表达式语言

LangChain 使用 `|` 运算符连接组件，类似 Unix 管道：

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI

prompt = ChatPromptTemplate.from_template("用{style}解释{topic}")
chat = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)
parser = StrOutputParser()

# 用 | 连接成链
chain = prompt | chat | parser
result = chain.invoke({"style": "通俗易懂", "topic": "雪崩的形成原理"})
print(result)
```

### 5.3 Runnable 组件

```python
from langchain_core.runnables import RunnableLambda, RunnablePassthrough, RunnableParallel

# RunnableLambda：包装自定义函数
count_chain = RunnableLambda(lambda x: {"text": x, "count": len(x.split())})
print(count_chain.invoke("雪崩是一种自然灾害"))

# RunnablePassthrough：透传输入
print(RunnablePassthrough().invoke({"key": "value"}))  # {'key': 'value'}

# RunnableParallel：并行执行
parallel = RunnableParallel(
    original=RunnablePassthrough(),
    length=RunnableLambda(lambda x: len(x)),
    upper=RunnableLambda(lambda x: x.upper()),
)
print(parallel.invoke("avalanche"))
# {'original': 'avalanche', 'length': 9, 'upper': 'AVALANCHE'}
```

### 5.4 链的调用方式

```python
chain = prompt | chat | parser

# 1. 同步调用
result = chain.invoke({"topic": "雪崩"})

# 2. 批量调用
results = chain.batch([{"topic": "雪崩"}, {"topic": "泥石流"}])

# 3. 流式调用
for chunk in chain.stream({"topic": "雪崩"}):
    print(chunk, end="", flush=True)


---

## 第六部分：Memory 记忆机制

### 6.1 为什么需要 Memory

LLM 默认是**无状态的**——每次调用都独立，不记得之前的对话。Memory 组件让链/Agent 能记住上下文。

### 6.2 ConversationBufferMemory

```python
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory()

memory.save_context(
    {"input": "什么是雪崩？"},
    {"output": "雪崩是山坡积雪大规模崩塌的现象。"}
)
memory.save_context(
    {"input": "它有哪些类型？"},
    {"output": "主要分为湿雪崩、干雪崩和板雪崩。"}
)

print(memory.buffer)
# Human: 什么是雪崩？ / AI: 雪崩是...
# Human: 它有哪些类型？ / AI: 主要分为...
```

### 6.3 窗口记忆与摘要记忆

```python
from langchain.memory import ConversationBufferWindowMemory

# 只记住最近 k 轮对话
memory = ConversationBufferWindowMemory(k=3)
for i in range(5):
    memory.save_context({"input": f"问题{i}"}, {"output": f"回答{i}"})
# 只保留最近3轮

from langchain.memory import ConversationSummaryMemory

# 将对话总结成摘要（节省 token）
memory = ConversationSummaryMemory(llm=ChatOpenAI(model="gpt-4o-mini"))
memory.save_context(
    {"input": "雪崩形成条件？"},
    {"output": "需要陡峭山坡、积雪、触发因素。"}
)
print(memory.buffer)  # 摘要文本
```

### 6.4 在链中使用 Memory

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

memory = ConversationBufferMemory(return_messages=True)

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是雪崩防御专家。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])

def load_history(input_dict):
    history = memory.load_memory_variables({})["history"]
    return {"history": history, "input": input_dict["input"]}

chain = (
    RunnablePassthrough.assign(history=load_history)
    | prompt | chat | StrOutputParser()
)

# 对话1
result1 = chain.invoke({"input": "什么是雪崩？"})
memory.save_context({"input": "什么是雪崩？"}, {"output": result1})

# 对话2（AI知道"它"指雪崩）
result2 = chain.invoke({"input": "它有哪些类型？"})
memory.save_context({"input": "它有哪些类型？"}, {"output": result2})
```

---

## 第七部分：Embedding 向量嵌入

### 7.1 什么是 Embedding

Embedding 将文本转换为**高维向量**（如 1536 维），使语义相近的文本在向量空间中距离也近。

```
"雪崩是自然灾害"   →  [0.12, -0.34, 0.56, ..., 0.78]
"山体滑坡是地质灾害" →  [0.15, -0.31, 0.52, ..., 0.75]  (语义相近)
"今天天气不错"     →  [-0.45, 0.23, -0.11, ..., 0.02]  (语义不同)
```

### 7.2 使用 Embedding

```python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

# 嵌入单条文本
vector = embeddings.embed_query("雪崩是山坡积雪的大规模崩塌")
print(len(vector))  # 1536

# 嵌入多条文本
texts = ["雪崩形成需要陡坡和积雪", "温度骤升增加雪崩风险"]
vectors = embeddings.embed_documents(texts)
print(len(vectors))  # 2
```

### 7.3 计算语义相似度

```python
import numpy as np

def cosine_similarity(v1, v2):
    return np.dot(v1, v2) / (np.linalg.norm(v1) * np.linalg.norm(v2))

v1 = embeddings.embed_query("雪崩是一种雪灾害")
v2 = embeddings.embed_query("雪崩是积雪崩塌现象")
v3 = embeddings.embed_query("今天去爬山")

print(f"雪崩 vs 雪崩: {cosine_similarity(v1, v2):.4f}")  # ~0.92

---

## 第八部分：Vector Store 向量数据库

### 8.1 什么是向量数据库

向量数据库存储文本的 Embedding 向量，并支持**相似度搜索**——给定查询向量，快速找到最相似的文本。

```
常用向量数据库：
  Chroma   — 轻量级，适合开发/原型
  FAISS    — Facebook开源，高性能，纯内存
  Pinecone — 云服务，适合生产环境
  Milvus   — 开源，适合大规模
```

### 8.2 使用 Chroma

```python
# pip install chromadb
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_core.documents import Document

# 准备文档
docs = [
    Document(page_content="雪崩是山坡积雪大规模崩塌的自然现象，常发生于30-45度陡坡。",
             metadata={"source": "雪崩基础", "page": 1}),
    Document(page_content="湿雪崩多发生在春季升温时，雪层含水量增加导致不稳定。",
             metadata={"source": "雪崩类型", "page": 2}),
    Document(page_content="干雪崩多发生在冬季，干燥松散的雪粉状崩塌，速度极快。",
             metadata={"source": "雪崩类型", "page": 3}),
    Document(page_content="雪崩预防措施包括：监测积雪、控制坡度、设置防护网、限制通行。",
             metadata={"source": "预防措施", "page": 4}),
    Document(page_content="温度骤升是雪崩的重要触发因素，会导致雪层快速融化。",
             metadata={"source": "触发因素", "page": 5}),
]

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(
    documents=docs,
    embedding=embeddings,
    persist_directory="./vectorstore"
)

# 相似度搜索
results = vectorstore.similarity_search("温度变化对雪崩的影响", k=2)
for doc in results:
    print(f"[{doc.metadata['source']}] {doc.page_content}\n")
```

### 8.3 使用 FAISS 与文档分割

```python
# pip install faiss-cpu
from langchain_community.vectorstores import FAISS

vectorstore = FAISS.from_documents(docs, embeddings)
results = vectorstore.similarity_search("雪崩类型", k=2)

# 保存和加载
vectorstore.save_local("./faiss_index")
loaded = FAISS.load_local("./faiss_index", embeddings, 
                          allow_dangerous_deserialization=True)

# 文档分割
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

loader = TextLoader("./data/avalanche_guide.txt")
documents = loader.load()

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200,
    separators=["\n\n", "\n", "。", "，", " ", ""],
)
chunks = text_splitter.split_documents(documents)
print(f"原始: {len(documents)} → 分割: {len(chunks)} 块")

vectorstore = Chroma.from_documents(chunks, embeddings)
```

---

## 第九部分：RAG 检索增强生成

### 9.1 什么是 RAG

RAG = **检索增强生成**。先从知识库检索相关文档，再把文档作为上下文喂给 LLM 生成回答。

```
用户问题 → Embedding → 向量数据库检索 → 取回相关文档
                                              ↓
用户问题 + 相关文档 → LLM → 生成回答（基于文档，减少幻觉）
```

### 9.2 为什么需要 RAG

```
不用 RAG：LLM 知识有截止日期、不了解私有数据、会"幻觉"
用 RAG：基于你的文档回答、可引用来源、知识库可随时更新、无需微调
```

### 9.3 基础 RAG 链

```python
from langchain_core.runnables import RunnablePassthrough

# 1. 向量数据库 → 检索器
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# 2. RAG Prompt
rag_prompt = ChatPromptTemplate.from_template("""
你是雪崩灾害防御专家。根据以下参考文档回答问题。
如果文档中没有相关信息，请说"根据现有资料无法回答"。

参考文档：
{context}

问题：{question}
回答：""")

# 3. 格式化检索文档
def format_docs(docs):
    return "\n\n".join(f"[文档{i+1}] {doc.page_content}" for i, doc in enumerate(docs))

# 4. 构建 RAG 链
chat = ChatOpenAI(model="gpt-4o-mini", temperature=0)

rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | rag_prompt | chat | StrOutputParser()
)

# 5. 调用
answer = rag_chain.invoke("温度骤升对雪崩有什么影响？")
print(answer)
```

### 9.4 带来源引用的 RAG

```python
def rag_with_sources(question: str):
    docs = retriever.invoke(question)
    context = format_docs(docs)
    answer = (rag_prompt | chat | StrOutputParser()).invoke({
        "context": context, "question": question
    })
    sources = [{"source": doc.metadata.get("source", "未知"),
                "content": doc.page_content[:100]} for doc in docs]
    return {"answer": answer, "sources": sources}

result = rag_with_sources("如何预防雪崩？")
print(f"回答: {result['answer']}")
print(f"\n来源:")
for s in result["sources"]:
    print(f"  - [{s['source']}] {s['content']}...")
```

### 9.5 对话式 RAG（带历史记忆）

```python
from langchain_core.prompts import MessagesPlaceholder

rag_chat_prompt = ChatPromptTemplate.from_messages([
    ("system", """你是雪崩防御专家。根据参考文档回答问题。
参考文档：{context}
如果文档中没有相关信息，请说明。"""),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{question}"),
])

memory = ConversationBufferMemory(return_messages=True)

def chat_rag(question: str):
    docs = retriever.invoke(question)
    context = format_docs(docs)
    history = memory.load_memory_variables({})["history"]
    
    answer = (rag_chat_prompt | chat | StrOutputParser()).invoke({
        "context": context, "history": history, "question": question
    })
    memory.save_context({"input": question}, {"output": answer})
    return answer

# 多轮对话
print(chat_rag("雪崩有哪些类型？"))

---

## 第十部分：Tool 工具与函数调用

### 10.1 什么是 Tool

Tool（工具）是让 LLM 能够**调用外部函数**的机制——查数据库、调API、执行计算、搜索网页等。这是构建 Agent 的基础。

### 10.2 使用 @tool 装饰器定义工具

```python
from langchain_core.tools import tool

@tool
def get_avalanche_risk(slope_angle: float, snow_depth: float, temperature: float) -> str:
    """根据坡度、积雪深度和温度评估雪崩风险。
    
    Args:
        slope_angle: 山坡角度（度），0-90
        snow_depth: 积雪深度（厘米）
        temperature: 当前温度（摄氏度）
    
    Returns:
        风险评估结果
    """
    risk_score = 0
    if slope_angle > 38:
        risk_score += 40
    elif slope_angle > 30:
        risk_score += 20
    
    if snow_depth > 30:
        risk_score += 30
    elif snow_depth > 15:
        risk_score += 15
    
    if temperature > -5:
        risk_score += 30
    elif temperature > -15:
        risk_score += 10
    
    if risk_score >= 70:
        return f"高风险（评分{risk_score}）"
    elif risk_score >= 40:
        return f"中风险（评分{risk_score}）"
    else:
        return f"低风险（评分{risk_score}）"

@tool
def get_weather_forecast(location: str) -> str:
    """获取指定地点的天气预报。
    
    Args:
        location: 地点名称
    """
    # 模拟天气API
    return f"{location}：温度-8°C，风速12m/s，降雪量15mm，未来24h温度升至-2°C"

# 查看工具信息
print(get_avalanche_risk.name)        # get_avalanche_risk
print(get_avalanche_risk.description)  # 函数docstring
print(get_avalanche_risk.args)         # 参数schema

# 直接调用
result = get_avalanche_risk.invoke({
    "slope_angle": 42, "snow_depth": 35, "temperature": -3
})
print(result)  # 高风险（评分100）
```

### 10.3 使用 StructuredTool

```python
from langchain_core.tools import StructuredTool
from pydantic import BaseModel, Field

class WeatherInput(BaseModel):
    location: str = Field(description="地点名称")
    date: str = Field(description="日期，格式YYYY-MM-DD")

def weather_func(location: str, date: str) -> str:
    return f"{location} {date}：温度-10°C，风速8m/s，小雪"

weather_tool = StructuredTool.from_function(
    func=weather_func,
    name="get_weather",
    description="获取指定地点和日期的天气",
    args_schema=WeatherInput,
)

print(weather_tool.invoke({"location": "天山", "date": "2025-01-15"}))
```

### 10.4 工具包组合

```python
# 定义一组雪崩相关工具
tools = [
    get_avalanche_risk,
    get_weather_forecast,
]

# 也可用预置工具包
# from langchain_community.tools import DuckDuckGoSearchRun
# search = DuckDuckGoSearchRun()
# tools.append(search)

for t in tools:
    print(f"工具: {t.name}")
    print(f"  描述: {t.description[:60]}...")
    print()
```

---

## 第十一部分：Agent 智能体

### 11.1 什么是 Agent

Agent（智能体）= **LLM + 工具 + 推理循环**。LLM 自主决定调用哪些工具、按什么顺序调用，直到完成任务。

```
用户目标 → LLM 思考 → 选择工具 → 调用工具 → 观察结果
    ↑                                         ↓
    └───────── 继续推理 ←───────── 还需要更多信息？
                                       ↓
                                   完成，返回结果
```

### 11.2 ReAct 模式

ReAct = **Reasoning + Acting**，是最常用的 Agent 模式：

```
Thought: 我需要先查天气，再评估雪崩风险
Action: get_weather_forecast
Action Input: {"location": "天山"}
Observation: 天山：温度-8°C，风速12m/s...
Thought: 现在我有了天气数据，可以评估风险了
Action: get_avalanche_risk
Action Input: {"slope_angle": 40, "snow_depth": 30, "temperature": -8}
Observation: 高风险（评分85）
Thought: 我已经得到了完整评估结果
Final Answer: 天山区域雪崩风险为高风险...
```

### 11.3 使用 create_tool_calling_agent

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.agents import create_tool_calling_agent, AgentExecutor

# 1. 初始化模型
chat = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# 2. 定义工具
@tool
def get_weather(location: str) -> str:
    """获取指定地点的天气信息"""
    return f"{location}：温度-8°C，风速12m/s，降雪15mm，未来24h升温至-2°C"

@tool
def assess_risk(slope: float, snow_depth: float, temp: float) -> str:
    """评估雪崩风险等级"""
    score = 0
    if slope > 38: score += 40
    if snow_depth > 30: score += 30
    if temp > -5: score += 30
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return f"{level}（评分{score}/100）"

tools = [get_weather, assess_risk]

# 3. 创建 Prompt
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是雪崩预警AI助手。你可以使用工具来获取天气和评估风险。"
     "请一步步思考，必要时调用多个工具。"),
    ("human", "{input}"),
    MessagesPlaceholder(variable_name="agent_scratchpad"),
])

# 4. 创建 Agent
agent = create_tool_calling_agent(chat, tools, prompt)

# 5. 创建 Agent 执行器
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# 6. 调用
result = agent_executor.invoke({
    "input": "天山的坡度是42度，积雪深度35cm，请评估雪崩风险"
})
print(result["output"])
# Agent 会自动：1.调用get_weather查天气 2.调用assess_risk评估 3.综合回答
```

### 11.4 使用 create_structured_chat_agent

```python
from langchain.agents import create_structured_chat_agent

# 结构化对话 Agent（支持更复杂的工具调用）
prompt = ChatPromptTemplate.from_messages([
    ("system", """你是雪崩灾害防御AI助手。你可以使用以下工具：
{tools}

使用工具时请按以下格式：
Action: 工具名称
Action Input: 工具参数（JSON）

开始！"""),
    MessagesPlaceholder(variable_name="chat_history", optional=True),
    ("human", "{input}\n\n{agent_scratchpad}"),
])

agent = create_structured_chat_agent(chat, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True, 
                                handle_parsing_errors=True)

result = agent_executor.invoke({
    "input": "查一下阿勒泰的天气，然后评估坡度38度、积雪25cm的风险"
})
```

### 11.5 Agent 的关键参数

```python
agent_executor = AgentExecutor(
    agent=agent,
    tools=tools,
    verbose=True,           # 打印推理过程
    max_iterations=10,      # 最大迭代次数（防止无限循环）
    handle_parsing_errors=True,  # 解析错误时自动恢复
    return_intermediate_steps=True,  # 返回中间步骤

---

## 第十二部分：LCEL 表达式语言进阶

### 12.1 LCEL 核心特性

LCEL（LangChain Expression Language）让链的构建更简洁：

```python
# 链自动支持的能力：
# - 流式输出：chain.stream()
# - 异步支持：chain.ainvoke()
# - 批量处理：chain.batch()
# - 重试机制：chain.with_retry()
# - 回调支持：chain.invoke(config={"callbacks": [...]})
```

### 12.2 with_structured_output

```python
from pydantic import BaseModel, Field

class RiskReport(BaseModel):
    level: str = Field(description="风险等级")
    score: int = Field(description="风险评分0-100")
    advice: str = Field(description="建议措施")

# 让 Chat Model 直接输出结构化数据
structured_chat = chat.with_structured_output(RiskReport)

result = structured_chat.invoke("坡度42度，新雪30cm，温度骤升10度，评估雪崩风险")
print(result.level)   # 高风险
print(result.score)   # 85
print(result.advice)  # 禁止通行，启动预警...
```

### 12.3 with_retry 重试机制

```python
# 链出错时自动重试
robust_chain = (prompt | chat | parser).with_retry(
    stop_after_attempt=3,
    retry_if_exception_type=(Exception,),
)
```

---

## 第十三部分：实战——雪崩知识问答机器人

完整整合前面所有知识，构建一个带 RAG + Memory + 工具调用的雪崩问答机器人：

```python
"""雪崩知识问答机器人 - 完整示例"""

from dotenv import load_dotenv
load_dotenv()

from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_core.tools import tool
from langchain.memory import ConversationBufferMemory
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.documents import Document

# ========== 1. 准备知识库 ==========
knowledge_docs = [
    Document(page_content="雪崩是山坡积雪在重力作用下大规模崩塌的自然现象。"
             "常发生于30-45度的陡坡，速度可达200km/h。",
             metadata={"source": "雪崩基础"}),
    Document(page_content="湿雪崩：春季升温时发生，雪层含水量高，沿坡面滑动，"
             "速度较慢但破坏力大，留下沟槽痕迹。",
             metadata={"source": "雪崩类型"}),
    Document(page_content="干雪崩：冬季发生，干燥松散的雪粉状崩塌，"
             "速度极快，形成雪雾云，是最危险的类型。",
             metadata={"source": "雪崩类型"}),
    Document(page_content="板雪崩：雪层整体断裂滑落，常因一名滑雪者触发，"
             "断裂线明显，是最常见的致死原因。",
             metadata={"source": "雪崩类型"}),
    Document(page_content="雪崩预防措施：1)部署监测站 2)控制积雪（人工引爆）"
             "3)设置防护网和挡雪墙 4)限制危险区域通行 5)公众教育。",
             metadata={"source": "预防措施"}),
    Document(page_content="雪崩触发因素：新雪负荷、温度骤升、风力搬运积雪、"
             "降雨、人为扰动（滑雪、徒步）、地震。",
             metadata={"source": "触发因素"}),
]

# ========== 2. 创建向量数据库 ==========
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(knowledge_docs, embeddings)
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

def format_docs(docs):
    return "\n\n".join(f"[{d.metadata['source']}] {d.page_content}" for d in docs)

# ========== 3. 定义工具 ==========
@tool
def search_knowledge(query: str) -> str:
    """搜索雪崩知识库，获取相关专业信息"""
    docs = retriever.invoke(query)
    return format_docs(docs)

@tool
def calculate_risk(slope: float, snow_depth: float, temperature: float) -> str:
    """根据坡度、积雪深度、温度计算雪崩风险评分"""
    score = 0
    if slope > 38: score += 40
    elif slope > 30: score += 20
    if snow_depth > 30: score += 30
    elif snow_depth > 15: score += 15
    if temperature > -5: score += 30
    elif temperature > -15: score += 10
    level = "高风险" if score >= 70 else "中风险" if score >= 40 else "低风险"
    return f"风险等级：{level}，评分：{score}/100"

tools = [search_knowledge, calculate_risk]

# ========== 4. 创建 Agent ==========
chat = ChatOpenAI(model="gpt-4o-mini", temperature=0)

prompt = ChatPromptTemplate.from_messages([
    ("system", """你是雪崩灾害防御AI助手。你可以：
1. 搜索知识库获取雪崩专业知识
2. 根据参数计算雪崩风险评分

请根据用户问题，合理使用工具，给出专业、准确的回答。
如果需要引用知识库内容，请标注来源。"""),
    MessagesPlaceholder(variable_name="chat_history", optional=True),
    ("human", "{input}"),
    MessagesPlaceholder(variable_name="agent_scratchpad"),
])

agent = create_tool_calling_agent(chat, tools, prompt)
agent_executor = AgentExecutor(
    agent=agent, tools=tools, verbose=True,
    max_iterations=5, handle_parsing_errors=True,
)

# ========== 5. 对话交互 ==========
print("=" * 60)
print("雪崩知识问答机器人")
print("输入 'quit' 退出")
print("=" * 60)

chat_history = []
while True:
    user_input = input("\n用户: ").strip()
    if user_input.lower() in ("quit", "exit", "q"):
        print("再见！")
        break
    if not user_input:
        continue
    
    result = agent_executor.invoke({
        "input": user_input,
        "chat_history": chat_history,
    })
    
    answer = result["output"]
    print(f"\nAI: {answer}")
    chat_history.append(("human", user_input))
    chat_history.append(("ai", answer))
```

---

## 第十四部分：总结与最佳实践

### LangChain 核心知识图谱

```
LangChain
├── Model I/O
│   ├── LLM / ChatModel      — 模型调用
│   ├── PromptTemplate       — 提示模板
│   └── OutputParser         — 输出解析
├── Retrieval
│   ├── Embedding            — 向量嵌入
│   ├── VectorStore          — 向量数据库
│   └── RAG                  — 检索增强生成
├── Chain（LCEL）
│   ├── | 运算符             — 串联组件
│   ├── RunnableLambda       — 自定义函数
│   ├── RunnablePassthrough  — 透传
│   └── RunnableParallel     — 并行
├── Memory
│   ├── BufferMemory         — 完整历史
│   ├── WindowMemory         — 滑动窗口
│   └── SummaryMemory        — 摘要
├── Tool & Agent
│   ├── @tool 装饰器         — 定义工具
│   ├── AgentExecutor        — 执行器
│   └── ReAct 模式           — 推理+行动
```

### 最佳实践

```
1. Prompt 设计：
   ✓ 用 system message 设定角色
   ✓ 用 Few-Shot 给出示例
   ✓ 用 {format_instructions} 确保输出格式

2. RAG 优化：
   ✓ 文档分割时设置合理 chunk_size（500-1000）
   ✓ chunk_overlap 防止信息截断（100-200）
   ✓ 检索 k 值通常 3-5，太多会引入噪声

3. Agent 设计：
   ✓ 工具描述要清晰（docstring 很重要）
   ✓ 设置 max_iterations 防止无限循环
   ✓ handle_parsing_errors=True 容错

4. 生产环境：
   ✓ 使用 with_retry 增加健壮性
   ✓ 用 Callbacks 做日志和监控
   ✓ 温度通常设 0 保证稳定性
   ✓ 持久化向量数据库
```

### 安装依赖汇总

```bash
pip install langchain langchain-community langchain-openai langchain-core \
            chromadb faiss-cpu python-dotenv pydantic numpy
```
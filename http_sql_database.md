# HTTP 协议、RESTful API 与 SQL 数据库完整学习指南

> 🌐 从 HTTP 请求到数据库存储——全栈开发的通信与数据基石

---

## 📚 目录

### 第一篇：HTTP 协议 (1-8)
1. HTTP 是什么？URL 的结构
2. HTTP 请求与响应
3. HTTP 方法（GET/POST/PUT/DELETE...）
4. HTTP 状态码
5. HTTP Headers
6. Cookie、Session 与 Token
7. HTTPS 与 SSL/TLS
8. HTTP/2 与 HTTP/3

### 第二篇：RESTful API 设计 (9-13)
9. 什么是 REST
10. RESTful API 设计规范
11. API 版本管理
12. API 认证方式
13. API 文档与 Swagger/OpenAPI

### 第三篇：SQL 基础 (14-22)
14. 数据库基础概念
15. SQLite 安装与使用
16. 创建表与数据类型
17. CRUD 基本操作
18. WHERE 条件查询
19. ORDER BY、LIMIT 与分页
20. 聚合函数与 GROUP BY
21. JOIN 多表查询
22. 子查询

### 第四篇：数据库设计 (23-27)
23. 数据库设计原则
24. 范式与反范式
25. 索引
26. 事务与 ACID
27. FastAPI + SQLAlchemy 实战

---

# 第一篇：HTTP 协议

---

## 第一部分：HTTP 是什么？URL 的结构

### HTTP 协议简介

HTTP（HyperText Transfer Protocol，超文本传输协议）是 Web 通信的基础协议。

```
浏览器（客户端）                         服务器
    │                                     │
    │  ────── HTTP 请求 ────────────────→  │
    │  GET /users/1 HTTP/1.1              │
    │  Host: api.example.com              │
    │                                     │
    │  ←────── HTTP 响应 ────────────────  │
    │  HTTP/1.1 200 OK                    │
    │  Content-Type: application/json     │
    │  {"id": 1, "name": "张三"}          │
    │                                     │
```

**HTTP 的特点：**
- **无状态**：每次请求都是独立的，服务器不记得你之前来过
- **请求-响应模型**：客户端发请求，服务器返响应
- **基于 TCP**：可靠传输，先建立 TCP 连接再发 HTTP 请求

### URL 的结构

URL（Uniform Resource Locator，统一资源定位符）是 Web 上资源的地址。

```
        协议        域名        端口     路径        查询参数        锚点
         │           │          │        │            │             │
    https://api.example.com:8080/users/123?name=张三&age=25#profile
         │           │          │        │            │             │
      scheme       host       port    path         query         fragment
```

**各部分说明：**

| 部分 | 说明 | 示例 |
|------|------|------|
| scheme | 协议 | `http`、`https` |
| host | 域名/IP | `api.example.com`、`192.168.1.1` |
| port | 端口 | `80`(HTTP默认)、`443`(HTTPS默认)、`8080`、`3000` |
| path | 路径 | `/users/123`、`/api/v1/products` |
| query | 查询字符串 | `?name=张三&age=25` |
| fragment | 锚点 | `#profile`（仅浏览器使用，不发到服务器）|

### URL 编码

URL 只能使用 ASCII 字符，特殊字符需要编码：

```python
# Python 中的 URL 编码
from urllib.parse import quote, unquote

# 编码
quote("张三")          # '%E5%BC%A0%E4%B8%89'
quote("hello world")   # 'hello%20world'
quote("a&b=c")         # 'a%26b%3Dc'

# 解码
unquote('%E5%BC%A0%E4%B8%89')  # '张三'
unquote('hello%20world')        # 'hello world'
```

**常见编码：**

| 字符 | 编码 |
|------|------|
| 空格 | `%20` 或 `+` |
| 中文 | `%E5%BC%A0...`（UTF-8编码） |
| `&` | `%26` |
| `=` | `%3D` |
| `?` | `%3F` |
| `/` | `%2F` |

### URI vs URL vs URN

```
URI（统一资源标识符）—— 是一个总称
  ├── URL（统一资源定位符）—— 通过地址定位
  │     例：https://example.com/users/1
  └── URN（统一资源名称）—— 通过名称定位
        例：urn:isbn:978-3-16-148410-0
```

日常开发中，**URI 和 URL 几乎可以互换使用**。

---

## 第二部分：HTTP 请求与响应

### HTTP 请求结构

一个 HTTP 请求由四部分组成：

```
POST /api/users HTTP/1.1          ← ① 请求行（方法 路径 协议版本）
Host: api.example.com             ← ② 请求头
Content-Type: application/json
Authorization: Bearer eyJhbG...
User-Agent: Mozilla/5.0...
Accept: application/json
                                  ← ③ 空行（分隔头和体）
{"name": "张三", "age": 25}       ← ④ 请求体（可选）
```

### HTTP 响应结构

```
HTTP/1.1 200 OK                   ← ① 状态行（协议版本 状态码 状态文字）
Content-Type: application/json    ← ② 响应头
Content-Length: 35
Date: Wed, 13 Dec 2026 15:00:00 GMT
                                  ← ③ 空行
{"id": 1, "name": "张三", "age": 25}  ← ④ 响应体
```

### 用 curl 发送 HTTP 请求

```bash
# GET 请求
curl https://api.example.com/users

# POST 请求（发送 JSON）
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name": "张三", "age": 25}'

# 带认证
curl -H "Authorization: Bearer token123" \
  https://api.example.com/users/1

# 显示响应头
curl -I https://api.example.com/users

# 显示完整请求和响应
curl -v https://api.example.com/users

# 跟随重定向
curl -L https://example.com/redirect

# 保存响应到文件
curl -o response.json https://api.example.com/users
```

### 用 Python 发送 HTTP 请求

```python
# 使用 requests 库（推荐）
import requests

# GET 请求
response = requests.get("https://api.example.com/users/1")
print(response.status_code)    # 200
print(response.json())         # {"id": 1, "name": "张三"}

# POST 请求
response = requests.post(
    "https://api.example.com/users",
    json={"name": "张三", "age": 25},
    headers={"Authorization": "Bearer token123"}
)

# PUT 请求
response = requests.put(
    "https://api.example.com/users/1",
    json={"name": "李四", "age": 30}
)

# DELETE 请求
response = requests.delete("https://api.example.com/users/1")

# 带查询参数
response = requests.get(
    "https://api.example.com/users",
    params={"page": 1, "size": 10, "name": "张三"}
)
# 实际请求 URL: /users?page=1&size=10&name=张三
```

```python
# 使用 httpx（支持异步）
import httpx
import asyncio

async def fetch_user():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/users/1")
        return response.json()

asyncio.run(fetch_user())
```

---

## 第三部分：HTTP 方法

### 常用 HTTP 方法

| 方法 | 语义 | 幂等 | 安全 | 典型用途 |
|------|------|------|------|---------|
| **GET** | 获取资源 | 是 | 是 | 获取用户列表 |
| **POST** | 创建资源 | 否 | 否 | 创建新用户 |
| **PUT** | 替换资源（整体更新） | 是 | 否 | 更新用户全部信息 |
| **PATCH** | 修改资源（部分更新） | 否 | 否 | 只更新用户名 |
| **DELETE** | 删除资源 | 是 | 否 | 删除用户 |
| HEAD | 获取响应头 | 是 | 是 | 检查资源是否存在 |
| OPTIONS | 获取支持的方 | 是 | 是 | CORS 预检请求 |

**概念说明：**
- **幂等**：多次执行结果相同。如 DELETE 同一条记录，删一次和删十次结果一样
- **安全**：不修改服务器数据。如 GET 只是读取

### GET vs POST

```
GET：
  - 参数在 URL 查询字符串中：/users?name=张三
  - 有长度限制（浏览器限制，约 2KB-8KB）
  - 会被缓存、收藏夹保存
  - 不应包含敏感信息
  - 幂等

POST：
  - 参数在请求体中
  - 无长度限制
  - 不会被缓存
  - 可以包含敏感信息
  - 不幂等
```

### PUT vs PATCH

```json
// 原始用户数据
{
  "id": 1,
  "name": "张三",
  "age": 25,
  "email": "zhangsan@example.com"
}

// PUT /users/1（整体替换，必须提供所有字段）
{
  "name": "李四",
  "age": 30,
  "email": "lisi@example.com"
}
// 结果：name、age、email 都被更新

// PATCH /users/1（部分更新，只提供要改的字段）
{
  "name": "李四"
}

---

## 第四部分：HTTP 状态码

### 状态码分类

| 范围 | 类别 | 含义 |
|------|------|------|
| 1xx | 信息 | 请求已接收，继续处理 |
| 2xx | 成功 | 请求已成功处理 |
| 3xx | 重定向 | 需要进一步操作 |
| 4xx | 客户端错误 | 请求有语法错误或无法完成 |
| 5xx | 服务器错误 | 服务器处理出错 |

### 常见状态码

#### 2xx 成功

| 状态码 | 名称 | 使用场景 |
|--------|------|---------|
| **200** | OK | GET/PUT/PATCH 成功 |
| **201** | Created | POST 成功创建了资源 |
| **204** | No Content | DELETE 成功，无返回内容 |

#### 3xx 重定向

| 状态码 | 名称 | 使用场景 |
|--------|------|---------|
| **301** | Moved Permanently | 永久重定向 |
| **302** | Found | 临时重定向 |
| **304** | Not Modified | 资源未修改，用缓存 |

#### 4xx 客户端错误

| 状态码 | 名称 | 使用场景 |
|--------|------|---------|
| **400** | Bad Request | 请求参数错误 |
| **401** | Unauthorized | 未认证（未登录） |
| **403** | Forbidden | 无权限 |
| **404** | Not Found | 资源不存在 |
| **405** | Method Not Allowed | 方法不允许 |
| **409** | Conflict | 冲突（如重复注册） |
| **422** | Unprocessable Entity | 字段验证失败 |
| **429** | Too Many Requests | 请求过于频繁（限流） |

```python
# 401 vs 403 的区别
# 401 Unauthorized：你是谁？（没登录）
# 403 Forbidden：我知道你是谁，但你没权限
```

#### 5xx 服务器错误

| 状态码 | 名称 | 使用场景 |
|--------|------|---------|
| **500** | Internal Server Error | 服务器内部错误 |
| **502** | Bad Gateway | 网关错误 |
| **503** | Service Unavailable | 服务不可用 |
| **504** | Gateway Timeout | 网关超时 |

### FastAPI 中的状态码

```python
from fastapi import FastAPI, status

app = FastAPI()

@app.get("/users/{user_id}", status_code=status.HTTP_200_OK)
async def get_user(user_id: int):
    return {"id": user_id}

@app.post("/users", status_code=status.HTTP_201_CREATED)
async def create_user(user: dict):
    return {"id": 1, **user}

@app.delete("/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(user_id: int):
    return None
```

---

## 第五部分：HTTP Headers

### 常用请求头

| 请求头 | 说明 | 示例 |
|--------|------|------|
| `Host` | 服务器域名 | `api.example.com` |
| `User-Agent` | 客户端信息 | `Mozilla/5.0...` |
| `Accept` | 期望的响应类型 | `application/json` |
| `Content-Type` | 请求体类型 | `application/json` |
| `Authorization` | 认证信息 | `Bearer token123` |
| `Cookie` | Cookie 信息 | `session_id=abc123` |
| `Origin` | 请求来源 | `https://example.com` |

### 常用响应头

| 响应头 | 说明 | 示例 |
|--------|------|------|
| `Content-Type` | 响应体类型 | `application/json; charset=utf-8` |
| `Content-Length` | 响应体大小 | `1024` |
| `Set-Cookie` | 设置 Cookie | `session_id=abc123; HttpOnly` |
| `Cache-Control` | 缓存策略 | `max-age=3600` |
| `Access-Control-Allow-Origin` | CORS 跨域 | `*` |
| `Location` | 重定向地址 | `https://example.com/new` |

### Content-Type 常见值

| Content-Type | 说明 | 示例 |
|-------------|------|------|
| `application/json` | JSON | `{"name": "张三"}` |
| `text/html` | HTML | `<html>...</html>` |
| `text/plain` | 纯文本 | `Hello World` |
| `application/x-www-form-urlencoded` | 表单 | `name=张三&age=25` |
| `multipart/form-data` | 文件上传 | 二进制 |

### FastAPI 中的 Header 操作

```python
from fastapi import FastAPI, Header, Response

app = FastAPI()

# 读取请求头
@app.get("/headers")
async def read_headers(
    user_agent: str | None = Header(None),
    authorization: str | None = Header(None)
):
    return {"user_agent": user_agent, "authorization": authorization}

# 设置响应头
@app.get("/custom-header")
async def custom_header(response: Response):
    response.headers["X-Custom-Header"] = "Hello"
    response.headers["Cache-Control"] = "no-cache"

---

## 第六部分：Cookie、Session 与 Token

### Cookie

Cookie 是服务器发送给浏览器的小段数据，浏览器会保存并在后续请求中带上。

```
服务器 → Set-Cookie 响应头 → 浏览器存储
浏览器 → Cookie 请求头 → 服务器读取
```

```
# 服务器响应
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict; Max-Age=3600

# 浏览器后续请求
Cookie: session_id=abc123
```

**Cookie 属性：**

| 属性 | 说明 |
|------|------|
| `Name=Value` | Cookie 名称和值 |
| `Max-Age` | 有效期（秒） |
| `HttpOnly` | 禁止 JavaScript 访问（防 XSS） |
| `Secure` | 只通过 HTTPS 传输 |
| `SameSite` | 跨站策略（Strict/Lax/None） |

### Session

Session 是服务器端保存的用户状态。

```
1. 用户登录 → 服务器创建 Session，返回 session_id（通过 Cookie）
2. 用户后续请求 → 浏览器带上 session_id
3. 服务器根据 session_id 找到用户信息
```

### Token（JWT）

JWT（JSON Web Token）是无状态的认证方案。

```
1. 用户登录 → 服务器验证密码 → 生成 JWT 返回
2. 客户端保存 JWT（localStorage 或 Cookie）
3. 后续请求在 Authorization 头带上 JWT
4. 服务器验证 JWT 签名，提取用户信息
```

**JWT 的结构：**

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwibmFtZSI6IuW8oOaYryJ9.aBcDeF...
│                  │                                  │
Header（头部）      Payload（载荷）                    Signature（签名）
```

### Cookie vs Session vs Token

| 特性 | Cookie | Session | Token(JWT) |
|------|--------|---------|------------|
| 存储位置 | 浏览器 | 服务器 | 客户端 |
| 状态 | 有状态 | 有状态 | 无状态 |
| 扩展性 | 差 | 差 | 好 |
| 跨域 | 困难 | 困难 | 容易 |

### FastAPI 中的 JWT 实现

```python
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

async def get_current_user(token: str = Depends(oauth2_scheme)):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: int = payload.get("sub")
        if user_id is None:
            raise credentials_exception
        return user_id
    except JWTError:
        raise credentials_exception

@app.get("/users/me")
async def read_users_me(current_user: int = Depends(get_current_user)):
    return {"user_id": current_user}
```

---

## 第七部分：HTTPS 与 SSL/TLS

### HTTP vs HTTPS

```
HTTP：  明文传输，数据可被窃听、篡改
HTTPS： 加密传输，数据安全

HTTPS = HTTP + SSL/TLS（加密层）
```

### HTTPS 的工作原理

```
1. 客户端 → 服务器：发起连接，发送支持的加密算法
2. 服务器 → 客户端：返回数字证书（含公钥）
3. 客户端验证证书（CA 签名）
4. 客户端用公钥加密一个随机密钥，发给服务器
5. 服务器用私钥解密，得到随机密钥
6. 双方用这个随机密钥加密通信
```

### 免费证书

Let's Encrypt（https://letsencrypt.org）提供免费 SSL 证书：

```bash
# 安装 certbot
brew install certbot    # macOS
sudo apt install certbot  # Ubuntu

# 获取证书
sudo certbot certonly --standalone -d example.com

# 自动续期
sudo certbot renew --dry-run
```

---

## 第八部分：HTTP/2 与 HTTP/3

| 版本 | 年份 | 主要改进 |
|------|------|---------|
| HTTP/1.0 | 1996 | 基础协议 |
| HTTP/1.1 | 1997 | 持久连接、管道化、Host头 |
| HTTP/2 | 2015 | 二进制分帧、多路复用、头部压缩 |
| HTTP/3 | 2022 | 基于 QUIC（UDP）、更快 |

### HTTP/1.1 的队头阻塞

```
请求1 ──→ 响应1 ──→ 请求2 ──→ 响应2 ──→ 请求3 ──→ 响应3
                                                ↑
                                           前面慢了，后面全等
```

### HTTP/2 多路复用

```
请求1 ─┐

---

# 第二篇：RESTful API 设计

---

## 第九部分：什么是 REST

### REST 简介

REST（Representational State Transfer，表述性状态转移）是一种 API 设计风格。

**REST 的核心思想：**
- 一切皆资源（用 URL 表示资源）
- 用 HTTP 方法表示操作
- 用 HTTP 状态码表示结果
- 无状态（每次请求包含所有信息）

### RESTful API 示例

```
资源：用户（users）

GET    /users          → 获取所有用户
POST   /users          → 创建新用户
GET    /users/123      → 获取 ID 为 123 的用户
PUT    /users/123      → 更新 ID 为 123 的用户
PATCH  /users/123      → 修改 ID 为 123 的用户
DELETE /users/123      → 删除 ID 为 123 的用户

GET    /users/123/posts    → 获取用户 123 的所有文章
POST   /users/123/posts    → 为用户 123 创建新文章
```

### REST 六大原则

1. **客户端-服务器分离**：前端和后端独立开发
2. **无状态**：每个请求包含所有必要信息
3. **可缓存**：响应应明确标示是否可缓存
4. **统一接口**：URL 定位资源，HTTP 方法表示操作
5. **分层系统**：客户端不需要知道直接连的是什么
6. **按需代码**（可选）：服务器可发送可执行代码

---

## 第十部分：RESTful API 设计规范

### URL 设计规范

```bash
# ✅ 好的 URL 设计
GET    /users              # 获取用户列表
GET    /users/123          # 获取单个用户
POST   /users              # 创建用户
PUT    /users/123          # 更新用户
DELETE /users/123          # 删除用户

# 嵌套资源
GET    /users/123/posts         # 用户 123 的文章列表
GET    /users/123/posts/456     # 用户 123 的文章 456

# 查询参数用于过滤、排序、分页
GET    /users?role=admin        # 过滤
GET    /users?sort=name         # 排序
GET    /users?sort=-created_at  # 降序
GET    /users?page=1&size=20   # 分页
```

```bash
# ❌ 不好的 URL 设计
GET    /getUsers           # 用了动词
POST   /createUser         # 用了动词
GET    /user/123           # 单数（应该用复数）
GET    /users/list          # 多余的 list
DELETE /users/123/delete   # 多余的 delete
```

### URL 设计规则

| 规则 | 说明 | 示例 |
|------|------|------|
| 用名词 | 资源用名词 | `/users` 不是 `/getUsers` |
| 用复数 | 统一用复数 | `/users` 不是 `/user` |
| 层级表达关系 | 嵌套资源 | `/users/123/posts` |
| 查询参数过滤 | 过滤条件放 query | `/users?role=admin` |
| 不用文件后缀 | 不要 .json | `/users` 不是 `/users.json` |
| 版本号 | 放在路径前 | `/api/v1/users` |

### 响应格式

**成功响应：**

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "name": "张三",
    "email": "zhangsan@example.com"
  }
}
```

**列表响应（带分页）：**

```json
{
  "code": 200,
  "message": "success",
  "data": [
    {"id": 1, "name": "张三"},
    {"id": 2, "name": "李四"}
  ],
  "pagination": {
    "page": 1,
    "size": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

**错误响应：**

```json
{
  "code": 409,
  "message": "邮箱已被注册",
  "errors": [
    {"field": "email", "message": "该邮箱已存在"}
  ]
}
```

### 分页与排序

```bash
# 分页
GET /users?page=1&size=20

# 排序
GET /users?sort=name              # 升序
GET /users?sort=-name             # 降序（- 表示降序）
GET /users?sort=name,-created_at  # 多字段排序
```

---

## 第十一部分：API 版本管理

### 版本管理方式

```bash
# 方式 1：URL 路径（最常用，推荐）
GET /api/v1/users
GET /api/v2/users

# 方式 2：查询参数
GET /api/users?version=1

# 方式 3：请求头
GET /api/users
Accept-Version: 1
```

### FastAPI 中的版本管理

```python
from fastapi import FastAPI, APIRouter

app = FastAPI()
v1_router = APIRouter(prefix="/api/v1")
v2_router = APIRouter(prefix="/api/v2")

@v1_router.get("/users/{user_id}")
async def get_user_v1(user_id: int):
    return {"id": user_id, "name": "张三"}

@v2_router.get("/users/{user_id}")
async def get_user_v2(user_id: int):
    return {"id": user_id, "name": "张三", "email": "zhangsan@example.com"}

app.include_router(v1_router)
app.include_router(v2_router)
```

---

## 第十二部分：API 认证方式

### 1. Bearer Token（JWT）

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### 2. API Key

```
X-API-Key: abc123xyz
```

```python
from fastapi import Header, HTTPException

@app.get("/protected")
async def protected(api_key: str = Header(..., alias="X-API-Key")):
    if api_key != "expected_key":
        raise HTTPException(status_code=401, detail="Invalid API key")
    return {"message": "authorized"}
```

### 3. OAuth 2.0

```
授权码模式流程：
1. 客户端 → 授权服务器：重定向用户到授权页面
2. 用户 → 授权服务器：同意授权
3. 授权服务器 → 客户端：返回授权码
4. 客户端 → 授权服务器：用授权码换 access_token
5. 客户端 → 资源服务器：用 access_token 访问资源
```

---

## 第十三部分：API 文档与 Swagger/OpenAPI

### FastAPI 自带的 Swagger UI

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(
    title="用户管理 API",
    description="一个完整的用户管理 RESTful API",
    version="1.0.0"
)

class UserCreate(BaseModel):
    name: str
    email: str
    age: int

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    age: int

@app.post("/users", response_model=UserResponse, tags=["用户管理"], summary="创建用户")
async def create_user(user: UserCreate):
    """
    创建一个新用户。

    - **name**: 用户名
    - **email**: 邮箱（唯一）
    - **age**: 年龄
    """
    return {"id": 1, **user.model_dump()}
```

启动后访问：
- Swagger UI：`http://localhost:8000/docs`
- ReDoc：`http://localhost:8000/redoc`

### CORS 跨域配置

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://myapp.com"],
    allow_credentials=True,
    allow_methods=["*"],

---

# 第三篇：SQL 基础

---

## 第十四部分：数据库基础概念

### 关系型 vs 非关系型数据库

| 类型 | 代表 | 特点 | 适用场景 |
|------|------|------|---------|
| **关系型** | MySQL、PostgreSQL、SQLite | 表结构、SQL、ACID | 结构化数据 |
| **非关系型** | MongoDB、Redis | 文档/键值对、灵活 | 非结构化数据、缓存 |

### 常见关系型数据库

| 数据库 | 特点 | 适用场景 |
|--------|------|---------|
| **SQLite** | 轻量、文件型、零配置 | 学习、小型项目 |
| **MySQL** | 最流行、生态好 | Web 应用 |
| **PostgreSQL** | 功能强大 | 复杂业务 |

**本教程使用 SQLite**（Python 内置，无需安装）。

### 数据库 vs 表 vs 记录

```
数据库（Database）
  └── 表（Table）
        ├── 记录1：id=1, name=张三, age=25
        ├── 记录2：id=2, name=李四, age=30
        └── 记录3：id=3, name=王五, age=28
```

---

## 第十五部分：SQLite 安装与使用

### Python 中使用 SQLite

```python
import sqlite3

# 连接数据库（不存在则自动创建）
conn = sqlite3.connect("test.db")
# 内存数据库（临时，适合测试）
# conn = sqlite3.connect(":memory:")

# 创建游标
cursor = conn.cursor()

# 执行 SQL
cursor.execute("SELECT 1 + 1")
print(cursor.fetchone())  # (2,)

# 关闭
cursor.close()
conn.close()
```

### 命令行使用

```bash
# 打开数据库
sqlite3 test.db

# 命令
.tables              # 查看所有表
.schema users        # 查看表结构
.headers on          # 显示列名
.mode column         # 列对齐
SELECT * FROM users;
.quit
```

---

## 第十六部分：创建表与数据类型

### SQL 数据类型

| 类型 | 说明 | 示例 |
|------|------|------|
| `INTEGER` | 整数 | 1, 42, -10 |
| `REAL` | 浮点数 | 3.14, -0.5 |
| `TEXT` | 文本 | "张三" |
| `BLOB` | 二进制 | 图片 |
| `NULL` | 空值 | NULL |

### 创建表

```sql
-- 用户表
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    age INTEGER DEFAULT 0,
    role TEXT DEFAULT 'user',
    created_at TEXT DEFAULT (datetime('now', 'localtime'))
);

-- 文章表
CREATE TABLE posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT,
    user_id INTEGER NOT NULL,
    status TEXT DEFAULT 'draft',
    views INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now', 'localtime')),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 约束

| 约束 | 说明 |
|------|------|
| `PRIMARY KEY` | 主键，唯一标识 |
| `NOT NULL` | 不允许为空 |
| `UNIQUE` | 值唯一 |
| `DEFAULT` | 默认值 |
| `CHECK` | 检查约束 |
| `FOREIGN KEY` | 外键，关联其他表 |

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    price REAL CHECK(price >= 0),
    stock INTEGER CHECK(stock >= 0)
);
```

### 修改表结构

```sql
ALTER TABLE users ADD COLUMN phone TEXT;
DROP TABLE IF EXISTS comments;
ALTER TABLE users RENAME TO members;
```

### Python 中创建表

```python
import sqlite3

def init_db():
    conn = sqlite3.connect("test.db")
    cursor = conn.cursor()

    cursor.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT NOT NULL UNIQUE,
            age INTEGER DEFAULT 0,
            role TEXT DEFAULT 'user',
            created_at TEXT DEFAULT (datetime('now', 'localtime'))
        )
    """)

    cursor.execute("""
        CREATE TABLE IF NOT EXISTS posts (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            content TEXT,
            user_id INTEGER NOT NULL,
            status TEXT DEFAULT 'draft',
            views INTEGER DEFAULT 0,
            created_at TEXT DEFAULT (datetime('now', 'localtime')),
            FOREIGN KEY (user_id) REFERENCES users(id)
        )
    """)

    conn.commit()
    cursor.close()
    conn.close()


---

## 第十七部分：CRUD 基本操作

### C - Create（创建）

```sql
-- 插入一条
INSERT INTO users (name, email, age) VALUES ('张三', 'zhangsan@example.com', 25);

-- 插入多条
INSERT INTO users (name, email, age) VALUES
    ('李四', 'lisi@example.com', 30),
    ('王五', 'wangwu@example.com', 28);
```

```python
import sqlite3

conn = sqlite3.connect("test.db")
cursor = conn.cursor()

# 插入一条（参数化查询，防 SQL 注入）
cursor.execute(
    "INSERT INTO users (name, email, age) VALUES (?, ?, ?)",
    ("张三", "zhangsan@example.com", 25)
)
conn.commit()
print(f"插入的 ID: {cursor.lastrowid}")

# 批量插入
users = [
    ("李四", "lisi@example.com", 30),
    ("王五", "wangwu@example.com", 28),
]
cursor.executemany(
    "INSERT INTO users (name, email, age) VALUES (?, ?, ?)",
    users
)
conn.commit()
print(f"插入了 {cursor.rowcount} 条")

cursor.close()
conn.close()
```

### R - Read（读取）

```sql
SELECT * FROM users;                    -- 所有列
SELECT name, email, age FROM users;     -- 特定列
SELECT * FROM users WHERE id = 1;       -- 指定行
SELECT * FROM users LIMIT 5;            -- 限制行数
```

```python
conn = sqlite3.connect("test.db")
conn.row_factory = sqlite3.Row
cursor = conn.cursor()

# 查询所有
cursor.execute("SELECT * FROM users")
for row in cursor.fetchall():
    print(f"ID: {row['id']}, 姓名: {row['name']}")

# 查询单条
cursor.execute("SELECT * FROM users WHERE id = ?", (1,))
row = cursor.fetchone()
if row:
    print(f"用户: {row['name']}")

cursor.close()
conn.close()
```

### U - Update（更新）

```sql
UPDATE users SET age = 26 WHERE id = 1;
UPDATE users SET name = '张三丰', age = 100 WHERE id = 1;
UPDATE users SET role = 'admin' WHERE age > 50;
```

```python
cursor.execute("UPDATE users SET age = ? WHERE id = ?", (26, 1))
conn.commit()
print(f"更新了 {cursor.rowcount} 条")
```

### D - Delete（删除）

```sql
DELETE FROM users WHERE id = 5;
```

```python
cursor.execute("DELETE FROM users WHERE id = ?", (5,))
conn.commit()
print(f"删除了 {cursor.rowcount} 条")
```

> **警告：** DELETE 和 UPDATE 一定要带 WHERE！不带会修改/删除所有数据！

---

## 第十八部分：WHERE 条件查询

### 比较运算符

| 运算符 | 说明 | 示例 |
|--------|------|------|
| `=` | 等于 | `WHERE age = 25` |
| `!=` / `<>` | 不等于 | `WHERE age != 25` |
| `>` | 大于 | `WHERE age > 25` |
| `<` | 小于 | `WHERE age < 25` |
| `>=` | 大于等于 | `WHERE age >= 25` |
| `<=` | 小于等于 | `WHERE age <= 25` |

### 逻辑运算符

```sql
-- AND：同时满足
SELECT * FROM users WHERE age > 20 AND age < 30;

-- OR：满足任一
SELECT * FROM users WHERE role = 'admin' OR role = 'editor';

-- NOT：取反
SELECT * FROM users WHERE NOT role = 'admin';
```

### BETWEEN

```sql
-- 年龄在 20 到 30 之间（包含边界）
SELECT * FROM users WHERE age BETWEEN 20 AND 30;
```

### IN

```sql
-- 角色是 admin 或 editor 或 moderator
SELECT * FROM users WHERE role IN ('admin', 'editor', 'moderator');

-- 不在列表中
SELECT * FROM users WHERE role NOT IN ('admin', 'editor');
```

### LIKE（模糊查询）

```sql
-- 以张开头
SELECT * FROM users WHERE name LIKE '张%';

-- 以三结尾
SELECT * FROM users WHERE name LIKE '%三';

-- 包含张
SELECT * FROM users WHERE name LIKE '%张%';

-- 第二个字是三（每个 _ 代表一个字符）
SELECT * FROM users WHERE name LIKE '_三%';
```

| 通配符 | 说明 |
|--------|------|
| `%` | 任意多个字符（包括零个） |
| `_` | 单个字符 |

### NULL 处理

```sql
-- 查询 NULL（不能用 = NULL）
SELECT * FROM users WHERE phone IS NULL;

-- 查询非 NULL
SELECT * FROM users WHERE phone IS NOT NULL;
```

### 综合示例

```sql
-- 查找年龄在 20-30 之间、角色为 user、姓名包含"张"的用户
SELECT * FROM users
WHERE age BETWEEN 20 AND 30
  AND role = 'user'
  AND name LIKE '%张%';

-- 查找管理员或年龄大于 50 的用户，排除没有邮箱的
SELECT * FROM users
WHERE (role = 'admin' OR age > 50)
  AND email IS NOT NULL;
```

---

## 第十九部分：ORDER BY、LIMIT 与分页

### ORDER BY 排序

```sql
-- 升序（默认）
SELECT * FROM users ORDER BY age ASC;

-- 降序
SELECT * FROM users ORDER BY age DESC;

-- 多字段排序
SELECT * FROM users ORDER BY role ASC, age DESC;
```

### LIMIT 与 OFFSET 分页

```sql
-- 取前 10 条
SELECT * FROM users LIMIT 10;

-- 跳过前 20 条，取 10 条（第 3 页，每页 10 条）
SELECT * FROM users LIMIT 10 OFFSET 20;

-- 另一种写法
SELECT * FROM users LIMIT 20, 10;  -- OFFSET 20, LIMIT 10
```

### 分页公式

```
page = 当前页码（从 1 开始）
size = 每页条数

OFFSET = (page - 1) * size
LIMIT = size
```

```python
# Python 中的分页
def get_users_page(page: int, size: int):
    conn = sqlite3.connect("test.db")
    conn.row_factory = sqlite3.Row
    cursor = conn.cursor()

    offset = (page - 1) * size
    cursor.execute(
        "SELECT * FROM users ORDER BY id DESC LIMIT ? OFFSET ?",
        (size, offset)
    )
    users = [dict(row) for row in cursor.fetchall()]

    # 获取总数
    cursor.execute("SELECT COUNT(*) FROM users")
    total = cursor.fetchone()[0]

    cursor.close()
conn.close()

    return {
        "data": users,
        "pagination": {
            "page": page,
            "size": size,
            "total": total,
            "total_pages": (total + size - 1) // size
        }
    }

# 使用
result = get_users_page(page=1, size=10)
print(result)
```

---

## 第二十部分：聚合函数与 GROUP BY

### 聚合函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `COUNT()` | 计数 | `COUNT(*)` |
| `SUM()` | 求和 | `SUM(views)` |
| `AVG()` | 平均值 | `AVG(age)` |
| `MAX()` | 最大值 | `MAX(age)` |
| `MIN()` | 最小值 | `MIN(age)` |

```sql
-- 用户总数
SELECT COUNT(*) FROM users;

-- 平均年龄
SELECT AVG(age) FROM users;

-- 最大年龄
SELECT MAX(age) FROM users;

-- 文章总浏览量
SELECT SUM(views) FROM posts;
```

### GROUP BY 分组

```sql
-- 按角色分组，统计每组人数
SELECT role, COUNT(*) as count FROM users GROUP BY role;
-- 结果：
-- admin  | 2
-- user   | 10
-- editor | 3

-- 每个用户的文章数
SELECT user_id, COUNT(*) as post_count
FROM posts
GROUP BY user_id;

-- 每个用户文章的总浏览量
SELECT user_id, COUNT(*) as post_count, SUM(views) as total_views
FROM posts
GROUP BY user_id;
```

### HAVING（分组后过滤）

```sql
-- 文章数大于 5 的用户
SELECT user_id, COUNT(*) as post_count
FROM posts
GROUP BY user_id
HAVING post_count > 5;

-- 平均年龄大于 25 的角色
SELECT role, AVG(age) as avg_age
FROM users
GROUP BY role
HAVING avg_age > 25;
```

### WHERE vs HAVING

```sql
-- WHERE：分组前过滤行
-- HAVING：分组后过滤组

SELECT role, COUNT(*) as count
FROM users
WHERE age > 20         -- 先过滤掉年龄 ≤ 20 的行
GROUP BY role

---

## 第二十一部分：JOIN 多表查询

### 为什么需要 JOIN

数据分散在多个表中，需要联表查询才能获取完整信息。

```
users 表：                    posts 表：
id | name    | email          id | title    | user_id
1  | 张三    | z@ex.com       1  | 文章A    | 1
2  | 李四    | l@ex.com       2  | 文章B    | 1
                              3  | 文章C    | 2

想查询：每篇文章的标题和作者名字 → 需要 JOIN
```

### JOIN 的类型

```
INNER JOIN：只返回两表都匹配的行
LEFT JOIN：左表全保留，右表不匹配的填 NULL
RIGHT JOIN：右表全保留，左表不匹配的填 NULL（SQLite 不支持）
FULL JOIN：两边都保留（SQLite 不支持）
```

### INNER JOIN

```sql
-- 查询每篇文章及其作者名
SELECT posts.title, users.name AS author
FROM posts
INNER JOIN users ON posts.user_id = users.id;

-- 使用别名简化
SELECT p.title, u.name AS author
FROM posts p
INNER JOIN users u ON p.user_id = u.id;
```

### LEFT JOIN

```sql
-- 查询所有用户及其文章数（包括没写文章的用户）
SELECT u.name, COUNT(p.id) AS post_count
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id;
-- 结果：
-- 张三 | 2
-- 李四 | 1
-- 王五 | 0  ← 没写文章也显示
```

### 多表 JOIN

```sql
-- 查询评论、评论者名字、文章标题
SELECT c.content, u.name AS commenter, p.title AS post_title
FROM comments c
INNER JOIN users u ON c.user_id = u.id
INNER JOIN posts p ON c.post_id = p.id;
```

### JOIN 示例汇总

```sql
-- 1. 查询用户的所有文章
SELECT u.name, p.title, p.created_at
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
ORDER BY u.id, p.created_at DESC;

-- 2. 每篇文章的评论数
SELECT p.title, COUNT(c.id) AS comment_count
FROM posts p
LEFT JOIN comments c ON p.id = c.post_id
GROUP BY p.id;

-- 3. 浏览量最高的 5 篇文章及作者
SELECT p.title, p.views, u.name AS author
FROM posts p
INNER JOIN users u ON p.user_id = u.id
ORDER BY p.views DESC
LIMIT 5;
```

---

## 第二十二部分：子查询

### 什么是子查询

子查询是嵌套在另一个查询中的查询。

### WHERE 中的子查询

```sql
-- 查询写了文章的用户
SELECT * FROM users
WHERE id IN (SELECT DISTINCT user_id FROM posts);

-- 查询年龄大于平均年龄的用户
SELECT * FROM users
WHERE age > (SELECT AVG(age) FROM users);

-- 查询浏览量最高的文章
SELECT * FROM posts
WHERE views = (SELECT MAX(views) FROM posts);
```

### FROM 中的子查询

```sql
-- 每个角色的用户数
SELECT role_count.role, role_count.count
FROM (
    SELECT role, COUNT(*) AS count
    FROM users
    GROUP BY role
) AS role_count
WHERE role_count.count > 3;
```

### SELECT 中的子查询

```sql
-- 查询用户信息及其文章数
SELECT
    u.id, u.name,
    (SELECT COUNT(*) FROM posts p WHERE p.user_id = u.id) AS post_count
FROM users u;
```

### EXISTS

```sql
-- 查询有文章的用户
SELECT * FROM users u
WHERE EXISTS (
    SELECT 1 FROM posts p WHERE p.user_id = u.id
);

-- 查询没有文章的用户
SELECT * FROM users u
WHERE NOT EXISTS (

---

# 第四篇：数据库设计

---

## 第二十三部分：数据库设计原则

### 设计流程

```
1. 需求分析 → 确定要存储什么数据
2. 识别实体 → 确定有哪些表
3. 识别关系 → 确定表之间的关系
4. 定义字段 → 确定每个表的列
5. 确定约束 → 主键、外键、唯一、非空
6. 优化调整 → 索引、范式
```

### 实体关系（ER）模型

```
1. 一对一（1:1）
   用户 ↔ 用户详情

2. 一对多（1:N）—— 最常见
   用户 → 文章
   一个用户可以写多篇文章，一篇文章只属于一个用户

3. 多对多（M:N）
   文章 ↔ 标签
   一篇文章可以有多个标签，一个标签可以用于多篇文章
   → 需要中间表（关联表）
```

### 一对多关系设计

```sql
-- 用户表（一）
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

-- 文章表（多）—— 在"多"的一方加外键
CREATE TABLE posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    user_id INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 多对多关系设计

```sql
-- 文章表
CREATE TABLE posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL
);

-- 标签表
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE
);

-- 中间表
CREATE TABLE post_tags (
    post_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (post_id, tag_id),
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);

-- 查询文章的所有标签
SELECT t.name FROM tags t
INNER JOIN post_tags pt ON t.id = pt.tag_id
WHERE pt.post_id = 1;
```

---

## 第二十四部分：范式与反范式

### 数据库范式

#### 第一范式（1NF）：字段不可再分

```
❌ 不满足：phone 存了 "13800000000, 13900000000"
✅ 满足：每个字段只存一个值
```

#### 第二范式（2NF）：非主键字段完全依赖主键

```
❌ 订单项表：order_id | product_id | product_name | quantity
   product_name 只依赖 product_id

✅ 拆分：
   订单项表：order_id | product_id | quantity
   产品表：  product_id | product_name
```

#### 第三范式（3NF）：非主键字段直接依赖主键

```
❌ 用户表：id | name | dept_id | dept_name
   dept_name 依赖 dept_id，不是直接依赖 id

✅ 拆分：
   用户表：id | name | dept_id
   部门表：dept_id | dept_name
```

### 反范式

有时候为了查询性能，故意违反范式（用空间换时间）。

```sql
-- 反范式：在 order_items 中直接存 product_name
-- 查询不需要 JOIN，但商品改名时要同步更新
SELECT order_id, product_name, quantity FROM order_items;
```

---

## 第二十五部分：索引

### 什么是索引

索引是数据库的"目录"，加速查询。

```sql
-- 创建索引
CREATE INDEX idx_users_email ON users(email);

-- 创建唯一索引
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- 创建联合索引
CREATE INDEX idx_posts_user_status ON posts(user_id, status);

-- 查看索引
.indices users

-- 删除索引
DROP INDEX idx_users_email;
```

### 什么时候建索引

| 场景 | 是否建索引 |
|------|-----------|
| WHERE 条件中的列 | ✅ |
| JOIN 关联的列 | ✅ |
| ORDER BY 排序的列 | ✅ |
| 频繁更新的列 | ❌ |
| 数据量小的表 | ❌ |

### EXPLAIN 查看查询计划

```sql
EXPLAIN QUERY PLAN SELECT * FROM users WHERE email = 'z@ex.com';
-- 使用了 idx_users_email 索引
```

---

## 第二十六部分：事务与 ACID

### ACID 属性

| 属性 | 说明 |
|------|------|
| **A**tomicity（原子性） | 全部成功或全部回滚 |
| **C**onsistency（一致性） | 数据从一个合法状态变到另一个 |
| **I**solation（隔离性） | 并发事务互不干扰 |
| **D**urability（持久性） | 提交后永久保存 |

### SQL 事务

```sql
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE user_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE user_id = 2;
COMMIT;
-- 或 ROLLBACK;
```

### Python 中的事务

```python
import sqlite3

conn = sqlite3.connect("bank.db")
cursor = conn.cursor()

try:
    cursor.execute("UPDATE accounts SET balance = balance - 100 WHERE user_id = 1")
    cursor.execute("UPDATE accounts SET balance = balance + 100 WHERE user_id = 2")
    conn.commit()
    print("转账成功")
except Exception as e:
    conn.rollback()
    print(f"转账失败: {e}")
finally:

---

## 第二十七部分：FastAPI + SQLAlchemy 实战

### 安装

```bash
pip install sqlalchemy
```

### database.py

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

SQLALCHEMY_DATABASE_URL = "sqlite:///./app.db"

engine = create_engine(
    SQLALCHEMY_DATABASE_URL,
    connect_args={"check_same_thread": False}
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### models.py

```python
from sqlalchemy import Column, Integer, String, Text, ForeignKey, DateTime
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from database import Base

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    email = Column(String(200), nullable=False, unique=True, index=True)
    age = Column(Integer, default=0)
    role = Column(String(20), default="user")
    created_at = Column(DateTime(timezone=True), server_default=func.now())

    posts = relationship("Post", back_populates="author", cascade="all, delete-orphan")

class Post(Base):
    __tablename__ = "posts"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    content = Column(Text)
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    status = Column(String(20), default="draft")
    views = Column(Integer, default=0)
    created_at = Column(DateTime(timezone=True), server_default=func.now())

    author = relationship("User", back_populates="posts")
```

### schemas.py

```python
from pydantic import BaseModel, EmailStr
from datetime import datetime

class UserBase(BaseModel):
    name: str
    email: EmailStr
    age: int = 0

class UserCreate(UserBase):
    pass

class UserUpdate(BaseModel):
    name: str | None = None
    age: int | None = None

class UserResponse(UserBase):
    id: int
    role: str
    created_at: datetime
    class Config:
        from_attributes = True

class PostBase(BaseModel):
    title: str
    content: str | None = None

class PostCreate(PostBase):
    pass

class PostResponse(PostBase):
    id: int
    user_id: int
    status: str
    views: int
    created_at: datetime
    class Config:
        from_attributes = True
```

### crud.py

```python
from sqlalchemy.orm import Session
import models, schemas

def get_user(db: Session, user_id: int):
    return db.query(models.User).filter(models.User.id == user_id).first()

def get_user_by_email(db: Session, email: str):
    return db.query(models.User).filter(models.User.email == email).first()

def get_users(db: Session, skip: int = 0, limit: int = 20):
    return db.query(models.User).offset(skip).limit(limit).all()

def create_user(db: Session, user: schemas.UserCreate):
    db_user = models.User(name=user.name, email=user.email, age=user.age)
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user

def update_user(db: Session, user_id: int, user: schemas.UserUpdate):
    db_user = get_user(db, user_id)
    if not db_user:
        return None
    for key, value in user.model_dump(exclude_unset=True).items():
        setattr(db_user, key, value)
    db.commit()
    db.refresh(db_user)
    return db_user

def delete_user(db: Session, user_id: int):
    db_user = get_user(db, user_id)
    if db_user:
        db.delete(db_user)
        db.commit()
    return db_user

def create_post(db: Session, post: schemas.PostCreate, user_id: int):
    db_post = models.Post(**post.model_dump(), user_id=user_id)
    db.add(db_post)
    db.commit()
    db.refresh(db_post)
    return db_post

def get_user_posts(db: Session, user_id: int):
    return db.query(models.Post).filter(models.Post.user_id == user_id).all()
```

### main.py

```python
from fastapi import FastAPI, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List
import models, schemas, crud
from database import engine, get_db

models.Base.metadata.create_all(bind=engine)

app = FastAPI(title="博客 API", version="1.0.0")

@app.post("/users", response_model=schemas.UserResponse, status_code=status.HTTP_201_CREATED)
def create_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    if crud.get_user_by_email(db, user.email):
        raise HTTPException(status_code=400, detail="邮箱已被注册")
    return crud.create_user(db, user)

@app.get("/users", response_model=List[schemas.UserResponse])
def list_users(skip: int = 0, limit: int = 20, db: Session = Depends(get_db)):
    return crud.get_users(db, skip=skip, limit=limit)

@app.get("/users/{user_id}", response_model=schemas.UserResponse)
def get_user(user_id: int, db: Session = Depends(get_db)):
    user = crud.get_user(db, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="用户不存在")
    return user

@app.put("/users/{user_id}", response_model=schemas.UserResponse)
def update_user(user_id: int, user: schemas.UserUpdate, db: Session = Depends(get_db)):
    updated = crud.update_user(db, user_id, user)
    if not updated:
        raise HTTPException(status_code=404, detail="用户不存在")
    return updated

@app.delete("/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_user(user_id: int, db: Session = Depends(get_db)):
    if not crud.delete_user(db, user_id):
        raise HTTPException(status_code=404, detail="用户不存在")
    return None

@app.post("/users/{user_id}/posts", response_model=schemas.PostResponse, status_code=status.HTTP_201_CREATED)
def create_post(user_id: int, post: schemas.PostCreate, db: Session = Depends(get_db)):
    if not crud.get_user(db, user_id):
        raise HTTPException(status_code=404, detail="用户不存在")
    return crud.create_post(db, post, user_id)
```


---

## SQL 速查表

```sql
-- ═══ 创建表 ═══
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    age INTEGER DEFAULT 0
);

-- ═══ 插入 ═══
INSERT INTO users (name, email, age) VALUES ('张三', 'z@ex.com', 25);

-- ═══ 查询 ═══
SELECT * FROM users;
SELECT * FROM users WHERE age > 20;
SELECT * FROM users WHERE name LIKE '张%';
SELECT * FROM users ORDER BY age DESC LIMIT 10 OFFSET 0;

-- ═══ 更新 ═══
UPDATE users SET age = 26 WHERE id = 1;

-- ═══ 删除 ═══
DELETE FROM users WHERE id = 1;

-- ═══ 聚合 ═══
SELECT COUNT(*) FROM users;
SELECT AVG(age) FROM users;
SELECT role, COUNT(*) FROM users GROUP BY role;

-- ═══ JOIN ═══
SELECT u.name, p.title
FROM users u
INNER JOIN posts p ON u.id = p.user_id;

-- ═══ 事务 ═══
BEGIN TRANSACTION;
-- SQL 操作
COMMIT;
-- 或 ROLLBACK;

-- ═══ 索引 ═══
CREATE INDEX idx_email ON users(email);
```

---

## 总结

### HTTP 核心概念

```
请求：方法 + URL + Headers + Body
响应：状态码 + Headers + Body

GET    → 获取      200/404
POST   → 创建      201/400/409
PUT    → 替换      200/404
PATCH  → 修改      200/404
DELETE → 删除      204/404
```

### RESTful API 设计要点

```
URL 用名词复数：/users /posts
HTTP 方法表示操作：GET/POST/PUT/DELETE
状态码表示结果：200/201/400/404/500
版本管理：/api/v1/users
认证：Bearer Token / API Key
```

### SQL 核心操作

```
CRUD：INSERT / SELECT / UPDATE / DELETE
条件：WHERE / AND / OR / IN / LIKE / BETWEEN
排序分页：ORDER BY / LIMIT / OFFSET
聚合：COUNT / SUM / AVG / GROUP BY / HAVING
联表：INNER JOIN / LEFT JOIN
事务：BEGIN / COMMIT / ROLLBACK
```

### 数据库设计要点

```
1. 识别实体和关系（1:1 / 1:N / M:N）
2. 遵循三范式（减少冗余）
3. 合理使用索引（加速查询）
4. 用事务保证数据一致性
5. 用 ORM（SQLAlchemy）简化开发
```

祝你学习顺利！

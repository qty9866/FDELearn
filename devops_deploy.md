# DevOps 部署完整学习指南

> 🚀 从开发到上线——Docker 容器化、Linux 运维、自动化测试与 CI/CD

---

## 📚 目录

### 第一篇：Linux 基础 (1-5)
1. Linux 命令行基础
2. 文件与目录操作
3. 文本处理工具
4. 进程管理
5. 网络与防火墙

### 第二篇：Docker 容器化 (6-11)
6. Docker 是什么？
7. 安装 Docker
8. 镜像与容器
9. Dockerfile
10. Docker Compose
11. Docker 实战：部署 FastAPI + Vue3

### 第三篇：测试 (12-15)
12. 测试分类
13. pytest 单元测试
14. FastAPI 测试
15. 前端测试

### 第四篇：CI/CD (16-19)
16. CI/CD 概念
17. GitHub Actions
18. Docker + CI/CD 流水线
19. 部署策略

---

# 第一篇：Linux 基础

---

## 第一部分：Linux 命令行基础

### 为什么学 Linux

```
90% 的服务器运行 Linux
Docker 基于 Linux
部署 = Linux + 命令行
```

### 终端与 Shell

```bash
# 打开终端
# macOS: Terminal / iTerm2
# Linux: Terminal
# Windows: WSL / Git Bash

# 查看当前 Shell
echo $SHELL
# /bin/zsh（macOS 默认）
# /bin/bash（Linux 默认）

# 提示符
user@host:~$
│    │    │ │
│    │    │ └── 普通用户（# 是 root）
│    │    └── 当前目录（~ 是 home）
│    └── 主机名
└── 用户名
```

### 基本命令

```bash
# 查看当前目录
pwd
# /Users/qitianyu/Desktop/WorkProgram/FDE-learn

# 列出文件
ls                  # 基本列出
ls -l               # 详细信息
ls -la              # 包含隐藏文件
ls -lh              # 人类可读的文件大小
# drwxr-xr-x  5 user  staff  160B Dec 13 15:00 front/
# -rw-r--r--  1 user  staff  2.5K Dec 13 15:00 README.md

# 切换目录
cd /Users/qitianyu  # 绝对路径
cd Desktop          # 相对路径
cd ..               # 返回上级
cd ~                # 回到 home
cd -                # 返回上一个目录

# 查看系统信息
uname -a            # 系统信息
whoami              # 当前用户
date                # 当前时间
df -h               # 磁盘使用
free -h             # 内存使用（Linux）
```

---

## 第二部分：文件与目录操作

### 目录操作

```bash
# 创建目录
mkdir myproject                # 创建单层
mkdir -p a/b/c                 # 递归创建多层

# 删除目录
rmdir myproject                # 删除空目录
rm -rf myproject               # 强制删除（危险！）
```

### 文件操作

```bash
# 创建文件
touch newfile.txt              # 创建空文件
echo "hello" > file.txt        # 创建并写入
echo "world" >> file.txt       # 追加写入

# 复制
cp file.txt file_copy.txt      # 复制文件
cp -r dir1 dir2                # 递归复制目录

# 移动/重命名
mv old_name.txt new_name.txt   # 重命名
mv file.txt /other/dir/        # 移动

# 删除
rm file.txt                    # 删除文件
rm -f file.txt                 # 强制删除不提示
rm -rf dir/                    # 递归删除目录
```

### 文件权限

```bash
ls -l file.txt
# -rw-r--r--  1 user  staff  100 Dec 13 15:00 file.txt
#  └┬─┬─┬─
#   │  │  └── 其他用户权限（r-- = 只读）
#   │  └─── 组权限（r-- = 只读）
#   └──── 所有者权限（rw- = 读写）

# 修改权限
chmod 755 file.txt             # rwxr-xr-x
chmod +x script.sh             # 添加执行权限
chmod -w file.txt              # 移除写权限

# 权限数字：
# r=4  w=2  x=1
# 7 = rwx (4+2+1)
# 6 = rw- (4+2)
# 5 = r-x (4+1)
# 4 = r-- (4)
```

### 文件查找

```bash
# find 命令
find . -name "*.py"                    # 按名字找
find . -name "*.py" -type f            # 只找文件
find . -name "*.py" -type f -exec wc -l {} +  # 对找到的文件执行命令
find /var/log -name "*.log" -mtime -1  # 1天内修改的文件
find . -size +10M                      # 大于 10MB 的文件

# which / whereis
which python                           # 查找命令位置
whereis python                         # 查找命令及相关文件
```

---

## 第三部分：文本处理工具

### cat / less / head / tail

```bash
# 查看文件内容
cat file.txt                  # 显示全部
less file.txt                 # 分页查看（q 退出，/ 搜索）
head -20 file.txt             # 前 20 行
tail -20 file.txt             # 后 20 行
tail -f /var/log/app.log      # 实时跟踪（看日志）
```

### grep 文本搜索

```bash
# 基本搜索
grep "error" app.log          # 搜索包含 error 的行
grep -i "error" app.log       # 忽略大小写
grep -n "error" app.log       # 显示行号
grep -c "error" app.log       # 统计匹配行数
grep -v "error" app.log       # 反向（不包含 error 的行）
grep -r "error" /var/log/     # 递归搜索目录

# 正则搜索
grep -E "^Error|Warning" app.log    # 以 Error 开头或包含 Warning
grep -E "[0-9]{4}-[0-9]{2}-[0-9]{2}" app.log  # 搜索日期格式

# 管道组合
cat app.log | grep "error" | head -10
ps aux | grep python          # 查找 python 进程
```

### sed / awk

```bash
# sed：流编辑器
sed 's/old/new/g' file.txt           # 全局替换
sed -i 's/old/new/g' file.txt        # 直接修改文件
sed -n '10,20p' file.txt             # 显示 10-20 行
sed '/^$/d' file.txt                 # 删除空行

# awk：文本分析
awk '{print $1}' file.txt            # 打印第一列
awk -F',' '{print $2}' file.csv      # CSV 打印第二列
awk '{sum += $1} END {print sum}' nums.txt  # 求和
```

### 管道与重定向

```bash
# 管道：把前一个命令的输出作为后一个的输入
command1 | command2

# 重定向
command > file.txt       # 输出覆盖到文件
command >> file.txt      # 输出追加到文件
command 2> error.log     # 错误输出到文件
command > out.txt 2>&1   # 标准输出和错误都到文件
command < input.txt      # 从文件读入

# 示例
ps aux | grep python | wc -l          # python 进程数

---

## 第四部分：进程管理

### 查看进程

```bash
# ps 命令
ps aux                  # 查看所有进程
ps aux | grep python    # 查找 python 进程

# top / htop
top                     # 实时进程监控
htop                    # 更友好的监控（需安装）

# 输出说明
# USER  PID  %CPU %MEM  VSZ   RSS   TTY  STAT  COMMAND
# user  1234 2.3  5.2   50000 20000 ?    S     python app.py
```

### 管理进程

```bash
# 后台运行
python app.py &                    # 后台运行
nohup python app.py &              # 后台运行，终端关闭不停止
nohup python app.py > app.log 2>&1 &  # 后台运行并记录日志

# 终止进程
kill 1234                          # 发送 SIGTERM（优雅退出）
kill -9 1234                       # 发送 SIGKILL（强制杀死）
killall python                     # 杀死所有 python 进程
pkill -f "python app.py"           # 按命令名杀

# 查看端口占用
lsof -i :8000                      # 谁占用了 8000 端口
netstat -tlnp                      # 查看所有端口（Linux）
```

### 系统服务（systemd）

```bash
# 启动/停止/重启服务
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl status nginx
sudo systemctl enable nginx        # 开机自启
sudo systemctl disable nginx       # 禁止开机自启
```

---

## 第五部分：网络与防火墙

### 网络命令

```bash
# 查看网络配置
ifconfig                   # 查看网络接口
ip addr                    # 查看网络接口（Linux 推荐）

# 测试连通性
ping google.com            # 测试网络连通
ping -c 4 google.com      # 发 4 个包

# 查看端口
curl http://localhost:8000/health    # 测试 HTTP 接口
telnet example.com 80                 # 测试端口连通
nc -zv example.com 443               # 测试端口连通

# 下载
wget https://example.com/file.zip
curl -O https://example.com/file.zip

# DNS 查询
nslookup example.com
dig example.com
```

### SSH 远程连接

```bash
# 连接远程服务器
ssh user@server_ip
ssh -p 2222 user@server_ip         # 指定端口

# SSH 密钥登录（免密码）
ssh-keygen -t ed25519              # 生成密钥
ssh-copy-id user@server_ip         # 复制公钥到服务器

# SCP 文件传输
scp file.txt user@server:/path/    # 上传
scp user@server:/path/file.txt .   # 下载
scp -r dir/ user@server:/path/     # 递归上传目录

# SSH 配置（~/.ssh/config）
Host myserver
    HostName 192.168.1.100
    User root
    Port 22
    IdentityFile ~/.ssh/id_ed25519

# 有了配置后
ssh myserver    # 直接连接
```

### 防火墙（ufw）

```bash
# Ubuntu 防火墙
sudo ufw enable                    # 启用防火墙
sudo ufw allow 22                  # 允许 SSH
sudo ufw allow 80                  # 允许 HTTP
sudo ufw allow 443                 # 允许 HTTPS
sudo ufw allow 8000                # 允许 8000 端口
sudo ufw status                    # 查看规则
sudo ufw deny 3306                 # 拒绝 MySQL 外部访问
```

---

# 第二篇：Docker 容器化

---

## 第六部分：Docker 是什么？

### Docker 解决的问题

```
开发环境：      "在我的电脑上能跑啊！"
测试环境：      "配置不一样，跑不起来。"
生产环境：      "依赖版本不对，崩溃了。"

Docker：        "打包整个环境，到哪都能跑。"
```

### Docker 核心概念

```
镜像（Image）    → 只读模板，类似安装包
容器（Container）→ 运行中的实例，类似运行的程序
仓库（Registry）  → 存放镜像的地方（Docker Hub）
Dockerfile      → 构建镜像的脚本
```

### Docker vs 虚拟机

| 特性 | Docker 容器 | 虚拟机 |
|------|------------|--------|
| 启动 | 秒级 | 分钟级 |
| 资源 | MB 级 | GB 级 |
| 隔离 | 进程级 | 系统级 |
| 性能 | 接近原生 | 有损耗 |

---

## 第七部分：安装 Docker

### macOS

```bash
# 方式 1：Docker Desktop
# 下载：https://www.docker.com/products/docker-desktop

# 方式 2：Homebrew
brew install --cask docker

# 验证
docker --version
docker run hello-world
```

### Linux (Ubuntu)

```bash
# 安装
sudo apt update
sudo apt install docker.io

# 启动并设置开机自启
sudo systemctl start docker
sudo systemctl enable docker

# 免 sudo 运行
sudo usermod -aG docker $USER
# 重新登录生效

# 验证
docker --version
docker run hello-world
```

### Docker 国内镜像加速

```bash
# 配置镜像加速
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://mirror.ccs.tencentyun.com",
    "https://docker.mirrors.ustc.edu.cn"
  ]
}
EOF

# 重启 Docker
sudo systemctl daemon-reload

---

## 第八部分：镜像与容器

### 镜像操作

```bash
# 搜索镜像
docker search python
docker search nginx

# 拉取镜像
docker pull python:3.12          # 指定版本
docker pull python:latest        # 最新版
docker pull nginx:alpine         # Alpine 精简版

# 查看本地镜像
docker images
# REPOSITORY   TAG       IMAGE ID       SIZE
# python       3.12      abc123def456   1.0GB
# nginx        alpine    def789abc123   40MB

# 删除镜像
docker rmi python:3.12
docker rmi $(docker images -q) --force    # 删除所有镜像
```

### 容器操作

```bash
# 运行容器
docker run hello-world                    # 运行并退出
docker run -it python:3.12 bash           # 交互式进入
docker run -d --name myapp python:3.12    # 后台运行
docker run -d -p 8000:8000 myapp          # 端口映射（主机:容器）
docker run -d -v /host/data:/container/data myapp  # 挂载卷
docker run -d -e ENV_VAR=value myapp      # 环境变量
docker run -d --restart=always myapp      # 自动重启

# 查看运行中的容器
docker ps
docker ps -a               # 包括已停止的

# 容器管理
docker stop myapp          # 停止
docker start myapp         # 启动
docker restart myapp       # 重启
docker rm myapp            # 删除（需先停止）
docker rm -f myapp         # 强制删除

# 进入运行中的容器
docker exec -it myapp bash
docker exec -it myapp sh   # Alpine 没有 bash

# 查看容器日志
docker logs myapp
docker logs -f myapp       # 实时跟踪
docker logs --tail 20 myapp  # 最后 20 行

# 查看容器详情
docker inspect myapp

# 查看容器资源使用
docker stats
```

### 常用镜像

```bash
# Python
docker pull python:3.12

# Node.js
docker pull node:20-alpine

# Nginx
docker pull nginx:alpine

# PostgreSQL
docker pull postgres:16

# Redis
docker pull redis:7-alpine

# MySQL
docker pull mysql:8
```

---

## 第九部分：Dockerfile

### Dockerfile 是什么

Dockerfile 是一个文本文件，包含构建镜像的指令。

### Dockerfile 指令

| 指令 | 说明 | 示例 |
|------|------|------|
| `FROM` | 基础镜像 | `FROM python:3.12` |
| `WORKDIR` | 工作目录 | `WORKDIR /app` |
| `COPY` | 复制文件 | `COPY . /app` |
| `RUN` | 构建时执行命令 | `RUN pip install fastapi` |
| `ENV` | 环境变量 | `ENV PORT=8000` |
| `EXPOSE` | 声明端口 | `EXPOSE 8000` |
| `CMD` | 启动命令 | `CMD ["uvicorn", "main:app"]` |
| `ENTRYPOINT` | 入口点 | `ENTRYPOINT ["python"]` |

### FastAPI 项目的 Dockerfile

```dockerfile
# 基础镜像
FROM python:3.12-slim

# 设置工作目录
WORKDIR /app

# 先复制依赖文件（利用缓存层）
COPY requirements.txt .

# 安装依赖
RUN pip install --no-cache-dir -r requirements.txt

# 复制项目代码
COPY . .

# 声明端口
EXPOSE 8000

# 启动命令
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### requirements.txt

```txt
fastapi==0.115.0
uvicorn[standard]==0.32.0
sqlalchemy==2.0.35
pydantic==2.9.2
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
```

### 构建和运行

```bash
# 构建镜像
docker build -t myapi:1.0 .
# -t: 标签
# .: 构建上下文（当前目录）

# 查看构建的镜像
docker images

# 运行容器
docker run -d --name api -p 8000:8000 myapi:1.0

# 测试
curl http://localhost:8000/docs

# 查看日志
docker logs -f api
```

### Vue3 前端的 Dockerfile

```dockerfile
# 阶段 1：构建
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# 阶段 2：运行
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 多阶段构建的优势

```dockerfile
# 传统构建：最终镜像包含 Node.js + 源码 → 1GB+
# 多阶段构建：最终镜像只有 Nginx + 编译产物 → 40MB
```

### .dockerignore

```
# 类似 .gitignore，排除不需要的文件
node_modules/
dist/
.git/
.env
*.pyc
__pycache__/
venv/

---

## 第十部分：Docker Compose

### 什么是 Docker Compose

Docker Compose 用于定义和运行**多容器**应用。用一个 YAML 文件配置所有服务。

### docker-compose.yml 示例

```yaml
version: "3.8"

services:
  # 后端 API
  api:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend:/app
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
      - SECRET_KEY=mysecretkey
    depends_on:
      - db
    restart: always

  # 数据库
  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=myapp
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: always

  # 前端
  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - api
    restart: always

# 数据卷
volumes:
  pgdata:
```

### Docker Compose 命令

```bash
# 启动所有服务（后台）
docker compose up -d

# 启动并重新构建
docker compose up -d --build

# 查看运行状态
docker compose ps

# 查看日志
docker compose logs
docker compose logs -f api       # 跟踪特定服务

# 停止
docker compose stop

# 停止并删除
docker compose down

# 停止并删除数据卷
docker compose down -v

# 重启特定服务
docker compose restart api

# 进入容器
docker compose exec api bash
```

---

## 第十一部分：Docker 实战——部署 FastAPI + Vue3

### 项目结构

```
myproject/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   └── database.py
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.js
│   └── src/
└── nginx/
    └── nginx.conf
```

### backend/Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### backend/requirements.txt

```txt
fastapi==0.115.0
uvicorn[standard]==0.32.0
sqlalchemy==2.0.35
psycopg2-binary==2.9.9
pydantic==2.9.2
```

### backend/main.py

```python
from fastapi import FastAPI
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker
import os

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://user:pass@db:5432/myapp")
engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)

app = FastAPI(title="My API")

@app.get("/")
async def root():
    return {"message": "Hello from Docker!"}

@app.get("/health")
async def health():
    return {"status": "healthy"}

@app.get("/db-test")
async def db_test():
    db = SessionLocal()
    try:
        result = db.execute(text("SELECT 1")).fetchone()
        return {"db_connection": "ok", "result": str(result)}
    finally:
        db.close()
```

### frontend/Dockerfile

```dockerfile
# 构建阶段
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# 运行阶段
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### frontend/nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;

    # 前端静态文件
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # API 代理到后端
    location /api/ {
        proxy_pass http://api:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### docker-compose.yml

```yaml
version: "3.8"

services:
  api:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
    depends_on:
      db:
        condition: service_healthy
    restart: always

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=myapp
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - api
    restart: always

volumes:
  pgdata:
```

### 启动

```bash
# 一键启动
docker compose up -d --build

# 查看状态
docker compose ps

# 测试
curl http://localhost/              # 前端
curl http://localhost:8000/health   # 后端
curl http://localhost/api/health    # 通过 Nginx 代理

# 停止

---

# 第三篇：测试

---

## 第十二部分：测试分类

### 测试金字塔

```
            ╱╲
           ╱E2E╲           ← 少量（端到端测试）
          ╱──────╲
         ╱ 集成测试 ╲       ← 中量
        ╱────────────╲
       ╱   单元测试    ╲    ← 大量
      ╱──────────────────╲
```

| 测试类型 | 说明 | 占比 | 速度 |
|---------|------|------|------|
| 单元测试 | 测试单个函数/方法 | 70% | 极快 |
| 集成测试 | 测试模块间协作 | 20% | 较快 |
| E2E 测试 | 模拟用户完整操作 | 10% | 较慢 |

### 安装 pytest

```bash
pip install pytest pytest-asyncio httpx
```

---

## 第十三部分：pytest 单元测试

### 第一个测试

```python
# test_math.py

def add(a, b):
    return a + b

def test_add():
    assert add(1, 2) == 3
    assert add(-1, 1) == 0
    assert add(0, 0) == 0
```

```bash
# 运行测试
pytest test_math.py

# 详细输出
pytest test_math.py -v

# 显示打印
pytest test_math.py -s

# 只运行失败的
pytest --lf
```

### 断言

```python
def test_assertions():
    # 基本断言
    assert 1 + 1 == 2
    assert "hello" in "hello world"
    assert 3 > 2
    assert True

    # 判断异常
    import pytest
    with pytest.raises(ZeroDivisionError):
        1 / 0

    with pytest.raises(ValueError, match="invalid"):
        int("invalid")
```

### fixture（测试夹具）

```python
import pytest

@pytest.fixture
def sample_data():
    """提供测试数据"""
    return {"name": "张三", "age": 25}

def test_name(sample_data):
    assert sample_data["name"] == "张三"

def test_age(sample_data):
    assert sample_data["age"] == 25
```

### fixture 作用域

```python
@pytest.fixture(scope="function")  # 每个测试函数（默认）
@pytest.fixture(scope="class")     # 每个测试类
@pytest.fixture(scope="module")    # 每个测试文件
@pytest.fixture(scope="session")   # 整个测试会话
def db():
    conn = create_connection()
    yield conn          # yield 之前是 setup，之后是 teardown
    conn.close()
```

### 参数化测试

```python
import pytest

@pytest.mark.parametrize("a, b, expected", [
    (1, 2, 3),
    (-1, 1, 0),
    (0, 0, 0),
    (100, 200, 300),
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

### 跳过和标记

```python
import pytest

@pytest.mark.skip(reason="暂不测试")
def test_future_feature():
    pass

@pytest.mark.skipif(sys.platform == "win32", reason="不支持 Windows")
def test_linux_only():
    pass

@pytest.mark.slow
def test_large_dataset():
    pass

# 运行时
pytest -m "not slow"    # 跳过 slow 标记的
```

---

## 第十四部分：FastAPI 测试

### 使用 TestClient

```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello World"}

def test_create_user():
    response = client.post(
        "/users",
        json={"name": "张三", "email": "z@ex.com", "age": 25}
    )
    assert response.status_code == 201
    assert response.json()["name"] == "张三"

def test_get_user():
    # 先创建
    create_resp = client.post("/users", json={"name": "李四", "email": "l@ex.com", "age": 30})
    user_id = create_resp.json()["id"]

    # 再获取
    response = client.get(f"/users/{user_id}")
    assert response.status_code == 200
    assert response.json()["name"] == "李四"

def test_user_not_found():
    response = client.get("/users/9999")
    assert response.status_code == 404
```

### 测试数据库

```python
# conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from fastapi.testclient import TestClient
from main import app, get_db
from models import Base

SQLITE_URL = "sqlite:///./test.db"
engine = create_engine(SQLITE_URL, connect_args={"check_same_thread": False})
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

@pytest.fixture(scope="function")
def db():
    Base.metadata.create_all(bind=engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(bind=engine)

@pytest.fixture(scope="function")
def client(db):
    def override_get_db():
        try:
            yield db
        finally:
            pass
    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
    app.dependency_overrides.clear()
```

```python
# test_users.py
def test_create_user(client):
    response = client.post(
        "/users",
        json={"name": "张三", "email": "z@ex.com", "age": 25}
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "张三"
    assert data["email"] == "z@ex.com"

def test_duplicate_email(client):
    user_data = {"name": "张三", "email": "z@ex.com", "age": 25}
    # 第一次创建
    client.post("/users", json=user_data)
    # 第二次应失败
    response = client.post("/users", json=user_data)
    assert response.status_code == 400
```

---

## 第十五部分：前端测试

### Vitest（Vue3 推荐）

```bash
npm install -D vitest @vue/test-utils
```

```javascript
// src/components/Counter.vue
// <template>
//   <div>
//     <span>{{ count }}</span>
//     <button @click="increment">+1</button>
//   </div>
// </template>
// <script setup>
// import { ref } from 'vue'
// const count = ref(0)
// const increment = () => count.value++
// </script>

// tests/counter.test.js
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import Counter from '../src/components/Counter.vue'

describe('Counter', () => {
  it('初始值为 0', () => {
    const wrapper = mount(Counter)
    expect(wrapper.text()).toContain('0')
  })

  it('点击按钮后加 1', async () => {
    const wrapper = mount(Counter)
    await wrapper.find('button').trigger('click')
    expect(wrapper.text()).toContain('1')
  })

  it('点击 3 次后值为 3', async () => {
    const wrapper = mount(Counter)
    const button = wrapper.find('button')
    await button.trigger('click')
    await button.trigger('click')
    await button.trigger('click')
    expect(wrapper.text()).toContain('3')
  })
})
```

```bash
# 运行
npx vitest

# 监听模式

---

# 第四篇：CI/CD

---

## 第十六部分：CI/CD 概念

### 什么是 CI/CD

```
CI（Continuous Integration，持续集成）
  → 代码提交后自动运行测试、构建

CD（Continuous Delivery / Deployment，持续交付/部署）
  → 测试通过后自动部署到服务器

流程：
  开发者 push 代码 → GitHub
    → CI 触发：lint → test → build
    → 全部通过 → CD 触发：deploy
    → 部署到服务器
```

### 常见 CI/CD 工具

| 工具 | 特点 | 适用 |
|------|------|------|
| **GitHub Actions** | GitHub 内置、免费额度 | GitHub 项目 |
| GitLab CI | GitLab 内置 | GitLab 项目 |
| Jenkins | 老牌、插件多 | 企业自建 |

---

## 第十七部分：GitHub Actions

### 基本概念

```
Workflow（工作流）  → 一个 YAML 文件
  └── Job（任务）    → 一组步骤
        └── Step（步骤）→ 具体命令
```

### 创建 Workflow

在项目根目录创建 `.github/workflows/ci.yml`：

```yaml
name: CI

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest httpx

      - name: Run tests
        run: pytest -v

      - name: Run lint
        run: |
          pip install ruff
          ruff check .
```

### 前端 CI

```yaml
name: Frontend CI

on:
  push:
    paths: ["frontend/**"]
  pull_request:
    paths: ["frontend/**"]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json
      - run: cd frontend && npm ci
      - run: cd frontend && npm run lint
      - run: cd frontend && npm run build
```

### 多任务 + Docker 构建

```yaml
name: Full CI/CD

on:
  push:
    branches: [main]

jobs:
  backend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r backend/requirements.txt
      - run: pip install pytest httpx
      - run: cd backend && pytest -v

  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: cd frontend && npm ci
      - run: cd frontend && npm run build

  docker-build:
    needs: [backend-test, frontend-test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Build and push backend
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: myuser/myapi:latest
      - name: Build and push frontend
        uses: docker/build-push-action@v5
        with:
          context: ./frontend
          push: true

---

## 第十八部分：Docker + CI/CD 自动部署

### 自动部署到服务器

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /opt/myapp
            git pull origin main
            docker compose up -d --build
            docker image prune -f
```

### 在 GitHub 设置 Secrets

```
GitHub 仓库 → Settings → Secrets and variables → Actions → New repository secret

SERVER_HOST      → 服务器 IP
SERVER_USER      → SSH 用户名
SSH_PRIVATE_KEY  → SSH 私钥
DOCKER_USERNAME  → Docker Hub 用户名
DOCKER_PASSWORD  → Docker Hub 密码
```

---

## 第十九部分：部署策略

### 蓝绿部署

```
蓝（旧版本）  ← 当前线上
绿（新版本）  ← 准备就绪

切换：蓝 → 绿（瞬间切换）
回滚：绿 → 蓝（秒级回滚）
```

### 滚动部署

```
逐个替换：
  服务器1: 旧 → 新 ✓
  服务器2: 旧 → 新 ✓
  服务器3: 旧 → 新 ✓
```

### 金丝雀部署

```
5% → 新版本（观察）
20% → 新版本
50% → 新版本
100% → 新版本
```

### Nginx 反向代理

```nginx
upstream backend {
    server 127.0.0.1:8000;
}

server {
    listen 80;
    server_name api.example.com;
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 80;
    server_name example.com;
    location / {
        root /var/www/frontend/dist;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
    location /api/ {
        proxy_pass http://backend/;
    }
}
```

### HTTPS

```bash
# Let's Encrypt 免费证书
sudo certbot --nginx -d example.com -d api.example.com
# 自动续期
sudo crontab -e
# 0 3 * * * certbot renew --quiet
```

---

## 速查表

```bash
# ═══ Linux ═══
ls -la                    # 列出文件
grep "error" file.log     # 搜索文本
ps aux | grep python      # 查找进程
kill -9 PID               # 杀进程
ssh user@host             # SSH 连接

# ═══ Docker ═══
docker build -t myapp .               # 构建镜像
docker run -d -p 8000:8000 myapp      # 运行容器
docker ps                             # 查看容器
docker logs -f myapp                  # 查看日志
docker exec -it myapp bash            # 进入容器
docker compose up -d --build          # Compose 启动
docker compose down                   # Compose 停止

# ═══ 测试 ═══
pytest -v                  # 运行测试
npx vitest                 # 前端测试
```

---

## 总结

### DevOps 核心流程

```
开发 → 测试 → 构建 → 部署 → 监控
 ↓      ↓      ↓      ↓      ↓
IDE   pytest  Docker  CI/CD  日志
```

### 关键工具链

| 环节 | 工具 |
|------|------|
| 版本控制 | Git |
| 容器化 | Docker / Docker Compose |
| 后端测试 | pytest / TestClient |
| 前端测试 | Vitest / @vue/test-utils |
| CI/CD | GitHub Actions |
| 反向代理 | Nginx |
| SSL 证书 | Let's Encrypt |

### 学习路线

```
Linux 基础 → Docker → 测试 → CI/CD → 部署
  ↓           ↓        ↓       ↓       ↓
命令行      Dockerfile  pytest  Actions  Nginx
进程管理    Compose    fixture  Secrets  HTTPS
SSH        多阶段     TestClient 自动部署
```

祝你学习顺利！
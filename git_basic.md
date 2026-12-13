# Git 版本控制完整学习指南

> 🔧 代码的时光机——记录每一次修改，随时回退，团队协作的基石

---

## 📚 目录

### 入门篇 (1-5)
1. Git 是什么？为什么需要它？
2. 安装与配置
3. 核心概念：工作区 / 暂存区 / 仓库
4. 第一个 Git 仓库
5. 基础工作流：add → commit → log

### 日常篇 (6-10)
6. 修改与撤销
7. diff 查看差异
8. .gitignore 忽略文件
9. 分支管理
10. 合并分支

### 协作篇 (11-15)
11. 远程仓库
12. push 与 pull
13. clone 与 fork
14. Pull Request 工作流
15. 解决冲突

### 进阶篇 (16-20)
16. stash 暂存
17. rebase 变基
18. tag 标签与版本
19. reflog 与数据恢复
20. 最佳实践与常见问题

---

## 第一部分：Git 是什么？为什么需要它？

### 没有版本控制的日子

```
项目文档_v1.doc
项目文档_v2.doc
项目文档_v2_final.doc
项目文档_v2_final_真的最终版.doc
项目文档_v2_final_真的最终版_改了一个字.doc
```

**痛点：**
- ❌ 不知道改了什么
- ❌ 不知道谁改的
- ❌ 想回退找不到旧版本
- ❌ 多人协作互相覆盖
- ❌ 文件命名混乱

### Git 解决了什么

**Git 是一个分布式版本控制系统**，它可以：

1. **记录历史**：每一次修改都有记录，可以回到任意版本
2. **多人协作**：多人同时开发，互不干扰，最后合并
3. **分支管理**：在不影响主线的情况下开发新功能
4. **备份恢复**：代码推送到远程仓库，不怕丢
5. **追溯责任**：谁改的、什么时候改的、为什么改，一目了然

### Git vs 其他版本控制工具

| 工具 | 类型 | 特点 | 适用场景 |
|------|------|------|---------|
| **Git** | 分布式 | 速度快、分支轻量、离线可用 | 几乎所有项目 |
| SVN | 集中式 | 需要中央服务器，离线不可用 | 传统企业 |
| Mercurial | 分布式 | 类似 Git，更简洁 | 少数项目 |

**结论：直接学 Git，它是行业标准。**

---

## 第二部分：安装与配置

### 安装

#### macOS

```bash
# 方式 1：Xcode Command Line Tools（推荐）
xcode-select --install

# 方式 2：Homebrew
brew install git

# 验证安装
git --version
# git version 2.39.0
```

#### Windows

```bash
# 下载安装包：https://git-scm.com/download/win
# 安装后打开 Git Bash

# 验证安装
git --version
```

#### Linux

```bash
# Ubuntu / Debian
sudo apt install git

# CentOS / RHEL
sudo yum install git

# 验证安装
git --version
```

### 首次配置

安装后**必须**做全局配置，告诉 Git 你是谁：

```bash
# 配置用户名（必须）
git config --global user.name "你的名字"

# 配置邮箱（必须）
git config --global user.email "your_email@example.com"

# 配置默认编辑器（可选）
git config --global core.editor "code --wait"    # VS Code
git config --global core.editor vim               # Vim

# 配置默认分支名（Git 2.28+）
git config --global init.defaultBranch main

# 查看所有配置
git config --list

# 查看某个配置
git config user.name
```

### 配置 SSH 密钥（推荐）

使用 SSH 密钥可以免密码推送代码到 GitHub/GitLab：

```bash
# 1. 生成 SSH 密钥
ssh-keygen -t ed25519 -C "your_email@example.com"
# 一路回车即可（密码可留空）

# 2. 查看公钥
cat ~/.ssh/id_ed25519.pub
# 输出类似：ssh-ed25519 AAAAC3NzaC1... your_email@example.com

# 3. 复制公钥，添加到 GitHub
#    GitHub → Settings → SSH and GPG keys → New SSH key

# 4. 测试连接
ssh -T git@github.com
# 输出：Hi username! You've successfully authenticated...
```

---

## 第三部分：核心概念——工作区 / 暂存区 / 仓库

### 三大区域

这是 Git 最核心的概念，理解了它，Git 就懂了一半。

```
┌──────────────┐    git add    ┌──────────────┐   git commit   ┌──────────────┐
│              │ ────────────→ │              │ ─────────────→ │              │
│   工作区      │               │   暂存区      │                │   仓库        │
│  (Working    │               │  (Staging    │                │ (Repository) │
│   Directory) │ ←──────────── │   Area)      │ ←───────────── │              │
│              │  git restore  │              │  git restore   │              │
└──────────────┘               └──────────────┘                └──────────────┘
       ↑                                                            │
       │                    git checkout / git reset               │
       └──────────────────────────────────────────────────────────┘
```

### 通俗理解

把 Git 想象成一个**拍照流程**：

| Git 区域 | 拍照比喻 | 说明 |
|---------|---------|------|
| **工作区** | 你在场景里摆姿势 | 你正在编辑的文件 |
| **暂存区** | 摄影师按下快门前对焦 | 标记哪些文件准备好被"拍照"了 |
| **仓库** | 照片存入相册 | 一次快照（commit），永久保存 |

### 详细说明

#### 1. 工作区（Working Directory）

就是你能在电脑上看到的目录和文件。

```bash
# 假设你的项目目录
/Users/qitianyu/Desktop/WorkProgram/FDE-learn/

# 里面所有文件都在"工作区"
front/html.md       ← 工作区
python_basic/        ← 工作区
Christmas/           ← 工作区
```

#### 2. 暂存区（Staging Area / Index）

一个临时区域，存放"准备提交"的文件快照。

```bash
# 把文件放入暂存区
git add front/html.md

# 查看暂存区状态
git status
# Changes to be committed:
#         modified:   front/html.md
```

#### 3. 仓库（Repository / .git 目录）

Git 的核心数据库，存储所有版本快照。

```bash
# 把暂存区的内容存入仓库
git commit -m "更新 HTML 教程"

# 查看仓库历史
git log
```

### 文件的四种状态

```
未跟踪 (Untracked) ──git add──→ 已暂存 (Staged) ──git commit──→ 已提交 (Committed)
                                     ↑                              │
                                     │ git add                      │ 修改文件
                                     │                              ↓
                                  已修改 (Modified) ←─────────────────
```

| 状态 | 说明 | 命令 |
|------|------|------|
| Untracked | 新文件，Git 还没跟踪 | `git add` |
| Modified | 已跟踪文件被修改，未暂存 | `git add` |
| Staged | 已暂存，准备提交 | `git commit` |

---

## 第四部分：第一个 Git 仓库

### 创建仓库

```bash
# 方式 1：在现有目录初始化
cd /Users/qitianyu/Desktop/WorkProgram/FDE-learn
git init
# 输出：Initialized empty Git repository in .../FDE-learn/.git/

# 方式 2：克隆远程仓库
git clone https://github.com/username/repo.git
git clone git@github.com:username/repo.git    # SSH 方式（推荐）
```

### 第一次提交

```bash
# 1. 查看当前状态
git status
# Untracked files:
#   front/html.md
#   python_basic/fastapi.md
#   ...

# 2. 添加所有文件到暂存区
git add .

# 或者添加特定文件
git add front/html.md python_basic/fastapi.md

# 3. 查看暂存状态
git status
# Changes to be committed:
#         new file:   front/html.md
#         new file:   python_basic/fastapi.md

# 4. 提交到仓库
git commit -m "Initial commit: Complete FDE learning repository"

# 5. 查看提交历史
git log
# commit 2f9ba7b (HEAD -> main)
# Author: qitianyu <qitianyu@example.com>
# Date:   Wed Dec 13 15:28:00 2026
#
#     update_html
```

---

## 第五部分：基础工作流——add → commit → log

### 完整日常工作流

```bash
# ① 修改文件（在编辑器中编辑）

# ② 查看修改了什么
git status                    # 查看哪些文件被修改
git diff                      # 查看具体修改内容

# ③ 暂存修改
git add .                     # 暂存所有修改
git add front/html.md         # 暂存特定文件
git add front/                # 暂存整个目录

# ④ 提交
git commit -m "修复 HTML 教程的排版问题"
git commit -m "添加 Git 基础教程" -m "详细介绍了三大区域和基础工作流"

# ⑤ 查看历史
git log                       # 查看提交历史
git log --oneline             # 简洁模式
git log --oneline --graph     # 图形模式
git log -3                    # 只看最近 3 条
```

### git log 常用选项

```bash
# 简洁单行显示
git log --oneline
# 2f9ba7b update_html
# b0867da Initial commit: Complete FDE learning repository

# 图形化显示分支
git log --oneline --graph --all
# * 2f9ba7b (HEAD -> main, origin/main) update_html
# * b0867da Initial commit

# 显示每次提交的改动
git log -p

# 显示每次提交的文件变更统计
git log --stat
# commit b0867da
#  front/html.md    | 2090 +++++++
#  front/js.md      |  821 ++
#  6 files changed, 5849 insertions(+)

# 按作者过滤
git log --author="qitianyu"

# 按日期过滤
git log --since="2026-12-01"
git log --after="1 week ago"

# 搜索提交信息
git log --grep="修复"
```

### commit message 规范

```bash
# ❌ 不好
git commit -m "fix"
git commit -m "改了点东西"
git commit -m "asdfasdf"

# ✅ 好的提交信息
git commit -m "修复用户登录时密码校验的 bug"
git commit -m "添加 Git 版本控制学习教程"
git commit -m "优化 CSS Grid 布局的响应式断点"
```

**约定式提交（Conventional Commits）规范：**

```
<类型>(<范围>): <描述>

类型：
  feat:     新功能
  fix:      修复 bug
  docs:     文档变更
  style:    代码格式（不影响功能）
  refactor: 重构（既不是新功能也不是修 bug）
  test:     测试相关
  chore:    构建/工具变更
```

```bash
git commit -m "feat: 添加用户注册功能"
git commit -m "fix: 修复登录页空指针异常"
git commit -m "docs: 完善 FastAPI 教程"
git commit -m "refactor: 重构数据库连接池逻辑"
```

---

## 第六部分：修改与撤销

### 撤销工作区的修改

```bash
# 场景：你修改了文件，但想放弃修改，回到上次 commit 的状态

# 旧写法（Git 2.23 之前）
git checkout -- front/html.md

# 新写法（Git 2.23+，推荐）
git restore front/html.md

# 恢复所有文件
git restore .
```

### 撤销暂存区的修改

```bash
# 场景：你 git add 了文件，但后悔了，想从暂存区拿出来

# 旧写法
git reset HEAD front/html.md

# 新写法（推荐）
git restore --staged front/html.md

# 撤销所有暂存
git restore --staged .
```

### 修改最近一次提交

```bash
# 场景 1：提交信息写错了
git commit --amend -m "修正后的提交信息"

# 场景 2：忘了添加一个文件
git add front/style.css
git commit --amend --no-edit    # --no-edit 保持原提交信息不变
```

> **注意：** `--amend` 会修改 commit hash，如果已经 push 到远程，**不要**用 amend！

### 撤销提交（三种方式）

```bash
# 场景：提交了错误的代码，想撤销

# 假设提交历史：
# c3 (HEAD) 第三次提交
# c2        第二次提交
# c1        第一次提交

# ──────────────────────────────────────
# 方式 1：git reset --soft（保留修改在暂存区）
# ──────────────────────────────────────
git reset --soft HEAD~1
# 效果：撤销 commit，修改保留在暂存区
# HEAD → c2，工作区和暂存区保留 c3 的修改

# ──────────────────────────────────────
# 方式 2：git reset --mixed（默认，保留修改在工作区）
# ──────────────────────────────────────
git reset HEAD~1
# 效果：撤销 commit，修改保留在工作区（未暂存）

# ──────────────────────────────────────
# 方式 3：git reset --hard（彻底删除修改！危险！）
# ──────────────────────────────────────
git reset --hard HEAD~1
# 效果：撤销 commit，修改全部丢弃！不可恢复！
```

### reset 三种模式对比

| 模式 | 工作区 | 暂存区 | 仓库 | 安全性 |
|------|--------|--------|------|--------|
| `--soft` | 保留 | 保留 | 回退 | 安全 |
| `--mixed` (默认) | 保留 | 清空 | 回退 | 安全 |
| `--hard` | 清空 | 清空 | 回退 | 危险 |

### git revert（安全的撤销）

```bash
# 场景：已经 push 到远程，不能 reset，但要撤销某次提交
# revert 会创建一个"反向提交"来抵消目标提交

git revert HEAD                    # 撤销最近一次提交
git revert abc1234                 # 撤销指定提交
git revert HEAD~3                  # 撤销 3 次前的提交

# Git 会让你编辑提交信息，保存即可
```

**reset vs revert：**

| 命令 | 原理 | 历史 | 适用场景 |
|------|------|------|---------|
| `reset` | 删除提交 | 历史消失 | 本地未推送的提交 |
| `revert` | 新增反向提交 | 历史保留 | 已推送的提交 |

---

## 第七部分：diff 查看差异

### 查看工作区差异

```bash
# 查看所有未暂存的修改
git diff

# 查看特定文件
git diff front/html.md

# 查看已暂存但未提交的修改
git diff --staged
# 或
git diff --cached
```

### diff 输出解读

```bash
git diff front/html.md
```

```diff
diff --git a/front/html.md b/front/html.md    # 文件名
index 1a2b3c4..5d6e7f8 100644                 # 文件 hash
--- a/front/html.md                            # 旧版本（a）
+++ b/front/html.md                            # 新版本（b）
@@ -10,7 +10,9 @@                             # 变更位置：第 10 行起，7 行变 9 行

 ## HTML 基础                                  # 未变行（空格开头）
-旧的描述文字                                    # 删除的行（- 开头）
+新的描述文字                                    # 新增的行（+ 开头）
+新增的第二行                                    # 新增的行
 ## HTML 文档结构                               # 未变行
```

### 其他 diff 用法

```bash
# 比较两个分支
git diff main..dev

# 比较两个提交
git diff abc1234 def5678

# 只看哪些文件变了（不看具体内容）
git diff --stat


---

## 第八部分：.gitignore 忽略文件

### 为什么需要 .gitignore

有些文件**不应该**被 Git 跟踪：
- 环境配置文件（含密码）
- 依赖包目录（node_modules、venv）
- 编译产物（dist、build）
- 系统文件（.DS_Store、Thumbs.db）
- IDE 配置（.idea、.vscode）

### 创建 .gitignore 文件

```bash
# 在仓库根目录创建
touch .gitignore
```

### 常用 .gitignore 模板

```gitignore
# ═══ 操作系统文件 ═══
.DS_Store
Thumbs.db
desktop.ini

# ═══ IDE / 编辑器 ═══
.idea/
.vscode/
*.swp
*.swo
*~

# ═══ Python ═══
__pycache__/
*.py[cod]
*$py.class
*.so
venv/
env/
.venv/
*.egg-info/
dist/
build/

# ═══ Node.js ═══
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# ═══ 环境变量与密钥 ═══
.env
.env.local
.env.*.local
*.pem
*.key

# ═══ 数据库 ═══
*.sqlite
*.sqlite3
*.db

# ═══ 日志 ═══
*.log
logs/
```

### .gitignore 语法规则

```gitignore
# 注释行

# 忽略所有 .log 文件
*.log

# 忽略 node_modules 目录
node_modules/

# 忽略所有目录下的 test 文件夹
**/test/

# 只忽略根目录的 config.json
/config.json

# 不忽略 src 目录下的 config.json（即使上面忽略了）
!src/config.json

# 忽略 doc 目录下所有 .pdf 文件
doc/**/*.pdf
```

### 已经跟踪的文件如何忽略

```bash
# 问题：文件已经被 git 跟踪了，后来加到 .gitignore 不会生效

# 解决：先从跟踪中移除（但保留本地文件）
git rm --cached .env
git rm --cached -r node_modules/    # 递归移除目录

# 然后提交
git commit -m "移除不应跟踪的文件"
```

---

## 第九部分：分支管理

### 什么是分支

分支是 Git 最强大的功能。它让你可以**在不影响主线的情况下**开发新功能。

```
main:     A ── B ── C ──────────────── F (合并)
                       \             /
feature:                D ── E ──────
```

**通俗理解：** 分支就像平行宇宙，你在另一个宇宙里随意折腾，不影响原来的世界。

### 分支基本操作

```bash
# 查看所有分支（* 号标记当前分支）
git branch
# * main
#   dev
#   feature/login

# 查看远程分支
git branch -r
# origin/main
# origin/dev

# 查看所有分支（本地 + 远程）
git branch -a

# 创建分支
git branch dev                    # 创建 dev 分支（不切换）
git branch feature/login          # 创建 feature/login 分支

# 切换分支
git checkout dev                  # 旧写法
git switch dev                    # 新写法（推荐）

# 创建并切换（一步到位）
git checkout -b feature/register  # 旧写法
git switch -c feature/register    # 新写法（推荐）

# 删除分支（安全删除，已合并才能删）
git branch -d feature/login

# 强制删除（即使没合并也删）
git branch -D feature/login

# 重命名分支
git branch -m old-name new-name
```

### 分支命名规范

```
main              ← 主分支，生产环境代码
dev / develop     ← 开发分支
feature/xxx       ← 新功能分支
bugfix/xxx        ← 修复分支
hotfix/xxx        ← 紧急修复
release/x.x.x     ← 发布分支
```

```bash
git switch -c feature/user-authentication
git switch -c bugfix/login-redirect
git switch -c hotfix/sql-injection
git switch -c release/1.0.0
```

---

## 第十部分：合并分支

### git merge

```bash
# 场景：把 feature 分支合并到 main

# 1. 先切换到目标分支
git switch main

# 2. 合并 feature 分支
git merge feature/login

# 3. 删除已合并的分支（可选）
git branch -d feature/login
```

### 合并的两种方式

#### Fast-forward 合并（快进合并）

当目标分支没有新提交时，Git 直接把指针往前移：

```
合并前：
main:     A ── B ── C
                       \
feature:                D ── E

合并后（fast-forward）：
main:     A ── B ── C ── D ── E
```

#### 三方合并（Three-way merge）

当两个分支都有各自的新提交时，Git 会创建一个合并提交：

```
合并前：
main:     A ── B ── C ──── F
                       \
feature:                D ── E

合并后：
main:     A ── B ── C ──── F ── M (合并提交)
                       \      /
feature:                D ── E
```

### --no-ff 保留分支历史

```bash
# 默认能 fast-forward 就 fast-forward（历史是一条直线）
git merge feature

# 强制创建合并提交（保留分支痕迹）
git merge --no-ff feature -m "合并 feature 分支"
```

### squash 合并

```bash
# 把 feature 分支的所有提交压缩成一个提交
git merge --squash feature

---

## 第十一部分：远程仓库

### 什么是远程仓库

远程仓库是托管在网络上的代码仓库，用于备份和团队协作。

| 平台 | 特点 |
|------|------|
| **GitHub** | 全球最大，开源社区 |
| **GitLab** | 可私有部署，CI/CD 强大 |
| **Gitee** | 国内速度快 |
| **Bitbucket** | Atlassian 出品，小团队免费 |

### 查看远程仓库

```bash
# 查看远程仓库
git remote
# origin

# 查看远程仓库地址
git remote -v
# origin  git@github.com:user/repo.git (fetch)
# origin  git@github.com:user/repo.git (push)

# 查看远程仓库详情
git remote show origin
```

### 添加 / 删除 / 修改远程仓库

```bash
# 添加远程仓库
git remote add origin git@github.com:username/repo.git
git remote add upstream git@github.com:original/repo.git

# 修改远程仓库地址
git remote set-url origin git@github.com:newuser/newrepo.git

# 重命名远程仓库
git remote rename origin upstream

# 删除远程仓库
git remote remove origin
```

---

## 第十二部分：push 与 pull

### push 推送

```bash
# 首次推送：设置上游分支
git push -u origin main
# -u 等同于 --set-upstream，以后直接 git push 即可

# 后续推送
git push

# 推送特定分支
git push origin dev

# 推送所有分支
git push --all

# 推送标签
git push origin v1.0.0
git push --tags

# 强制推送（危险！会覆盖远程历史）
git push --force
# 推荐用 --force-with-lease（更安全）
git push --force-with-lease
```

### pull 拉取

```bash
# 拉取并合并（= fetch + merge）
git pull

# 拉取并变基（更干净的历史）
git pull --rebase

# 拉取特定分支
git pull origin dev
```

### fetch vs pull

```bash
# git fetch：只下载，不合并（安全）
git fetch origin
git log origin/main --oneline    # 先看看远程有什么变化
git merge origin/main             # 确认后再合并

# git pull：下载 + 合并（一步到位，但可能产生意外合并）
git pull
```

| 命令 | 动作 | 安全性 |
|------|------|--------|
| `fetch` | 只下载远程变化 | 最安全 |
| `pull` | 下载 + 自动合并 | 可能产生冲突 |

---

## 第十三部分：clone 与 fork

### clone 克隆仓库

```bash
# HTTPS 方式
git clone https://github.com/username/repo.git

# SSH 方式（推荐）
git clone git@github.com:username/repo.git

# 克隆到指定目录
git clone git@github.com:username/repo.git my-project

# 只克隆最新提交（大仓库优化）
git clone --depth 1 git@github.com:username/repo.git

# 克隆特定分支
git clone -b dev git@github.com:username/repo.git
```

### fork 与 clone 的区别

```
FORK（在 GitHub 上操作）：
  原仓库 (github.com/原作者/repo)
    ↓ fork（在服务器上复制一份到你账号下）
  你的仓库 (github.com/你/repo)

CLONE（在本地操作）：
  你的仓库 (github.com/你/repo)
    ↓ clone（下载到本地电脑）
  本地仓库 (你的电脑)
```

### Fork 工作流（开源贡献）

```bash
# 1. 在 GitHub 上 Fork 原仓库

# 2. 克隆你 fork 的仓库
git clone git@github.com:你的用户名/repo.git
cd repo

# 3. 添加上游仓库（原仓库）
git remote add upstream git@github.com:原作者/repo.git

# 4. 创建功能分支
git switch -c feature/my-feature

# 5. 修改代码并提交
git add .
git commit -m "feat: 添加新功能"

# 6. 推送到你的 fork
git push origin feature/my-feature

# 7. 在 GitHub 上创建 Pull Request

# 8. 同步上游更新（之后保持同步）
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

---

## 第十四部分：Pull Request 工作流

### 什么是 Pull Request

Pull Request（PR）= "请拉取我的代码"。它是一种**请求合并**的协作机制。

### 完整 PR 流程

```
1. 从 main 创建 feature 分支
   git switch -c feature/user-login

2. 开发并提交
   git add .
   git commit -m "feat: 实现用户登录功能"

3. 推送到远程
   git push -u origin feature/user-login

4. 在 GitHub 上创建 Pull Request
   base: main  ←  compare: feature/user-login

5. 团队成员 Code Review

6. 通过后合并（Merge Pull Request）

7. 删除远程分支
   git push origin --delete feature/user-login

8. 本地同步
   git switch main
   git pull
   git branch -d feature/user-login
```

### PR 描述模板

```markdown
## 描述
实现用户登录功能，支持邮箱+密码登录

## 改动内容
- 添加 User model 和 schema
- 实现登录 API 端点 /api/login
- 添加 JWT token 生成
- 编写单元测试

## 测试
- [x] 单元测试通过
- [x] 手动测试登录流程
- [x] 错误密码返回 401

## 关联 Issue
Closes #42
```

---

## 第十五部分：解决冲突

### 什么是冲突

当两个分支修改了**同一文件的同一区域**，Git 无法自动合并，需要人工解决。

```
main 分支改了第 10 行：  <title>我的网站</title>
dev 分支也改了第 10 行：  <title>我的博客</title>

→ Git 不知道保留哪个，产生冲突！
```

### 冲突时的表现

```bash
git merge dev
# Auto-merging index.html
# CONFLICT (content): Merge conflict in index.html
# Automatic merge failed; fix conflicts and then commit the result.
```

### 冲突文件的标记

```html
<!-- index.html 中的冲突标记 -->

<title>
<<<<<<< HEAD
我的网站           ← 当前分支（main）的内容
=======
我的博客           ← 要合并的分支（dev）的内容
>>>>>>> dev
</title>
```

### 解决冲突的步骤

```bash
# 1. 查看哪些文件有冲突
git status
# Unmerged paths:
#         both modified:   index.html

# 2. 打开冲突文件，手动编辑
#    保留需要的内容，删除冲突标记（<<<<<<< ======= >>>>>>>）

# 3. 标记冲突已解决
git add index.html

# 4. 完成合并
git commit -m "合并 dev 分支，解决 index.html 冲突"

# 5. 如果想放弃合并
git merge --abort
```

### 解决冲突的策略

```html
<!-- 策略 1：保留当前分支（ours）-->
<title>我的网站</title>

<!-- 策略 2：保留对方分支（theirs）-->
<title>我的博客</title>

<!-- 策略 3：手动融合两者 -->
<title>我的网站 · 博客</title>
```

```bash
# 用命令选择策略
git checkout --ours index.html     # 保留当前分支

---

## 第十六部分：stash 暂存

### 什么是 stash

当你在开发中突然要切换分支处理 bug，但当前工作还没完成不想提交，用 stash 临时保存。

```bash
# 场景：正在 feature 分支写代码，突然要修 bug

# 1. 临时保存当前修改
git stash

# 2. 查看暂存列表
git stash list

# 3. 切换分支修 bug
git switch main
# ... 修复 bug，提交 ...

# 4. 切回 feature 分支
git switch feature

# 5. 恢复暂存的修改
git stash pop          # 恢复并删除 stash
git stash apply        # 恢复但保留 stash

# 6. 删除 stash
git stash drop stash@{0}    # 删除指定
git stash clear              # 删除所有
```

### stash 高级用法

```bash
# 暂存时添加描述
git stash push -m "用户登录功能开发到一半"

# 暂存所有文件（包括未跟踪的）
git stash -u

# 暂存特定文件
git stash push front/html.md

# 查看暂存内容
git stash show -p stash@{0}
```

---

## 第十七部分：rebase 变基

### 什么是 rebase

rebase = "重新设置基准"。它可以把你的分支"嫁接"到另一个分支的最新提交上。

```
rebase 前：
main:     A ── B ── C ──── F
                       \
feature:                D ── E

rebase 后：
main:     A ── B ── C ── F
                          \
feature:                   D' ── E'
```

### merge vs rebase

| 特性 | merge | rebase |
|------|-------|--------|
| 历史 | 保留分叉 | 一条直线 |
| 提交 | 保留原始提交 | 重写提交 hash |
| 冲突 | 一次解决 | 可能多次解决 |

### rebase 基本用法

```bash
# 把 feature 变基到 main
git switch feature
git rebase main

# 如果有冲突
# 1. 解决冲突  2. git add .  3. git rebase --continue

# 放弃 rebase
git rebase --abort
```

### 交互式 rebase（整理提交历史）

```bash
git rebase -i HEAD~5

# 命令说明：
# pick    = 使用该提交（默认）
# reword  = 修改提交信息
# squash  = 合并到上一个提交
# drop    = 删除该提交
```

### rebase 黄金法则

> **永远不要 rebase 已经推送到公共分支的提交！**

---

## 第十八部分：tag 标签与版本

```bash
# 创建轻量标签
git tag v1.0.0

# 创建附注标签（推荐）
git tag -a v1.0.0 -m "第一个正式版本"

# 查看所有标签
git tag

# 推送标签到远程
git push origin v1.0.0
git push --tags

# 删除标签
git tag -d v1.0.0
git push origin --delete v1.0.0
```

### 语义化版本

```
v 主版本号 . 次版本号 . 修订号
   1        . 2        . 3

主版本号：不兼容的 API 修改
次版本号：向下兼容的功能新增

---

## 第十九部分：reflog 与数据恢复

### 什么是 reflog

reflog 记录了 **HEAD 的所有移动历史**，即使 commit 被 reset 删除了，也能通过 reflog 找回。

### 找回误删的提交

```bash
# 场景：误用了 git reset --hard 删除了提交

# 1. 查看 reflog
git reflog
# 2f9ba7b HEAD@{0}: reset: moving to HEAD~2
# def5678 HEAD@{1}: commit: 重要的提交

# 2. 找到误删的 commit hash（如 def5678）

# 3. 恢复
git reset --hard def5678
# 或创建新分支指向它
git switch -c recovery def5678
```

### 恢复误删的分支

```bash
# 1. 找到该分支最后的 commit
git reflog
# abc1234 HEAD@{5}: commit: feature 分支的最后提交

# 2. 重新创建分支
git switch -c feature abc1234
```

---

## 第二十部分：最佳实践与常见问题

### Git 最佳实践

```bash
# 好：一个 commit 做一件事
git commit -m "feat: 添加用户注册 API"
git commit -m "fix: 修复密码校验逻辑"

# 不好：一个 commit 包含多个不相关的改动
git commit -m "添加注册API、修复登录bug、更新文档"
```

#### 分支策略

```
main     ← 只放稳定的、可发布的代码
dev      ← 开发集成分支
feature/* ← 功能开发分支
```

#### 每次提交前检查

```bash
git status          # 检查有没有不该提交的文件
git diff --staged   # 检查暂存的内容是否正确
git commit -m "..."
```

### 常见问题与解决方案

#### Q1：commit message 写错了怎么办？

```bash
# 还没 push
git commit --amend -m "正确的信息"

# 已经 push
git commit --amend -m "正确的信息"
git push --force-with-lease
```

#### Q2：提交了不该提交的文件怎么办？

```bash
git rm --cached .env
echo ".env" >> .gitignore
git add .gitignore
git commit -m "移除 .env 并添加到 .gitignore"
```

#### Q3：想撤销某个文件到特定版本怎么办？

```bash
git restore --source=abc1234 front/html.md
```

#### Q4：如何查看某个文件的修改历史？

```bash
# 查看文件的提交历史
git log --oneline -- front/html.md

# 查看谁修改了这个文件（逐行作者）
git blame front/html.md
```

#### Q5：pull 时出现冲突怎么办？

```bash
git pull
# CONFLICT (content): Merge conflict in xxx

# 解决冲突后
git add .
git commit -m "解决 pull 冲突"

# 或者放弃
git merge --abort
```

---

## 常用命令速查表

```bash
# ═══ 配置 ═══
git config --global user.name "名字"
git config --global user.email "邮箱"

# ═══ 初始化 ═══
git init
git clone <url>

# ═══ 日常操作 ═══
git status
git add .
git commit -m "信息"
git log --oneline --graph
git diff

# ═══ 撤销 ═══
git restore <file>
git restore --staged <file>
git commit --amend -m "信息"
git reset --soft HEAD~1
git reset --hard HEAD~1
git revert HEAD

# ═══ 分支 ═══
git branch
git switch -c <name>
git merge <branch>
git rebase <branch>

# ═══ 远程 ═══
git remote -v
git push -u origin main
git pull
git fetch

# ═══ 暂存 ═══
git stash
git stash pop

# ═══ 标签 ═══
git tag -a v1.0.0 -m "信息"
git push --tags

# ═══ 恢复 ═══
git reflog
git reset --hard <hash>
```

---

## 总结

### Git 核心心智模型

```
工作区 ──add──→ 暂存区 ──commit──→ 仓库 ──push──→ 远程仓库
  ↑                ↑                   ↑              │
  └──restore───────┘                   │              │
  └────────────restore --staged────────┘              │
  └─────────────────────────pull──────────────────────┘
```

### 日常工作流

```
1. git switch -c feature/xxx      # 创建功能分支
2. 编写代码
3. git add .                      # 暂存
4. git commit -m "feat: xxx"      # 提交
5. git push -u origin feature/xxx # 推送
6. 创建 Pull Request              # 代码审查
7. 合并到 main                    # 合并
8. git switch main && git pull    # 同步
9. git branch -d feature/xxx      # 清理
```

### 参考资源

- Pro Git Book（免费）：https://git-scm.com/book/zh/v2
- Learn Git Branching（互动游戏）：https://learngitbranching.js.org
- GitHub Docs：https://docs.github.com

祝你 Git 学习顺利！


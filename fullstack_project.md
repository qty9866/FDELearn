# 全栈项目实战：博客系统（Vue3 + FastAPI + PostgreSQL）

> 🚀 从零到部署——完整全栈项目，渐进式构建，每一步都有完整代码

---

## 📚 目录

1. 项目规划与架构
2. 项目初始化
3. 后端：数据库模型设计
4. 后端：用户认证（JWT）
5. 后端：文章 CRUD API
6. 后端：评论系统
7. 前端：项目初始化（Vue3 + Vite）
8. 前端：路由与布局
9. 前端：API 封装与 Axios
10. 前端：用户认证页面
11. 前端：文章列表与详情
12. 前端：文章发布与编辑
13. Docker 容器化部署
14. 项目总结

---

## 第一部分：项目规划与架构

### 功能需求

```
用户系统：
  - 注册 / 登录 / 登出
  - JWT 认证
  - 角色权限（user / admin）

文章系统：
  - 文章列表（分页）
  - 文章详情
  - 发布文章（需登录）
  - 编辑/删除文章（作者或管理员）

评论系统：
  - 文章评论
  - 删除评论（作者或管理员）
```

### 技术栈

```
前端：Vue3 + Vue Router + Pinia + Axios + Vite
后端：FastAPI + SQLAlchemy + Pydantic + JWT
数据库：PostgreSQL（开发用 SQLite）
部署：Docker + Docker Compose + Nginx
```

### 项目结构

```
blog/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── auth.py
│   ├── crud/
│   │   ├── user.py
│   │   ├── post.py
│   │   └── comment.py
│   └── routers/
│       ├── auth.py
│       ├── posts.py
│       └── comments.py
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.js
│   ├── nginx.conf
│   └── src/
│       ├── main.js
│       ├── App.vue
│       ├── router/index.js
│       ├── stores/auth.js
│       ├── api/
│       │   ├── index.js
│       │   ├── auth.js
│       │   ├── posts.js
│       │   └── comments.js
│       ├── components/
│       │   ├── NavBar.vue
│       │   └── Pagination.vue
│       └── views/
│           ├── HomeView.vue
│           ├── LoginView.vue
│           ├── RegisterView.vue
│           ├── PostListView.vue
│           ├── PostDetailView.vue
│           ├── PostEditView.vue
│           └── NotFoundView.vue
```

### 架构图

```
┌───────────────────────────────────┐
│            浏览器                   │
│   Vue3 SPA (Router + Pinia)       │
└──────────────┬────────────────────┘
               │ HTTP/JSON (Axios)
               ↓
┌───────────────────────────────────┐
│        Nginx (反向代理)             │
│   /  → 前端静态文件                  │
│   /api/ → 后端 FastAPI             │
└──────────────┬────────────────────┘
               ↓
┌───────────────────────────────────┐
│        FastAPI (uvicorn)           │
│   auth │ posts │ comments         │
│        SQLAlchemy ORM              │
└──────────────┬────────────────────┘
               ↓
┌───────────────────────────────────┐
│         PostgreSQL                 │
│   users | posts | comments        │
└───────────────────────────────────┘
```

---

## 第二部分：项目初始化

### 创建项目目录

```bash
mkdir blog && cd blog
mkdir backend frontend
```

### 后端初始化

```bash
cd backend
python -m venv venv
source venv/bin/activate

# requirements.txt
cat > requirements.txt << 'EOF'
fastapi==0.115.0
uvicorn[standard]==0.32.0
sqlalchemy==2.0.35
psycopg2-binary==2.9.9
pydantic==2.9.2
pydantic-settings==2.5.2
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.12
email-validator==2.2.0
EOF

pip install -r requirements.txt
```

### 前端初始化

```bash
cd ../frontend
npm create vite@latest . -- --template vue
npm install

---

## 第三部分：后端——数据库模型设计

### backend/config.py

```python
import os
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str = os.getenv("DATABASE_URL", "sqlite:///./blog.db")
    SECRET_KEY: str = os.getenv("SECRET_KEY", "change-in-production")
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 60 * 24

    class Config:
        env_file = ".env"

settings = Settings()
```

### backend/database.py

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
from config import settings

engine = create_engine(
    settings.DATABASE_URL,
    connect_args={"check_same_thread": False} if "sqlite" in settings.DATABASE_URL else {}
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

### backend/models.py

```python
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Boolean
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from database import Base

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), unique=True, nullable=False, index=True)
    email = Column(String(200), unique=True, nullable=False, index=True)
    hashed_password = Column(String(200), nullable=False)
    is_admin = Column(Boolean, default=False)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime(timezone=True), server_default=func.now())

    posts = relationship("Post", back_populates="author", cascade="all, delete-orphan")
    comments = relationship("Comment", back_populates="author", cascade="all, delete-orphan")

class Post(Base):
    __tablename__ = "posts"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    content = Column(Text, nullable=False)
    summary = Column(String(500))
    published = Column(Boolean, default=False)
    views = Column(Integer, default=0)
    author_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    author = relationship("User", back_populates="posts")
    comments = relationship("Comment", back_populates="post", cascade="all, delete-orphan")

class Comment(Base):
    __tablename__ = "comments"

    id = Column(Integer, primary_key=True, index=True)
    content = Column(Text, nullable=False)
    author_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    post_id = Column(Integer, ForeignKey("posts.id"), nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now())

    author = relationship("User", back_populates="comments")

---

## 第四部分：后端——用户认证（JWT）

### backend/schemas.py

```python
from pydantic import BaseModel, EmailStr, Field
from datetime import datetime

class UserCreate(BaseModel):
    username: str = Field(min_length=3, max_length=50)
    email: EmailStr
    password: str = Field(min_length=6, max_length=100)

class UserLogin(BaseModel):
    username: str
    password: str

class UserResponse(BaseModel):
    id: int
    username: str
    email: str
    is_admin: bool
    created_at: datetime
    class Config:
        from_attributes = True

class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"
    user: UserResponse

class PostCreate(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    content: str = Field(min_length=1)
    summary: str | None = None
    published: bool = False

class PostUpdate(BaseModel):
    title: str | None = None
    content: str | None = None
    summary: str | None = None
    published: bool | None = None

class PostResponse(BaseModel):
    id: int
    title: str
    content: str
    summary: str | None
    published: bool
    views: int
    author_id: int
    author_name: str | None = None
    created_at: datetime
    class Config:
        from_attributes = True

class PostListResponse(BaseModel):
    items: list[PostResponse]
    total: int
    page: int
    size: int
    total_pages: int

class CommentCreate(BaseModel):
    content: str = Field(min_length=1, max_length=1000)

class CommentResponse(BaseModel):
    id: int
    content: str
    author_id: int
    author_name: str | None = None
    post_id: int
    created_at: datetime
    class Config:
        from_attributes = True
```

### backend/auth.py

```python
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError
from passlib.context import CryptContext
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session
from config import settings
from database import get_db
from models import User

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)

def decode_token(token: str) -> dict | None:
    try:
        return jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
    except JWTError:
        return None

def get_current_user(token: str = Depends(oauth2_scheme), db: Session = Depends(get_db)) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="无法验证凭据",
        headers={"WWW-Authenticate": "Bearer"},
    )
    payload = decode_token(token)
    if not payload:
        raise credentials_exception
    user_id = payload.get("sub")
    if not user_id:
        raise credentials_exception
    user = db.query(User).filter(User.id == int(user_id)).first()
    if not user:
        raise credentials_exception
    return user

def get_current_admin(current_user: User = Depends(get_current_user)) -> User:

---

## 第五部分：后端——文章 CRUD API

### backend/crud/post.py

```python
from sqlalchemy.orm import Session
from models import Post
from schemas import PostCreate, PostUpdate
import math

def get_posts(db: Session, page: int = 1, size: int = 10, published_only: bool = True):
    query = db.query(Post)
    if published_only:
        query = query.filter(Post.published == True)
    total = query.count()
    posts = query.order_by(Post.created_at.desc()).offset((page - 1) * size).limit(size).all()
    total_pages = math.ceil(total / size) if total > 0 else 0
    return {
        "items": [
            {**{c.name: getattr(p, c.name) for c in p.__table__.columns},
             "author_name": p.author.username if p.author else None}
            for p in posts
        ],
        "total": total, "page": page, "size": size, "total_pages": total_pages
    }

def get_post(db: Session, post_id: int, increment_views: bool = True):
    post = db.query(Post).filter(Post.id == post_id).first()
    if post and increment_views:
        post.views += 1
        db.commit()
        db.refresh(post)
    return post

def create_post(db: Session, post: PostCreate, user_id: int):
    db_post = Post(**post.model_dump(), author_id=user_id)
    db.add(db_post)
    db.commit()
    db.refresh(db_post)
    return db_post

def update_post(db: Session, post_id: int, post: PostUpdate):
    db_post = get_post(db, post_id, increment_views=False)
    if not db_post:
        return None
    for key, value in post.model_dump(exclude_unset=True).items():
        setattr(db_post, key, value)
    db.commit()
    db.refresh(db_post)
    return db_post

def delete_post(db: Session, post_id: int):
    db_post = get_post(db, post_id, increment_views=False)
    if db_post:
        db.delete(db_post)
        db.commit()
    return db_post
```

### backend/routers/auth.py

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from database import get_db
from models import User
from schemas import UserCreate, UserLogin, Token
from auth import hash_password, verify_password, create_access_token

router = APIRouter(prefix="/api/auth", tags=["认证"])

@router.post("/register", response_model=Token, status_code=status.HTTP_201_CREATED)
def register(user: UserCreate, db: Session = Depends(get_db)):
    if db.query(User).filter(User.username == user.username).first():
        raise HTTPException(status_code=400, detail="用户名已存在")
    if db.query(User).filter(User.email == user.email).first():
        raise HTTPException(status_code=400, detail="邮箱已注册")
    db_user = User(username=user.username, email=user.email,
                   hashed_password=hash_password(user.password))
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    token = create_access_token({"sub": str(db_user.id)})
    return {"access_token": token, "user": db_user}

@router.post("/login", response_model=Token)
def login(user: UserLogin, db: Session = Depends(get_db)):
    db_user = db.query(User).filter(User.username == user.username).first()
    if not db_user or not verify_password(user.password, db_user.hashed_password):
        raise HTTPException(status_code=401, detail="用户名或密码错误")

### backend/routers/posts.py

```python
from fastapi import APIRouter, Depends, HTTPException, status, Query
from sqlalchemy.orm import Session
from database import get_db
from models import Post, User
from schemas import PostCreate, PostUpdate, PostResponse, PostListResponse
from auth import get_current_user
from crud.post import get_posts, get_post, create_post, update_post, delete_post

router = APIRouter(prefix="/api/posts", tags=["文章"])

@router.get("", response_model=PostListResponse)
def list_posts(page: int = Query(1, ge=1), size: int = Query(10, ge=1, le=50),
               db: Session = Depends(get_db)):
    return get_posts(db, page=page, size=size, published_only=True)

@router.get("/{post_id}", response_model=PostResponse)
def get_post_detail(post_id: int, db: Session = Depends(get_db)):
    post = get_post(db, post_id)
    if not post or not post.published:
        raise HTTPException(status_code=404, detail="文章不存在")
    return {**{c.name: getattr(post, c.name) for c in post.__table__.columns},
            "author_name": post.author.username}

@router.post("", response_model=PostResponse, status_code=status.HTTP_201_CREATED)
def create_post_api(post: PostCreate, db: Session = Depends(get_db),
                    current_user: User = Depends(get_current_user)):
    new_post = create_post(db, post, current_user.id)
    return {**{c.name: getattr(new_post, c.name) for c in new_post.__table__.columns},
            "author_name": current_user.username}

@router.put("/{post_id}", response_model=PostResponse)
def update_post_api(post_id: int, post: PostUpdate, db: Session = Depends(get_db),
                    current_user: User = Depends(get_current_user)):
    db_post = get_post(db, post_id, increment_views=False)
    if not db_post:
        raise HTTPException(status_code=404, detail="文章不存在")
    if db_post.author_id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="无权修改")
    updated = update_post(db, post_id, post)
    return {**{c.name: getattr(updated, c.name) for c in updated.__table__.columns},
            "author_name": updated.author.username}

@router.delete("/{post_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post_api(post_id: int, db: Session = Depends(get_db),
                    current_user: User = Depends(get_current_user)):
    db_post = get_post(db, post_id, increment_views=False)
    if not db_post:
        raise HTTPException(status_code=404, detail="文章不存在")
    if db_post.author_id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="无权删除")
    delete_post(db, post_id)
    return None
```

---

## 第六部分：后端——评论系统与 main.py

### backend/routers/comments.py

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from database import get_db
from models import Comment, Post, User
from schemas import CommentCreate, CommentResponse
from auth import get_current_user

router = APIRouter(prefix="/api/posts/{post_id}/comments", tags=["评论"])

@router.get("", response_model=list[CommentResponse])
def list_comments(post_id: int, db: Session = Depends(get_db)):
    post = db.query(Post).filter(Post.id == post_id).first()
    if not post:
        raise HTTPException(status_code=404, detail="文章不存在")
    comments = db.query(Comment).filter(Comment.post_id == post_id)\
        .order_by(Comment.created_at.desc()).all()
    return [{**{c.name: getattr(cm, c.name) for c in cm.__table__.columns},
             "author_name": cm.author.username} for cm in comments]

@router.post("", response_model=CommentResponse, status_code=status.HTTP_201_CREATED)
def create_comment(post_id: int, comment: CommentCreate, db: Session = Depends(get_db),
                   current_user: User = Depends(get_current_user)):
    post = db.query(Post).filter(Post.id == post_id).first()
    if not post:
        raise HTTPException(status_code=404, detail="文章不存在")
    if not post.published:
        raise HTTPException(status_code=403, detail="文章未发布")
    db_comment = Comment(content=comment.content, author_id=current_user.id, post_id=post_id)
    db.add(db_comment)
    db.commit()
    db.refresh(db_comment)
    return {**{c.name: getattr(db_comment, c.name) for c in db_comment.__table__.columns},
            "author_name": current_user.username}

@router.delete("/{comment_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_comment(post_id: int, comment_id: int, db: Session = Depends(get_db),
                   current_user: User = Depends(get_current_user)):
    comment = db.query(Comment).filter(Comment.id == comment_id, Comment.post_id == post_id).first()
    if not comment:
        raise HTTPException(status_code=404, detail="评论不存在")
    if comment.author_id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="无权删除")
    db.delete(comment)
    db.commit()
    return None
```

### backend/main.py

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from database import engine, Base
from routers import auth, posts, comments

# 创建表
Base.metadata.create_all(bind=engine)

app = FastAPI(title="博客系统 API", version="1.0.0")

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173", "http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 注册路由
app.include_router(auth.router)
app.include_router(posts.router)
app.include_router(comments.router)

@app.get("/")
async def root():
    return {"message": "博客系统 API", "docs": "/docs"}

@app.get("/api/health")
async def health():
    return {"status": "healthy"}
```

### 运行后端

```bash
cd backend
uvicorn main:app --reload --port 8000

---

## 第七部分：前端——项目初始化

### frontend/vite.config.js

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true
      }
    }
  }
})
```

### frontend/src/main.js

```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'
import './style.css'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.mount('#app')
```

### frontend/src/App.vue

```vue
<template>
  <div id="app">
    <NavBar />
    <main class="container">
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import { RouterView } from 'vue-router'
import NavBar from './components/NavBar.vue'
</script>

<style>
.container { max-width: 900px; margin: 0 auto; padding: 20px; }
</style>
```

---

## 第八部分：前端——路由与布局

### frontend/src/router/index.js

```javascript
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const routes = [
  { path: '/', name: 'home', component: () => import('../views/HomeView.vue') },
  { path: '/login', name: 'login', component: () => import('../views/LoginView.vue') },
  { path: '/register', name: 'register', component: () => import('../views/RegisterView.vue') },
  { path: '/posts', name: 'post-list', component: () => import('../views/PostListView.vue') },
  { path: '/posts/:id', name: 'post-detail', component: () => import('../views/PostDetailView.vue') },
  { path: '/posts/new', name: 'post-create',
    component: () => import('../views/PostEditView.vue'),
    meta: { requiresAuth: true } },
  { path: '/posts/:id/edit', name: 'post-edit',
    component: () => import('../views/PostEditView.vue'),
    meta: { requiresAuth: true } },
  { path: '/:pathMatch(.*)*', name: 'not-found',
    component: () => import('../views/NotFoundView.vue') }
]

const router = createRouter({ history: createWebHistory(), routes })

router.beforeEach((to, from, next) => {
  const auth = useAuthStore()
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    next({ name: 'login', query: { redirect: to.fullPath } })
  } else {
    next()
  }
})

export default router
```

### frontend/src/components/NavBar.vue

```vue
<template>
  <nav class="navbar">
    <div class="nav-container">
      <RouterLink to="/" class="nav-logo">我的博客</RouterLink>
      <div class="nav-links">
        <RouterLink to="/posts">文章</RouterLink>
        <template v-if="auth.isLoggedIn">
          <RouterLink to="/posts/new">写文章</RouterLink>
          <span class="welcome">欢迎, {{ auth.user?.username }}</span>
          <button @click="logout" class="btn-logout">登出</button>
        </template>
        <template v-else>
          <RouterLink to="/login">登录</RouterLink>
          <RouterLink to="/register">注册</RouterLink>
        </template>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { RouterLink, useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()
const router = useRouter()

const logout = () => {
  auth.logout()
  router.push('/')
}
</script>

<style scoped>
.navbar { background: #2c3e50; padding: 15px 0; }
.nav-container { max-width: 900px; margin: 0 auto; padding: 0 20px;
  display: flex; justify-content: space-between; align-items: center; }
.nav-logo { color: white; font-size: 1.3em; font-weight: bold; text-decoration: none; }
.nav-links { display: flex; gap: 20px; align-items: center; }
.nav-links a { color: #ecf0f1; text-decoration: none; }
.nav-links a:hover { color: #3498db; }
.welcome { color: #bdc3c7; }

---

## 第九部分：前端——API 封装与状态管理

### frontend/src/api/index.js

```javascript
import axios from 'axios'

const api = axios.create({
  baseURL: '/api',
  timeout: 10000
})

api.interceptors.request.use(config => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

api.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      localStorage.removeItem('token')
      localStorage.removeItem('user')
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)

export default api
```

### frontend/src/api/auth.js / posts.js / comments.js

```javascript
// auth.js
import api from './index'
export default {
  register: (data) => api.post('/auth/register', data),
  login: (data) => api.post('/auth/login', data)
}

// posts.js
import api from './index'
export default {
  getList: (page = 1, size = 10) => api.get('/posts', { params: { page, size } }),
  getDetail: (id) => api.get(`/posts/${id}`),
  create: (data) => api.post('/posts', data),
  update: (id, data) => api.put(`/posts/${id}`, data),
  delete: (id) => api.delete(`/posts/${id}`)
}

// comments.js
import api from './index'
export default {
  getList: (postId) => api.get(`/posts/${postId}/comments`),
  create: (postId, data) => api.post(`/posts/${postId}/comments`, data),
  delete: (postId, commentId) => api.delete(`/posts/${postId}/comments/${commentId}`)
}
```

### frontend/src/stores/auth.js

```javascript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import authApi from '../api/auth'

export const useAuthStore = defineStore('auth', () => {
  const token = ref(localStorage.getItem('token') || null)
  const user = ref(JSON.parse(localStorage.getItem('user') || 'null'))

  const isLoggedIn = computed(() => !!token.value)
  const isAdmin = computed(() => user.value?.is_admin || false)

  async function register(data) {
    const res = await authApi.register(data)
    setAuth(res.data)
    return res.data
  }

  async function login(data) {
    const res = await authApi.login(data)
    setAuth(res.data)
    return res.data
  }

  function setAuth(data) {
    token.value = data.access_token
    user.value = data.user
    localStorage.setItem('token', data.access_token)
    localStorage.setItem('user', JSON.stringify(data.user))
  }

  function logout() {
    token.value = null
    user.value = null
    localStorage.removeItem('token')
    localStorage.removeItem('user')
  }


---

## 第十部分：前端——视图页面

### frontend/src/views/LoginView.vue

```vue
<template>
  <div class="auth-page">
    <h2>登录</h2>
    <form @submit.prevent="handleLogin">
      <div class="form-group">
        <label>用户名</label>
        <input v-model="form.username" type="text" required />
      </div>
      <div class="form-group">
        <label>密码</label>
        <input v-model="form.password" type="password" required />
      </div>
      <p v-if="error" class="error">{{ error }}</p>
      <button type="submit" :disabled="loading">{{ loading ? '登录中...' : '登录' }}</button>
    </form>
    <p>还没有账号？<RouterLink to="/register">注册</RouterLink></p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, useRoute, RouterLink } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()
const router = useRouter()
const route = useRoute()

const form = ref({ username: '', password: '' })
const error = ref('')
const loading = ref(false)

const handleLogin = async () => {
  loading.value = true
  error.value = ''
  try {
    await auth.login(form.value)
    router.push(route.query.redirect || '/')
  } catch (err) {
    error.value = err.response?.data?.detail || '登录失败'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.auth-page { max-width: 400px; margin: 50px auto; }
.form-group { margin-bottom: 15px; }
.form-group label { display: block; margin-bottom: 5px; }
.form-group input { width: 100%; padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
button { width: 100%; padding: 10px; background: #3498db; color: white;
  border: none; border-radius: 4px; cursor: pointer; }
button:disabled { background: #95a5a6; }
.error { color: #e74c3c; }
</style>
```

### frontend/src/views/RegisterView.vue

```vue
<template>
  <div class="auth-page">
    <h2>注册</h2>
    <form @submit.prevent="handleRegister">
      <div class="form-group">
        <label>用户名</label>
        <input v-model="form.username" type="text" required minlength="3" />
      </div>
      <div class="form-group">
        <label>邮箱</label>
        <input v-model="form.email" type="email" required />
      </div>
      <div class="form-group">
        <label>密码</label>
        <input v-model="form.password" type="password" required minlength="6" />
      </div>
      <p v-if="error" class="error">{{ error }}</p>
      <button type="submit" :disabled="loading">{{ loading ? '注册中...' : '注册' }}</button>
    </form>
    <p>已有账号？<RouterLink to="/login">登录</RouterLink></p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, RouterLink } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()
const router = useRouter()

const form = ref({ username: '', email: '', password: '' })
const error = ref('')
const loading = ref(false)

const handleRegister = async () => {
  loading.value = true
  error.value = ''
  try {
    await auth.register(form.value)
    router.push('/')
  } catch (err) {
    error.value = err.response?.data?.detail || '注册失败'
  } finally {
    loading.value = false
  }
}
</script>
```

### frontend/src/views/PostListView.vue

```vue
<template>
  <div>
    <h2>文章列表</h2>
    <div v-if="loading">加载中...</div>
    <div v-else-if="posts.length === 0">暂无文章</div>
    <div v-else>
      <article v-for="post in posts" :key="post.id" class="post-card">
        <h3><RouterLink :to="`/posts/${post.id}`">{{ post.title }}</RouterLink></h3>
        <p class="summary">{{ post.summary || '暂无摘要' }}</p>
        <div class="meta">
          <span>作者: {{ post.author_name }}</span>
          <span>浏览: {{ post.views }}</span>
          <span>{{ formatDate(post.created_at) }}</span>
        </div>
      </article>

      <div class="pagination">
        <button @click="changePage(page - 1)" :disabled="page <= 1">上一页</button>
        <span>第 {{ page }} / {{ totalPages }} 页</span>
        <button @click="changePage(page + 1)" :disabled="page >= totalPages">下一页</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import postsApi from '../api/posts'

const posts = ref([])
const page = ref(1)
const totalPages = ref(0)
const loading = ref(true)

const fetchPosts = async () => {
  loading.value = true
  try {
    const res = await postsApi.getList(page.value)
    posts.value = res.data.items
    totalPages.value = res.data.total_pages
  } finally {
    loading.value = false
  }
}

const changePage = (newPage) => {
  if (newPage >= 1 && newPage <= totalPages.value) {
    page.value = newPage
    fetchPosts()
  }
}

const formatDate = (dateStr) => {
  return new Date(dateStr).toLocaleDateString('zh-CN')
}

onMounted(fetchPosts)
</script>

<style scoped>
.post-card { border: 1px solid #eee; padding: 20px; margin-bottom: 15px; border-radius: 8px; }
.post-card h3 a { color: #2c3e50; text-decoration: none; }
.summary { color: #666; margin: 10px 0; }
.meta { display: flex; gap: 15px; font-size: 0.85em; color: #999; }
.pagination { display: flex; gap: 15px; align-items: center; justify-content: center; margin-top: 20px; }
.pagination button { padding: 5px 15px; cursor: pointer; }

### frontend/src/views/PostDetailView.vue

```vue
<template>
  <div v-if="loading">加载中...</div>
  <div v-else-if="!post">文章不存在</div>
  <article v-else class="post-detail">
    <h1>{{ post.title }}</h1>
    <div class="meta">
      <span>作者: {{ post.author_name }}</span>
      <span>浏览: {{ post.views }}</span>
      <span>{{ formatDate(post.created_at) }}</span>
    </div>
    <div v-if="auth.isLoggedIn && (post.author_id === auth.user?.id || auth.isAdmin)" class="actions">
      <RouterLink :to="`/posts/${post.id}/edit`">编辑</RouterLink>
      <button @click="handleDelete" class="btn-delete">删除</button>
    </div>
    <div class="content">{{ post.content }}</div>

    <section class="comments">
      <h3>评论 ({{ comments.length }})</h3>
      <form v-if="auth.isLoggedIn" @submit.prevent="handleComment" class="comment-form">
        <textarea v-model="commentText" placeholder="写下你的评论..." rows="3" required></textarea>
        <button type="submit">发表评论</button>
      </form>
      <p v-else><RouterLink to="/login">登录</RouterLink>后发表评论</p>
      <div v-for="c in comments" :key="c.id" class="comment">
        <p>{{ c.content }}</p>
        <div class="comment-meta">
          <span>{{ c.author_name }}</span>
          <span>{{ formatDate(c.created_at) }}</span>
          <button v-if="auth.isLoggedIn && (c.author_id === auth.user?.id || auth.isAdmin)"
                  @click="deleteComment(c.id)" class="btn-sm">删除</button>
        </div>
      </div>
    </section>
  </article>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter, RouterLink } from 'vue-router'
import { useAuthStore } from '../stores/auth'
import postsApi from '../api/posts'
import commentsApi from '../api/comments'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const post = ref(null)
const comments = ref([])
const commentText = ref('')
const loading = ref(true)

const fetchPost = async () => {
  try {
    const res = await postsApi.getDetail(route.params.id)
    post.value = res.data
  } catch { post.value = null }
  finally { loading.value = false }
}

const fetchComments = async () => {
  const res = await commentsApi.getList(route.params.id)
  comments.value = res.data
}

const handleComment = async () => {
  try {
    await commentsApi.create(route.params.id, { content: commentText.value })
    commentText.value = ''
    await fetchComments()
  } catch (err) { alert(err.response?.data?.detail || '评论失败') }
}

const deleteComment = async (id) => {
  if (!confirm('确定删除？')) return
  await commentsApi.delete(route.params.id, id)
  await fetchComments()
}

const handleDelete = async () => {
  if (!confirm('确定删除这篇文章？')) return
  await postsApi.delete(post.value.id)
  router.push('/posts')
}

const formatDate = (d) => new Date(d).toLocaleDateString('zh-CN')

onMounted(() => { fetchPost(); fetchComments() })
</script>

<style scoped>
.meta { display: flex; gap: 15px; color: #999; font-size: 0.85em; margin: 10px 0; }
.actions { margin: 15px 0; display: flex; gap: 10px; }
.actions a { background: #2ecc71; color: white; padding: 5px 15px; text-decoration: none; border-radius: 4px; }
.btn-delete { background: #e74c3c; color: white; border: none; padding: 5px 15px; border-radius: 4px; cursor: pointer; }
.content { margin: 20px 0; line-height: 1.8; white-space: pre-wrap; }
.comments { border-top: 1px solid #eee; padding-top: 20px; margin-top: 30px; }
.comment-form textarea { width: 100%; padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
.comment-form button { margin-top: 10px; padding: 8px 20px; background: #3498db; color: white; border: none; border-radius: 4px; cursor: pointer; }
.comment { border-bottom: 1px solid #eee; padding: 15px 0; }
.comment-meta { display: flex; gap: 15px; font-size: 0.8em; color: #999; }

### frontend/src/views/PostEditView.vue

```vue
<template>
  <div class="post-edit">
    <h2>{{ isEdit ? '编辑文章' : '写新文章' }}</h2>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label>标题</label>
        <input v-model="form.title" type="text" required maxlength="200" />
      </div>
      <div class="form-group">
        <label>摘要</label>
        <input v-model="form.summary" type="text" maxlength="500" />
      </div>
      <div class="form-group">
        <label>内容</label>
        <textarea v-model="form.content" rows="15" required></textarea>
      </div>
      <div class="form-group">
        <label><input type="checkbox" v-model="form.published" /> 发布</label>
      </div>
      <p v-if="error" class="error">{{ error }}</p>
      <button type="submit" :disabled="loading">{{ loading ? '保存中...' : '保存' }}</button>
    </form>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import postsApi from '../api/posts'

const route = useRoute()
const router = useRouter()
const isEdit = computed(() => !!route.params.id)
const form = ref({ title: '', summary: '', content: '', published: false })
const error = ref('')
const loading = ref(false)

onMounted(async () => {
  if (isEdit.value) {
    try {
      const res = await postsApi.getDetail(route.params.id)
      form.value = { title: res.data.title, summary: res.data.summary || '',
                     content: res.data.content, published: res.data.published }
    } catch { router.push('/posts') }
  }
})

const handleSubmit = async () => {
  loading.value = true
  error.value = ''
  try {
    if (isEdit.value) {
      await postsApi.update(route.params.id, form.value)
    } else {
      await postsApi.create(form.value)
    }
    router.push('/posts')
  } catch (err) {
    error.value = err.response?.data?.detail || '保存失败'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.post-edit { max-width: 700px; }
.form-group { margin-bottom: 15px; }
.form-group label { display: block; margin-bottom: 5px; }
.form-group input[type="text"] { width: 100%; padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
.form-group textarea { width: 100%; padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
button { padding: 10px 30px; background: #3498db; color: white; border: none; border-radius: 4px; cursor: pointer; }
button:disabled { background: #95a5a6; }
.error { color: #e74c3c; }
</style>
```

### frontend/src/views/HomeView.vue

```vue
<template>
  <div class="home">
    <h1>欢迎来到我的博客</h1>
    <p>一个使用 Vue3 + FastAPI 构建的全栈博客系统</p>
    <RouterLink to="/posts" class="btn">浏览文章</RouterLink>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>

<style scoped>
.home { text-align: center; padding: 50px 20px; }
.btn { display: inline-block; margin-top: 20px; padding: 10px 30px;
  background: #3498db; color: white; text-decoration: none; border-radius: 4px; }
</style>
```

### frontend/src/views/NotFoundView.vue

```vue
<template>
  <div style="text-align: center; padding: 50px;">
    <h1>404</h1>
    <p>页面不存在</p>
    <RouterLink to="/">返回首页</RouterLink>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>
```

### 运行前端

```bash
cd frontend
npm run dev

---

## 第十三部分：Docker 容器化部署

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

### frontend/Dockerfile

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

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

    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://api:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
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
      - DATABASE_URL=postgresql://user:pass@db:5432/blog
      - SECRET_KEY=production-secret-key
    depends_on:
      db:
        condition: service_healthy
    restart: always

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=blog
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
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

### 一键部署

```bash
# 启动所有服务
docker compose up -d --build

# 查看状态
docker compose ps

# 查看日志
docker compose logs -f

# 测试
curl http://localhost/api/health     # 前端代理到后端
curl http://localhost:8000/docs      # 后端 API 文档

# 停止
docker compose down
```

---

## 第十四部分：项目总结

### 项目完整功能清单

```
后端 API：
  ✅ POST   /api/auth/register     注册
  ✅ POST   /api/auth/login        登录
  ✅ GET    /api/posts             文章列表（分页）
  ✅ GET    /api/posts/{id}        文章详情
  ✅ POST   /api/posts             创建文章（需登录）
  ✅ PUT    /api/posts/{id}        更新文章（作者/管理员）
  ✅ DELETE /api/posts/{id}        删除文章（作者/管理员）
  ✅ GET    /api/posts/{id}/comments   评论列表
  ✅ POST   /api/posts/{id}/comments   发表评论（需登录）
  ✅ DELETE /api/posts/{id}/comments/{cid}  删除评论

前端页面：
  ✅ 首页
  ✅ 登录 / 注册
  ✅ 文章列表（分页）
  ✅ 文章详情 + 评论
  ✅ 写文章 / 编辑文章
  ✅ 404 页面

部署：
  ✅ Docker 容器化
  ✅ Docker Compose 多服务编排
  ✅ Nginx 反向代理
  ✅ PostgreSQL 数据库
```

### 技术亮点

```
后端：
  - FastAPI + SQLAlchemy ORM
  - JWT 认证（bcrypt 密码加密）
  - Pydantic 数据验证
  - 路由分模块（auth / posts / comments）
  - CRUD 分层架构
  - CORS 跨域配置
  - 自动 API 文档（Swagger UI）

前端：
  - Vue3 Composition API
  - Vue Router 路由管理 + 路由守卫
  - Pinia 状态管理
  - Axios 封装 + 拦截器
  - 响应式布局
  - 分页组件
```

### 学到的全栈技能

```
1. 数据库设计：用户-文章-评论的关系模型
2. API 设计：RESTful 规范 + JWT 认证
3. 前后端分离：Vue3 + FastAPI
4. 状态管理：Pinia + localStorage
5. 容器化部署：Docker + Docker Compose
6. 反向代理：Nginx 配置
7. 开发工作流：Vite 代理 → 开发 → Docker 部署
```

### 后续可扩展的方向

```
- 文章搜索（全文检索）
- 标签系统
- 文件上传（头像、图片）
- WebSocket 实时通知
- 富文本编辑器（Markdown）
- 国际化（i18n）
- 单元测试 + E2E 测试
- CI/CD 自动部署
```

祝你项目开发顺利！
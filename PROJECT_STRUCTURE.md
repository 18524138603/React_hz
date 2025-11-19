# 📂 项目结构

## 🎯 项目概述

完整的全栈 Portfolio 网站，包含前端（React）和后端（Node.js + Express + MongoDB）。

## 📁 目录结构

```
react_1/
├── 📄 START_HERE.md                     # 项目启动指南（从这里开始）
├── 📄 CONTACT_MANAGEMENT_QUICK_START.md # 消息管理功能快速指南
├── 📄 package.json                      # 根目录依赖（MongoDB 驱动）
│
├── 📂 web/                              # 前端项目
│   ├── 📄 README.md                     # 前端文档
│   ├── 📄 BACKEND_INTEGRATION.md        # 前后端对接说明
│   ├── 📄 package.json                  # 前端依赖
│   ├── 📄 vite.config.ts                # Vite 配置
│   ├── 📄 tailwind.config.js            # Tailwind CSS 配置
│   ├── 📄 tsconfig.json                 # TypeScript 配置
│   │
│   ├── 📂 src/
│   │   ├── 📄 main.tsx                  # 应用入口
│   │   ├── 📄 App.tsx                   # 根组件
│   │   │
│   │   ├── 📂 pages/                    # 页面组件
│   │   │   ├── Home.tsx                 # 首页
│   │   │   ├── Projects.tsx             # 项目列表
│   │   │   ├── Blog.tsx                 # 博客列表
│   │   │   ├── BlogDetail.tsx           # 博客详情
│   │   │   ├── Contact.tsx              # 联系页面
│   │   │   ├── Login.tsx                # 登录页面
│   │   │   ├── Register.tsx             # 注册页面
│   │   │   ├── NotFound.tsx             # 404 页面
│   │   │   └── 📂 admin/                # 管理后台
│   │   │       ├── AdminDashboard.tsx   # 管理后台首页
│   │   │       ├── ProjectManagement.tsx # 项目管理
│   │   │       ├── BlogManagement.tsx   # 博客管理
│   │   │       └── ContactManagement.tsx # 消息管理
│   │   │
│   │   ├── 📂 components/               # 通用组件
│   │   │   ├── Header.tsx               # 导航头
│   │   │   ├── Footer.tsx               # 页脚
│   │   │   ├── Loading.tsx              # 加载组件
│   │   │   ├── Error.tsx                # 错误组件
│   │   │   ├── Toast.tsx                # 提示组件
│   │   │   ├── Skeletons.tsx            # 骨架屏
│   │   │   ├── ProjectCard.tsx          # 项目卡片
│   │   │   ├── BlogPostCard.tsx         # 博客卡片
│   │   │   ├── ProtectedRoute.tsx       # 路由保护
│   │   │   └── 📂 admin/
│   │   │       ├── StatCard.tsx         # 统计卡片
│   │   │       ├── ProjectForm.tsx      # 项目表单
│   │   │       └── BlogForm.tsx         # 博客表单
│   │   │
│   │   ├── 📂 contexts/                 # React Context
│   │   │   └── AuthContext.tsx          # 认证上下文
│   │   │
│   │   ├── 📂 hooks/                    # 自定义 Hooks
│   │   │   └── useToast.ts              # Toast Hook
│   │   │
│   │   ├── 📂 services/                 # API 服务
│   │   │   ├── api.ts                   # Axios 实例
│   │   │   ├── authService.ts           # 认证服务
│   │   │   ├── projectService.ts        # 项目服务
│   │   │   ├── blogService.ts           # 博客服务
│   │   │   ├── contactService.ts        # 联系服务
│   │   │   └── mockData.ts              # Mock 数据
│   │   │
│   │   └── 📂 types/                    # TypeScript 类型
│   │       └── index.ts                 # 类型定义
│   │
│   └── 📂 dist/                         # 构建产物（npm run build）
│
└── 📂 server/                           # 后端项目
    ├── 📄 README.md                     # 后端文档（详细 API 说明）
    ├── 📄 API_DOCUMENTATION.md          # API 文档
    ├── 📄 DEPLOYMENT_GUIDE.md           # 部署指南
    ├── 📄 QUICK_START.md                # 快速开始
    ├── 📄 package.json                  # 后端依赖
    ├── 📄 server.js                     # 服务器入口
    ├── 📄 .env                          # 环境变量（需自行创建）
    ├── 📄 setup-env.ps1                 # 环境变量设置脚本
    ├── 📄 postman_collection.json       # Postman 接口集合
    │
    ├── 📂 config/                       # 配置
    │   └── db.js                        # MongoDB 连接
    │
    ├── 📂 models/                       # Mongoose 模型
    │   ├── User.js                      # 用户模型
    │   ├── Project.js                   # 项目模型
    │   ├── BlogPost.js                  # 博客模型
    │   ├── Comment.js                   # 评论模型
    │   └── Contact.js                   # 联系消息模型
    │
    ├── 📂 controllers/                  # 控制器
    │   ├── authController.js            # 认证控制器
    │   ├── projectController.js         # 项目控制器
    │   ├── blogController.js            # 博客控制器
    │   ├── commentController.js         # 评论控制器
    │   └── contactController.js         # 联系控制器
    │
    ├── 📂 routes/                       # 路由
    │   ├── authRoutes.js                # 认证路由
    │   ├── projectRoutes.js             # 项目路由
    │   ├── blogRoutes.js                # 博客路由
    │   └── contactRoutes.js             # 联系路由
    │
    ├── 📂 middleware/                   # 中间件
    │   ├── auth.js                      # 认证中间件
    │   ├── validate.js                  # 验证中间件
    │   └── errorHandler.js              # 错误处理
    │
    ├── 📂 utils/                        # 工具函数
    │   └── generateToken.js             # JWT 生成
    │
    └── 📂 scripts/                      # 脚本
        └── seed.js                      # 数据库种子数据
```

## 📚 核心文档

### 🚀 启动指南
- **`START_HERE.md`** - 从这里开始，项目总体启动指南
- **`server/QUICK_START.md`** - 后端快速开始
- **`web/BACKEND_INTEGRATION.md`** - 前后端对接说明

### 📖 功能文档
- **`CONTACT_MANAGEMENT_QUICK_START.md`** - 消息管理功能指南
- **`server/README.md`** - 后端完整文档（API、架构、使用）
- **`web/README.md`** - 前端完整文档（组件、路由、状态）

### 🔧 技术文档
- **`server/API_DOCUMENTATION.md`** - 详细的 API 接口文档
- **`server/DEPLOYMENT_GUIDE.md`** - 部署指南（Render、Railway 等）
- **`server/postman_collection.json`** - Postman 接口测试集合

## 🔑 关键文件说明

### 前端关键文件

| 文件 | 说明 |
|------|------|
| `web/src/main.tsx` | 应用入口，渲染根组件 |
| `web/src/App.tsx` | 根组件，配置路由 |
| `web/src/contexts/AuthContext.tsx` | 全局认证状态管理 |
| `web/src/services/api.ts` | Axios 实例，配置请求拦截器 |
| `web/vite.config.ts` | Vite 配置，代理设置 |
| `web/tailwind.config.js` | Tailwind CSS 自定义配置 |

### 后端关键文件

| 文件 | 说明 |
|------|------|
| `server/server.js` | 服务器入口，Express 应用配置 |
| `server/config/db.js` | MongoDB 数据库连接 |
| `server/.env` | 环境变量（需自行创建）|
| `server/middleware/auth.js` | JWT 认证中间件 |
| `server/scripts/seed.js` | 数据库初始化脚本 |

## 🛠️ 技术栈

### 前端
```
React 19 + TypeScript
├── Vite (构建工具)
├── React Router DOM (路由)
├── Axios (HTTP 客户端)
├── Tailwind CSS (样式)
└── Marked (Markdown 渲染)
```

### 后端
```
Node.js + Express + MongoDB
├── Mongoose (ODM)
├── JWT (身份验证)
├── bcryptjs (密码加密)
├── Express Validator (数据验证)
├── Helmet (安全头)
└── CORS (跨域处理)
```

## 📝 快速开始

### 1. 克隆/打开项目
```bash
cd react_1
```

### 2. 启动后端
```bash
cd server
npm install
npm run seed    # 初始化数据
npm run dev     # 启动开发服务器
```

### 3. 启动前端（新终端）
```bash
cd web
npm install
npm run dev
```

### 4. 访问应用
- 前端: http://localhost:5173
- 后端: http://localhost:3000

## 🔐 默认账号

**管理员**:
- 邮箱: `admin@example.com`
- 密码: `admin123`

**普通用户**:
- 邮箱: `user@example.com`
- 密码: `user123`

## 📊 功能模块

### 公共功能
- ✅ 首页（Hero + 项目展示 + 博客预览）
- ✅ 项目列表（分页、搜索、筛选）
- ✅ 博客列表（分页、搜索）
- ✅ 博客详情（Markdown 渲染、评论系统）
- ✅ 联系表单
- ✅ 用户登录/注册

### 管理后台（仅管理员）
- ✅ 数据统计概览
- ✅ 项目管理（CRUD）
- ✅ 博客管理（CRUD + Markdown 编辑器）
- ✅ 消息管理（查看、回复、删除）

### 技术特性
- ✅ JWT 身份验证
- ✅ 路由保护
- ✅ 响应式设计
- ✅ 骨架屏加载
- ✅ Toast 提示
- ✅ 表单验证
- ✅ 评论系统（增删改）
- ✅ MongoDB 持久化

## 📦 构建部署

### 前端构建
```bash
cd web
npm run build
# 产物在 dist/ 目录
```

### 后端部署
参考 `server/DEPLOYMENT_GUIDE.md` 部署到 Render、Railway 或其他平台。

## 🐛 故障排除

### 常见问题

**1. MongoDB 连接失败**
- 检查 `server/.env` 中的 `MONGO_URI`
- 确认 MongoDB Atlas IP 白名单

**2. CORS 错误**
- 检查后端 `server.js` 的 CORS 配置
- 确认前端请求 URL 正确

**3. 前端 404**
- 确认后端正在运行
- 检查 `web/src/services/api.ts` 的 `baseURL`

详细排查步骤请参考各文档的故障排除部分。

## 📞 获取帮助

- 查看 `START_HERE.md` - 项目总览
- 查看 `server/README.md` - 后端文档
- 查看 `web/README.md` - 前端文档
- 查看 `server/API_DOCUMENTATION.md` - API 详情

---

**项目版本**: v1.0.0  
**最后更新**: 2024-11-17


# 🚀 快速启动指南

## 立即开始

### 1️⃣ 启动后端（Terminal 1）

```powershell
cd server
npm run dev
```

**预期输出**:
```
✅ MongoDB Connected: cluster0.806ueaq.mongodb.net
📊 Database: portfolio
🚀 Server running on port 3000
```

---

### 2️⃣ 启动前端（Terminal 2）

```powershell
cd web
npm run dev
```

**预期输出**:
```
  VITE v7.x.x  ready in xxx ms
  ➜  Local:   http://localhost:5173/
```

---

### 3️⃣ 访问应用

打开浏览器访问：**http://localhost:5173**

---

### 4️⃣ 使用测试账号登录

**管理员账号**:
- 邮箱: `admin@example.com`
- 密码: `admin123`

**普通用户账号**:
- 邮箱: `user@example.com`
- 密码: `user123`

---

## ✨ 功能演示

### 公开功能（无需登录）
- 🏠 首页
- 📁 项目展示（3个示例项目）
- 📝 博客文章（2篇示例文章）
- 💬 查看评论
- 📧 联系表单

### 需要登录的功能
- 👤 个人资料
- 💬 添加评论
- 💬 编辑/删除自己的评论

### 管理员功能
- 📊 管理后台（/admin）
- ➕ 创建项目
- ✏️ 编辑项目
- 🗑️ 删除项目
- ➕ 创建博客（支持 Markdown）
- ✏️ 编辑博客
- 🗑️ 删除博客
- 📧 查看联系表单

---

## 🛠️ 常用命令

### 后端命令

```powershell
# 开发模式（自动重启）
cd server
npm run dev

# 生产模式
npm start

# 导入测试数据
npm run seed

# 测试数据库连接
npm run test-db

# 测试 API 接口
powershell -ExecutionPolicy Bypass -File test.ps1
```

### 前端命令

```powershell
# 开发模式
cd web
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview
```

---

## 🔧 快速排查问题

### 问题 1: 后端无法启动

**检查**:
1. 数据库连接是否正常
   ```powershell
   cd server
   npm run test-db
   ```

2. 端口 3000 是否被占用
   ```powershell
   netstat -ano | findstr :3000
   ```

**解决**:
```powershell
# 重新导入数据
cd server
npm run seed

# 重启服务
npm run dev
```

---

### 问题 2: 前端无法连接后端（CORS 错误）

**检查**:
1. 后端是否运行
   ```powershell
   curl http://localhost:3000
   ```

2. 环境变量是否正确
   - `server/.env`: `CLIENT_URL=http://localhost:5173`
   - `web/.env`: `VITE_API_BASE_URL=http://localhost:3000/api`

**解决**:
1. 重启后端服务器
2. 清除浏览器缓存（Ctrl+Shift+Delete）
3. 查看 `server/CORS_FIX.md` 获取详细指南

---

### 问题 3: 登录失败（401 错误）

**检查**:
1. 是否使用正确的账号密码
2. 数据库中是否有用户数据

**解决**:
```powershell
# 重新导入用户数据
cd server
npm run seed

# 验证用户数据
node check-users.js
```

---

### 问题 4: 前端页面空白

**检查**:
1. 浏览器控制台是否有错误（F12）
2. Network 标签是否有 404 错误

**解决**:
```powershell
# 重新安装依赖
cd web
pnpm install

# 重启开发服务器
pnpm run dev
```

---

## 📚 文档索引

### 后端文档
- 📖 `server/README.md` - 项目主文档
- 📡 `server/API_DOCUMENTATION.md` - API 详细文档
- 🚀 `server/DEPLOYMENT_GUIDE.md` - 部署指南
- 🔧 `server/CORS_FIX.md` - CORS 问题解决
- ⚡ `server/QUICK_START.md` - 快速开始
- 📊 `server/PROJECT_STRUCTURE.md` - 项目结构
- ✅ `server/TEST_API.md` - API 测试指南
- 📝 `server/TEST_RESULTS.md` - 测试结果
- 🎉 `server/FINAL_TEST_SUMMARY.md` - 最终测试总结

### 前端文档
- 📖 `web/README.md` - 前端项目文档
- 🔗 `web/BACKEND_INTEGRATION.md` - 前后端对接指南

---

## 🎯 测试清单

使用以下清单确保一切正常：

### 后端测试
- [ ] 服务器运行在 3000 端口
- [ ] 数据库连接成功
- [ ] 可以访问 http://localhost:3000
- [ ] API 返回正确的数据

### 前端测试
- [ ] 服务器运行在 5173 端口
- [ ] 可以访问 http://localhost:5173
- [ ] 首页正常显示
- [ ] 可以查看项目列表
- [ ] 可以查看博客列表

### 功能测试
- [ ] 可以正常登录
- [ ] 可以查看个人信息
- [ ] 可以添加评论
- [ ] 管理员可以访问后台
- [ ] 可以创建/编辑/删除项目
- [ ] 可以创建/编辑/删除博客

---

## 🌟 项目特点

### 前端技术栈
- ⚛️ React 19
- 🎨 Tailwind CSS
- 🛣️ React Router
- 📡 Axios
- 📝 Markdown 支持
- 🎭 骨架屏加载
- 🔔 Toast 通知
- 📱 响应式设计

### 后端技术栈
- 🟢 Node.js + Express
- 🍃 MongoDB + Mongoose
- 🔐 JWT 认证
- 🔒 bcrypt 密码加密
- 🛡️ Helmet 安全头
- 🚦 速率限制
- ✅ 输入验证

---

## 📊 数据库信息

### 数据统计
- 👥 用户: 2 个（1 管理员 + 1 普通用户）
- 📁 项目: 3 个
- 📝 博客: 2 篇
- 💬 评论: 2 条

### 测试数据
运行以下命令重新导入测试数据：

```powershell
cd server
npm run seed
```

---

## 🎉 开始使用

**准备就绪！现在你可以：**

1. ✅ 启动后端：`cd server && npm run dev`
2. ✅ 启动前端：`cd web && npm run dev`
3. ✅ 访问应用：http://localhost:5173
4. ✅ 登录测试：admin@example.com / admin123
5. ✅ 开始开发你的功能！

---

**祝开发愉快！🚀**

如有问题，请查看相关文档或检查浏览器控制台和服务器日志。



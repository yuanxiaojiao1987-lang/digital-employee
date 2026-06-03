# 数字员工平台 - 开发计划

## 1. 项目概述

| 项目信息 | 内容 |
|---------|------|
| 项目名称 | Digital Employee（数字员工平台）|
| 项目类型 | 日事清插件模块（独立前端 + 后端服务）|
| 核心功能 | 文档格式转换（第一期）|
| 技术栈 | React + TypeScript + Tailwind + Node.js (Express) |
| 部署方式 | 私有化部署（客户服务器）|

---

## 2. 开发阶段划分

### Phase 1：项目初始化与架构搭建

**目标**：搭建基础项目结构，实现前后端骨架

**时间预估**：3-4 天

#### 任务清单

| # | 任务 | 描述 | 工时 |
|---|------|------|------|
| 1.1 | 项目结构设计 | 前后端目录结构、模块划分 | 2h |
| 1.2 | 前端项目初始化 | React + TypeScript + Tailwind | 2h |
| 1.3 | 后端项目初始化 | Node.js + Express + TypeScript | 2h |
| 1.4 | 日志系统 | electron-log / winston 日志配置 | 2h |
| 1.5 | 配置文件设计 | Coze API 配置结构 | 2h |
| 1.6 | 开发规范 | ESLint + Prettier + Commitlint | 2h |
| 1.7 | 构建配置 | 前端 build 配置 + 后端打包 | 2h |

**交付物**：
- 前后端可运行的基础项目
- 配置文件结构
- 构建脚本

**关键文件**：
```
digital-employee/
├── frontend/                    # 前端
│   ├── src/
│   │   ├── components/         # 组件
│   │   ├── pages/              # 页面
│   │   ├── hooks/              # 自定义 Hooks
│   │   ├── services/           # API 调用
│   │   └── styles/             # 样式
│   └── package.json
│
├── backend/                     # 后端
│   ├── src/
│   │   ├── routes/             # 路由
│   │   ├── services/           # 业务逻辑
│   │   ├── utils/              # 工具函数
│   │   └── config/             # 配置
│   └── package.json
│
└── config/
    └── default.json            # 默认配置
```

---

### Phase 2：核心功能 - 文档上传

**目标**：实现文件上传组件，支持拖拽、点击、批量上传

**时间预估**：3-4 天

#### 任务清单

| # | 任务 | 描述 | 工时 |
|---|------|------|------|
| 2.1 | 文件上传组件 | 拖拽上传 + 点击上传 UI | 4h |
| 2.2 | 文件类型校验 | 前端校验文件扩展名 | 2h |
| 2.3 | 文件大小校验 | 前端校验文件大小（≤20MB）| 2h |
| 2.4 | 多文件管理 | 文件列表展示、移除、队列 | 4h |
| 2.5 | 文件预览 | 显示文件名、大小、类型图标 | 2h |
| 2.6 | 后端文件接收 | Express 接收文件接口 | 4h |
| 2.7 | 文件存储 | 临时文件存储 + 自动清理 | 2h |

**交付物**：
- 文件上传 UI（支持拖拽）
- 文件校验逻辑
- 后端文件接收接口

**关键文件**：
```
frontend/
├── src/components/
│   ├── FileUploader.tsx        # 文件上传组件
│   ├── FileList.tsx           # 文件列表组件
│   └── FileItem.tsx           # 单个文件项
backend/
├── src/routes/
│   └── upload.ts              # 文件上传路由
└── src/services/
    └── fileStorage.ts         # 文件存储服务
```

---

### Phase 3：核心功能 - 格式选择与转换

**目标**：实现格式选择 UI，调用 Coze API 完成文档转换

**时间预估**：5-7 天

#### 任务清单

| # | 任务 | 描述 | 工时 |
|---|------|------|------|
| 3.1 | 格式选择组件 | 格式按钮组 UI | 2h |
| 3.2 | 格式过滤逻辑 | 根据输入文件类型过滤可选格式 | 2h |
| 3.3 | Coze API 客户端 | 后端调用 Coze API 封装 | 6h |
| 3.4 | 文件 Base64 编码 | 文件转 Base64 用于传输 | 2h |
| 3.5 | 转换请求接口 | POST /api/convert | 4h |
| 3.6 | 进度推送 | 转换进度实时推送（SSE 或轮询）| 4h |
| 3.7 | 结果处理 | 转换成功/失败处理 | 4h |

**交付物**：
- 格式选择 UI（根据文件类型动态显示可选格式）
- Coze API 集成
- 转换进度展示
- 结果展示

**关键文件**：
```
frontend/
├── src/components/
│   ├── FormatSelector.tsx     # 格式选择器
│   └── ConvertProgress.tsx    # 转换进度组件
├── src/pages/
│   └── index.tsx             # 主页面
backend/
├── src/routes/
│   └── convert.ts             # 转换接口
├── src/services/
│   ├── cozeClient.ts          # Coze API 客户端
│   └── fileService.ts         # 文件处理服务
└── src/config/
    └── coze.ts                # Coze 配置
```

**Coze API 集成说明**：

```typescript
// 调用流程
1. 接收文件 + 目标格式
2. 文件转为 Base64
3. 组装 Coze API 请求：
   - endpoint: https://api.coze.cn/v1/chat
   - method: POST
   - headers: Authorization: Bearer {apiKey}
   - body: { bot_id, messages: [{ role: 'user', content: ... }] }
4. 轮询获取结果（chatCompletions + retrieve）
5. 返回转换后的文件内容
```

---

### Phase 4：结果下载

**目标**：实现转换结果展示和文件下载

**时间预估**：2-3 天

#### 任务清单

| # | 任务 | 描述 | 工时 |
|---|------|------|------|
| 4.1 | 结果展示组件 | 显示转换成功/失败状态 | 2h |
| 4.2 | 单个下载 | 下载单个转换后的文件 | 2h |
| 4.3 | 批量下载 | 打包为 ZIP 下载 | 4h |
| 4.4 | 下载接口 | GET /api/download/:id | 2h |
| 4.5 | 临时文件清理 | 24h 后自动清理已下载文件 | 2h |

**交付物**：
- 转换结果列表
- 单文件下载
- ZIP 批量下载

**关键文件**：
```
frontend/
├── src/components/
│   ├── ResultList.tsx          # 结果列表
│   └── ResultItem.tsx         # 单个结果项
backend/
├── src/routes/
│   └── download.ts            # 下载接口
└── src/services/
    └── fileCleaner.ts         # 文件清理服务
```

---

### Phase 5：异常处理与用户体验

**目标**：完善异常处理，提升用户体验

**时间预估**：2-3 天

#### 任务清单

| # | 任务 | 描述 | 工时 |
|---|------|------|------|
| 5.1 | 错误提示组件 | 统一错误展示样式 | 2h |
| 5.2 | 文件大小超限提示 | 超过 20MB 提示 | 1h |
| 5.3 | 格式不支持提示 | 不支持格式即时提示 | 1h |
| 5.4 | 网络错误处理 | 网络断开提示 + 重试 | 2h |
| 5.5 | 转换超时处理 | 超时提示 + 最多重试 2 次 | 2h |
| 5.6 | 空状态设计 | 无文件上传时的引导页 | 2h |

**交付物**：
- 完整的异常处理
- 用户友好的提示信息

---

### Phase 6：集成与测试

**目标**：日事清导航栏入口集成，全流程测试

**时间预估**：3-4 天

#### 任务清单

| # | 任务 | 描述 | 工时 |
|---|------|------|------|
| 6.1 | 日事清入口集成 | 导航栏添加"数字员工"入口 | 4h |
| 6.2 | 前后端联调 | API 接口联调 | 4h |
| 6.3 | 单元测试 | 核心函数测试 | 4h |
| 6.4 | E2E 测试 | 完整流程测试 | 4h |
| 6.5 | 性能测试 | 大文件处理测试 | 2h |
| 6.6 | 部署文档 | 部署手册、配置说明 | 2h |

**交付物**：
- 日事清导航栏入口
- 完整可用的数字员工平台
- 部署文档

---

## 3. 里程碑计划

| 里程碑 | 内容 | 目标 |
|--------|------|------|
| M1 | Phase 1 完成，项目骨架 | Day 4 |
| M2 | Phase 2 完成，文件上传 | Day 8 |
| M3 | Phase 3 完成，格式转换 | Day 15 |
| M4 | Phase 4 完成，下载功能 | Day 18 |
| M5 | Phase 5 完成，异常处理 | Day 21 |
| M6 | Phase 6 完成，集成测试 | Day 25 |
| **M7** | **正式发布 v1.0** | **Day 28** |

---

## 4. 技术架构

### 4.1 技术栈

| 层级 | 技术选型 | 说明 |
|------|----------|------|
| 前端框架 | React 18 | 日事清现有技术栈 |
| 语言 | TypeScript | 类型安全 |
| 样式 | Tailwind CSS | 原子化 CSS，与日事清一致 |
| UI 组件 | Ant Design | 企业级组件库 |
| 后端框架 | Express.js | 轻量 Node.js 框架 |
| 语言 | TypeScript | 与前端统一语言 |
| 日志 | Winston | 日志记录 |
| 配置文件 | dotenv + JSON | 环境变量 + 配置文件 |
| 构建 | Vite + tsc | 前端构建 + 后端编译 |

### 4.2 目录结构

```
digital-employee/
├── frontend/                    # 前端（最终嵌入日事清）
│   ├── src/
│   │   ├── components/
│   │   │   ├── FileUploader.tsx
│   │   │   ├── FileList.tsx
│   │   │   ├── FormatSelector.tsx
│   │   │   ├── ConvertProgress.tsx
│   │   │   ├── ResultList.tsx
│   │   │   └── ErrorToast.tsx
│   │   ├── pages/
│   │   │   └── index.tsx       # 主页面
│   │   ├── hooks/
│   │   │   └── useUpload.ts
│   │   ├── services/
│   │   │   └── api.ts          # API 调用
│   │   ├── styles/
│   │   │   └── index.css
│   │   └── App.tsx
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── tailwind.config.js
│
├── backend/                     # 后端服务
│   ├── src/
│   │   ├── index.ts            # 服务入口
│   │   ├── routes/
│   │   │   ├── upload.ts       # 文件上传
│   │   │   ├── convert.ts      # 转换请求
│   │   │   └── download.ts     # 文件下载
│   │   ├── services/
│   │   │   ├── cozeClient.ts   # Coze API
│   │   │   ├── fileService.ts  # 文件处理
│   │   │   └── fileCleaner.ts  # 文件清理
│   │   ├── middleware/
│   │   │   └── errorHandler.ts
│   │   └── types/
│   │       └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── config/
│   └── default.json            # 配置文件模板
│
└── docs/
    └── deployment.md           # 部署文档
```

---

## 5. API 接口设计

### 5.1 接口列表

| 方法 | 路径 | 描述 | 请求体 | 响应 |
|------|------|------|--------|------|
| POST | /api/upload | 上传文件 | FormData (file) | { fileId, name, size } |
| POST | /api/convert | 发起转换 | { fileId, targetFormat } | { taskId, status } |
| GET | /api/status/:taskId | 查询进度 | - | { status, progress, result? } |
| GET | /api/download/:fileId | 下载结果 | - | 文件流 |
| DELETE | /api/file/:fileId | 删除文件 | - | { success } |

### 5.2 接口详细设计

#### POST /api/upload

**请求**：
```
Content-Type: multipart/form-data
file: [文件二进制]
```

**响应**：
```json
{
  "success": true,
  "data": {
    "fileId": "uuid-xxx",
    "name": "报告.docx",
    "size": 1024000,
    "type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
  }
}
```

#### POST /api/convert

**请求**：
```json
{
  "fileId": "uuid-xxx",
  "targetFormat": "pdf"
}
```

**响应**：
```json
{
  "success": true,
  "data": {
    "taskId": "task-xxx",
    "status": "processing"
  }
}
```

#### GET /api/status/:taskId

**响应（处理中）**：
```json
{
  "success": true,
  "data": {
    "status": "processing",
    "progress": 45,
    "message": "正在转换..."
  }
}
```

**响应（成功）**：
```json
{
  "success": true,
  "data": {
    "status": "completed",
    "progress": 100,
    "result": {
      "fileId": "result-xxx",
      "downloadUrl": "/api/download/result-xxx"
    }
  }
}
```

**响应（失败）**：
```json
{
  "success": true,
  "data": {
    "status": "failed",
    "error": "Coze API 调用超时"
  }
}
```

---

## 6. 配置文件设计

### 6.1 Coze 配置 (config/coze.json)

```json
{
  "coze": {
    "endpoint": "https://api.coze.cn",
    "apiKey": "${COZE_API_KEY}",
    "botId": "${COZE_BOT_ID}"
  },
  "file": {
    "maxSize": 20971520,
    "maxBatch": 10,
    "tempDir": "./temp",
    "cleanAfterHours": 24
  },
  "convert": {
    "timeout": 60000,
    "retryTimes": 2
  },
  "server": {
    "port": 3001
  }
}
```

### 6.2 环境变量

```bash
# .env 文件（不提交到代码仓库）
COZE_API_KEY=your_api_key_here
COZE_BOT_ID=your_bot_id_here
PORT=3001
NODE_ENV=production
```

---

## 7. 测试计划

### 7.1 测试用例

| 优先级 | 用例 | 测试内容 |
|--------|------|----------|
| P0 | 文件上传 | 拖拽上传、点击上传、大文件拒绝 |
| P0 | 格式转换 | Word→PDF、PDF→Word、Excel→CSV |
| P0 | 结果下载 | 单文件下载、批量下载 |
| P1 | 异常处理 | 网络断开、超时、API 失败 |
| P2 | UI 交互 | 加载状态、错误提示、空状态 |

### 7.2 兼容性测试

| 环境 | 测试内容 |
|------|----------|
| Chrome 90+ | 主要测试浏览器 |
| Edge 90+ | 兼容模式 |
| 日事清集成 | 导航栏入口跳转 |

---

## 8. 风险与应对

| 风险 | 影响 | 应对 |
|------|------|------|
| Coze API 不稳定 | 转换失败 | 增加重试机制，给用户友好提示 |
| 大文件处理慢 | 超时 | 增加超时时间，优化处理逻辑 |
| 文件安全 | 文档泄露 | 转换后立即清理，不留存储 |
| 日事清集成复杂度 | 入口无法实现 | 提前和文书确认集成方案 |

---

## 9. 资源估算

### 9.1 工时估算

| Phase | 工时 |
|-------|------|
| Phase 1 | 16h |
| Phase 2 | 20h |
| Phase 3 | 30h |
| Phase 4 | 12h |
| Phase 5 | 10h |
| Phase 6 | 20h |
| **总计** | **~108h** |

### 9.2 角色分工

| 角色 | 负责 |
|------|------|
| 前端开发 | Phase 1-6 前端部分 |
| 后端开发 | Phase 1-6 后端 + Coze API 集成 |
| 测试 | Phase 6 测试 |

### 9.3 按单人估算

**按 1 人全职开发**：约 3 周（21 天）

**按 2 人并行**：
- 前端：108h × 50% = 54h ≈ 7 天
- 后端：108h × 50% = 54h ≈ 7 天
- 合计约 **7-10 天**（取决于交接效率）

---

## 10. 后续规划（供记录）

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 会话存档 | P2 | 保存对话记录 |
| 多 Bot 管理 | P2 | 支持切换不同 Bot |
| 使用统计 | P3 | 调用次数、耗时统计 |
| 与日事清联动 | P1 | 任务、项目数据互通 |

---

*文档版本：v1.0*  
*创建日期：2026-05-13*  
*最后更新：2026-05-13*
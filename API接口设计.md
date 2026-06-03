# 数字员工平台 - API 接口设计

## 1. 概述

### 1.1 基本信息

| 项目 | 内容 |
|------|------|
| 服务类型 | RESTful API |
| 基础路径 | `/api/digital-employee` |
| 数据格式 | JSON |
| 认证方式 | 日事清 Session 认证 |
| 部署方式 | 私有化部署 |

### 1.2 错误响应格式

```json
{
  "code": 400,
  "message": "错误描述",
  "data": null
}
```

### 1.3 分页响应格式

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

---

## 2. 数字员工管理

### 2.1 获取数字员工列表

**接口**：`GET /api/digital-employee/bots`

**Query 参数**：
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | string | 否 | `team` / `my`，默认返回所有可见 |
| keyword | string | 否 | 搜索关键词（匹配名称/描述）|
| page | int | 否 | 页码，默认 1 |
| pageSize | int | 否 | 每页数量，默认 20 |

**响应**：
```json
{
  "code": 200,
  "data": {
    "list": [
      {
        "id": "uuid-xxx",
        "name": "文档转换助手",
        "avatar": "📄",
        "description": "Word/PDF/Excel 格式互转",
        "type": "team",
        "creator": {
          "id": "user-001",
          "name": "巨石"
        },
        "status": "online",
        "cozeConfig": {
          "endpoint": "https://api.coze.cn",
          "botId": "7381234567890"
        },
        "createdAt": "2026-05-10T10:00:00Z"
      }
    ],
    "total": 3
  }
}
```

---

### 2.2 获取数字员工详情

**接口**：`GET /api/digital-employee/bots/{id}`

**响应**：
```json
{
  "code": 200,
  "data": {
    "id": "uuid-xxx",
    "name": "文档转换助手",
    "avatar": "📄",
    "description": "Word/PDF/Excel 格式互转",
    "type": "team",
    "creator": {
      "id": "user-001",
      "name": "巨石"
    },
    "status": "online",
    "cozeConfig": {
      "endpoint": "https://api.coze.cn",
      "botId": "7381234567890",
      "connectionStatus": "connected",
      "lastCheckAt": "2026-05-13T10:00:00Z"
    },
    "usageGuide": "支持 Word→PDF/Markdown、PDF→Word 等格式互转...",
    "createdAt": "2026-05-10T10:00:00Z",
    "updatedAt": "2026-05-13T10:00:00Z"
  }
}
```

---

### 2.3 创建数字员工

**接口**：`POST /api/digital-employee/bots`

**请求体**：
```json
{
  "name": "文档转换助手",
  "avatar": "📄",
  "description": "Word/PDF/Excel 格式互转",
  "shareScope": "team",
  "cozeConfig": {
    "endpoint": "https://api.coze.cn",
    "apiKey": "sk-ant-xxxxxx",
    "botId": "7381234567890"
  }
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 是 | 数字员工名称，最大 50 字符 |
| avatar | string | 否 | 头像 emoji 或图片 URL |
| description | string | 否 | 描述，最大 200 字符 |
| shareScope | string | 否 | `team` / `private`，默认 `team` |
| cozeConfig.endpoint | string | 是 | API 地址 |
| cozeConfig.apiKey | string | 是 | API Key（加密存储）|
| cozeConfig.botId | string | 是 | Bot ID |

**响应**：
```json
{
  "code": 200,
  "data": {
    "id": "uuid-new",
    "name": "文档转换助手",
    "status": "online"
  }
}
```

---

### 2.4 更新数字员工

**接口**：`PUT /api/digital-employee/bots/{id}`

**请求体**：
```json
{
  "name": "新名称",
  "avatar": "📝",
  "description": "新描述",
  "shareScope": "private"
}
```

---

### 2.5 删除数字员工

**接口**：`DELETE /api/digital-employee/bots/{id}`

**响应**：
```json
{
  "code": 200,
  "message": "删除成功"
}
```

---

### 2.6 测试 Coze 连接

**接口**：`POST /api/digital-employee/bots/{id}/test`

**响应**：
```json
{
  "code": 200,
  "data": {
    "success": true,
    "botName": "文档转换助手",
    "status": "online",
    "responseTime": 120
  }
}
```

或失败：
```json
{
  "code": 200,
  "data": {
    "success": false,
    "error": "认证失败，请检查 API Key"
  }
}
```

---

## 3. 文档转换

### 3.1 上传文件

**接口**：`POST /api/digital-employee/upload`

**请求**：
```
Content-Type: multipart/form-data
botId: uuid-xxx
file: [文件二进制]
```

**限制**：
- 单文件 ≤ 20MB
- 支持格式：.doc, .docx, .pdf, .xlsx, .xls, .pptx, .ppt, .txt, .md

**响应**：
```json
{
  "code": 200,
  "data": {
    "fileId": "file-uuid-xxx",
    "fileName": "项目需求文档.docx",
    "fileSize": 2419200,
    "fileType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
  }
}
```

---

### 3.2 发起转换

**接口**：`POST /api/digital-employee/convert`

**请求体**：
```json
{
  "botId": "uuid-xxx",
  "fileId": "file-uuid-xxx",
  "targetFormat": "markdown"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| botId | string | 是 | 数字员工 ID |
| fileId | string | 是 | 文件 ID |
| targetFormat | string | 是 | 目标格式 |

**targetFormat 可选值**：
| 值 | 说明 |
|------|------|
| pdf | PDF |
| markdown | Markdown |
| word | Word (.docx) |
| html | HTML |
| csv | CSV（仅 Excel）|
| text | 纯文本 |

**响应**：
```json
{
  "code": 200,
  "data": {
    "taskId": "task-uuid-xxx",
    "status": "processing"
  }
}
```

---

### 3.3 查询转换状态

**接口**：`GET /api/digital-employee/tasks/{taskId}`

**响应（处理中）**：
```json
{
  "code": 200,
  "data": {
    "taskId": "task-uuid-xxx",
    "status": "processing",
    "progress": 45,
    "message": "正在转换..."
  }
}
```

**响应（成功）**：
```json
{
  "code": 200,
  "data": {
    "taskId": "task-uuid-xxx",
    "status": "completed",
    "progress": 100,
    "result": {
      "fileId": "result-uuid-xxx",
      "fileName": "项目需求文档.md",
      "downloadUrl": "/api/digital-employee/download/result-uuid-xxx"
    }
  }
}
```

**响应（失败）**：
```json
{
  "code": 200,
  "data": {
    "taskId": "task-uuid-xxx",
    "status": "failed",
    "error": "Coze API 调用超时"
  }
}
```

---

### 3.4 下载转换结果

**接口**：`GET /api/digital-employee/download/{fileId}`

**响应**：文件流

---

### 3.5 批量下载

**接口**：`GET /api/digital-employee/download/batch`

**Query 参数**：
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| fileIds | string | 是 | 文件 ID，多个用逗号分隔 |

**响应**：ZIP 压缩包

---

## 4. 权限管理

### 4.1 获取管理员列表

**接口**：`GET /api/digital-employee/admins`

**响应**：
```json
{
  "code": 200,
  "data": {
    "list": [
      {
        "userId": "user-001",
        "name": "巨石",
        "isAdmin": true,
        "addedAt": "2026-05-01T10:00:00Z"
      },
      {
        "userId": "user-003",
        "name": "王五",
        "isAdmin": true,
        "addedAt": "2026-05-10T10:00:00Z"
      }
    ]
  }
}
```

---

### 4.2 设置管理员

**接口**：`POST /api/digital-employee/admins`

**请求体**：
```json
{
  "userId": "user-003",
  "isAdmin": true
}
```

**响应**：
```json
{
  "code": 200,
  "message": "设置成功"
}
```

---

### 4.3 移除管理员

**接口**：`DELETE /api/digital-employee/admins/{userId}`

**响应**：
```json
{
  "code": 200,
  "message": "移除成功"
}
```

---

## 5. 数据库表设计

### 5.1 数字员工表

```sql
CREATE TABLE digital_employee_bots (
  id VARCHAR(36) PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  avatar VARCHAR(255),
  description VARCHAR(200),
  share_scope ENUM('team', 'private') DEFAULT 'team',
  creator_id VARCHAR(36) NOT NULL,
  status ENUM('online', 'offline') DEFAULT 'offline',
  coze_endpoint VARCHAR(255) NOT NULL,
  coze_api_key_encrypted TEXT NOT NULL,
  coze_bot_id VARCHAR(50) NOT NULL,
  coze_connection_status ENUM('connected', 'disconnected') DEFAULT 'disconnected',
  coze_last_check_at DATETIME,
  usage_guide TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_creator (creator_id),
  INDEX idx_share_scope (share_scope)
);
```

### 5.2 管理员表

```sql
CREATE TABLE digital_employee_admins (
  id VARCHAR(36) PRIMARY KEY,
  user_id VARCHAR(36) NOT NULL UNIQUE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_user (user_id)
);
```

### 5.3 文件表

```sql
CREATE TABLE digital_employee_files (
  id VARCHAR(36) PRIMARY KEY,
  original_name VARCHAR(255) NOT NULL,
  stored_name VARCHAR(255) NOT NULL,
  file_size BIGINT NOT NULL,
  file_type VARCHAR(100) NOT NULL,
  target_format VARCHAR(20),
  bot_id VARCHAR(36),
  task_id VARCHAR(36),
  status ENUM('pending', 'processing', 'completed', 'failed') DEFAULT 'pending',
  result_file_id VARCHAR(36),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  expires_at DATETIME,
  INDEX idx_bot (bot_id),
  INDEX idx_task (task_id)
);
```

---

## 6. 状态码定义

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未登录或 Session 过期 |
| 403 | 无权限（普通员工尝试创建/配置）|
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |

---

## 7. 权限控制逻辑

### 7.1 角色说明

| 角色 | 说明 |
|------|------|
| 管理员 | 可创建/配置/删除自己的数字员工，可查看/使用团队数字员工 |
| 普通员工 | 只能查看/使用团队数字员工，不能创建/配置/删除 |

### 7.2 接口权限

| 接口 | 管理员 | 普通员工 |
|------|--------|----------|
| GET /bots (team) | ✅ | ✅ |
| GET /bots (my) | ✅ | ❌ |
| GET /bots/{id} | ✅ | ✅ |
| POST /bots | ✅ | ❌ |
| PUT /bots/{id} | ✅ (自己的) | ❌ |
| DELETE /bots/{id} | ✅ (自己的) | ❌ |
| POST /bots/{id}/test | ✅ (自己的) | ❌ |
| POST /convert | ✅ | ✅ |
| GET /admins | ✅ | ❌ |
| POST /admins | ✅ | ❌ |
| DELETE /admins/{id} | ✅ | ❌ |

---

*文档版本：v1.0*  
*创建日期：2026-05-13*  
*最后更新：2026-05-13*
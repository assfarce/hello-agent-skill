# Claude Code GUI API 规范

## API 概览

### Base URL

```
本地开发: http://localhost:8080/api
生产环境: https://claude-api.yourdomain.com/api
```

### 认证

所有 API 请求都需要在 Header 中携带 JWT Token：

```http
Authorization: Bearer <jwt_token>
```

### 响应格式

#### 成功响应

```json
{
  "success": true,
  "data": { ... },
  "timestamp": 1707494400000
}
```

#### 错误响应

```json
{
  "success": false,
  "error": {
    "code": "ERR_CODE",
    "message": "Human readable error message",
    "details": { ... }
  },
  "timestamp": 1707494400000
}
```

### HTTP 状态码

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 204 | 成功（无内容返回） |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 409 | 资源冲突 |
| 429 | 请求过于频繁 |
| 500 | 服务器错误 |
| 503 | 服务不可用 |

---

## REST API 端点

### 1. 认证相关

#### POST /api/auth/google

Google OAuth 登录

**Request:**
```json
{
  "idToken": "google_id_token"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user-uuid",
      "email": "user@gmail.com",
      "name": "User Name",
      "avatar": "https://..."
    },
    "accessToken": "jwt_token",
    "expiresIn": 2592000
  }
}
```

#### POST /api/auth/pairing/request

请求设备配对

**Request:**
```json
{
  "deviceInfo": {
    "deviceId": "device-uuid",
    "deviceName": "iPhone 15 Pro",
    "platform": "ios",
    "version": "1.0.0"
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "pairingCode": "ABC123",
    "expiresIn": 300,
    "qrCode": "data:image/png;base64,..."
  }
}
```

#### POST /api/auth/pairing/verify

验证配对码

**Request:**
```json
{
  "pairingCode": "ABC123",
  "deviceId": "device-uuid"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "accessToken": "jwt_token",
    "refreshToken": "refresh_token",
    "expiresIn": 2592000
  }
}
```

#### GET /api/auth/devices

获取已授权设备列表

**Response:**
```json
{
  "success": true,
  "data": {
    "devices": [
      {
        "id": "device-uuid",
        "name": "iPhone 15 Pro",
        "platform": "ios",
        "lastSeenAt": "2024-02-09T10:30:00Z",
        "pairedAt": "2024-02-01T15:20:00Z",
        "isCurrentDevice": true
      }
    ]
  }
}
```

#### DELETE /api/auth/devices/:deviceId

撤销设备授权

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "Device revoked successfully"
  }
}
```

---

### 2. 会话管理

#### GET /api/sessions

获取会话列表

**Query Parameters:**
- `page` (int, optional): 页码，默认 1
- `pageSize` (int, optional): 每页数量，默认 20
- `search` (string, optional): 搜索关键词
- `sortBy` (string, optional): 排序字段 (createdAt|updatedAt|usage)
- `order` (string, optional): 排序方向 (asc|desc)

**Response:**
```json
{
  "success": true,
  "data": {
    "sessions": [
      {
        "id": "session-uuid",
        "title": "重构用户认证模块",
        "status": "active|paused|completed",
        "createdAt": "2024-02-09T10:00:00Z",
        "updatedAt": "2024-02-09T10:30:00Z",
        "messageCount": 42,
        "tokenUsage": {
          "input": 12500,
          "output": 8300,
          "total": 20800
        },
        "model": "sonnet-4.5",
        "tags": ["refactoring", "auth"]
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 156,
      "totalPages": 8
    }
  }
}
```

#### GET /api/sessions/:sessionId

获取会话详情

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "session-uuid",
    "title": "重构用户认证模块",
    "status": "active",
    "createdAt": "2024-02-09T10:00:00Z",
    "updatedAt": "2024-02-09T10:30:00Z",
    "model": "sonnet-4.5",
    "context": {
      "size": 45678,
      "maxSize": 200000,
      "compressed": false
    },
    "messages": [
      {
        "id": "msg-uuid",
        "role": "user|assistant",
        "content": "帮我重构认证模块",
        "timestamp": "2024-02-09T10:00:00Z",
        "toolCalls": []
      }
    ],
    "tokenUsage": {
      "input": 12500,
      "output": 8300,
      "total": 20800,
      "cost": 0.52
    },
    "files": [
      {
        "path": "src/auth/auth.service.ts",
        "action": "modified",
        "diff": "..."
      }
    ]
  }
}
```

#### POST /api/sessions

创建新会话

**Request:**
```json
{
  "title": "新会话标题",
  "model": "sonnet-4.5",
  "systemPrompt": "You are a helpful assistant...",
  "tags": ["tag1", "tag2"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "session-uuid",
    "title": "新会话标题",
    "status": "active",
    "createdAt": "2024-02-09T11:00:00Z"
  }
}
```

#### PUT /api/sessions/:sessionId

更新会话

**Request:**
```json
{
  "title": "更新后的标题",
  "tags": ["new-tag"],
  "status": "paused"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "session-uuid",
    "title": "更新后的标题",
    "updatedAt": "2024-02-09T11:30:00Z"
  }
}
```

#### DELETE /api/sessions/:sessionId

删除会话

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "Session deleted successfully"
  }
}
```

#### POST /api/sessions/:sessionId/messages

发送消息到会话

**Request:**
```json
{
  "content": "帮我优化这个函数",
  "files": ["src/utils/helper.ts"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "messageId": "msg-uuid",
    "timestamp": "2024-02-09T11:30:00Z"
  }
}
```

*注意：实际的 AI 响应通过 WebSocket 实时推送*

---

### 3. Agent 管理

#### GET /api/agents

获取 Agent 列表

**Query Parameters:**
- `status` (string, optional): 过滤状态 (running|paused|completed|failed)
- `type` (string, optional): Agent 类型 (explore|plan|bash|general)

**Response:**
```json
{
  "success": true,
  "data": {
    "agents": [
      {
        "id": "agent-uuid",
        "type": "explore",
        "sessionId": "session-uuid",
        "status": "running",
        "startedAt": "2024-02-09T10:15:00Z",
        "progress": {
          "current": 5,
          "total": 10,
          "percentage": 50
        },
        "description": "Exploring codebase for authentication patterns"
      }
    ]
  }
}
```

#### GET /api/agents/:agentId

获取 Agent 详情

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "agent-uuid",
    "type": "explore",
    "sessionId": "session-uuid",
    "status": "running",
    "startedAt": "2024-02-09T10:15:00Z",
    "logs": [
      {
        "timestamp": "2024-02-09T10:15:05Z",
        "level": "info",
        "message": "Searching for files matching pattern **/*.ts"
      }
    ],
    "result": null,
    "canResume": false
  }
}
```

#### POST /api/agents/:agentId/resume

Resume 一个 Agent

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "agent-uuid",
    "status": "running",
    "resumedAt": "2024-02-09T11:00:00Z"
  }
}
```

#### POST /api/agents/:agentId/cancel

取消 Agent 执行

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "agent-uuid",
    "status": "cancelled",
    "cancelledAt": "2024-02-09T11:05:00Z"
  }
}
```

---

### 4. Skills 管理

#### GET /api/skills

获取 Skills 列表

**Query Parameters:**
- `status` (string, optional): 过滤状态 (installed|available)
- `category` (string, optional): 分类

**Response:**
```json
{
  "success": true,
  "data": {
    "skills": [
      {
        "id": "skill-commit",
        "name": "commit",
        "displayName": "Git Commit Helper",
        "version": "1.2.0",
        "latestVersion": "1.3.0",
        "status": "installed",
        "enabled": true,
        "hasUpdate": true,
        "description": "Helps create semantic git commits",
        "author": "Claude Code Team",
        "category": "git",
        "installedAt": "2024-01-15T10:00:00Z"
      }
    ]
  }
}
```

#### GET /api/skills/:skillId

获取 Skill 详情

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "skill-commit",
    "name": "commit",
    "displayName": "Git Commit Helper",
    "version": "1.2.0",
    "latestVersion": "1.3.0",
    "description": "Helps create semantic git commits",
    "author": "Claude Code Team",
    "repository": "https://github.com/...",
    "documentation": "# Usage\n...",
    "changelog": [
      {
        "version": "1.3.0",
        "date": "2024-02-01",
        "changes": ["Add support for conventional commits"]
      }
    ],
    "dependencies": [],
    "permissions": ["git"],
    "usage": {
      "command": "/commit",
      "description": "Create a semantic commit"
    }
  }
}
```

#### POST /api/skills/:skillId/install

安装 Skill

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "skill-commit",
    "status": "installed",
    "installedAt": "2024-02-09T11:00:00Z"
  }
}
```

#### POST /api/skills/:skillId/upgrade

升级 Skill

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "skill-commit",
    "oldVersion": "1.2.0",
    "newVersion": "1.3.0",
    "upgradedAt": "2024-02-09T11:05:00Z"
  }
}
```

#### POST /api/skills/upgrade-all

批量升级所有 Skills

**Response:**
```json
{
  "success": true,
  "data": {
    "upgraded": [
      {
        "id": "skill-commit",
        "oldVersion": "1.2.0",
        "newVersion": "1.3.0"
      }
    ],
    "failed": [],
    "total": 1,
    "upgradedAt": "2024-02-09T11:10:00Z"
  }
}
```

#### PUT /api/skills/:skillId/toggle

启用/禁用 Skill

**Request:**
```json
{
  "enabled": false
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "skill-commit",
    "enabled": false
  }
}
```

#### DELETE /api/skills/:skillId

卸载 Skill

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "Skill uninstalled successfully"
  }
}
```

---

### 5. Hooks 管理

#### GET /api/hooks

获取 Hooks 列表

**Response:**
```json
{
  "success": true,
  "data": {
    "hooks": [
      {
        "id": "hook-uuid",
        "name": "user-prompt-submit",
        "type": "user-prompt-submit-hook",
        "enabled": true,
        "script": "#!/bin/bash\necho 'Hook executed'",
        "lastExecutedAt": "2024-02-09T10:30:00Z",
        "executionCount": 42
      }
    ]
  }
}
```

#### GET /api/hooks/:hookId

获取 Hook 详情

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "hook-uuid",
    "name": "user-prompt-submit",
    "type": "user-prompt-submit-hook",
    "enabled": true,
    "script": "#!/bin/bash\necho 'Hook executed'",
    "description": "Runs before submitting user prompt",
    "logs": [
      {
        "timestamp": "2024-02-09T10:30:00Z",
        "output": "Hook executed\n",
        "exitCode": 0,
        "duration": 125
      }
    ]
  }
}
```

#### POST /api/hooks

创建 Hook

**Request:**
```json
{
  "name": "my-custom-hook",
  "type": "user-prompt-submit-hook",
  "script": "#!/bin/bash\necho 'Custom hook'",
  "enabled": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "hook-uuid",
    "name": "my-custom-hook",
    "createdAt": "2024-02-09T11:00:00Z"
  }
}
```

#### PUT /api/hooks/:hookId

更新 Hook

**Request:**
```json
{
  "script": "#!/bin/bash\necho 'Updated hook'",
  "enabled": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "hook-uuid",
    "updatedAt": "2024-02-09T11:05:00Z"
  }
}
```

#### DELETE /api/hooks/:hookId

删除 Hook

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "Hook deleted successfully"
  }
}
```

---

### 6. MCP Servers 管理

#### GET /api/mcp/servers

获取 MCP Servers 列表

**Response:**
```json
{
  "success": true,
  "data": {
    "servers": [
      {
        "id": "mcp-github",
        "name": "GitHub MCP Server",
        "version": "3.0.0",
        "status": "running|stopped|error",
        "url": "http://localhost:3001",
        "uptime": 3600,
        "requestCount": 156,
        "lastHealthCheck": "2024-02-09T10:30:00Z"
      }
    ]
  }
}
```

#### GET /api/mcp/servers/:serverId

获取 MCP Server 详情

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "mcp-github",
    "name": "GitHub MCP Server",
    "version": "3.0.0",
    "status": "running",
    "config": {
      "port": 3001,
      "apiKey": "***hidden***",
      "features": ["repos", "issues", "prs"]
    },
    "health": {
      "status": "healthy",
      "latency": 45,
      "lastCheck": "2024-02-09T10:30:00Z"
    },
    "logs": []
  }
}
```

#### POST /api/mcp/servers/:serverId/start

启动 MCP Server

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "mcp-github",
    "status": "running",
    "startedAt": "2024-02-09T11:00:00Z"
  }
}
```

#### POST /api/mcp/servers/:serverId/stop

停止 MCP Server

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "mcp-github",
    "status": "stopped",
    "stoppedAt": "2024-02-09T11:05:00Z"
  }
}
```

#### POST /api/mcp/servers/:serverId/restart

重启 MCP Server

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "mcp-github",
    "status": "running",
    "restartedAt": "2024-02-09T11:10:00Z"
  }
}
```

---

### 7. 使用统计

#### GET /api/usage

获取使用统计

**Query Parameters:**
- `period` (string, required): 统计周期 (day|week|month|year|all)
- `startDate` (string, optional): 开始日期 (ISO 8601)
- `endDate` (string, optional): 结束日期 (ISO 8601)

**Response:**
```json
{
  "success": true,
  "data": {
    "period": "month",
    "startDate": "2024-02-01T00:00:00Z",
    "endDate": "2024-02-29T23:59:59Z",
    "summary": {
      "totalSessions": 156,
      "totalMessages": 3420,
      "totalTokens": {
        "input": 1250000,
        "output": 830000,
        "total": 2080000
      },
      "estimatedCost": {
        "currency": "USD",
        "amount": 52.80
      },
      "modelBreakdown": {
        "sonnet-4.5": {
          "tokens": 1500000,
          "cost": 30.00
        },
        "opus-4.6": {
          "tokens": 580000,
          "cost": 22.80
        }
      }
    },
    "timeline": [
      {
        "date": "2024-02-01",
        "tokens": 68000,
        "cost": 1.70,
        "sessions": 5
      }
    ]
  }
}
```

#### GET /api/usage/context

获取当前上下文使用情况

**Response:**
```json
{
  "success": true,
  "data": {
    "activeSessions": [
      {
        "sessionId": "session-uuid",
        "title": "重构认证模块",
        "contextSize": 45678,
        "maxContextSize": 200000,
        "utilization": 22.8,
        "compressed": false
      }
    ],
    "totalContextSize": 125678,
    "averageContextSize": 41892
  }
}
```

---

### 8. 文件操作（代理）

#### POST /api/files/read

读取文件

**Request:**
```json
{
  "path": "/projects/my-app/src/main.ts",
  "encoding": "utf-8"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "path": "/projects/my-app/src/main.ts",
    "content": "import { ... }",
    "size": 2048,
    "mtime": "2024-02-09T10:00:00Z"
  }
}
```

#### POST /api/files/write

写入文件

**Request:**
```json
{
  "path": "/projects/my-app/src/new-file.ts",
  "content": "export const greeting = 'Hello';",
  "encoding": "utf-8"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "path": "/projects/my-app/src/new-file.ts",
    "size": 35,
    "created": true
  }
}
```

#### GET /api/files/tree

获取文件树

**Query Parameters:**
- `path` (string, required): 根路径
- `depth` (int, optional): 深度限制，默认 3

**Response:**
```json
{
  "success": true,
  "data": {
    "path": "/projects/my-app",
    "tree": [
      {
        "name": "src",
        "type": "directory",
        "children": [
          {
            "name": "main.ts",
            "type": "file",
            "size": 2048,
            "mtime": "2024-02-09T10:00:00Z"
          }
        ]
      }
    ]
  }
}
```

---

### 9. Git 操作

#### GET /api/git/status

获取 Git 状态

**Query Parameters:**
- `path` (string, required): 仓库路径

**Response:**
```json
{
  "success": true,
  "data": {
    "path": "/projects/my-app",
    "branch": "main",
    "ahead": 2,
    "behind": 0,
    "staged": ["src/main.ts"],
    "modified": ["src/utils.ts"],
    "untracked": ["new-file.ts"]
  }
}
```

#### GET /api/git/worktrees

获取 Worktree 列表

**Query Parameters:**
- `path` (string, required): 仓库路径

**Response:**
```json
{
  "success": true,
  "data": {
    "worktrees": [
      {
        "path": "/projects/my-app",
        "branch": "main",
        "isMain": true
      },
      {
        "path": "/projects/my-app-feature",
        "branch": "feature/new-ui",
        "isMain": false
      }
    ]
  }
}
```

#### POST /api/git/worktree/create

创建 Worktree

**Request:**
```json
{
  "repoPath": "/projects/my-app",
  "branch": "feature/test",
  "path": "/projects/my-app-test"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "path": "/projects/my-app-test",
    "branch": "feature/test",
    "createdAt": "2024-02-09T11:00:00Z"
  }
}
```

---

### 10. 系统配置

#### GET /api/config

获取系统配置

**Response:**
```json
{
  "success": true,
  "data": {
    "version": "1.0.0",
    "claudeVersion": "0.5.2",
    "models": ["sonnet-4.5", "opus-4.6", "haiku-4.5"],
    "defaultModel": "sonnet-4.5",
    "fastModeEnabled": false,
    "features": {
      "skills": true,
      "mcp": true,
      "git": true
    }
  }
}
```

#### PUT /api/config

更新系统配置

**Request:**
```json
{
  "defaultModel": "opus-4.6",
  "fastModeEnabled": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "defaultModel": "opus-4.6",
    "fastModeEnabled": true,
    "updatedAt": "2024-02-09T11:00:00Z"
  }
}
```

---

## WebSocket API

### 连接

```
wss://claude.yourdomain.com/ws
```

**认证：**
```
Query Parameter: ?token=<jwt_token>
或
Header: Authorization: Bearer <jwt_token>
```

### 消息格式

#### Client → Server

**通用格式：**
```json
{
  "type": "message_type",
  "requestId": "unique-request-id",
  "payload": { ... }
}
```

#### Server → Client

**通用格式：**
```json
{
  "type": "message_type",
  "requestId": "unique-request-id",  // 如果是响应
  "payload": { ... },
  "timestamp": 1707494400000
}
```

---

### 消息类型

#### 1. 心跳

**Client → Server:**
```json
{
  "type": "ping"
}
```

**Server → Client:**
```json
{
  "type": "pong",
  "timestamp": 1707494400000
}
```

#### 2. 发送聊天消息

**Client → Server:**
```json
{
  "type": "chat",
  "requestId": "req-123",
  "payload": {
    "sessionId": "session-uuid",
    "message": "帮我优化这个函数",
    "files": ["src/utils.ts"]
  }
}
```

**Server → Client (确认):**
```json
{
  "type": "chat_ack",
  "requestId": "req-123",
  "payload": {
    "messageId": "msg-uuid"
  }
}
```

**Server → Client (AI 响应):**
```json
{
  "type": "assistant_message",
  "payload": {
    "sessionId": "session-uuid",
    "messageId": "msg-uuid",
    "content": "让我帮你分析...",
    "delta": "一段文字",  // streaming 时使用
    "done": false
  }
}
```

#### 3. 工具调用通知

**Server → Client:**
```json
{
  "type": "tool_call",
  "payload": {
    "sessionId": "session-uuid",
    "toolName": "Read",
    "toolId": "tool-uuid",
    "status": "executing|completed|failed",
    "args": {
      "file_path": "src/main.ts"
    },
    "result": "文件内容..."  // completed 时
  }
}
```

#### 4. Agent 事件

**Server → Client (Agent 启动):**
```json
{
  "type": "agent_started",
  "payload": {
    "agentId": "agent-uuid",
    "sessionId": "session-uuid",
    "agentType": "explore",
    "description": "Exploring codebase..."
  }
}
```

**Server → Client (Agent 进度):**
```json
{
  "type": "agent_progress",
  "payload": {
    "agentId": "agent-uuid",
    "progress": {
      "current": 5,
      "total": 10,
      "percentage": 50
    },
    "message": "Processing file 5 of 10..."
  }
}
```

**Server → Client (Agent 完成):**
```json
{
  "type": "agent_completed",
  "payload": {
    "agentId": "agent-uuid",
    "result": { ... },
    "canResume": true
  }
}
```

#### 5. 使用统计更新

**Server → Client:**
```json
{
  "type": "usage_update",
  "payload": {
    "sessionId": "session-uuid",
    "deltaTokens": {
      "input": 125,
      "output": 83
    },
    "totalTokens": {
      "input": 12625,
      "output": 8383
    }
  }
}
```

#### 6. 文件变更通知

**Server → Client:**
```json
{
  "type": "file_changed",
  "payload": {
    "sessionId": "session-uuid",
    "action": "created|modified|deleted",
    "path": "src/new-file.ts",
    "diff": "..."  // modified 时
  }
}
```

#### 7. Skill 升级进度

**Server → Client:**
```json
{
  "type": "skill_upgrade_progress",
  "payload": {
    "skillId": "skill-commit",
    "status": "downloading|installing|completed|failed",
    "progress": 75,
    "message": "Installing dependencies..."
  }
}
```

#### 8. 订阅/取消订阅

**Client → Server (订阅会话):**
```json
{
  "type": "subscribe",
  "payload": {
    "channel": "session",
    "sessionId": "session-uuid"
  }
}
```

**Client → Server (订阅 Agent):**
```json
{
  "type": "subscribe",
  "payload": {
    "channel": "agent",
    "agentId": "agent-uuid"
  }
}
```

**Client → Server (取消订阅):**
```json
{
  "type": "unsubscribe",
  "payload": {
    "channel": "session",
    "sessionId": "session-uuid"
  }
}
```

---

## 错误码

| 错误码 | HTTP 状态 | 说明 |
|--------|-----------|------|
| ERR_UNAUTHORIZED | 401 | 未认证或 Token 无效 |
| ERR_FORBIDDEN | 403 | 无权限访问 |
| ERR_NOT_FOUND | 404 | 资源不存在 |
| ERR_CONFLICT | 409 | 资源冲突（如重复创建） |
| ERR_VALIDATION | 400 | 请求参数验证失败 |
| ERR_RATE_LIMIT | 429 | 请求过于频繁 |
| ERR_CLAUDE_CLI | 500 | Claude CLI 执行错误 |
| ERR_FILE_SYSTEM | 500 | 文件系统操作错误 |
| ERR_GIT | 500 | Git 操作错误 |
| ERR_INTERNAL | 500 | 内部服务器错误 |

---

## Rate Limiting

### 限制规则

| 端点类型 | 限制 |
|---------|------|
| 认证相关 | 10 请求/分钟 |
| 读操作（GET） | 100 请求/分钟 |
| 写操作（POST/PUT/DELETE） | 30 请求/分钟 |
| 文件操作 | 20 请求/分钟 |
| WebSocket 消息 | 60 消息/分钟 |

### 响应 Header

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1707494460
```

### 超限响应

```json
{
  "success": false,
  "error": {
    "code": "ERR_RATE_LIMIT",
    "message": "Rate limit exceeded. Try again in 30 seconds.",
    "details": {
      "retryAfter": 30,
      "limit": 100,
      "reset": 1707494460
    }
  }
}
```

---

## API 版本控制

### 版本策略

- URL 路径版本控制：`/api/v1/sessions`
- 当前版本：v1
- 向后兼容：旧版本至少支持 6 个月

### 弃用通知

**Response Header:**
```http
X-API-Deprecated: true
X-API-Sunset: 2024-08-09T00:00:00Z
X-API-Deprecation-Info: https://docs.example.com/api/deprecation/v1
```

---

## 总结

这份 API 规范提供了：

✅ **完整的 REST API** - CRUD 操作全覆盖
✅ **实时 WebSocket API** - 实时推送和双向通信
✅ **清晰的错误处理** - 统一的错误码和格式
✅ **安全认证** - JWT Token + 设备管理
✅ **Rate Limiting** - 防止滥用
✅ **版本控制** - 向后兼容支持

下一步可以基于这个 API 规范进行前后端开发。

# Claude Code GUI 数据库设计

## 数据库选型

### 主数据库：SQLite

**理由：**
- ✅ 轻量级，无需单独服务器
- ✅ 适合单用户本地部署
- ✅ 性能足够（本地 I/O）
- ✅ 零配置，易于备份
- ✅ 支持事务和并发
- ✅ 未来可迁移到 PostgreSQL

### 缓存：Redis（可选）

**用途：**
- WebSocket 连接状态
- 配对码临时存储
- Session 锁
- Rate limiting 计数器

---

## Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = "file:./claude-code.db"
}

// ============ 用户和认证 ============

model User {
  id            String    @id @default(uuid())
  email         String    @unique
  name          String?
  avatar        String?
  provider      String    // "google" | "apple" | "email"
  providerId    String    // OAuth provider user ID
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  devices       Device[]
  sessions      Session[]
  checkpoints   Checkpoint[]

  @@index([email])
  @@index([providerId])
}

model Device {
  id            String    @id // Client-generated UUID
  userId        String
  name          String    // "iPhone 15 Pro"
  platform      String    // "ios" | "macos" | "web"
  version       String    // App version
  lastSeenAt    DateTime  @default(now())
  pairedAt      DateTime  @default(now())
  createdAt     DateTime  @default(now())

  // Relations
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  auditLogs     AuditLog[]

  @@index([userId])
  @@index([lastSeenAt])
}

// ============ 会话管理 ============

model Session {
  id            String    @id @default(uuid())
  userId        String
  title         String
  status        String    @default("active") // "active" | "paused" | "completed" | "archived"
  model         String    @default("sonnet-4.5") // "sonnet-4.5" | "opus-4.6" | "haiku-4.5"
  systemPrompt  String?   @db.Text
  tags          String?   // JSON array: ["tag1", "tag2"]

  // Token usage
  inputTokens   Int       @default(0)
  outputTokens  Int       @default(0)
  totalTokens   Int       @default(0)
  estimatedCost Float     @default(0.0)

  // Context
  contextSize   Int       @default(0)
  maxContextSize Int      @default(200000)
  compressed    Boolean   @default(false)

  // Metadata
  messageCount  Int       @default(0)
  startedAt     DateTime  @default(now())
  lastActiveAt  DateTime  @default(now())
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  messages      Message[]
  agents        Agent[]
  fileChanges   FileChange[]

  @@index([userId])
  @@index([status])
  @@index([lastActiveAt])
  @@index([createdAt])
}

model Message {
  id            String    @id @default(uuid())
  sessionId     String
  role          String    // "user" | "assistant" | "system"
  content       String    @db.Text

  // Token usage for this message
  inputTokens   Int       @default(0)
  outputTokens  Int       @default(0)

  // Metadata
  timestamp     DateTime  @default(now())
  toolCalls     String?   @db.Text // JSON array of tool calls
  attachments   String?   @db.Text // JSON array of file paths

  // Relations
  session       Session   @relation(fields: [sessionId], references: [id], onDelete: Cascade)

  @@index([sessionId])
  @@index([timestamp])
}

// ============ Agent 管理 ============

model Agent {
  id            String    @id @default(uuid())
  sessionId     String
  type          String    // "explore" | "plan" | "bash" | "general-purpose"
  status        String    @default("running") // "running" | "paused" | "completed" | "failed" | "cancelled"
  description   String?   @db.Text

  // Progress
  currentStep   Int       @default(0)
  totalSteps    Int       @default(0)

  // Result
  result        String?   @db.Text // JSON
  error         String?   @db.Text
  canResume     Boolean   @default(false)

  // Timestamps
  startedAt     DateTime  @default(now())
  completedAt   DateTime?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  session       Session   @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  logs          AgentLog[]

  @@index([sessionId])
  @@index([status])
  @@index([type])
  @@index([startedAt])
}

model AgentLog {
  id            String    @id @default(uuid())
  agentId       String
  level         String    // "info" | "warn" | "error" | "debug"
  message       String    @db.Text
  metadata      String?   @db.Text // JSON
  timestamp     DateTime  @default(now())

  // Relations
  agent         Agent     @relation(fields: [agentId], references: [id], onDelete: Cascade)

  @@index([agentId])
  @@index([timestamp])
}

// ============ Skills 管理 ============

model Skill {
  id            String    @id // e.g., "skill-commit"
  name          String    @unique // e.g., "commit"
  displayName   String    // e.g., "Git Commit Helper"
  version       String    // Installed version
  latestVersion String?   // Available latest version
  status        String    @default("installed") // "installed" | "disabled"
  enabled       Boolean   @default(true)

  // Metadata
  description   String?   @db.Text
  author        String?
  repository    String?
  category      String?

  // Tracking
  installedAt   DateTime  @default(now())
  lastUpgraded  DateTime?
  usageCount    Int       @default(0)
  lastUsedAt    DateTime?

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  @@index([name])
  @@index([status])
  @@index([category])
}

// ============ Hooks 管理 ============

model Hook {
  id            String    @id @default(uuid())
  name          String    @unique
  type          String    // "user-prompt-submit-hook" | "session-start-hook" | etc.
  enabled       Boolean   @default(true)
  script        String    @db.Text
  description   String?   @db.Text

  // Execution tracking
  executionCount Int      @default(0)
  lastExecutedAt DateTime?
  lastExitCode  Int?

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  logs          HookLog[]

  @@index([type])
  @@index([enabled])
}

model HookLog {
  id            String    @id @default(uuid())
  hookId        String
  output        String    @db.Text
  error         String?   @db.Text
  exitCode      Int
  duration      Int       // milliseconds
  timestamp     DateTime  @default(now())

  // Relations
  hook          Hook      @relation(fields: [hookId], references: [id], onDelete: Cascade)

  @@index([hookId])
  @@index([timestamp])
}

// ============ MCP Servers ============

model McpServer {
  id            String    @id // e.g., "mcp-github"
  name          String    @unique
  version       String
  status        String    @default("stopped") // "running" | "stopped" | "error"
  url           String    // e.g., "http://localhost:3001"
  config        String    @db.Text // JSON config

  // Health tracking
  uptime        Int       @default(0) // seconds
  requestCount  Int       @default(0)
  lastHealthCheck DateTime?
  lastHealthStatus String? // "healthy" | "unhealthy"
  latency       Int?      // milliseconds

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  logs          McpLog[]

  @@index([status])
}

model McpLog {
  id            String    @id @default(uuid())
  serverId      String
  level         String    // "info" | "warn" | "error"
  message       String    @db.Text
  metadata      String?   @db.Text // JSON
  timestamp     DateTime  @default(now())

  // Relations
  server        McpServer @relation(fields: [serverId], references: [id], onDelete: Cascade)

  @@index([serverId])
  @@index([timestamp])
}

// ============ 文件变更跟踪 ============

model FileChange {
  id            String    @id @default(uuid())
  sessionId     String
  action        String    // "created" | "modified" | "deleted"
  path          String
  diff          String?   @db.Text
  size          Int?
  timestamp     DateTime  @default(now())

  // Relations
  session       Session   @relation(fields: [sessionId], references: [id], onDelete: Cascade)

  @@index([sessionId])
  @@index([timestamp])
  @@index([path])
}

// ============ Git 集成 ============

model Checkpoint {
  id            String    @id @default(uuid())
  userId        String
  name          String
  description   String?   @db.Text
  repoPath      String
  branch        String
  commitHash    String

  // State snapshot
  sessionIds    String    @db.Text // JSON array
  workingDir    String?   @db.Text // JSON

  createdAt     DateTime  @default(now())

  // Relations
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([repoPath])
  @@index([createdAt])
}

// ============ 审计日志 ============

model AuditLog {
  id            String    @id @default(uuid())
  deviceId      String
  action        String    // "session.create" | "skill.upgrade" | "file.delete" | etc.
  resource      String    // Resource type
  resourceId    String?   // Resource ID
  details       String?   @db.Text // JSON
  ipAddress     String?
  userAgent     String?
  status        String    // "success" | "failed" | "denied"
  timestamp     DateTime  @default(now())

  // Relations
  device        Device    @relation(fields: [deviceId], references: [id], onDelete: Cascade)

  @@index([deviceId])
  @@index([action])
  @@index([timestamp])
  @@index([status])
}

// ============ 系统配置 ============

model SystemConfig {
  key           String    @id
  value         String    @db.Text // JSON
  description   String?
  updatedAt     DateTime  @updatedAt
  createdAt     DateTime  @default(now())
}
```

---

## 数据库迁移策略

### 1. Prisma Migrations

```bash
# 创建新迁移
npx prisma migrate dev --name init

# 应用迁移到生产
npx prisma migrate deploy

# 重置数据库（开发环境）
npx prisma migrate reset
```

### 2. 种子数据

```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  // 创建默认系统配置
  await prisma.systemConfig.upsert({
    where: { key: 'defaultModel' },
    update: {},
    create: {
      key: 'defaultModel',
      value: JSON.stringify('sonnet-4.5'),
      description: 'Default Claude model',
    },
  });

  await prisma.systemConfig.upsert({
    where: { key: 'fastModeEnabled' },
    update: {},
    create: {
      key: 'fastModeEnabled',
      value: JSON.stringify(false),
      description: 'Fast mode enabled',
    },
  });
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

---

## 查询示例

### 1. 获取用户的所有活跃会话

```typescript
const activeSessions = await prisma.session.findMany({
  where: {
    userId: 'user-uuid',
    status: 'active',
  },
  include: {
    messages: {
      orderBy: {
        timestamp: 'desc',
      },
      take: 1, // 只获取最后一条消息
    },
    agents: {
      where: {
        status: 'running',
      },
    },
  },
  orderBy: {
    lastActiveAt: 'desc',
  },
});
```

### 2. 获取会话的完整对话历史

```typescript
const sessionWithMessages = await prisma.session.findUnique({
  where: { id: 'session-uuid' },
  include: {
    messages: {
      orderBy: {
        timestamp: 'asc',
      },
    },
    user: {
      select: {
        email: true,
        name: true,
      },
    },
  },
});
```

### 3. 统计用户的 Token 使用

```typescript
const usage = await prisma.session.aggregate({
  where: {
    userId: 'user-uuid',
    createdAt: {
      gte: new Date('2024-02-01'),
      lte: new Date('2024-02-29'),
    },
  },
  _sum: {
    inputTokens: true,
    outputTokens: true,
    totalTokens: true,
    estimatedCost: true,
  },
  _count: {
    id: true,
  },
});
```

### 4. 查找需要升级的 Skills

```typescript
const skillsWithUpdates = await prisma.skill.findMany({
  where: {
    status: 'installed',
    enabled: true,
    NOT: {
      version: {
        equals: prisma.skill.fields.latestVersion,
      },
    },
  },
  orderBy: {
    usageCount: 'desc',
  },
});
```

### 5. 获取 Agent 执行日志

```typescript
const agentWithLogs = await prisma.agent.findUnique({
  where: { id: 'agent-uuid' },
  include: {
    logs: {
      orderBy: {
        timestamp: 'asc',
      },
    },
    session: {
      select: {
        title: true,
      },
    },
  },
});
```

### 6. 审计日志查询

```typescript
const auditLogs = await prisma.auditLog.findMany({
  where: {
    device: {
      userId: 'user-uuid',
    },
    action: {
      startsWith: 'file.',
    },
    timestamp: {
      gte: new Date(Date.now() - 24 * 60 * 60 * 1000), // 最近24小时
    },
  },
  include: {
    device: {
      select: {
        name: true,
        platform: true,
      },
    },
  },
  orderBy: {
    timestamp: 'desc',
  },
});
```

---

## 数据库优化

### 1. 索引优化

已在 schema 中定义的关键索引：
- 用户相关：`email`, `providerId`
- 会话查询：`userId`, `status`, `lastActiveAt`, `createdAt`
- Agent 查询：`sessionId`, `status`, `type`
- 时间序列：所有 `timestamp` 字段
- 审计日志：`deviceId`, `action`, `timestamp`

### 2. 定期清理策略

```typescript
// 清理旧日志（保留最近 30 天）
async function cleanupOldLogs() {
  const thirtyDaysAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);

  await prisma.agentLog.deleteMany({
    where: {
      timestamp: {
        lt: thirtyDaysAgo,
      },
    },
  });

  await prisma.hookLog.deleteMany({
    where: {
      timestamp: {
        lt: thirtyDaysAgo,
      },
    },
  });

  await prisma.mcpLog.deleteMany({
    where: {
      timestamp: {
        lt: thirtyDaysAgo,
      },
    },
  });
}

// 归档旧会话（超过 90 天未活跃）
async function archiveOldSessions() {
  const ninetyDaysAgo = new Date(Date.now() - 90 * 24 * 60 * 60 * 1000);

  await prisma.session.updateMany({
    where: {
      lastActiveAt: {
        lt: ninetyDaysAgo,
      },
      status: {
        not: 'archived',
      },
    },
    data: {
      status: 'archived',
    },
  });
}
```

### 3. 备份策略

```bash
#!/bin/bash
# backup-database.sh

BACKUP_DIR="/app/data/backups"
DB_PATH="/app/data/claude-code.db"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# 创建备份
sqlite3 $DB_PATH ".backup $BACKUP_DIR/claude-code_$TIMESTAMP.db"

# 压缩
gzip $BACKUP_DIR/claude-code_$TIMESTAMP.db

# 删除 30 天前的备份
find $BACKUP_DIR -name "*.db.gz" -mtime +30 -delete

echo "Backup completed: claude-code_$TIMESTAMP.db.gz"
```

---

## 数据迁移到 PostgreSQL（未来）

### 为什么要迁移？

- 多用户支持（如果需要）
- 更强的并发性能
- 更丰富的查询功能
- 更好的扩展性

### 迁移步骤

1. **修改 Prisma Schema**

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

2. **数据导出/导入**

```bash
# 从 SQLite 导出
sqlite3 claude-code.db .dump > dump.sql

# 使用 pgloader 迁移
pgloader sqlite://claude-code.db postgresql://user:password@localhost/claude-code
```

3. **验证数据一致性**

```typescript
// 验证记录数
const sqliteCount = await sqlitePrisma.session.count();
const pgCount = await pgPrisma.session.count();
assert(sqliteCount === pgCount);
```

---

## Redis 数据结构（缓存层）

### 1. 配对码存储

```redis
# Key: pairing:{code}
# Value: JSON
# TTL: 300 秒 (5分钟)

SET pairing:ABC123 '{"userId":"user-uuid","deviceInfo":{...},"timestamp":1707494400000}' EX 300
```

### 2. WebSocket 连接映射

```redis
# Key: ws:user:{userId}
# Value: Set of connection IDs
# TTL: 根据连接状态

SADD ws:user:user-uuid conn-123
SADD ws:user:user-uuid conn-456
```

### 3. Rate Limiting

```redis
# Key: ratelimit:{userId}:{endpoint}
# Value: Counter
# TTL: 60 秒

INCR ratelimit:user-uuid:/api/sessions
EXPIRE ratelimit:user-uuid:/api/sessions 60
```

### 4. Session 锁

```redis
# Key: lock:session:{sessionId}
# Value: Lock ID
# TTL: 30 秒

SET lock:session:session-uuid lock-123 NX EX 30
```

### 5. 热数据缓存

```redis
# Key: cache:sessions:{userId}
# Value: JSON
# TTL: 300 秒

SET cache:sessions:user-uuid '[{...},{...}]' EX 300
```

---

## 数据一致性保证

### 1. 事务操作

```typescript
// 创建会话并发送第一条消息
const result = await prisma.$transaction(async (tx) => {
  const session = await tx.session.create({
    data: {
      userId: 'user-uuid',
      title: '新会话',
      model: 'sonnet-4.5',
    },
  });

  const message = await tx.message.create({
    data: {
      sessionId: session.id,
      role: 'user',
      content: '你好',
    },
  });

  return { session, message };
});
```

### 2. 乐观锁

```typescript
// 使用 updatedAt 作为版本字段
await prisma.session.update({
  where: {
    id: 'session-uuid',
    updatedAt: lastKnownUpdatedAt, // 确保没有其他进程修改过
  },
  data: {
    status: 'completed',
  },
});
```

### 3. 软删除

```typescript
// 添加 deletedAt 字段
model Session {
  // ...
  deletedAt DateTime?
}

// 软删除
await prisma.session.update({
  where: { id: 'session-uuid' },
  data: { deletedAt: new Date() },
});

// 查询时过滤已删除
await prisma.session.findMany({
  where: {
    deletedAt: null,
  },
});
```

---

## 数据库监控

### 1. 查询性能监控

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  log: [
    {
      emit: 'event',
      level: 'query',
    },
  ],
});

prisma.$on('query', (e) => {
  if (e.duration > 100) {
    console.warn('Slow query detected:', {
      query: e.query,
      duration: e.duration,
      params: e.params,
    });
  }
});
```

### 2. 连接池监控

```typescript
const pool = new Pool({
  max: 20, // 最大连接数
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

pool.on('connect', () => {
  console.log('New client connected');
});

pool.on('remove', () => {
  console.log('Client removed from pool');
});
```

---

## 总结

这个数据库设计提供了：

✅ **完整的数据模型** - 覆盖所有核心功能
✅ **良好的关系设计** - 使用外键和级联删除
✅ **性能优化** - 合理的索引设计
✅ **可扩展性** - 易于添加新表和字段
✅ **数据一致性** - 事务和乐观锁支持
✅ **可维护性** - 使用 Prisma ORM，类型安全
✅ **备份和迁移** - 清晰的策略

下一步可以基于这个 schema 开始数据库实现和 API 开发。

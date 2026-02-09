# Claude Code GUI 系统架构设计

## 架构概览

### 系统拓扑

```
┌─────────────────────────────────────────────────────────────┐
│                    Internet / Cloudflare CDN                 │
│                  wss://claude.yourdomain.com                 │
└─────────────────────────────────────────────────────────────┘
                            ↕️ TLS 1.3
┌─────────────────────────────────────────────────────────────┐
│                    Cloudflare Tunnel                         │
│              (Zero Trust Access / Edge Proxy)                │
└─────────────────────────────────────────────────────────────┘
                            ↕️ 加密通道
┌─────────────────────────────────────────────────────────────┐
│                      macOS Host                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Kubernetes Cluster (本地)                │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │         Namespace: claude-system                │  │  │
│  │  │  ┌────────────────────────────────────────────┐ │  │  │
│  │  │  │  Pod: claude-code-daemon                   │ │  │  │
│  │  │  │  ┌──────────────────────────────────────┐  │ │  │  │
│  │  │  │  │  Container: daemon                   │  │ │  │  │
│  │  │  │  │  - API Server (Port 8080)            │  │ │  │  │
│  │  │  │  │  - WebSocket Server                  │  │ │  │  │
│  │  │  │  │  - Claude CLI Manager                │  │ │  │  │
│  │  │  │  └──────────────────────────────────────┘  │ │  │  │
│  │  │  │  ┌──────────────────────────────────────┐  │ │  │  │
│  │  │  │  │  Container: cloudflared (sidecar)    │  │ │  │  │
│  │  │  │  │  - Tunnel Client                     │  │ │  │  │
│  │  │  │  └──────────────────────────────────────┘  │ │  │  │
│  │  │  └────────────────────────────────────────────┘ │  │  │
│  │  │  ┌────────────────────────────────────────────┐ │  │  │
│  │  │  │  Service: claude-daemon-service            │ │  │  │
│  │  │  │  Type: ClusterIP                           │ │  │  │
│  │  │  │  Port: 8080                                │ │  │  │
│  │  │  └────────────────────────────────────────────┘ │  │  │
│  │  │  ┌────────────────────────────────────────────┐ │  │  │
│  │  │  │  PVC: claude-data (10Gi)                   │ │  │  │
│  │  │  │  - Sessions DB                             │ │  │  │
│  │  │  │  - Logs                                    │ │  │  │
│  │  │  │  - Cache                                   │ │  │  │
│  │  │  └────────────────────────────────────────────┘ │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                         │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │   HostPath Volumes                              │  │  │
│  │  │   - /Users/xxx/Projects → /projects (rw)        │  │  │
│  │  │   - /Users/xxx/.claude → /root/.claude (ro)     │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │   macOS Native App (Flutter Desktop)                  │  │
│  │   - 本地 IPC/localhost 连接                            │  │
│  │   - 完整功能访问                                       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

                            ↕️ WSS + HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    Remote Clients                            │
│  ┌──────────────────────┐  ┌──────────────────────┐         │
│  │  iOS App             │  │  Web App             │         │
│  │  - iPhone/iPad       │  │  - Browser           │         │
│  │  - Native Push       │  │  - PWA               │         │
│  └──────────────────────┘  └──────────────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

---

## 核心组件设计

### 1. Claude Code Daemon（后端核心）

#### 技术选型

**推荐：Node.js + TypeScript**

理由：
- ✅ 与 Claude CLI（可能是 Node.js）集成方便
- ✅ WebSocket 支持成熟（ws 库）
- ✅ 生态丰富，开发效率高
- ✅ 异步 I/O 适合大量并发连接

备选：
- Go：性能更好，但生态不如 Node.js
- Rust：最高性能，但开发成本高

#### 模块架构

```
claude-code-daemon/
├── src/
│   ├── main.ts                     # 应用入口
│   ├── config/                     # 配置管理
│   │   ├── index.ts
│   │   ├── env.ts
│   │   └── constants.ts
│   ├── server/                     # 服务器层
│   │   ├── http-server.ts          # HTTP/REST API
│   │   ├── websocket-server.ts     # WebSocket 服务
│   │   └── middleware/             # 中间件
│   │       ├── auth.ts
│   │       ├── rate-limit.ts
│   │       └── logger.ts
│   ├── api/                        # API 层
│   │   ├── routes/
│   │   │   ├── sessions.ts
│   │   │   ├── agents.ts
│   │   │   ├── skills.ts
│   │   │   ├── hooks.ts
│   │   │   ├── mcp.ts
│   │   │   └── usage.ts
│   │   └── controllers/
│   │       ├── session-controller.ts
│   │       ├── agent-controller.ts
│   │       └── ...
│   ├── services/                   # 业务逻辑层
│   │   ├── claude-cli/
│   │   │   ├── cli-manager.ts      # Claude CLI 管理器
│   │   │   ├── session-manager.ts  # 会话管理
│   │   │   ├── agent-manager.ts    # Agent 管理
│   │   │   └── command-executor.ts # 命令执行器
│   │   ├── auth/
│   │   │   ├── auth-service.ts     # 认证服务
│   │   │   ├── token-service.ts    # Token 管理
│   │   │   └── device-manager.ts   # 设备管理
│   │   ├── skills/
│   │   │   ├── skill-service.ts
│   │   │   └── upgrade-service.ts
│   │   ├── git/
│   │   │   ├── git-service.ts
│   │   │   └── github-service.ts
│   │   └── storage/
│   │       ├── database.ts
│   │       └── cache.ts
│   ├── models/                     # 数据模型
│   │   ├── session.ts
│   │   ├── agent.ts
│   │   ├── user.ts
│   │   ├── device.ts
│   │   └── skill.ts
│   ├── types/                      # TypeScript 类型定义
│   │   ├── api.ts
│   │   ├── claude.ts
│   │   └── websocket.ts
│   └── utils/                      # 工具函数
│       ├── logger.ts
│       ├── crypto.ts
│       └── file-system.ts
├── prisma/                         # 数据库 Schema
│   └── schema.prisma
├── tests/                          # 测试
│   ├── unit/
│   └── integration/
└── package.json
```

#### 核心类设计

**CLIManager - Claude CLI 管理器**

```typescript
class CLIManager {
  private sessions: Map<string, CLISession> = new Map();

  // 创建新会话
  async createSession(options: SessionOptions): Promise<Session> {
    const session = new CLISession(options);
    await session.initialize();
    this.sessions.set(session.id, session);
    return session.toJSON();
  }

  // 发送消息到会话
  async sendMessage(sessionId: string, message: string): Promise<void> {
    const session = this.sessions.get(sessionId);
    if (!session) throw new Error('Session not found');

    // 通过 IPC/stdin 发送到 Claude CLI
    await session.send(message);
  }

  // 监听输出
  onOutput(sessionId: string, callback: (data: string) => void): void {
    const session = this.sessions.get(sessionId);
    session?.on('output', callback);
  }

  // Resume agent
  async resumeAgent(agentId: string): Promise<void> {
    // 调用 Claude CLI 的 resume 功能
  }
}
```

**WebSocketServer - 实时通信**

```typescript
class WebSocketServer {
  private wss: WebSocket.Server;
  private clients: Map<string, AuthenticatedClient> = new Map();

  constructor(server: http.Server) {
    this.wss = new WebSocket.Server({ server });
    this.setupHandlers();
  }

  private setupHandlers(): void {
    this.wss.on('connection', async (ws, req) => {
      // 1. 验证 Token
      const token = this.extractToken(req);
      const user = await this.authService.verifyToken(token);

      if (!user) {
        ws.close(4001, 'Unauthorized');
        return;
      }

      // 2. 注册客户端
      const clientId = this.generateClientId();
      this.clients.set(clientId, { ws, user, deviceId: user.deviceId });

      // 3. 设置消息处理
      ws.on('message', (data) => this.handleMessage(clientId, data));
      ws.on('close', () => this.clients.delete(clientId));
    });
  }

  private async handleMessage(clientId: string, data: any): Promise<void> {
    const message = JSON.parse(data.toString());

    switch (message.type) {
      case 'chat':
        await this.handleChat(clientId, message);
        break;
      case 'execute_command':
        await this.handleCommand(clientId, message);
        break;
      case 'subscribe_agent':
        await this.handleAgentSubscription(clientId, message);
        break;
    }
  }

  // 广播消息到所有客户端
  broadcast(message: any): void {
    const payload = JSON.stringify(message);
    this.clients.forEach(client => {
      if (client.ws.readyState === WebSocket.OPEN) {
        client.ws.send(payload);
      }
    });
  }

  // 发送给特定设备
  sendToDevice(deviceId: string, message: any): void {
    const payload = JSON.stringify(message);
    this.clients.forEach(client => {
      if (client.deviceId === deviceId && client.ws.readyState === WebSocket.OPEN) {
        client.ws.send(payload);
      }
    });
  }
}
```

**AuthService - 认证服务**

```typescript
class AuthService {
  // Google OAuth 验证
  async verifyGoogleToken(idToken: string): Promise<User> {
    const ticket = await this.googleClient.verifyIdToken({
      idToken,
      audience: process.env.GOOGLE_CLIENT_ID,
    });

    const payload = ticket.getPayload();
    const email = payload.email;

    // 检查或创建用户
    let user = await this.db.user.findUnique({ where: { email } });
    if (!user) {
      user = await this.db.user.create({
        data: {
          email,
          provider: 'google',
          providerId: payload.sub,
        },
      });
    }

    return user;
  }

  // 设备配对
  async pairDevice(userId: string, deviceInfo: DeviceInfo): Promise<PairingCode> {
    // 生成 6 位配对码
    const code = this.generatePairingCode();

    // 存储到 Redis，5 分钟过期
    await this.redis.setex(`pairing:${code}`, 300, JSON.stringify({
      userId,
      deviceInfo,
      timestamp: Date.now(),
    }));

    return { code, expiresIn: 300 };
  }

  // 验证配对码并签发 Token
  async verifyPairingCode(code: string, deviceId: string): Promise<string> {
    const data = await this.redis.get(`pairing:${code}`);
    if (!data) throw new Error('Invalid or expired code');

    const { userId } = JSON.parse(data);

    // 创建设备记录
    const device = await this.db.device.create({
      data: {
        id: deviceId,
        userId,
        lastSeenAt: new Date(),
      },
    });

    // 签发 JWT Token
    const token = this.tokenService.generateToken({
      userId,
      deviceId,
    });

    // 删除配对码
    await this.redis.del(`pairing:${code}`);

    return token;
  }
}
```

---

### 2. Flutter 客户端架构

#### 技术栈

```yaml
dependencies:
  # 核心
  flutter:
    sdk: flutter

  # 状态管理
  riverpod: ^2.4.0

  # 路由
  go_router: ^13.0.0

  # 网络
  dio: ^5.4.0
  web_socket_channel: ^2.4.0

  # 认证
  google_sign_in: ^6.1.0
  sign_in_with_apple: ^5.0.0

  # 本地存储
  hive: ^2.2.3
  flutter_secure_storage: ^9.0.0

  # UI
  flutter_hooks: ^0.20.0
  gap: ^3.0.0

  # 平台特定
  desktop_window: ^0.4.0  # macOS
  flutter_local_notifications: ^16.0.0  # iOS push
```

#### 项目结构

```
lib/
├── main.dart
├── app.dart
├── core/
│   ├── network/
│   │   ├── api_client.dart
│   │   ├── websocket_client.dart
│   │   └── interceptors/
│   ├── auth/
│   │   ├── auth_manager.dart
│   │   └── token_storage.dart
│   ├── router/
│   │   └── app_router.dart
│   └── theme/
│       └── app_theme.dart
├── features/
│   ├── auth/
│   │   ├── presentation/
│   │   ├── providers/
│   │   └── models/
│   ├── sessions/
│   │   ├── presentation/
│   │   │   ├── pages/
│   │   │   │   ├── sessions_page.dart
│   │   │   │   └── session_detail_page.dart
│   │   │   └── widgets/
│   │   ├── providers/
│   │   │   └── sessions_provider.dart
│   │   └── models/
│   │       └── session.dart
│   ├── agents/
│   ├── skills/
│   ├── hooks/
│   ├── usage/
│   └── terminal/
└── shared/
    ├── widgets/
    └── utils/
```

#### 核心 Provider 设计

**WebSocketProvider - WebSocket 连接管理**

```dart
@riverpod
class WebSocketConnection extends _$WebSocketConnection {
  WebSocketChannel? _channel;
  StreamSubscription? _subscription;

  @override
  Future<WebSocketState> build() async {
    // 获取认证 token
    final token = ref.watch(authTokenProvider);
    if (token == null) {
      return WebSocketState.disconnected();
    }

    // 连接到 daemon
    await _connect(token);

    return WebSocketState.connected();
  }

  Future<void> _connect(String token) async {
    final url = ref.read(daemonUrlProvider);

    _channel = WebSocketChannel.connect(
      Uri.parse(url),
      headers: {'Authorization': 'Bearer $token'},
    );

    // 监听消息
    _subscription = _channel!.stream.listen(
      (message) => _handleMessage(json.decode(message)),
      onError: (error) => state = AsyncValue.error(error, StackTrace.current),
      onDone: () => _reconnect(),
    );
  }

  void _handleMessage(Map<String, dynamic> message) {
    switch (message['type']) {
      case 'agent_started':
        ref.read(agentsProvider.notifier).onAgentStarted(message);
        break;
      case 'log_output':
        ref.read(sessionLogsProvider.notifier).addLog(message);
        break;
      case 'usage_update':
        ref.read(usageProvider.notifier).update(message);
        break;
    }
  }

  void send(Map<String, dynamic> message) {
    if (_channel == null) throw StateError('Not connected');
    _channel!.sink.add(json.encode(message));
  }

  Future<void> _reconnect() async {
    await Future.delayed(Duration(seconds: 2));
    final token = ref.read(authTokenProvider);
    if (token != null) {
      await _connect(token);
    }
  }
}
```

**SessionsProvider - 会话管理**

```dart
@riverpod
class Sessions extends _$Sessions {
  @override
  Future<List<Session>> build() async {
    final api = ref.read(apiClientProvider);
    final response = await api.get('/api/sessions');
    return (response.data as List)
        .map((json) => Session.fromJson(json))
        .toList();
  }

  Future<void> createSession() async {
    state = const AsyncValue.loading();
    state = await AsyncValue.guard(() async {
      final api = ref.read(apiClientProvider);
      final response = await api.post('/api/sessions');
      final newSession = Session.fromJson(response.data);

      final sessions = await future;
      return [newSession, ...sessions];
    });
  }

  Future<void> deleteSession(String sessionId) async {
    final api = ref.read(apiClientProvider);
    await api.delete('/api/sessions/$sessionId');

    // 更新本地状态
    state = AsyncValue.data(
      (await future).where((s) => s.id != sessionId).toList(),
    );
  }

  Future<void> resumeSession(String sessionId) async {
    final ws = ref.read(webSocketConnectionProvider.notifier);
    ws.send({
      'type': 'resume_session',
      'session_id': sessionId,
    });
  }
}
```

---

### 3. 数据流设计

#### 对话流程

```
1. 用户在 iOS 输入消息
   ↓
2. Flutter App 发送 WebSocket 消息
   {
     "type": "chat",
     "session_id": "xxx",
     "message": "帮我重构..."
   }
   ↓
3. Daemon 接收消息
   ↓
4. Daemon 调用 Claude CLI
   $ claude "帮我重构..."
   ↓
5. Claude CLI 输出
   ↓
6. Daemon 实时推送到所有客户端
   {
     "type": "assistant_message",
     "session_id": "xxx",
     "content": "让我帮你分析...",
     "timestamp": 123456
   }
   ↓
7. Flutter App 接收并显示
```

#### Agent 监控流程

```
1. Claude CLI 启动 subagent
   ↓
2. Daemon 检测到新 agent
   ↓
3. Daemon 广播 WebSocket 消息
   {
     "type": "agent_started",
     "agent_id": "explore-001",
     "agent_type": "Explore",
     "status": "running"
   }
   ↓
4. 所有连接的客户端实时更新 UI
```

#### Skills 升级流程

```
1. iOS App 点击"升级所有"
   ↓
2. 发送 HTTP POST 请求
   POST /api/skills/upgrade-all
   ↓
3. Daemon 执行升级命令
   $ claude skill upgrade skill1
   $ claude skill upgrade skill2
   ↓
4. 实时推送进度
   WebSocket: {"type": "upgrade_progress", "skill": "skill1", "status": "downloading"}
   WebSocket: {"type": "upgrade_progress", "skill": "skill1", "status": "done"}
   ↓
5. 完成后返回结果
   HTTP 200 {"upgraded": ["skill1", "skill2"], "failed": []}
```

---

### 4. 性能优化

#### 后端优化

1. **连接池管理**
```typescript
class ConnectionPool {
  private pool: Map<string, CLIProcess> = new Map();
  private maxSize = 10;

  async acquire(sessionId: string): Promise<CLIProcess> {
    if (this.pool.has(sessionId)) {
      return this.pool.get(sessionId)!;
    }

    if (this.pool.size >= this.maxSize) {
      // LRU 淘汰
      const oldest = this.getOldest();
      oldest.kill();
      this.pool.delete(oldest.sessionId);
    }

    const process = await this.createProcess(sessionId);
    this.pool.set(sessionId, process);
    return process;
  }
}
```

2. **消息队列**
```typescript
// 使用 Redis Pub/Sub 或内存队列
class MessageQueue {
  private queue: Queue<Message> = new Queue();

  async enqueue(message: Message): Promise<void> {
    this.queue.push(message);
    this.process();
  }

  private async process(): Promise<void> {
    while (!this.queue.isEmpty()) {
      const message = this.queue.shift();
      await this.handle(message);
    }
  }
}
```

3. **缓存策略**
```typescript
// Redis 缓存热数据
const cache = {
  // 会话列表缓存 5 分钟
  sessions: { ttl: 300 },
  // Skills 列表缓存 1 小时
  skills: { ttl: 3600 },
  // Usage 统计缓存 30 秒
  usage: { ttl: 30 },
};
```

#### 前端优化

1. **分页加载**
```dart
// 会话列表分页
@riverpod
Future<PaginatedSessions> sessions(SessionsRef ref, {
  required int page,
  int pageSize = 20,
}) async {
  final api = ref.read(apiClientProvider);
  final response = await api.get('/api/sessions', queryParameters: {
    'page': page,
    'pageSize': pageSize,
  });
  return PaginatedSessions.fromJson(response.data);
}
```

2. **懒加载**
```dart
// 只在需要时加载 agent 详情
@riverpod
Future<AgentDetail> agentDetail(AgentDetailRef ref, String agentId) async {
  final api = ref.read(apiClientProvider);
  final response = await api.get('/api/agents/$agentId');
  return AgentDetail.fromJson(response.data);
}
```

3. **虚拟滚动**
```dart
// 大列表使用 ListView.builder
ListView.builder(
  itemCount: sessions.length,
  itemBuilder: (context, index) {
    return SessionListItem(session: sessions[index]);
  },
)
```

---

### 5. 监控和日志

#### 结构化日志

```typescript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

// 使用
logger.info('WebSocket connection established', {
  userId: 'user-123',
  deviceId: 'device-456',
  ip: req.ip,
});
```

#### 健康检查

```typescript
// HTTP 端点
app.get('/health', (req, res) => {
  res.json({
    status: 'healthy',
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    connections: wsServer.clients.size,
  });
});

app.get('/ready', async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
    claudeCli: await checkClaudeCLI(),
  };

  const isReady = Object.values(checks).every(c => c);
  res.status(isReady ? 200 : 503).json(checks);
});
```

#### Metrics 收集

```typescript
import { Counter, Histogram, register } from 'prom-client';

const httpRequestDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status'],
});

const websocketConnections = new Counter({
  name: 'websocket_connections_total',
  help: 'Total WebSocket connections',
  labelNames: ['status'],
});

// Prometheus 端点
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

---

## 部署架构

### 本地 K8s 部署

```yaml
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: claude-daemon
  namespace: claude-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: claude-daemon
  template:
    spec:
      containers:
      - name: daemon
        image: claude-daemon:latest
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: production
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
```

---

## 总结

这个系统架构设计提供了：

✅ **可扩展性**: 模块化设计，易于添加新功能
✅ **高性能**: 异步 I/O + 连接池 + 缓存
✅ **高可用**: K8s 自动重启 + 健康检查
✅ **可观测**: 结构化日志 + Metrics
✅ **安全性**: 多层认证 + 加密通信

下一步可以根据这个架构开始详细的 API 设计和数据库设计。

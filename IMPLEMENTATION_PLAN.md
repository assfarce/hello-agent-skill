# Claude Code GUI 实施方案总结

## 项目概述

**项目名称**: Claude Code Dashboard
**目标**: 为 Claude Code CLI 创建一个多平台（macOS/iOS/Web）的 GUI 管理工具
**定位**: CLI 的补充工具，而非替代

---

## 核心需求

### 痛点分析

当前 Claude Code CLI 存在的问题：

1. **资源管理混乱**
   - Subagents/Hooks/Skills/Commands/Plugins 需要敲命令才能查看
   - 没有统一的可视化管理界面

2. **状态信息不透明**
   - Usage（token 使用）、Context（上下文）信息不直观
   - 需要执行命令才能获取

3. **Resume 功能盲操作**
   - 不知道有哪些 agent 可以 resume
   - 看不到 agent 的详细信息和状态

4. **Teams 功能缺失**
   - 没有类似 tmux 的多会话管理
   - 会话切换不方便

5. **升级管理麻烦**
   - Skills/Plugins 需要手动检查和升级
   - Claude Code 本身的升级需要主动操作

6. **移动端缺失**
   - 无法在手机上查看和管理
   - 出门在外无法操作家里的 Claude Code

---

## 解决方案

### 核心功能模块

#### 1. 会话管理 (Sessions)
- ✅ 列表显示所有历史会话
- ✅ 搜索/过滤会话
- ✅ 点击直接打开/resume
- ✅ 显示每个会话的 token 使用、时长、状态
- ✅ 多会话并行管理（类似 tmux）

#### 2. 代理管理 (Agents)
- ✅ 实时显示运行中的 subagents
- ✅ 可 resume 的 agent 列表（带详情预览）
- ✅ Agent 执行状态和进度
- ✅ Agent 输出日志查看
- ✅ Agent 类型：Bash/Explore/Plan/General-purpose

#### 3. 技能管理 (Skills)
- ✅ 已安装 skills 列表
- ✅ 一键启用/禁用
- ✅ 查看 skill 文档
- ✅ 一键升级/批量升级
- ✅ Skill 市场（安装新 skills）
- ✅ 版本管理和回滚

#### 4. 钩子管理 (Hooks)
- ✅ 可视化配置各种 hooks
- ✅ 启用/禁用 hooks
- ✅ 查看 hook 执行日志
- ✅ 编辑 hook 脚本

#### 5. MCP 服务器管理
- ✅ MCP 服务器状态监控
- ✅ 一键启动/停止
- ✅ 配置管理
- ✅ 连接状态显示

#### 6. 使用统计 (Usage)
- ✅ Token 使用量图表（按时间/按会话）
- ✅ API 调用统计
- ✅ 成本估算
- ✅ Context 使用情况可视化

#### 7. 命令面板 (Commands)
- ✅ 显示所有可用的斜杠命令
- ✅ 命令搜索和过滤
- ✅ 快捷执行命令
- ✅ 命令历史记录

#### 8. 快捷操作
- ✅ 模型切换（Sonnet/Opus/Haiku）
- ✅ Fast Mode 切换
- ✅ 账户切换（多 Claude 账号）
- ✅ 主题切换（亮色/暗色）

#### 9. Git 集成
- ✅ GitHub 账户关联
- ✅ Git Worktree 可视化管理
- ✅ Checkpoint 功能（保存/恢复工作状态）
- ✅ PR/Issue 查看

#### 10. Terminal 集成
- ✅ 内嵌真实 terminal
- ✅ 直接运行 `claude` 命令
- ✅ 与 GUI 状态同步

---

## 技术架构

### 整体架构：Client-Server 模式

```
┌─────────────────────────────────────────────┐
│         macOS (Server / Daemon)              │
│  ┌────────────────────────────────────────┐  │
│  │   Claude Code Daemon Service           │  │
│  │   ├─ Claude Code CLI 实例管理          │  │
│  │   ├─ WebSocket Server (实时通信)       │  │
│  │   ├─ REST API (资源管理)               │  │
│  │   ├─ 文件系统访问                      │  │
│  │   └─ Sessions/Agents/Skills 管理       │  │
│  └────────────────────────────────────────┘  │
│          ↕️ 本地 IPC                          │
│  ┌────────────────────────────────────────┐  │
│  │   macOS GUI (Flutter Desktop)          │  │
│  │   - 本地直接访问 daemon                 │  │
│  │   - 最完整的功能                        │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
              ↕️ 网络通信 (WebSocket/HTTPS)
              ↕️ 通过 Cloudflare Tunnel
┌──────────────────────────────────────────────┐
│    iOS / Web (Client)                        │
│  ┌────────────────────────────────────────┐  │
│  │   Flutter Mobile/Web Client            │  │
│  │   - 连接到 macOS daemon                 │  │
│  │   - 完整的远程控制能力                  │  │
│  │   - 实时状态同步                        │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

### 通信协议

#### WebSocket（实时双向通信）

**Client → Server: 发送命令**
```json
{
  "type": "execute_command",
  "session_id": "abc123",
  "command": "/model opus",
  "timestamp": 1234567890
}
```

**Server → Client: 推送状态**
```json
{
  "type": "agent_started",
  "agent_id": "explore-001",
  "agent_type": "Explore",
  "timestamp": 1234567890
}
```

**Server → Client: 推送日志**
```json
{
  "type": "log_output",
  "session_id": "abc123",
  "content": "Searching for files...",
  "timestamp": 1234567890
}
```

#### REST API

```
# 会话管理
GET    /api/sessions              # 获取所有会话
POST   /api/sessions              # 创建新会话
GET    /api/sessions/:id          # 获取会话详情
DELETE /api/sessions/:id          # 删除会话

# Agent 管理
GET    /api/agents                # 获取所有 agents
POST   /api/agents/:id/resume     # Resume agent

# Skills 管理
GET    /api/skills                # 获取已安装 skills
POST   /api/skills/:id/upgrade    # 升级 skill
POST   /api/skills/upgrade-all    # 升级所有

# 统计信息
GET    /api/usage                 # 获取使用统计
GET    /api/context               # 获取上下文信息

# 文件操作（代理）
POST   /api/files/read            # 读取文件
POST   /api/files/write           # 写入文件
```

---

## 平台功能对比

| 功能 | macOS GUI | iOS App | Web App | 实现方式 |
|------|-----------|---------|---------|----------|
| 对话输入 | ✅ 本地 | ✅ 远程 | ✅ 远程 | iOS/Web 发送，Mac 执行 |
| 查看输出 | ✅ 本地 | ✅ 实时推送 | ✅ 实时推送 | WebSocket 推送 |
| 文件访问 | ✅ 直接 | ✅ API 代理 | ✅ API 代理 | REST API |
| Terminal | ✅ 原生 | ⚠️ 只读查看 | ⚠️ Web terminal | xterm.js |
| 命令执行 | ✅ 本地 | ✅ 远程执行 | ✅ 远程执行 | WebSocket |
| 模型切换 | ✅ | ✅ | ✅ | 同步设置 |
| Skills 管理 | ✅ | ✅ | ✅ | REST API |
| Agents 监控 | ✅ | ✅ | ✅ | WebSocket 推送 |
| Git 操作 | ✅ | ✅ | ✅ | API 代理 |
| 通知推送 | ✅ | ✅ 原生推送 | ⚠️ Web 通知 | Push API |
| 离线使用 | ✅ | ❌ 需联网 | ❌ 需联网 | - |

---

## 安全认证方案

### 多层安全防护

#### 1. 账号层：统一身份认证

**方案：Google/Apple 账号登录**

- macOS daemon 登录 Google/Apple 账号
- iOS/Web 必须使用**相同账号**登录
- 账号不匹配则拒绝连接

**登录流程：**
```
1. macOS 端登录
   → Google/Apple OAuth
   → 保存用户 email 和 user_id
   → Daemon 绑定到此账号

2. iOS 端登录
   → 同样的 Google/Apple OAuth
   → 验证 email 是否匹配
   → 匹配则允许继续配对
```

#### 2. 设备配对层

**二维码/配对码方式：**

```
1. iOS 请求连接
2. macOS 显示二维码或 6 位配对码
3. iOS 扫码或输入配对码
4. macOS 弹出确认："iPhone (张三的iPhone) 请求连接"
5. 用户点击"允许"
6. 签发长期 Token（30天有效期）
7. iOS 保存 Token，下次自动连接
```

**设备管理界面：**
```
macOS 设置 > 已授权设备
├─ 📱 iPhone 15 Pro (最后连接: 2分钟前) [撤销]
├─ 🌐 Chrome Browser (最后连接: 1小时前) [撤销]
└─ [添加新设备]
```

#### 3. Token 验证层

**JWT Token 机制：**

```typescript
// Token 包含信息
{
  userId: "google-oauth-user-id",
  deviceId: "iphone-device-uuid",
  issuedAt: 1707494400000,
  expiresAt: 1710086400000,  // 30天后
}

// 每次连接验证
function verifyToken(token: string): boolean {
  1. 验证签名是否有效
  2. 验证是否过期
  3. 验证设备是否在授权列表
  4. 验证用户账号是否匹配
}
```

#### 4. 网络传输层

**加密通信：**
- ✅ HTTPS/WSS 加密
- ✅ Cloudflare Tunnel 自动 TLS
- ✅ 不暴露真实 IP

#### 5. 权限控制层

**操作权限分级：**

```typescript
enum Permission {
  READ_ONLY,      // 只能查看（默认 Web）
  EXECUTE_SAFE,   // 可以执行安全操作（默认 iOS）
  EXECUTE_ALL,    // 可以执行所有操作（macOS）
}
```

**危险操作二次确认：**

```
iOS 发起: "删除所有会话"
↓
macOS 弹窗:
"⚠️ 来自 iPhone 的请求
设备请求执行危险操作：删除所有会话
[允许] [拒绝]"
```

#### 6. 审计日志

记录所有操作：
```
2024-02-09 14:23:45 [iPhone-xxx] 连接成功 (IP: 100.64.0.2)
2024-02-09 14:24:10 [iPhone-xxx] 发起对话: "帮我重构..."
2024-02-09 14:25:33 [iPhone-xxx] 读取文件: src/main.dart
2024-02-09 14:26:01 [iPhone-xxx] 尝试删除文件（被拒绝）
2024-02-09 14:27:15 [Web-Chrome] 连接成功
```

### 安全检查清单

每次连接时的验证流程：
```
✅ 1. Token 是否有效？
✅ 2. 账号是否匹配？（Google/Apple email）
✅ 3. 设备是否在授权列表？
✅ 4. Token 是否过期？
✅ 5. 连接频率是否异常？（防暴力破解）
✅ 6. 操作权限是否足够？
```

---

## 公网访问方案

### Cloudflare Tunnel（推荐方案）

#### 优势

✅ **完全免费**，无设备限制
✅ **自动 HTTPS**，无需管理证书
✅ **不需要公网 IP**，不用配置路由器端口转发
✅ **稳定可靠**，基于 Cloudflare 全球网络
✅ **自定义域名**（需域名托管在 Cloudflare）
✅ **未来可无缝对接 K8s**

#### 配置步骤

**1. 安装 cloudflared**
```bash
brew install cloudflare/cloudflare/cloudflared
cloudflared tunnel login
```

**2. 创建 Tunnel**
```bash
cloudflared tunnel create claude-code
# 输出: Created tunnel claude-code with id xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**3. 配置文件 `~/.cloudflared/config.yml`**
```yaml
tunnel: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
credentials-file: /Users/username/.cloudflared/xxxxxxxx.json

ingress:
  # WebSocket 连接
  - hostname: claude.yourdomain.com
    service: ws://localhost:8080
    originRequest:
      noTLSVerify: true
      connectTimeout: 30s
      tcpKeepAlive: 30s
      disableChunkedEncoding: true

  # HTTP API
  - hostname: claude-api.yourdomain.com
    service: http://localhost:8080

  # Catch-all
  - service: http_status:404
```

**4. 配置 DNS**
```bash
cloudflared tunnel route dns claude-code claude.yourdomain.com
```

**5. 启动服务**
```bash
# 测试
cloudflared tunnel run claude-code

# 开机自启
sudo cloudflared service install
sudo launchctl load /Library/LaunchDaemons/com.cloudflare.cloudflared.plist
```

#### 使用场景

```
你在任何地方：
- 家里 WiFi → wss://claude.yourdomain.com
- 公司网络 → wss://claude.yourdomain.com
- 咖啡店 4G → wss://claude.yourdomain.com
- 国外旅游 → wss://claude.yourdomain.com

都能访问家里的 Mac！
只要 Mac 不关机，随时随地可用。
```

---

## 容器化和 K8s 部署

### 为什么需要容器化？

1. **环境一致性**：开发、测试、生产环境完全一致
2. **易于管理**：统一的部署和升级方式
3. **自动恢复**：K8s 自动重启失败的容器
4. **资源控制**：限制 CPU 和内存使用
5. **版本回滚**：出问题可以快速回滚
6. **扩展性**：未来可以扩展到多副本

### Docker 化

**项目结构：**
```
claude-code-daemon/
├── Dockerfile
├── docker-compose.yml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── secrets.yaml
├── src/
│   ├── main.ts
│   ├── api/
│   ├── claude/
│   └── services/
└── .env.example
```

**Dockerfile（多阶段构建）：**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY src ./src
COPY tsconfig.json ./
RUN npm run build

FROM node:20-alpine
WORKDIR /app
RUN npm install -g @anthropic-ai/claude-cli
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s \
  CMD node dist/healthcheck.js
CMD ["node", "dist/main.js"]
```

**docker-compose.yml：**
```yaml
version: '3.8'

services:
  claude-daemon:
    build: .
    ports:
      - "8080:8080"
    environment:
      - CLAUDE_API_KEY=${CLAUDE_API_KEY}
    volumes:
      - ${HOME}/Projects:/projects:rw
      - ./data:/app/data
      - ${HOME}/.claude:/root/.claude:ro
    restart: unless-stopped

  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    restart: unless-stopped
    depends_on:
      - claude-daemon
```

### K8s 部署

**本地 K8s 选择：**
- Docker Desktop Kubernetes（最简单）
- Rancher Desktop（推荐）
- Kind（轻量级）

**k8s/deployment.yaml：**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: claude-code-daemon
  namespace: claude-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: claude-daemon
  template:
    metadata:
      labels:
        app: claude-daemon
    spec:
      containers:
      # 主容器
      - name: daemon
        image: claude-code-daemon:latest
        ports:
        - containerPort: 8080
        env:
        - name: CLAUDE_API_KEY
          valueFrom:
            secretKeyRef:
              name: claude-secrets
              key: api-key
        volumeMounts:
        - name: projects
          mountPath: /projects
        - name: data
          mountPath: /app/data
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
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080

      # Cloudflare Tunnel Sidecar
      - name: cloudflared
        image: cloudflare/cloudflared:latest
        args: ["tunnel", "--no-autoupdate", "run"]
        env:
        - name: TUNNEL_TOKEN
          valueFrom:
            secretKeyRef:
              name: cloudflare-secrets
              key: tunnel-token

      volumes:
      - name: projects
        hostPath:
          path: /Users/username/Projects
      - name: data
        persistentVolumeClaim:
          claimName: claude-data-pvc
```

**部署命令：**
```bash
# 创建 namespace
kubectl create namespace claude-system

# 创建 secrets
kubectl apply -f k8s/secrets.yaml

# 部署
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# 查看状态
kubectl get pods -n claude-system
kubectl logs -f deployment/claude-code-daemon -n claude-system
```

---

## 技术栈总结

### macOS Daemon（后端）
- **语言**: Node.js/TypeScript（或 Go/Rust）
- **框架**: Express.js + ws（WebSocket）
- **数据库**: SQLite（本地存储）
- **认证**: JWT + Google/Apple OAuth
- **CLI 集成**: 调用 `claude` 命令或 Anthropic API

### Flutter 前端
- **框架**: Flutter 3.x
- **状态管理**: Riverpod
- **路由**: go_router
- **网络**: dio + web_socket_channel
- **本地存储**: hive
- **认证**: google_sign_in / sign_in_with_apple

### 基础设施
- **公网穿透**: Cloudflare Tunnel
- **容器化**: Docker + Docker Compose
- **编排**: Kubernetes（本地）
- **监控**: 健康检查 + 日志

---

## 界面设计概览

### macOS/Web 桌面端

```
┌─────────────────────────────────────────────────────┐
│ Claude Code Dashboard    [账户] [模型▼] [Settings] │
├──────────┬──────────────────────────────────────────┤
│ Sessions │                                          │
│ Agents   │         主面板                           │
│ Skills   │         (根据侧边栏选择显示不同内容)       │
│ Hooks    │                                          │
│ MCP      │                                          │
│ Usage    │                                          │
│ Commands │                                          │
├──────────┴──────────────────────────────────────────┤
│ Terminal                                            │
│ $ claude "帮我重构..."                              │
└─────────────────────────────────────────────────────┘
```

### iOS 移动端

```
┌─────────────────────────┐
│ ☰  Claude Code  [•••]  │
├─────────────────────────┤
│                         │
│    主内容区域           │
│    (可滑动切换)         │
│                         │
│                         │
├─────────────────────────┤
│ [Sessions] [Agents] [...│
│  底部导航栏             │
└─────────────────────────┘
```

---

## 实施阶段

### MVP 阶段（最小可行产品）

**目标：基础可用**

1. ✅ macOS Daemon 基础框架
   - WebSocket Server
   - REST API
   - Claude CLI 集成

2. ✅ macOS GUI（Flutter Desktop）
   - 会话列表
   - Agent 监控
   - Terminal 集成

3. ✅ 认证系统
   - Google 账号登录
   - 二维码配对
   - JWT Token 验证

4. ✅ Cloudflare Tunnel 配置
   - 公网访问
   - HTTPS 加密

5. ✅ iOS App 基础功能
   - 连接到 daemon
   - 查看会话和 agents
   - 发送简单命令

### 第二阶段（功能完善）

1. ✅ Skills 管理
   - 列表显示
   - 一键升级
   - Skill 市场

2. ✅ Hooks 管理
   - 可视化配置
   - 日志查看

3. ✅ 使用统计
   - Token 统计
   - 图表展示
   - 成本估算

4. ✅ Git 集成
   - GitHub 关联
   - Worktree 管理
   - Checkpoint 功能

### 第三阶段（高级功能）

1. ✅ Docker 化
   - Dockerfile
   - docker-compose.yml

2. ✅ K8s 部署
   - 本地 K8s
   - 自动恢复
   - 资源管理

3. ✅ 高级安全
   - 权限分级
   - 审计日志
   - 异常检测

4. ✅ Web 版本
   - PWA 支持
   - 响应式设计

---

## 开发环境要求

### macOS（开发机）
- macOS 13.0+
- Homebrew
- Node.js 20+ / Go 1.21+ / Rust 1.70+
- Docker Desktop
- Flutter SDK 3.16+
- Cloudflare 账号（免费）
- Google Cloud（OAuth，免费）

### iOS 开发
- Xcode 15+
- Apple Developer Account（免费版即可）
- 真机测试（推送通知需要）

### 工具
- VS Code / Cursor
- Git
- kubectl（K8s 管理）
- Postman/Insomnia（API 测试）

---

## 风险和挑战

### 技术风险

1. **Claude CLI 集成复杂度**
   - 需要深入理解 CLI 的工作机制
   - 可能需要通过 API 而非 CLI 调用

2. **实时状态同步**
   - WebSocket 长连接的稳定性
   - 移动端后台运行限制

3. **文件系统访问**
   - 跨平台文件路径处理
   - 权限管理

### 安全风险

1. **公网暴露**
   - 必须做好认证和加密
   - 防止 DDOS 攻击

2. **Token 泄露**
   - 需要定期轮换
   - 安全存储

3. **权限滥用**
   - 严格的权限控制
   - 操作审计

### 解决方案

- 完善的测试（单元测试 + 集成测试）
- 详细的日志记录
- 监控和告警
- 定期安全审计
- 用户反馈机制

---

## 成本估算

### 开发成本
- Cloudflare Tunnel: **免费**
- Google OAuth: **免费**
- 域名（可选）: ~$10/年
- Apple Developer（iOS 发布）: $99/年（可选）

### 运维成本
- 硬件: 现有 Mac（0成本）
- 电费: 忽略不计
- 网络: 家庭宽带（已有）

**总成本: 接近 0（除非需要发布到 App Store）**

---

## 后续扩展

### 可能的功能

1. **团队协作**
   - 多用户共享一个 daemon
   - 权限管理

2. **Cloud Sync**
   - 会话云端备份
   - 多设备同步配置

3. **插件系统**
   - 第三方插件开发
   - 插件市场

4. **AI 增强**
   - 自动优化建议
   - 异常检测和告警

5. **性能监控**
   - 实时性能指标
   - 资源使用分析

---

## 总结

本方案提供了一个**完整的、可落地的** Claude Code GUI 解决方案：

✅ **解决痛点**: 可视化管理所有 Claude Code 资源
✅ **多端支持**: macOS/iOS/Web 全覆盖
✅ **安全可靠**: 多层安全防护
✅ **随时随地**: Cloudflare Tunnel 公网访问
✅ **易于部署**: Docker + K8s 现代化架构
✅ **零成本**: 全部使用免费服务

### 下一步行动

1. **确认技术栈**（Node.js/Go/Rust？）
2. **搭建项目骨架**
3. **实现 MVP**
4. **迭代完善**

准备好开始了吗？🚀

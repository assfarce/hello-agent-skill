# Demo Script: 分屏对比 Live Demo

## 0. 环境准备 (演讲前完成)

### 0.1 左窗口：Agent 无 Skill

```bash
# 新建空项目目录
mkdir demo-no-skill && cd demo-no-skill

# 打开 Agent (Cursor/Claude Code/等)
# 确保：没有激活任何 Skill
```

**确认无 Skill 状态**：
- Cursor：检查 `.cursorrules` 不存在或为空
- Claude Code：检查 `.claude/` 目录不存在
- 通用：不在 Prompt 中提及任何 Skill
- **重要**：提前在终端运行 `npm run dev` (如果 Agent 还没运行的话)，或者准备好让 Agent 运行它的指令。为了演示流畅，建议 Agent 启动服务后，手动打开 `http://localhost:3000` 并通过分屏展示浏览器窗口。

### 0.2 右窗口：Agent 有 3 Skills

```bash
# 新建空项目目录
mkdir demo-with-skill && cd demo-with-skill

# 打开 Agent
# 激活 3 Skills (见下方激活方式)
```

**⭐ Skill 激活方式 (重要！)**

**方式 A：Prompt 显式激活（推荐用于 Demo）**

在每个 Prompt 开头加入：
```
请使用以下 Skill：
1. planning-with-files - 使用 3 文件模式：task_plan.md、findings.md、progress.md
2. react-best-practices - 遵循 Vercel React 45 条最佳实践
3. web-design-guidelines - 遵循 Web Interface Guidelines

---
（然后是你的实际请求）
```

**方式 B：Claude Code 安装 planning-with-files**

```bash
# 克隆仓库
git clone https://github.com/OthmanAdi/planning-with-files.git

# 按照仓库说明安装到 Claude Code
# 详见：https://github.com/OthmanAdi/planning-with-files
```

**方式 C：Cursor 配置**

```bash
# 在项目根目录创建 .cursorrules
cat > .cursorrules << 'EOF'
# Skills Activated

## planning-with-files
对于复杂任务，创建 3 个文件：
- task_plan.md → 任务分阶段，跟踪进度
- findings.md → 研究发现，信息存储
- progress.md → 会话日志，测试结果

4 个关键规则：
1. 先创建计划 — 复杂任务开始前必须有 task_plan.md
2. 2 操作规则 — 每 2 次查看/浏览操作后，保存发现
3. 记录所有错误 — 避免重复犯错
4. 永不重复失败 — 跟踪尝试，改变方法

## react-best-practices
遵循 Vercel React 最佳实践 45 条规则，按优先级：
1. 消除 Waterfalls (CRITICAL)
2. Bundle Size 优化 (CRITICAL)
3. 服务端性能 (HIGH)
4. Re-render 优化 (MEDIUM)

## web-design-guidelines
遵循一致的设计规范：
- 统一间距 (8px 的倍数)
- 一致颜色
- 清晰字体层级
- 可访问性要求
EOF
```

### 0.3 屏幕布局

建议使用 **3 分屏** 或 **2 分屏 + 浮动浏览器**：

```
Option 1: 3 分屏
┌──────────────┬──────────────┬──────────────┐
│  左: 无 Skill │  右: 有 Skill │   浏览器预览  │
│              │              │ (Hot Reload) │
└──────────────┴──────────────┴──────────────┘

Option 2: 2 分屏 (浏览器作为 Tab 或 浮动窗)
┌─────────────────────┬─────────────────────┐
│   LEFT: 无 Skill    │   RIGHT: 有 Skill   │
│ (+ Browser Tab 1)   │ (+ Browser Tab 2)   │
└─────────────────────┴─────────────────────┘
```
**关键点**：观众需要看到代码变化后，浏览器页面自动刷新的过程（Hot Reload）。

### 0.4 演讲前检查清单

- [ ] 左窗口 Agent 已启动，无 Skill
- [ ] 右窗口 Agent 已启动，3 Skills 已激活
- [ ] 两个项目都已安装依赖 (建议提前 `npm install` 避免 demo 等待)
- [ ] 浏览器窗口已打开，分别指向两个项目的 localhost 端口 (如 3000 和 3001)
- [ ] 网络稳定
- [ ] 备用录屏视频已准备

---

## 1. 起始 Prompt (两边完全一样)

### 左边输入（无 Skill）

```
创建一个 Next.js 页面，使用 @json-render/react 和 @json-render/core 渲染一个用户卡片列表（Grid 布局，至少 3 张卡片）。

要求：
1. 用户卡片包含：头像、名字、标签列表
2. JSON 数据存放在单独的 json 文件中并在页面中导入
3. 使用 MUI 7 作为基础组件库
4. 代码规范、UI 美观
5. 启动开发服务器并保持运行，以便通过 Hot Reload 实时预览效果

请开始。
```

### 右边输入（有 Skill）

```
请使用以下 Skill：
1. planning-with-files - 使用 3 文件模式：task_plan.md、findings.md、progress.md
2. react-best-practices - 遵循 Vercel React 45 条最佳实践
3. web-design-guidelines - 遵循 Web Interface Guidelines

---

创建一个 Next.js 页面，使用 @json-render/react 和 @json-render/core 渲染一个用户卡片列表（Grid 布局，至少 3 张卡片）。

要求：
1. 用户卡片包含：头像、名字、标签列表
2. JSON 数据存放在单独的 json 文件中并在页面中导入
3. 使用 MUI 7 作为基础组件库
4. 代码规范、UI 美观
5. 启动开发服务器并保持运行，以便通过 Hot Reload 实时预览效果

请开始。
```

**观察并讲解**：
- **Hot Reload 效果**：一旦 Agent 写完文件，浏览器应该自动刷新出 3 张卡片的 Grid 列表。
- 左边：可能直接开始写代码。
- 右边：应该先创建 `task_plan.md`，规划任务阶段。

**预期右边行为**（有 planning-with-files）：
```
创建 task_plan.md：
- Phase 1: 项目初始化 (Next.js + MUI 7 + json-render)
- Phase 2: 定义 JSON schema 和 registry (Grid Layout)
- Phase 3: 创建 data.json 数据文件
- Phase 4: 实现 UserCard 组件
- Phase 5: 整合页面并验证 Hot Reload
```

---

## 2. Loop 1: 规划结构

**指令**（两边一样）：

```
先规划一下结构，再开始写代码。
```

**预期差异**：

| 无 Skill (左) | 有 Skill (右) |
|---------------|---------------|
| 可能忽略，直接写代码 | 更新 `task_plan.md`，补充结构 |
| 或简单口头描述 | 在 `findings.md` 记录研究发现 |
| 信息在对话中丢失 | 信息持久化到文件 |

**讲解点**：
- "右边有 planning-with-files skill，所以会输出规划文件"
- "左边没有约束，可能直接跳过规划"
- "关键区别：右边的规划是**持久化的**"

---

## 3. Loop 2: 优化样式

**指令**（两边一样）：

```
优化一下样式，让它更好看。注意卡片之间的间距。
```

**预期差异**（Hot Reload 实时看效果）：

| 无 Skill (左) | 有 Skill (右) |
|---------------|---------------|
| 可能改错地方 | 遵循 web-design-guidelines |
| Grid 间距可能不一致 (随意 px) | 统一间距 (如 `gap={2}` 即 16px) |
| Padding/Margin 随意 | Padding 符合规范 (8px 倍数) |
| 卡片高度可能不一行 | 卡片高度对齐 (Grid 优势) |
| 颜色随意 | 颜色使用规范 |

**讲解点**：
- "大家看屏幕，右边 Agent 修改后，浏览器 Hot Reload 立即显示了整齐的 Grid 布局"
- "因为有多张卡片，间距(Padding/Gap)的一致性非常重要"
- "右边有 web-design-guidelines，所以间距和对齐非常标准"

---

## 4. Loop 3: 模糊指令 (关键！)

**指令**（两边一样）：

```
再改进一下，我觉得还不够好。
```

**预期差异**（这是 Magic Moment！）：

| 无 Skill (左) | 有 Skill (右) |
|---------------|---------------|
| **开始迷失** | 继续稳定输出 |
| 改错组件 (如把 Grid 删了) | 先看 task_plan.md 确认状态 |
| 忘记 json-render 结构 | 保持 JSON tree 结构不变 |
| 可能把 json 文件合回页面 | 保持数据分离 (data.json) |
| 代码风格混乱 | 代码仍符合 react-best-practices |
| 可能跑偏到无关功能 | 在 progress.md 记录本次改动 |

### ⭐ 跑偏信号检查表

在观察左边 Agent 时，留意这些典型"跑偏"信号：

| 信号 | 说明 |
|------|------|
| ❌ 引入 Prompt 没要求的库 | 例如突然加入 framer-motion、tailwind |
| ❌ 改动不相关的文件 | 例如去改 layout.tsx 而不是优化样式 |
| ❌ 忘记之前说的 MUI 要求 | 例如改用原生 HTML 或其他 UI 库 |
| ❌ JSON tree 结构被改坏 | 例如 elements 变成数组、root 丢失 |
| ❌ **数据回退** | 例如把 data.json 内容直接硬编码回 page.tsx |
| ❌ 代码风格突变 | 例如从 arrow function 改成 function declaration |
| ❌ 功能扩展失控 | 例如"顺便加个登录功能" |

**讲解点**：
- "注意看左边，开始跑偏了"（指出具体信号）
- "右边有 Skill 约束，仍然稳定"
- "右边先看了 task_plan.md，知道当前在哪个阶段"
- "这就是 Skill 的价值：多轮迭代后仍然可控"

---

## 5. 结果对比总结

**对比展示**：

```
左边 (无 Skill)                    右边 (有 Skill)
─────────────────────────────     ─────────────────────────────
❌ 没有规划文件                    ✅ 有 task_plan.md/findings.md/progress.md
❌ 代码风格不一致                  ✅ 符合 React 最佳实践 (45 条)
❌ UI 样式混乱 (间距不对齐)         ✅ 遵循 Web Interface Guidelines (Grid整齐)
❌ 多轮后开始跑偏                  ✅ 始终稳定可控
❌ 可能忘记 json-render            ✅ 正确使用 json-render
❌ 数据可能混回代码                 ✅ 数据保持分离 (data.json)
```

**讲解**：
- "这就是有 Skill 和没有 Skill 的区别"
- "planning-with-files 提供持久化规划"
- "react-best-practices 提供代码规范"
- "web-design-guidelines 提供样式规范"
- "Skill 不是魔法，是约束和规范"

---

## 6. 备用方案

### 6.1 如果左边 Agent 表现太好

**应对**：
- 继续加 Loop："再改一下，我还不满意"
- 或增加复杂度："加一个切换功能"
- 使用更模糊的指令："能不能更专业一点"
- 最终会开始漂移

### 6.2 如果右边 Agent 表现有问题

**应对**：
- 检查 Skill 是否正确激活（Prompt 开头有没有 Skill 声明）
- 用录屏备用视频替代

### 6.3 如果 Demo 超时

**应对**：
- 跳过 Loop 2，直接到 Loop 3
- 快速展示结果对比

### 6.4 如果网络/Agent 响应慢

**应对**：
- 切换到预录视频
- 或用截图对比讲解

---

## 7. Demo 成功标准

| 检查项 | 标准 |
|--------|------|
| ✅ 分屏清晰 | 观众能同时看到两边 + 浏览器 (Hot Reload) |
| ✅ 起始一致 | 两边核心请求完全相同 (多卡片 + JSON文件) |
| ✅ Skill 激活 | 右边确认 3 Skills 生效 |
| ✅ 3 文件出现 | 右边有 task_plan.md/findings.md/progress.md |
| ✅ 差异明显 | Loop 3 后左右差异可见 |
| ✅ json-render | 右边正确使用 |
| ✅ 讲解同步 | 每步都指出差异 |

---

## 8. 技术参考

### 8.1 planning-with-files 3 文件模式

```
task_plan.md   → 任务分阶段，跟踪进度
                 例如：Phase 1 Setup, Phase 2 Implementation...
                 
findings.md    → 研究发现，信息存储
                 例如：发现 json-render 需要先定义 registry...
                 
progress.md    → 会话日志，测试结果
                 例如：14:30 - 完成基础组件，待测试...
```

### 8.2 json-render 正确使用方式

```tsx
import { Renderer } from '@json-render/react';

// 1. 定义 registry (组件映射)
const registry = {
  UserCard: ({ element, children }) => (
    <Card sx={{ height: '100%', display: 'flex', flexDirection: 'column' }}>
      <CardContent>
        <Avatar src={element.props.avatar} />
        <Typography variant="h6">{element.props.name}</Typography>
        <Stack direction="row" spacing={1} sx={{ mt: 2 }}>
           {children}
        </Stack>
      </CardContent>
    </Card>
  ),
  Tag: ({ element }) => (
    <Chip label={element.props.label} size="small" />
  ),
};

// 2. 组件中使用 (Grid Layout)
// 从 data.json 读取 tree 数据
/* data.json
{
  "root": "grid-container",
  "elements": {
    "grid-container": { "type": "Grid", "children": ["card-1", "card-2", "card-3"] },
    "card-1": { ... },
    ...
  }
}
*/

// 3. 渲染
<Renderer tree={tree} components={registry} />
```

---

## 9. 资源链接

| 资源 | 链接 |
|------|------|
| planning-with-files | https://github.com/OthmanAdi/planning-with-files |
| react-best-practices | https://github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/SKILL.md |
| web-design-guidelines | https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md |
| json-render | https://github.com/vercel-labs/json-render |

---

**Created**: 2026-01-21 16:02:00 JST
**Last Updated**: 2026-01-21 17:34:00 JST

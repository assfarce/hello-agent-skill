# Flutter 多平台 UI 设计文档

## 项目概述

本项目旨在使用 Flutter 创建一个跨 macOS、iOS 和 Web 平台的多端应用程序。

## 目标平台

- **macOS**: 桌面应用（原生 macOS 体验）
- **iOS**: 移动应用（原生 iOS 体验）
- **Web**: 浏览器应用（响应式 Web 体验）

## 架构设计

### 1. 分层架构

```
┌─────────────────────────────────────┐
│       Presentation Layer            │
│  (UI Components & Screens)          │
├─────────────────────────────────────┤
│       Business Logic Layer          │
│  (State Management & Controllers)   │
├─────────────────────────────────────┤
│       Data Layer                    │
│  (Models, Repositories, Services)   │
├─────────────────────────────────────┤
│       Platform Layer                │
│  (Platform-specific implementations)│
└─────────────────────────────────────┘
```

### 2. 核心模块

#### 2.1 UI 层 (Presentation)
- **响应式设计**: 使用 Flutter 的 `LayoutBuilder` 和 `MediaQuery` 实现自适应布局
- **平台感知组件**:
  - iOS: 使用 Cupertino 风格组件
  - macOS: 使用 macOS 风格组件
  - Web: 使用 Material Design 并优化鼠标交互
- **主题系统**:
  - 支持亮色/暗色模式
  - 平台特定的主题适配

#### 2.2 状态管理
推荐使用以下方案之一：
- **Provider**: 轻量级，适合中小型应用
- **Riverpod**: 现代化，类型安全
- **Bloc**: 适合大型企业应用，清晰的事件流

#### 2.3 数据层
- **本地存储**:
  - 使用 `shared_preferences` 存储简单配置
  - 使用 `hive` 或 `sqflite` 存储结构化数据
- **网络请求**:
  - 使用 `dio` 或 `http` 包
  - 统一的 API 服务层
  - 错误处理和重试机制

## UI/UX 设计

### 1. 导航结构

```
App Shell
├── Home / Dashboard
├── Feature A
│   ├── List View
│   └── Detail View
├── Feature B
│   ├── List View
│   └── Detail View
└── Settings
    ├── Preferences
    ├── Account
    └── About
```

### 2. 响应式断点

| 平台/尺寸 | 宽度范围 | 布局策略 |
|----------|---------|---------|
| Mobile (iOS) | < 600px | 单列布局，底部导航 |
| Tablet | 600-1024px | 双列布局，侧边导航 |
| Desktop (macOS/Web) | > 1024px | 多列布局，持久侧边栏 |

### 3. 平台特定的 UI 适配

#### iOS
- 使用 `CupertinoApp` 和 Cupertino 组件
- 底部标签栏导航
- iOS 风格的滑动返回手势
- 原生字体（SF Pro）

#### macOS
- 使用 `MacosApp`（macos_ui 包）
- 侧边栏 + 工具栏布局
- 原生窗口控件
- 支持键盘快捷键
- macOS 原生菜单栏

#### Web
- Material Design 风格
- 响应式布局
- 优化的鼠标悬停效果
- 键盘导航支持
- SEO 优化（使用 `flutter_web` 元标签）

## 项目结构

```
lib/
├── main.dart                    # 应用入口
├── app.dart                     # App 配置和路由
├── core/                        # 核心功能
│   ├── constants/              # 常量定义
│   ├── theme/                  # 主题配置
│   ├── utils/                  # 工具函数
│   └── platform/               # 平台检测
├── features/                    # 功能模块
│   ├── home/
│   │   ├── presentation/       # UI 组件
│   │   ├── business_logic/     # 业务逻辑
│   │   └── data/              # 数据层
│   ├── feature_a/
│   └── feature_b/
├── shared/                      # 共享组件
│   ├── widgets/                # 可复用组件
│   ├── models/                 # 数据模型
│   └── services/               # 共享服务
└── platform_specific/           # 平台特定代码
    ├── ios/
    ├── macos/
    └── web/
```

## 技术栈

### 核心依赖
```yaml
dependencies:
  flutter:
    sdk: flutter

  # UI
  cupertino_icons: ^1.0.6
  macos_ui: ^2.0.0

  # 状态管理
  provider: ^6.1.0
  # 或 riverpod: ^2.4.0

  # 路由
  go_router: ^13.0.0

  # 本地存储
  shared_preferences: ^2.2.0
  hive: ^2.2.3
  hive_flutter: ^1.1.0

  # 网络
  dio: ^5.4.0

  # 工具
  freezed_annotation: ^2.4.0
  json_annotation: ^4.8.0
```

### 开发依赖
```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter

  # 代码生成
  build_runner: ^2.4.0
  freezed: ^2.4.0
  json_serializable: ^6.7.0

  # 测试
  mockito: ^5.4.0
  integration_test:
    sdk: flutter

  # 代码质量
  flutter_lints: ^3.0.0
```

## 开发阶段

### Phase 1: 基础框架搭建
- [ ] 创建 Flutter 项目并配置多平台支持
- [ ] 设置项目结构
- [ ] 配置路由系统
- [ ] 实现主题系统

### Phase 2: 核心功能实现
- [ ] 实现主界面框架
- [ ] 开发平台特定的导航组件
- [ ] 实现响应式布局系统
- [ ] 添加状态管理

### Phase 3: 功能模块开发
- [ ] 开发各个功能模块
- [ ] 实现数据持久化
- [ ] 添加网络请求功能

### Phase 4: 平台优化
- [ ] iOS 平台优化和测试
- [ ] macOS 平台优化和测试
- [ ] Web 平台优化和测试
- [ ] 性能优化

### Phase 5: 测试和发布
- [ ] 单元测试
- [ ] 集成测试
- [ ] UI 测试
- [ ] 准备发布

## 最佳实践

### 1. 代码组织
- 遵循 Flutter 官方代码规范
- 使用 `flutter_lints` 进行代码检查
- 功能模块化，保持低耦合

### 2. 性能优化
- 使用 `const` 构造函数减少重建
- 合理使用 `ListView.builder` 等懒加载组件
- Web 平台使用 CanvasKit 渲染器获得更好的性能

### 3. 平台适配
- 使用 `Platform.is*` 或 `kIsWeb` 进行平台检测
- 提取平台特定逻辑到专门的文件
- 使用条件导入 (`import 'file.dart' if (dart.library.io) 'file_io.dart'`)

### 4. 可访问性
- 支持屏幕阅读器
- 提供充足的点击区域
- 支持键盘导航（Web/Desktop）
- 适配系统字体大小设置

## 资源和参考

- [Flutter 官方文档](https://docs.flutter.dev/)
- [Flutter Desktop](https://docs.flutter.dev/desktop)
- [Flutter Web](https://docs.flutter.dev/web)
- [Material Design](https://m3.material.io/)
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

## 下一步

1. 讨论并确认设计方案
2. 细化功能需求
3. 创建原型和线框图
4. 开始实现基础框架

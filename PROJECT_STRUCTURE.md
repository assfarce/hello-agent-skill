# Flutter 多平台项目结构详细说明

本文档详细说明项目的目录结构、文件组织和命名规范。

## 完整项目结构

```
my_flutter_app/
├── android/                      # Android 平台特定代码（保留但不主要支持）
├── ios/                          # iOS 平台特定代码
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   ├── Info.plist           # iOS 配置
│   │   ├── Assets.xcassets/     # iOS 资源
│   │   └── Runner.entitlements  # iOS 权限
│   ├── Runner.xcodeproj/        # Xcode 项目
│   └── Podfile                  # CocoaPods 依赖
├── macos/                        # macOS 平台特定代码
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   ├── Info.plist           # macOS 配置
│   │   ├── MainFlutterWindow.swift
│   │   ├── Assets.xcassets/     # macOS 资源
│   │   ├── DebugProfile.entitlements
│   │   └── Release.entitlements
│   ├── Runner.xcodeproj/        # Xcode 项目
│   └── Podfile                  # CocoaPods 依赖
├── web/                          # Web 平台特定代码
│   ├── index.html               # HTML 入口
│   ├── manifest.json            # PWA 配置
│   ├── favicon.png              # 网站图标
│   └── icons/                   # PWA 图标
├── lib/                          # Flutter 主代码
│   ├── main.dart                # 应用入口
│   ├── app.dart                 # App 配置
│   ├── core/                    # 核心模块
│   │   ├── constants/           # 常量定义
│   │   │   ├── app_constants.dart
│   │   │   ├── api_constants.dart
│   │   │   └── route_constants.dart
│   │   ├── theme/               # 主题配置
│   │   │   ├── app_theme.dart
│   │   │   ├── color_scheme.dart
│   │   │   ├── text_theme.dart
│   │   │   └── platform_theme.dart
│   │   ├── utils/               # 工具函数
│   │   │   ├── logger.dart
│   │   │   ├── validators.dart
│   │   │   ├── formatters.dart
│   │   │   └── extensions.dart
│   │   ├── platform/            # 平台检测和适配
│   │   │   ├── platform_info.dart
│   │   │   └── adaptive_widgets.dart
│   │   ├── router/              # 路由配置
│   │   │   ├── app_router.dart
│   │   │   └── route_guards.dart
│   │   └── errors/              # 错误处理
│   │       ├── exceptions.dart
│   │       └── error_handler.dart
│   ├── features/                # 功能模块（Feature-first 架构）
│   │   ├── home/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   ├── home_page.dart
│   │   │   │   │   └── home_page_ios.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   ├── stats_card.dart
│   │   │   │   │   ├── recent_activity_list.dart
│   │   │   │   │   └── quick_actions.dart
│   │   │   │   └── providers/
│   │   │   │       └── home_provider.dart
│   │   │   ├── business_logic/
│   │   │   │   ├── models/
│   │   │   │   │   ├── stat_model.dart
│   │   │   │   │   └── activity_model.dart
│   │   │   │   └── services/
│   │   │   │       └── home_service.dart
│   │   │   └── data/
│   │   │       ├── repositories/
│   │   │       │   └── home_repository.dart
│   │   │       └── datasources/
│   │   │           ├── home_local_datasource.dart
│   │   │           └── home_remote_datasource.dart
│   │   ├── auth/
│   │   │   ├── presentation/
│   │   │   │   ├── pages/
│   │   │   │   │   ├── login_page.dart
│   │   │   │   │   └── register_page.dart
│   │   │   │   ├── widgets/
│   │   │   │   │   ├── auth_form.dart
│   │   │   │   │   └── biometric_button.dart
│   │   │   │   └── providers/
│   │   │   │       └── auth_provider.dart
│   │   │   ├── business_logic/
│   │   │   │   ├── models/
│   │   │   │   │   └── user_model.dart
│   │   │   │   └── services/
│   │   │   │       ├── auth_service.dart
│   │   │   │       └── biometric_service.dart
│   │   │   └── data/
│   │   │       └── repositories/
│   │   │           └── auth_repository.dart
│   │   ├── profile/
│   │   │   └── ... (类似结构)
│   │   └── settings/
│   │       └── ... (类似结构)
│   ├── shared/                  # 共享组件和功能
│   │   ├── widgets/             # 可复用 UI 组件
│   │   │   ├── buttons/
│   │   │   │   ├── primary_button.dart
│   │   │   │   ├── secondary_button.dart
│   │   │   │   └── icon_button.dart
│   │   │   ├── cards/
│   │   │   │   ├── base_card.dart
│   │   │   │   └── info_card.dart
│   │   │   ├── inputs/
│   │   │   │   ├── text_field.dart
│   │   │   │   └── search_field.dart
│   │   │   ├── layouts/
│   │   │   │   ├── responsive_layout.dart
│   │   │   │   └── adaptive_scaffold.dart
│   │   │   ├── loading/
│   │   │   │   ├── loading_indicator.dart
│   │   │   │   └── skeleton_loader.dart
│   │   │   ├── navigation/
│   │   │   │   ├── app_bar.dart
│   │   │   │   ├── bottom_nav_bar.dart
│   │   │   │   └── side_menu.dart
│   │   │   └── dialogs/
│   │   │       ├── alert_dialog.dart
│   │   │       └── confirmation_dialog.dart
│   │   ├── models/              # 共享数据模型
│   │   │   ├── base_model.dart
│   │   │   └── api_response.dart
│   │   ├── services/            # 共享服务
│   │   │   ├── api_service.dart
│   │   │   ├── storage_service.dart
│   │   │   ├── notification_service.dart
│   │   │   └── analytics_service.dart
│   │   └── providers/           # 共享状态管理
│   │       ├── theme_provider.dart
│   │       └── app_provider.dart
│   └── platform_specific/       # 平台特定实现
│       ├── ios/
│       │   ├── ios_specific_widget.dart
│       │   └── ios_services.dart
│       ├── macos/
│       │   ├── macos_window_config.dart
│       │   ├── macos_menu_bar.dart
│       │   └── macos_services.dart
│       └── web/
│           ├── web_specific_widget.dart
│           └── web_services.dart
├── assets/                       # 资源文件
│   ├── images/                  # 图片资源
│   │   ├── logo.png
│   │   ├── logo@2x.png
│   │   ├── logo@3x.png
│   │   └── icons/
│   ├── fonts/                   # 字体文件
│   │   ├── Roboto-Regular.ttf
│   │   ├── Roboto-Bold.ttf
│   │   └── SFPro-Regular.ttf
│   ├── animations/              # Lottie 动画
│   │   └── loading.json
│   └── translations/            # 国际化文件
│       ├── en.json
│       └── zh.json
├── test/                         # 单元测试
│   ├── widget_test.dart
│   ├── core/
│   ├── features/
│   └── shared/
├── integration_test/             # 集成测试
│   └── app_test.dart
├── scripts/                      # 构建和部署脚本
│   ├── build_all.sh
│   ├── deploy_web.sh
│   └── generate_icons.sh
├── docs/                         # 项目文档
│   ├── DESIGN.md
│   ├── UI_DESIGN.md
│   ├── PLATFORM_FEATURES.md
│   └── API.md
├── .github/                      # GitHub 配置
│   └── workflows/               # CI/CD
│       ├── flutter_ci.yml
│       └── deploy.yml
├── pubspec.yaml                  # Flutter 项目配置
├── analysis_options.yaml         # 代码分析配置
├── README.md                     # 项目说明
├── CHANGELOG.md                  # 版本更新日志
└── .gitignore                   # Git 忽略文件
```

## 核心文件详解

### 1. main.dart - 应用入口

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:flutter/cupertino.dart';
import 'package:url_strategy/url_strategy.dart';

import 'app.dart';
import 'core/platform/platform_info.dart';
import 'platform_specific/macos/macos_window_config.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Web: 移除 URL 中的 #
  if (kIsWeb) {
    setPathUrlStrategy();
  }

  // macOS: 配置窗口
  if (PlatformInfo.isMacOS) {
    await MacOSWindowConfig.initialize();
  }

  // 运行应用
  runApp(const MyApp());
}
```

### 2. app.dart - App 配置

```dart
import 'package:flutter/material.dart';
import 'package:flutter/cupertino.dart';
import 'package:provider/provider.dart';

import 'core/router/app_router.dart';
import 'core/theme/app_theme.dart';
import 'core/platform/platform_info.dart';
import 'shared/providers/theme_provider.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => ThemeProvider()),
        // 其他 providers
      ],
      child: Consumer<ThemeProvider>(
        builder: (context, themeProvider, _) {
          // 根据平台选择 App 类型
          if (PlatformInfo.isIOS) {
            return _buildCupertinoApp(themeProvider);
          } else if (PlatformInfo.isMacOS) {
            return _buildMacOSApp(themeProvider);
          } else {
            return _buildMaterialApp(themeProvider);
          }
        },
      ),
    );
  }

  Widget _buildMaterialApp(ThemeProvider themeProvider) {
    return MaterialApp.router(
      title: 'My Flutter App',
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: themeProvider.themeMode,
      routerConfig: AppRouter.router,
    );
  }

  Widget _buildCupertinoApp(ThemeProvider themeProvider) {
    return CupertinoApp.router(
      title: 'My Flutter App',
      theme: AppTheme.cupertinoTheme,
      routerConfig: AppRouter.router,
    );
  }

  Widget _buildMacOSApp(ThemeProvider themeProvider) {
    return MaterialApp.router(
      title: 'My Flutter App',
      theme: AppTheme.macOSTheme,
      darkTheme: AppTheme.macOSDarkTheme,
      themeMode: themeProvider.themeMode,
      routerConfig: AppRouter.router,
    );
  }
}
```

### 3. core/platform/platform_info.dart - 平台检测

```dart
import 'dart:io' show Platform;
import 'package:flutter/foundation.dart' show kIsWeb;

class PlatformInfo {
  // 平台检测
  static bool get isIOS => !kIsWeb && Platform.isIOS;
  static bool get isMacOS => !kIsWeb && Platform.isMacOS;
  static bool get isAndroid => !kIsWeb && Platform.isAndroid;
  static bool get isWeb => kIsWeb;

  // 设备类型
  static bool get isMobile => isIOS || isAndroid;
  static bool get isDesktop => isMacOS;
  static bool get isApple => isIOS || isMacOS;

  // 平台名称
  static String get platformName {
    if (isIOS) return 'iOS';
    if (isMacOS) return 'macOS';
    if (isAndroid) return 'Android';
    if (isWeb) return 'Web';
    return 'Unknown';
  }

  // 是否支持触摸
  static bool get supportsTouch => isMobile;

  // 是否支持鼠标
  static bool get supportsMouse => isDesktop || isWeb;
}
```

### 4. core/router/app_router.dart - 路由配置

```dart
import 'package:go_router/go_router.dart';
import 'package:flutter/material.dart';

import '../../features/home/presentation/pages/home_page.dart';
import '../../features/auth/presentation/pages/login_page.dart';
import '../../features/profile/presentation/pages/profile_page.dart';
import '../../features/settings/presentation/pages/settings_page.dart';

class AppRouter {
  static final GoRouter router = GoRouter(
    initialLocation: '/',
    routes: [
      GoRoute(
        path: '/',
        name: 'home',
        builder: (context, state) => const HomePage(),
      ),
      GoRoute(
        path: '/login',
        name: 'login',
        builder: (context, state) => const LoginPage(),
      ),
      GoRoute(
        path: '/profile',
        name: 'profile',
        builder: (context, state) => const ProfilePage(),
      ),
      GoRoute(
        path: '/settings',
        name: 'settings',
        builder: (context, state) => const SettingsPage(),
        routes: [
          GoRoute(
            path: 'appearance',
            name: 'settings-appearance',
            builder: (context, state) => const AppearanceSettingsPage(),
          ),
        ],
      ),
    ],
    errorBuilder: (context, state) => const NotFoundPage(),
  );
}
```

### 5. core/theme/app_theme.dart - 主题配置

```dart
import 'package:flutter/material.dart';
import 'package:flutter/cupertino.dart';

import 'color_scheme.dart';
import 'text_theme.dart';

class AppTheme {
  // Material 亮色主题
  static ThemeData get lightTheme => ThemeData(
        useMaterial3: true,
        colorScheme: AppColorScheme.light,
        textTheme: AppTextTheme.material,
        appBarTheme: const AppBarTheme(
          centerTitle: false,
          elevation: 0,
        ),
        cardTheme: CardTheme(
          elevation: 2,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(12),
          ),
        ),
      );

  // Material 暗色主题
  static ThemeData get darkTheme => ThemeData(
        useMaterial3: true,
        colorScheme: AppColorScheme.dark,
        textTheme: AppTextTheme.material,
        appBarTheme: const AppBarTheme(
          centerTitle: false,
          elevation: 0,
        ),
      );

  // Cupertino 主题 (iOS)
  static CupertinoThemeData get cupertinoTheme => const CupertinoThemeData(
        primaryColor: CupertinoColors.activeBlue,
        brightness: Brightness.light,
      );

  // macOS 主题
  static ThemeData get macOSTheme => ThemeData(
        useMaterial3: true,
        colorScheme: AppColorScheme.light,
        textTheme: AppTextTheme.macOS,
      );

  static ThemeData get macOSDarkTheme => ThemeData(
        useMaterial3: true,
        colorScheme: AppColorScheme.dark,
        textTheme: AppTextTheme.macOS,
      );
}
```

### 6. Feature 模块示例结构

```dart
// features/home/presentation/pages/home_page.dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

import '../../../../core/platform/platform_info.dart';
import '../providers/home_provider.dart';
import '../widgets/stats_card.dart';
import '../widgets/recent_activity_list.dart';
import '../widgets/quick_actions.dart';

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => HomeProvider(),
      child: const _HomePageView(),
    );
  }
}

class _HomePageView extends StatefulWidget {
  const _HomePageView();

  @override
  State<_HomePageView> createState() => _HomePageViewState();
}

class _HomePageViewState extends State<_HomePageView> {
  @override
  void initState() {
    super.initState();
    Future.microtask(() {
      context.read<HomeProvider>().loadData();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('首页'),
        actions: [
          IconButton(
            icon: const Icon(Icons.settings),
            onPressed: () => context.go('/settings'),
          ),
        ],
      ),
      body: Consumer<HomeProvider>(
        builder: (context, provider, _) {
          if (provider.isLoading) {
            return const Center(child: CircularProgressIndicator());
          }

          return SingleChildScrollView(
            padding: const EdgeInsets.all(16),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                const StatsCards(),
                const SizedBox(height: 24),
                const RecentActivityList(),
                const SizedBox(height: 24),
                const QuickActions(),
              ],
            ),
          );
        },
      ),
    );
  }
}
```

## 文件命名规范

### Dart 文件命名
- **使用 snake_case**: `user_profile_page.dart`, `api_service.dart`
- **页面文件**: 以 `_page.dart` 结尾，如 `home_page.dart`
- **Widget 文件**: 描述性名称，如 `stats_card.dart`
- **Model 文件**: 以 `_model.dart` 结尾，如 `user_model.dart`
- **Service 文件**: 以 `_service.dart` 结尾，如 `auth_service.dart`
- **Provider 文件**: 以 `_provider.dart` 结尾，如 `theme_provider.dart`
- **Repository 文件**: 以 `_repository.dart` 结尾

### 类命名
- **使用 PascalCase**: `UserProfilePage`, `ApiService`
- **Widget 类**: 名词，如 `StatsCard`, `LoadingIndicator`
- **Provider 类**: 以 `Provider` 结尾，如 `AuthProvider`
- **Model 类**: 以 `Model` 结尾，如 `UserModel`

### 变量命名
- **使用 camelCase**: `userName`, `isLoading`
- **常量**: 使用 `lowerCamelCase`，如 `maxAttempts`
- **私有变量**: 以 `_` 开头，如 `_userId`

### 资源文件命名
- **图片**: 使用 snake_case，如 `user_avatar.png`, `logo_dark.svg`
- **图标**: 使用 `ic_` 前缀，如 `ic_home.png`

## pubspec.yaml 配置示例

```yaml
name: my_flutter_app
description: A multi-platform Flutter application
version: 1.0.0+1

environment:
  sdk: '>=3.2.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter

  # UI
  cupertino_icons: ^1.0.6
  macos_ui: ^2.0.0

  # 状态管理
  provider: ^6.1.0

  # 路由
  go_router: ^13.0.0

  # 本地存储
  shared_preferences: ^2.2.0
  hive: ^2.2.3
  hive_flutter: ^1.1.0

  # 网络
  dio: ^5.4.0
  connectivity_plus: ^5.0.0

  # 工具
  freezed_annotation: ^2.4.0
  json_annotation: ^4.8.0
  intl: ^0.18.0

  # iOS/macOS 特定
  local_auth: ^2.1.0
  image_picker: ^1.0.0

  # macOS 特定
  window_manager: ^0.3.0
  file_picker: ^6.0.0

  # Web 特定
  url_strategy: ^0.2.0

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

flutter:
  uses-material-design: true

  # 资源文件
  assets:
    - assets/images/
    - assets/animations/
    - assets/translations/

  # 字体
  fonts:
    - family: Roboto
      fonts:
        - asset: assets/fonts/Roboto-Regular.ttf
        - asset: assets/fonts/Roboto-Bold.ttf
          weight: 700

# 平台配置
flutter:
  platforms:
    ios:
      deployment_target: 13.0
    macos:
      deployment_target: 10.14
```

## 代码生成和工具

### 生成代码
```bash
# 生成 freezed 和 json_serializable 代码
flutter pub run build_runner build --delete-conflicting-outputs

# 监听模式（开发时使用）
flutter pub run build_runner watch
```

### 代码分析
```yaml
# analysis_options.yaml
include: package:flutter_lints/flutter.yaml

linter:
  rules:
    - prefer_const_constructors
    - prefer_const_literals_to_create_immutables
    - avoid_print
    - avoid_unnecessary_containers
    - use_key_in_widget_constructors
    - prefer_single_quotes
```

## Git 提交规范

### 提交信息格式
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type 类型
- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建过程或辅助工具

### 示例
```
feat(home): add stats cards to home page

- Implement StatsCard widget
- Add data fetching in HomeProvider
- Update responsive layout

Closes #123
```

## 最佳实践

### 1. 目录组织
- **Feature-first**: 按功能模块组织，而非按类型（page/widget/service）
- **共享优先**: 可复用的组件放在 `shared/` 目录
- **平台分离**: 平台特定代码放在 `platform_specific/` 目录

### 2. 文件大小
- 单个文件不超过 300 行
- 复杂 widget 拆分为多个小 widget
- 使用 part/part of 分割大文件（谨慎使用）

### 3. 依赖管理
- Provider/Model 的创建在需要的最小范围
- 避免全局单例（除非确实需要）
- 使用依赖注入

### 4. 资源管理
- 图片使用多倍图（@2x, @3x）
- Web 使用 WebP 格式
- 大图片使用懒加载

## 总结

良好的项目结构能够：
1. 提高代码可维护性
2. 便于团队协作
3. 支持功能的快速迭代
4. 降低技术债务

遵循这些规范，可以构建一个清晰、可扩展的 Flutter 多平台应用。

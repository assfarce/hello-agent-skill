# 平台特定功能设计

本文档详细说明各平台独有的功能和适配方案。

## iOS 平台特定功能

### 1. 原生 iOS 体验

#### 1.1 Cupertino 设计语言
```dart
// 使用 Cupertino 组件
CupertinoApp(
  theme: CupertinoThemeData(
    primaryColor: CupertinoColors.activeBlue,
    brightness: Brightness.light,
  ),
  home: CupertinoTabScaffold(...),
)
```

#### 1.2 iOS 导航模式
- **Tab Bar Navigation**: 底部标签栏（最多 5 个标签）
- **Navigation Bar**: 顶部导航栏，带返回按钮
- **Modal Presentation**: 全屏或半屏模态页面
- **Sliding Panel**: 从底部滑出的面板

#### 1.3 iOS 特有手势
- **边缘滑动返回**: 从左边缘滑动返回上一页
- **下拉刷新**: CupertinoSliverRefreshControl
- **滑动操作**: 列表项左右滑动显示操作按钮
- **长按菜单**: 长按显示上下文菜单

### 2. iOS 系统集成

#### 2.1 Face ID / Touch ID
```dart
// 使用 local_auth 包
dependencies:
  local_auth: ^2.1.0

// 实现生物认证
class BiometricAuth {
  final LocalAuthentication auth = LocalAuthentication();

  Future<bool> authenticate() async {
    try {
      return await auth.authenticate(
        localizedReason: '请验证身份以继续',
        options: const AuthenticationOptions(
          stickyAuth: true,
          biometricOnly: true,
        ),
      );
    } catch (e) {
      return false;
    }
  }
}
```

#### 2.2 通知推送
```dart
// 使用 flutter_local_notifications
dependencies:
  flutter_local_notifications: ^16.0.0

// iOS 特定配置
const DarwinInitializationSettings initializationSettingsIOS =
    DarwinInitializationSettings(
  requestAlertPermission: true,
  requestBadgePermission: true,
  requestSoundPermission: true,
);
```

#### 2.3 分享和系统集成
```dart
// 使用 share_plus
dependencies:
  share_plus: ^7.2.0

// 系统分享
await Share.share('分享内容',
  subject: '标题',
  sharePositionOrigin: box.localToGlobal(Offset.zero) & box.size,
);
```

#### 2.4 图片选择器
```dart
// 使用 image_picker
dependencies:
  image_picker: ^1.0.0

// 配置 Info.plist
<key>NSPhotoLibraryUsageDescription</key>
<string>需要访问相册以选择照片</string>
<key>NSCameraUsageDescription</key>
<string>需要访问相机以拍摄照片</string>
```

### 3. iOS 性能优化

#### 3.1 启动优化
- 使用 Flutter 的预编译模式
- 优化启动页面加载
- 延迟加载非关键资源

#### 3.2 内存管理
- 合理使用图片缓存
- 及时释放不用的资源
- 监控内存使用情况

#### 3.3 电池优化
- 减少后台活动
- 优化网络请求频率
- 使用低功耗 API

### 4. iOS 专有配置

#### Info.plist 关键配置
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <!-- 应用名称 -->
    <key>CFBundleName</key>
    <string>$(PRODUCT_NAME)</string>

    <!-- 显示名称 -->
    <key>CFBundleDisplayName</key>
    <string>我的应用</string>

    <!-- 支持的界面方向 -->
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>

    <!-- 状态栏样式 -->
    <key>UIStatusBarStyle</key>
    <string>UIStatusBarStyleDefault</string>

    <!-- 权限说明 -->
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>需要访问位置信息</string>
</dict>
</plist>
```

---

## macOS 平台特定功能

### 1. macOS 原生体验

#### 1.1 macOS UI 框架
```dart
// 使用 macos_ui 包
dependencies:
  macos_ui: ^2.0.0

// 基础应用结构
MacosApp(
  theme: MacosThemeData.light(),
  darkTheme: MacosThemeData.dark(),
  home: MacosWindow(
    sidebar: Sidebar(...),
    child: ContentArea(...),
  ),
)
```

#### 1.2 窗口管理
```dart
// 窗口配置
class WindowConfig {
  static const double minWidth = 800;
  static const double minHeight = 600;
  static const double defaultWidth = 1200;
  static const double defaultHeight = 800;

  // 使用 window_manager 包
  static Future<void> initialize() async {
    await windowManager.ensureInitialized();

    WindowOptions windowOptions = const WindowOptions(
      size: Size(defaultWidth, defaultHeight),
      minimumSize: Size(minWidth, minHeight),
      center: true,
      backgroundColor: Colors.transparent,
      skipTaskbar: false,
      titleBarStyle: TitleBarStyle.hidden,
    );

    windowManager.waitUntilReadyToShow(windowOptions, () async {
      await windowManager.show();
      await windowManager.focus();
    });
  }
}
```

#### 1.3 macOS 菜单栏
```dart
// 使用 macos_ui 的菜单系统
MacosApp(
  home: MacosWindow(
    sidebar: Sidebar(
      minWidth: 200,
      builder: (context, scrollController) {
        return SidebarItems(
          items: [
            SidebarItem(label: Text('主页')),
            SidebarItem(label: Text('设置')),
          ],
        );
      },
    ),
  ),
)

// 原生菜单栏（使用 platform_menus）
dependencies:
  platform_menus: ^1.0.0

// 配置菜单
PlatformMenuBar(
  menus: [
    PlatformMenu(
      label: '文件',
      menus: [
        PlatformMenuItem(
          label: '新建',
          shortcut: SingleActivator(LogicalKeyboardKey.keyN, meta: true),
          onSelected: () => handleNew(),
        ),
        PlatformMenuItem(
          label: '打开',
          shortcut: SingleActivator(LogicalKeyboardKey.keyO, meta: true),
          onSelected: () => handleOpen(),
        ),
      ],
    ),
  ],
)
```

### 2. macOS 系统集成

#### 2.1 文件系统访问
```dart
// 使用 file_picker
dependencies:
  file_picker: ^6.0.0

// 选择文件
FilePickerResult? result = await FilePicker.platform.pickFiles(
  type: FileType.custom,
  allowedExtensions: ['pdf', 'doc'],
  allowMultiple: true,
);

// 保存文件
String? outputPath = await FilePicker.platform.saveFile(
  dialogTitle: '保存文件',
  fileName: 'document.pdf',
);
```

#### 2.2 拖放功能
```dart
// 使用 desktop_drop
dependencies:
  desktop_drop: ^0.4.0

// 实现拖放
DropTarget(
  onDragDone: (detail) {
    for (final file in detail.files) {
      print('Dropped file: ${file.path}');
    }
  },
  child: Container(
    width: 200,
    height: 200,
    color: Colors.grey,
    child: Center(child: Text('拖放文件到这里')),
  ),
)
```

#### 2.3 系统托盘
```dart
// 使用 tray_manager
dependencies:
  tray_manager: ^0.2.0

// 配置托盘
await trayManager.setIcon(
  Platform.isMacOS
      ? 'assets/icons/tray_icon.png'
      : 'assets/icons/tray_icon.ico',
);

await trayManager.setContextMenu(
  Menu(items: [
    MenuItem(label: '显示窗口', onClick: () => windowManager.show()),
    MenuItem(label: '退出', onClick: () => exit(0)),
  ]),
);
```

#### 2.4 键盘快捷键
```dart
// 使用 hotkey_manager
dependencies:
  hotkey_manager: ^0.2.0

// 注册全局快捷键
await hotKeyManager.register(
  HotKey(
    key: LogicalKeyboardKey.keyN,
    modifiers: [HotKeyModifier.meta],
  ),
  keyDownHandler: (hotKey) {
    print('⌘+N pressed');
  },
);
```

### 3. macOS 特定配置

#### macos/Runner/Info.plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <!-- 应用名称 -->
    <key>CFBundleName</key>
    <string>$(PRODUCT_NAME)</string>

    <!-- 最低系统版本 -->
    <key>LSMinimumSystemVersion</key>
    <string>10.14</string>

    <!-- 应用分类 -->
    <key>LSApplicationCategoryType</key>
    <string>public.app-category.productivity</string>

    <!-- 文件关联 -->
    <key>CFBundleDocumentTypes</key>
    <array>
        <dict>
            <key>CFBundleTypeName</key>
            <string>Document</string>
            <key>LSHandlerRank</key>
            <string>Owner</string>
            <key>CFBundleTypeExtensions</key>
            <array>
                <string>myext</string>
            </array>
        </dict>
    </array>

    <!-- 网络权限 -->
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
    </dict>
</dict>
</plist>
```

#### macos/Runner/DebugProfile.entitlements
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <!-- 网络客户端权限 -->
    <key>com.apple.security.network.client</key>
    <true/>

    <!-- 网络服务器权限 -->
    <key>com.apple.security.network.server</key>
    <true/>

    <!-- 文件访问权限 -->
    <key>com.apple.security.files.user-selected.read-write</key>
    <true/>
</dict>
</plist>
```

---

## Web 平台特定功能

### 1. Web 优化

#### 1.1 渲染器选择
```bash
# HTML 渲染器（更小的包体积，更快的加载）
flutter build web --web-renderer html

# CanvasKit 渲染器（更好的性能和一致性）
flutter build web --web-renderer canvaskit

# 自动选择（推荐）
flutter build web --web-renderer auto
```

#### 1.2 PWA 配置
```json
// web/manifest.json
{
  "name": "我的 Flutter 应用",
  "short_name": "Flutter App",
  "start_url": ".",
  "display": "standalone",
  "background_color": "#FFFFFF",
  "theme_color": "#2196F3",
  "description": "一个跨平台的 Flutter 应用",
  "orientation": "portrait-primary",
  "prefer_related_applications": false,
  "icons": [
    {
      "src": "icons/Icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "icons/Icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

#### 1.3 Service Worker
```javascript
// web/flutter_service_worker.js
// 自动生成，配置缓存策略
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('flutter-cache').then((cache) => {
      return cache.addAll([
        '/',
        '/main.dart.js',
        '/assets/...',
      ]);
    })
  );
});
```

#### 1.4 Web 专属插件
```dart
// URL 策略
dependencies:
  url_strategy: ^0.2.0

// 移除 URL 中的 #
void main() {
  setPathUrlStrategy();
  runApp(MyApp());
}

// HTML 元素交互
import 'dart:html' as html;

void downloadFile(String url, String filename) {
  html.AnchorElement anchor = html.AnchorElement(href: url)
    ..setAttribute('download', filename)
    ..click();
}
```

### 2. Web SEO 优化

#### 2.1 Meta 标签
```html
<!-- web/index.html -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- SEO -->
  <title>我的 Flutter 应用</title>
  <meta name="description" content="应用描述">
  <meta name="keywords" content="关键词1, 关键词2">

  <!-- Open Graph -->
  <meta property="og:title" content="我的 Flutter 应用">
  <meta property="og:description" content="应用描述">
  <meta property="og:image" content="/assets/images/og-image.png">
  <meta property="og:url" content="https://example.com">

  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="我的 Flutter 应用">
  <meta name="twitter:description" content="应用描述">

  <!-- Favicon -->
  <link rel="icon" type="image/png" href="favicon.png"/>

  <!-- Apple Touch Icon -->
  <link rel="apple-touch-icon" href="icons/Icon-192.png">

  <!-- Theme Color -->
  <meta name="theme-color" content="#2196F3">
</head>
<body>
  <script src="main.dart.js" type="application/javascript"></script>
</body>
</html>
```

#### 2.2 预渲染/SSR
```dart
// 使用 flutter_web_prerender
// 或考虑使用 Jaspr 等 SSR 方案
```

### 3. Web 响应式设计

#### 3.1 断点检测
```dart
class ResponsiveBuilder extends StatelessWidget {
  final Widget mobile;
  final Widget? tablet;
  final Widget desktop;

  const ResponsiveBuilder({
    required this.mobile,
    this.tablet,
    required this.desktop,
  });

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        if (constraints.maxWidth < 600) {
          return mobile;
        } else if (constraints.maxWidth < 1024) {
          return tablet ?? desktop;
        } else {
          return desktop;
        }
      },
    );
  }
}
```

#### 3.2 鼠标交互
```dart
// 鼠标悬停效果
class HoverableCard extends StatefulWidget {
  @override
  _HoverableCardState createState() => _HoverableCardState();
}

class _HoverableCardState extends State<HoverableCard> {
  bool _isHovered = false;

  @override
  Widget build(BuildContext context) {
    return MouseRegion(
      onEnter: (_) => setState(() => _isHovered = true),
      onExit: (_) => setState(() => _isHovered = false),
      cursor: SystemMouseCursors.click,
      child: AnimatedContainer(
        duration: Duration(milliseconds: 200),
        transform: Matrix4.translationValues(0, _isHovered ? -4 : 0, 0),
        decoration: BoxDecoration(
          boxShadow: [
            BoxShadow(
              blurRadius: _isHovered ? 20 : 10,
              color: Colors.black26,
            ),
          ],
        ),
        child: Card(...),
      ),
    );
  }
}
```

### 4. Web 性能优化

#### 4.1 代码分割
```dart
// 使用 deferred loading
import 'package:flutter/material.dart';
import 'heavy_feature.dart' deferred as heavy;

class MyApp extends StatelessWidget {
  Future<void> loadHeavyFeature() async {
    await heavy.loadLibrary();
    // 使用 heavy.SomeWidget();
  }
}
```

#### 4.2 图片优化
```dart
// 使用 WebP 格式
Image.network(
  'image.webp',
  loadingBuilder: (context, child, loadingProgress) {
    if (loadingProgress == null) return child;
    return CircularProgressIndicator();
  },
)

// 响应式图片
Image.network(
  width > 1200 ? 'image_large.webp' : 'image_small.webp',
)
```

#### 4.3 懒加载
```dart
// 路由懒加载
final router = GoRouter(
  routes: [
    GoRoute(
      path: '/heavy',
      builder: (context, state) {
        return FutureBuilder(
          future: heavy.loadLibrary(),
          builder: (context, snapshot) {
            if (snapshot.connectionState == ConnectionState.done) {
              return heavy.HeavyPage();
            }
            return LoadingPage();
          },
        );
      },
    ),
  ],
);
```

---

## 跨平台功能统一

### 1. 平台检测
```dart
import 'dart:io' show Platform;
import 'package:flutter/foundation.dart' show kIsWeb;

class PlatformHelper {
  static bool get isIOS => !kIsWeb && Platform.isIOS;
  static bool get isMacOS => !kIsWeb && Platform.isMacOS;
  static bool get isWeb => kIsWeb;

  static bool get isMobile => isIOS;
  static bool get isDesktop => isMacOS;

  static bool get isApple => isIOS || isMacOS;
}
```

### 2. 条件导入
```dart
// shared_file.dart
import 'platform_specific_stub.dart'
    if (dart.library.io) 'platform_specific_io.dart'
    if (dart.library.html) 'platform_specific_web.dart';

void doSomething() {
  platformSpecificImplementation();
}
```

### 3. 统一的存储接口
```dart
abstract class StorageService {
  Future<void> save(String key, String value);
  Future<String?> read(String key);
  Future<void> delete(String key);

  factory StorageService() {
    if (kIsWeb) {
      return WebStorageService();
    } else {
      return NativeStorageService();
    }
  }
}
```

### 4. 统一的网络请求
```dart
class ApiService {
  final Dio _dio = Dio();

  ApiService() {
    _dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) {
        // 添加平台标识
        options.headers['X-Platform'] = PlatformHelper.currentPlatform;
        return handler.next(options);
      },
    ));
  }
}
```

---

## 依赖包总结

### iOS 专用
```yaml
dependencies:
  cupertino_icons: ^1.0.6
  local_auth: ^2.1.0  # 生物认证
  image_picker: ^1.0.0  # 图片选择
```

### macOS 专用
```yaml
dependencies:
  macos_ui: ^2.0.0  # macOS UI 组件
  window_manager: ^0.3.0  # 窗口管理
  platform_menus: ^1.0.0  # 原生菜单
  desktop_drop: ^0.4.0  # 拖放支持
  tray_manager: ^0.2.0  # 系统托盘
  hotkey_manager: ^0.2.0  # 快捷键
  file_picker: ^6.0.0  # 文件选择器
```

### Web 专用
```yaml
dependencies:
  url_strategy: ^0.2.0  # URL 策略
```

### 跨平台
```yaml
dependencies:
  flutter_local_notifications: ^16.0.0  # 通知
  share_plus: ^7.2.0  # 分享
  dio: ^5.4.0  # 网络请求
  go_router: ^13.0.0  # 路由
  hive: ^2.2.3  # 本地数据库
  shared_preferences: ^2.2.0  # 键值存储
```

---

## 测试策略

### 平台特定测试
```dart
// iOS 特定测试
testWidgets('iOS navigation test', (tester) async {
  await tester.pumpWidget(CupertinoApp(home: MyHomePage()));
  // 测试 iOS 特定交互
}, variant: TargetPlatformVariant.only(TargetPlatform.iOS));

// macOS 特定测试
testWidgets('macOS window test', (tester) async {
  // 测试窗口管理
}, variant: TargetPlatformVariant.only(TargetPlatform.macOS));

// Web 特定测试
testWidgets('Web responsive test', (tester) async {
  // 测试响应式布局
}, skip: !kIsWeb);
```

---

## 部署和发布

### iOS 发布
```bash
# 构建 iOS 应用
flutter build ios --release

# TestFlight 分发
# 使用 Xcode 上传到 App Store Connect
```

### macOS 发布
```bash
# 构建 macOS 应用
flutter build macos --release

# 代码签名
codesign --deep --force --verify --verbose \
  --sign "Developer ID Application: ..." \
  build/macos/Build/Products/Release/MyApp.app

# 公证
xcrun notarytool submit build/macos/Build/Products/Release/MyApp.app.zip \
  --apple-id "..." --password "..." --team-id "..."
```

### Web 发布
```bash
# 构建 Web 应用
flutter build web --release --web-renderer auto

# 部署到服务器
# 将 build/web 目录内容上传到 Web 服务器
```

---

## 总结

每个平台都有其独特的优势和特性：
- **iOS**: 注重触摸交互和手势，提供流畅的移动体验
- **macOS**: 强大的桌面功能，支持复杂的工作流
- **Web**: 无需安装，跨设备访问，SEO 友好

通过合理的架构设计和平台适配，可以实现一套代码，三端体验各有特色的应用。

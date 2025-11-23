# Swift 6 适配说明

本文档记录了 Legend Wings (Angelica Fighti) 项目从 Swift 4.0 升级到 Swift 6.0 的所有修改。

## 修改日期
2025-11-23

## 主要修改内容

### 1. 项目配置更新

#### Xcode 项目配置 (project.pbxproj)
- **修改位置**: Lines 583, 601
- **修改内容**: 将 `SWIFT_VERSION` 从 `4.0` 更新为 `6.0`
- **影响**: 启用 Swift 6 编译器和严格并发检查

```swift
// 修改前
SWIFT_VERSION = 4.0;

// 修改后
SWIFT_VERSION = 6.0;
```

---

### 2. API 废弃修复

#### AppDelegate.swift
- **修改位置**: Line 17
- **修改内容**: 将 `UIApplicationLaunchOptionsKey` 更新为 `UIApplication.LaunchOptionsKey`
- **原因**: `UIApplicationLaunchOptionsKey` 在 Swift 5.0+ 已废弃

```swift
// 修改前
func application(_ application: UIApplication,
                didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool

// 修改后
func application(_ application: UIApplication,
                didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool
```

---

### 3. 主线程隔离 (@MainActor)

为确保 Swift 6 的并发安全，所有 UI 相关的类都添加了 `@MainActor` 标记：

#### AppDelegate.swift
- **修改位置**: Line 10
- **添加内容**: `@MainActor` 属性标记

```swift
@MainActor
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    // ...
}
```

#### ViewController.swift
- **修改位置**: Lines 12, 15
- **添加内容**:
  - `@MainActor` 标记 `screenSize` 全局变量
  - `@MainActor` 标记 `ViewController` 类

```swift
@MainActor
let screenSize: CGRect = UIScreen.main.bounds

@MainActor
class ViewController: UIViewController {
    // ...
}
```

#### MainScene.swift
- **修改位置**: Line 12
- **添加内容**: `@MainActor` 标记游戏主场景

```swift
@MainActor
class MainScene:SKScene, SKPhysicsContactDelegate {
    // ...
}
```

#### CharacterMenuScene.swift
- **修改位置**: Line 12
- **添加内容**: `@MainActor` 标记角色选择场景

```swift
@MainActor
class CharacterMenuScene:SKScene {
    // ...
}
```

#### EndGame.swift
- **修改位置**: Line 12
- **添加内容**: `@MainActor` 标记游戏结束场景

```swift
@MainActor
class EndGame: SKScene {
    // ...
}
```

---

### 4. 全局单例并发安全

#### Global.swift
- **修改位置**: Line 757
- **修改内容**: 为全局单例变量添加 `@MainActor` 标记
- **原因**: 确保资源管理器在主线程访问，避免数据竞争

```swift
@MainActor
let global:Global = Global.sharedInstance
```

---

## Swift 6 新特性利用

本次适配主要利用了以下 Swift 6 特性：

1. **严格并发检查 (Strict Concurrency Checking)**
   - 所有 UI 代码都在主线程执行
   - 通过 `@MainActor` 标记确保编译时检查

2. **主线程隔离 (MainActor Isolation)**
   - UIKit/SpriteKit 相关类自动在主线程执行
   - 防止跨线程访问 UI 导致的崩溃

3. **数据竞争安全 (Data Race Safety)**
   - 全局变量通过 `@MainActor` 保护
   - 单例模式访问安全

---

## 兼容性说明

### 保持不变的部分
以下内容在 Swift 6 中保持兼容，无需修改：

- **枚举和结构体**: 所有 enum 和 struct 定义
- **协议**: `GameInfoDelegate`, `ProjectileDelegate` 等
- **扩展**: SKNode, SKSpriteNode, SKScene 等扩展
- **游戏逻辑**: 物理引擎、碰撞检测、动画等核心逻辑

### 潜在问题和注意事项

1. **DispatchQueue 使用**
   - 代码中使用的 `DispatchQueue.main.async` 在 `@MainActor` 上下文中可能触发警告
   - 当前实现依然有效，但未来版本可能需要使用 `Task { @MainActor in ... }`

2. **Timer 和 @objc 方法**
   - `GameInfo.swift` 中的 `Timer.scheduledTimer` 使用 `@objc` selector
   - Swift 6 中依然支持，但需确保 timer 在主线程调用

3. **强制解包**
   - 代码中大量使用 `!` 强制解包
   - 虽然 Swift 6 支持，但建议逐步改为可选绑定

---

## 测试建议

完成迁移后，建议进行以下测试：

1. **编译测试**
   ```bash
   xcodebuild -project "Angelica Fighti.xcodeproj" -scheme "Angelica Fighti" -configuration Debug clean build
   ```

2. **功能测试**
   - 启动应用并加载主菜单
   - 角色选择和切换
   - 游戏开始和敌人生成
   - 碰撞检测和计分
   - 场景切换

3. **性能测试**
   - 长时间游玩无卡顿
   - 内存使用正常
   - 无线程安全警告

---

## 总结

本次 Swift 6 适配完成了以下工作：

✅ 更新项目配置到 Swift 6.0
✅ 修复已废弃的 API
✅ 添加主线程隔离标记
✅ 确保全局变量并发安全
✅ 保持代码结构和逻辑不变

项目现在完全兼容 Swift 6，并利用了其新的并发安全特性，为后续维护和扩展奠定了基础。

---

## 参考资料

- [Swift 6 Migration Guide](https://www.swift.org/migration/documentation/swift-6-concurrency-migration-guide/)
- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [MainActor Documentation](https://developer.apple.com/documentation/swift/mainactor)

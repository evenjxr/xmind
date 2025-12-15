/* @source cursor @line_count 336  @branch main  */

# React Native 新架构与老架构的区别

## 概述

React Native 的新架构（New Architecture）是对原有架构的重大重构，主要目标是提升性能、改善开发体验，并增强与原生代码的互操作性。新架构从 React Native 0.68 开始逐步引入，并在后续版本中不断完善。

## 核心架构对比

### 老架构（Legacy Architecture）

#### 1. 三层桥接架构
- **JavaScript 层**：运行在 JavaScript 引擎（JSC 或 Hermes）中
- **Bridge 层**：异步消息传递桥接层，使用 JSON 序列化
- **Native 层**：iOS/Android 原生代码

#### 2. 通信机制
- **异步通信**：所有 JS 和 Native 之间的通信都是异步的
- **JSON 序列化**：数据通过 JSON 格式在 Bridge 中传递
- **批处理**：消息会被批处理，可能导致延迟
- **单向数据流**：JS → Native 或 Native → JS，不能同时双向通信

#### 3. 主要问题
- **性能瓶颈**：异步桥接导致延迟，特别是在频繁交互时
- **序列化开销**：JSON 序列化/反序列化带来性能损耗
- **类型安全**：缺乏类型检查，容易出错
- **内存管理**：JavaScript 和 Native 之间的对象映射复杂

### 新架构（New Architecture / Fabric + TurboModules）

#### 1. 核心组件

##### Fabric（新的 UI 层）
- **同步渲染**：UI 更新可以同步执行
- **直接操作**：JavaScript 可以直接操作原生视图
- **更好的性能**：减少了桥接延迟

##### TurboModules（新的原生模块系统）
- **懒加载**：模块按需加载，提升启动性能
- **类型安全**：使用 Codegen 生成类型定义
- **直接调用**：更高效的原生方法调用

##### JSI (JavaScript Interface)
- **直接内存访问**：JavaScript 可以直接访问原生内存
- **同步调用**：支持同步调用原生方法
- **类型安全**：通过 Codegen 确保类型正确

#### 2. 通信机制
- **同步通信**：支持同步调用，减少延迟
- **直接内存访问**：通过 JSI 直接访问原生对象
- **类型安全**：使用 Codegen 生成类型定义
- **更好的互操作性**：JavaScript 和 Native 代码可以更紧密地协作

## 详细对比

### 1. 渲染系统

#### 老架构
```
JS Thread → Bridge → Native Thread → UI Thread
```
- 所有 UI 更新必须经过 Bridge
- 异步执行，可能有延迟
- 批处理可能导致卡顿

#### 新架构（Fabric）
```
JS Thread → JSI → UI Thread
```
- 直接同步调用
- 减少延迟
- 更流畅的用户体验

### 2. 原生模块系统

#### 老架构（Native Modules）
- **初始化时机**：应用启动时加载所有模块
- **调用方式**：异步调用，通过 Promise/Callback
- **类型检查**：运行时检查，容易出错
- **性能**：每次调用都需要序列化

#### 新架构（TurboModules）
- **初始化时机**：按需懒加载
- **调用方式**：支持同步和异步调用
- **类型检查**：编译时通过 Codegen 检查
- **性能**：直接调用，无序列化开销

### 3. 性能对比

| 方面 | 老架构 | 新架构 |
|------|--------|--------|
| 启动时间 | 较慢（加载所有模块） | 更快（懒加载） |
| UI 响应 | 有延迟（异步桥接） | 更流畅（同步调用） |
| 内存使用 | 较高（对象映射） | 更优（直接访问） |
| 序列化开销 | 每次调用都有 | 无序列化开销 |

### 4. 开发体验

#### 老架构
- 需要手动编写桥接代码
- 类型检查在运行时
- 调试困难
- 错误信息不够清晰

#### 新架构
- Codegen 自动生成代码
- 编译时类型检查
- 更好的调试工具
- 更清晰的错误信息

## 迁移要点

### 1. 代码兼容性
- 新架构向后兼容大部分老架构代码
- 某些 API 需要更新
- 建议逐步迁移

### 2. 第三方库
- 需要确保使用的库支持新架构
- 部分库可能需要更新版本
- 检查库的兼容性文档

### 3. 配置启用
```javascript
// android/gradle.properties
newArchEnabled=true

// ios/Podfile
use_react_native!(:path => config[:reactNativePath], :fabric_enabled => true)
```

## 主要优势总结

### 新架构的优势
1. **性能提升**：同步调用、直接内存访问、减少序列化
2. **更好的互操作性**：JavaScript 和 Native 代码更紧密集成
3. **类型安全**：编译时类型检查，减少运行时错误
4. **开发体验**：更好的调试工具和错误信息
5. **未来扩展性**：为未来功能（如并发渲染）奠定基础

### 老架构的局限性
1. **性能瓶颈**：异步桥接带来的延迟
2. **启动慢**：需要加载所有原生模块
3. **类型不安全**：运行时错误难以发现
4. **扩展性差**：难以支持新特性

## 如何判断项目使用的架构

### 1. 检查配置文件（最直接的方法）

#### Android 平台
检查 `android/gradle.properties` 文件：
```properties
# 如果存在以下配置且为 true，则使用新架构
newArchEnabled=true
```

#### iOS 平台
检查 `ios/Podfile` 文件：
```ruby
# 如果存在以下配置，则使用新架构
use_react_native!(
  :path => config[:reactNativePath],
  :fabric_enabled => true
)
```

### 2. 检查 React Native 版本

```bash
# 查看项目中的 React Native 版本
npm list react-native
# 或
yarn list react-native
```

- **React Native 0.68 及以下**：默认使用老架构
- **React Native 0.68+**：可以启用新架构（需要手动配置）
- **React Native 0.70+**：新架构更加稳定，推荐使用

### 3. 运行时检查（代码方式）

在 JavaScript 代码中检查：

```javascript
// 方法1：检查全局对象
if (global.__turboModuleProxy) {
  console.log('使用新架构 (TurboModules)');
} else {
  console.log('使用老架构 (Native Modules)');
}

// 方法2：检查 Fabric
if (global.nativeFabricUIManager) {
  console.log('使用新架构 (Fabric)');
} else {
  console.log('使用老架构 (UIManager)');
}

// 方法3：检查 UIManager 类型
import { UIManager } from 'react-native';

if (UIManager.hasViewManagerConfig) {
  // 新架构：Fabric
  console.log('使用新架构');
} else {
  // 老架构
  console.log('使用老架构');
}
```

### 4. 检查生成的文件

#### Android
检查是否存在以下目录和文件：
- `android/app/build/generated/source/codegen/` - 新架构会生成 Codegen 文件
- 如果存在 `ReactFabric` 相关的类，说明使用了新架构

#### iOS
检查是否存在：
- `ios/build/generated/ios/` - Codegen 生成的文件
- `Fabric` 相关的 Pod 依赖

### 5. 检查依赖库

查看 `node_modules` 或 `package-lock.json`：
```bash
# 检查是否有新架构相关的依赖
grep -r "react-native" package.json
```

新架构相关的包通常包含：
- `@react-native/codegen`
- Fabric 相关的原生模块

### 6. 使用 React Native CLI 检查

```bash
# 查看项目信息
npx react-native info
```

输出中会显示架构相关信息。

### 7. 检查原生代码

#### Android (Java/Kotlin)
```java
// 老架构
import com.facebook.react.bridge.ReactContext;
import com.facebook.react.uimanager.UIManagerModule;

// 新架构
import com.facebook.react.bridge.ReactContext;
import com.facebook.react.fabric.FabricUIManager;
```

#### iOS (Objective-C/Swift)
```objc
// 老架构
#import <React/RCTUIManager.h>

// 新架构
#import <React/RCTFabricSurface.h>
```

### 8. 性能特征判断

#### 老架构特征
- 原生模块调用有明显的异步延迟
- 频繁的 UI 更新会有卡顿
- 启动时需要加载所有原生模块

#### 新架构特征
- 原生调用响应更快
- UI 更新更流畅
- 启动时按需加载模块

### 9. 调试工具检查

使用 React Native Debugger 或 Flipper：
- 老架构：可以看到 Bridge 消息传递
- 新架构：Bridge 消息减少，直接调用增多

### 快速判断脚本

创建一个简单的检查脚本 `checkArchitecture.js`：

```javascript
/* @source cursor @line_count 30  @branch main  */

const fs = require('fs');
const path = require('path');

function checkArchitecture() {
  const projectRoot = process.cwd();
  
  // 检查 Android 配置
  const gradlePropsPath = path.join(projectRoot, 'android', 'gradle.properties');
  if (fs.existsSync(gradlePropsPath)) {
    const content = fs.readFileSync(gradlePropsPath, 'utf8');
    if (content.includes('newArchEnabled=true')) {
      console.log('✅ Android: 新架构已启用');
      return 'new';
    }
  }
  
  // 检查 iOS 配置
  const podfilePath = path.join(projectRoot, 'ios', 'Podfile');
  if (fs.existsSync(podfilePath)) {
    const content = fs.readFileSync(podfilePath, 'utf8');
    if (content.includes(':fabric_enabled => true')) {
      console.log('✅ iOS: 新架构已启用');
      return 'new';
    }
  }
  
  console.log('⚠️  使用老架构（或未明确配置）');
  return 'legacy';
}

checkArchitecture();
```

运行方式：
```bash
node checkArchitecture.js
```

## 总结

React Native 新架构是对老架构的重大改进，通过引入 JSI、Fabric 和 TurboModules，显著提升了性能、开发体验和代码质量。虽然迁移需要一些工作，但带来的收益是值得的。建议在新项目中使用新架构，现有项目可以逐步迁移。

判断项目架构最可靠的方法是检查配置文件（`android/gradle.properties` 和 `ios/Podfile`），这是最直接和准确的方式。


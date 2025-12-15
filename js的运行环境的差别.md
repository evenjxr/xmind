/* @source cursor @line_count 626  @branch main  */

# JavaScript 运行环境的差别

JavaScript 可以在多种不同的运行环境中执行，每个环境都有其独特的特性、API 和限制。本文档详细对比各种主流 JavaScript 运行环境的差异。

---

## 1. 浏览器环境（Browser）

### 1.1 Chrome/Chromium 浏览器

#### 全局对象
- `window` - 浏览器窗口对象
- `document` - DOM 文档对象
- `navigator` - 浏览器信息对象
- `location` - URL 信息对象
- `history` - 浏览器历史对象

#### 可用 API
- **DOM API**：document, Element, Event 等
- **Web API**：fetch, localStorage, sessionStorage, IndexedDB
- **浏览器 API**：WebRTC, WebGL, Web Audio API, Geolocation API
- **异步 API**：Promise, async/await, setTimeout, setInterval

#### 模块系统
```javascript
// ES Modules (需要 type="module" 或 .mjs)
import { something } from './module.js';
export default function() { }

// 动态导入
const module = await import('./module.js');
```

#### 安全限制
- 同源策略（Same-Origin Policy）
- CORS 限制
- 无法直接访问文件系统
- 无法执行系统命令
- 受限于浏览器沙箱环境
- Content Security Policy (CSP)

#### 事件循环
- 宏任务：setTimeout, setInterval, I/O, UI 渲染
- 微任务：Promise, queueMicrotask, MutationObserver
- 渲染时机：每个宏任务后可能触发渲染

#### 代码示例
```javascript
// 浏览器环境
console.log(typeof window);     // "object"
console.log(typeof document);   // "object"
console.log(typeof global);     // "undefined"

// 使用 DOM API
document.getElementById('app').innerHTML = 'Hello';

// 使用 Web API
localStorage.setItem('key', 'value');
const data = await fetch('/api/data').then(r => r.json());
```

---

### 1.2 Firefox 浏览器

#### 特点
- 使用 SpiderMonkey 引擎
- 与 Chrome 基本 API 相同，但实现细节可能不同
- Firefox DevTools 提供独特的调试体验
- 对 WebAssembly 有良好支持

#### 差异点
```javascript
// Firefox 特有特性
// 某些实验性 API 可能不同
// 性能特征可能不同
```

---

### 1.3 Safari 浏览器

#### 特点
- 使用 JavaScriptCore 引擎
- 针对 Apple 设备优化
- 某些 API 支持可能不同
- 对 WebKit 特性有更好支持

---

## 2. Node.js 环境

### 全局对象
- `global` / `globalThis` - 全局对象（Node.js 18+ 推荐使用 globalThis）
- `process` - 进程对象
- `Buffer` - 二进制数据处理
- `__dirname` - 当前文件目录（CommonJS）
- `__filename` - 当前文件路径（CommonJS）

### 可用 API
- **文件系统**：fs 模块（同步/异步）
- **网络**：http, https, net, dgram 模块
- **进程管理**：process, child_process, cluster 模块
- **内置模块**：path, crypto, stream, events, util 等
- **异步 API**：Promise, async/await, setTimeout, setInterval, setImmediate

### 模块系统
```javascript
// CommonJS (默认)
const fs = require('fs');
module.exports = { ... };
exports.something = ...;

// ES Modules (需要 .mjs 或 package.json 中 "type": "module")
import fs from 'fs';
export default function() { }
export { something };
```

### 安全限制
- 可以访问文件系统（受操作系统权限限制）
- 可以执行系统命令
- 可以监听网络端口
- 受限于操作系统权限
- 没有浏览器同源策略

### 事件循环
- 基于 libuv 实现
- 阶段：timers → pending callbacks → idle → poll → check → close callbacks
- `process.nextTick()` 优先级最高
- `setImmediate()` 在 check 阶段执行

### 代码示例
```javascript
// Node.js 环境
console.log(typeof window);     // "undefined"
console.log(typeof document);   // "undefined"
console.log(typeof global);     // "object"

// 使用文件系统
const fs = require('fs');
const data = fs.readFileSync('./file.txt', 'utf8');

// 使用进程对象
console.log(process.env.NODE_ENV);
console.log(process.argv);

// 使用 Buffer
const buf = Buffer.from('hello');
```

---

## 3. Deno 环境

### 全局对象
- `globalThis` - 全局对象
- `Deno` - Deno 命名空间对象
- `window` - 浏览器兼容的全局对象（部分 API）

### 可用 API
- **Web 标准 API**：fetch, WebSocket, Worker, File API
- **Deno 特定 API**：Deno.readFile, Deno.writeFile, Deno.serve
- **文件系统**：Deno 命名空间下的文件操作
- **网络**：Deno.serve, Deno.connect
- **进程**：Deno.spawn, Deno.Command

### 模块系统
```javascript
// 仅支持 ES Modules
import { serve } from 'https://deno.land/std@0.200.0/http/server.ts';
export default function() { }
```

### 安全限制
- **默认安全**：默认情况下没有任何权限
- **权限标志**：需要显式授予权限（--allow-read, --allow-write, --allow-net 等）
- 更严格的权限控制模型
- 支持权限撤销

### 特点
- 原生支持 TypeScript
- 内置测试、格式化、linting 工具
- 使用 URL 导入模块（无需 node_modules）
- 默认安全模型

### 代码示例
```javascript
// Deno 环境
console.log(typeof Deno);       // "object"
console.log(typeof window);     // "object" (部分浏览器 API)

// 需要权限标志运行：deno run --allow-read app.ts
const data = await Deno.readTextFile('./file.txt');

// 使用 Web 标准 API
const response = await fetch('https://api.example.com');
```

---

## 4. Bun 环境

### 全局对象
- `globalThis` - 全局对象
- `Bun` - Bun 命名空间对象
- `process` - Node.js 兼容的进程对象

### 可用 API
- **Node.js 兼容 API**：大部分 Node.js API 可用
- **Web API**：fetch, WebSocket, File API（原生支持）
- **Bun 特定 API**：Bun.file, Bun.serve, Bun.spawn
- **内置工具**：打包器、测试运行器、包管理器

### 模块系统
```javascript
// 支持 CommonJS 和 ES Modules
const fs = require('fs');  // CommonJS
import fs from 'fs';       // ES Modules
```

### 安全限制
- 类似 Node.js，但可能有不同的默认行为
- 可以访问文件系统
- 可以执行系统命令

### 特点
- 使用 JavaScriptCore 引擎（而非 V8）
- 启动速度极快
- 原生支持 TypeScript
- 内置工具链
- 原生支持 Web API（无需 polyfill）

### 代码示例
```javascript
// Bun 环境
console.log(typeof Bun);        // "object"
console.log(typeof process);    // "object"

// 使用 Bun 特定 API
const file = Bun.file('./file.txt');
const text = await file.text();

// 原生支持 fetch（无需导入）
const response = await fetch('https://api.example.com');
```

---

## 5. React Native 环境

### 全局对象
- `global` - 全局对象
- `__DEV__` - 开发模式标志
- `console` - 控制台对象

### 可用 API
- **React Native API**：AppRegistry, StyleSheet, Animated, Platform
- **桥接原生模块**：NativeModules
- **网络**：fetch（原生实现）
- **存储**：AsyncStorage
- **文件系统**：有限的文件系统访问
- **设备 API**：Camera, Geolocation, PushNotification

### 模块系统
```javascript
// 支持 CommonJS 和 ES Modules
import { View, Text } from 'react-native';
const something = require('./module');
```

### 安全限制
- 受限于移动设备权限
- 无法直接访问某些系统资源
- 需要通过原生桥接访问设备功能

### 特点
- 使用 Hermes 引擎（可选，也可使用 JSC）
- 编译为原生代码
- 通过桥接与原生代码通信
- 支持热重载

### 代码示例
```javascript
// React Native 环境
console.log(typeof global);     // "object"
console.log(typeof window);     // "undefined"
console.log(__DEV__);           // true/false

// 使用 React Native API
import { View, Text, StyleSheet } from 'react-native';

// 使用设备 API
import { Platform } from 'react-native';
console.log(Platform.OS);  // 'ios' or 'android'
```

---

## 6. Electron 环境

### 全局对象
- `window` - 浏览器窗口对象（渲染进程）
- `process` - Node.js 进程对象
- `global` - 全局对象
- `require` - Node.js 模块系统

### 可用 API
- **浏览器 API**：所有 Chrome 浏览器 API
- **Node.js API**：所有 Node.js API
- **Electron API**：ipcRenderer, ipcMain, BrowserWindow, app 等

### 模块系统
```javascript
// 支持 CommonJS 和 ES Modules
const fs = require('fs');           // Node.js API
import { ipcRenderer } from 'electron';  // Electron API
```

### 安全限制
- 默认情况下可以访问 Node.js API（安全风险）
- 可以使用 contextIsolation 和 nodeIntegration 控制
- 建议使用预加载脚本和 IPC 通信

### 特点
- 结合了浏览器和 Node.js 的能力
- 主进程和渲染进程分离
- 可以访问操作系统 API
- 可以创建原生桌面应用

### 代码示例
```javascript
// Electron 渲染进程
console.log(typeof window);     // "object"
console.log(typeof process);    // "object"
console.log(typeof require);    // "function"

// 使用 Node.js API
const fs = require('fs');
const data = fs.readFileSync('./file.txt');

// 使用浏览器 API
document.getElementById('app').innerHTML = 'Hello';

// 使用 Electron API
const { ipcRenderer } = require('electron');
ipcRenderer.send('message', 'hello');
```

---

## 7. Web Workers 环境

### 全局对象
- `self` - Worker 全局对象
- `WorkerGlobalScope` - Worker 作用域
- `importScripts()` - 导入脚本函数

### 可用 API
- **Web Workers API**：postMessage, onmessage, importScripts
- **有限 Web API**：fetch, XMLHttpRequest, setTimeout, setInterval
- **WebAssembly**：支持 WebAssembly

### 不可用 API
- **DOM API**：无法访问 document, window
- **某些 Web API**：localStorage, sessionStorage（SharedWorker 除外）

### 模块系统
```javascript
// ES Modules (现代浏览器)
import { something } from './module.js';

// importScripts (传统方式)
importScripts('module1.js', 'module2.js');
```

### 安全限制
- 无法访问 DOM
- 无法访问某些浏览器 API
- 受限于同源策略
- 通过消息传递与主线程通信

### 代码示例
```javascript
// Web Worker 环境
console.log(typeof self);       // "object"
console.log(typeof window);     // "undefined"
console.log(typeof document);   // "undefined"

// 接收消息
self.onmessage = function(e) {
  const data = e.data;
  // 处理数据
  self.postMessage(result);
};

// 使用 fetch
fetch('/api/data').then(r => r.json());
```

---

## 8. Service Workers 环境

### 全局对象
- `self` - Service Worker 全局对象
- `ServiceWorkerGlobalScope` - Service Worker 作用域
- `caches` - Cache API
- `clients` - Clients API

### 可用 API
- **Service Worker API**：fetch, cache, clients, skipWaiting, claim
- **Push API**：推送通知
- **Background Sync API**：后台同步
- **有限 Web API**：fetch, setTimeout, setInterval

### 不可用 API
- **DOM API**：无法访问 document, window
- **同步 API**：localStorage, sessionStorage（使用 IndexedDB 替代）

### 模块系统
```javascript
// ES Modules (现代浏览器)
import { something } from './module.js';
```

### 安全限制
- 仅在 HTTPS 或 localhost 下运行
- 无法访问 DOM
- 生命周期受浏览器控制
- 通过消息传递与页面通信

### 代码示例
```javascript
// Service Worker 环境
console.log(typeof self);       // "object"
console.log(typeof caches);     // "object"

// 拦截网络请求
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(response => {
      return response || fetch(event.request);
    })
  );
});
```

---

## 9. 对比总结表

| 环境 | 全局对象 | DOM API | Node.js API | 模块系统 | 安全限制 | 典型用途 |
|------|---------|---------|-------------|---------|---------|---------|
| **浏览器** | window | ✅ | ❌ | ES Modules | 同源策略、CORS | Web 应用 |
| **Node.js** | global/globalThis | ❌ | ✅ | CommonJS + ES Modules | 操作系统权限 | 服务器、CLI |
| **Deno** | globalThis/Deno | ❌ | ❌ (Deno API) | ES Modules | 权限标志 | 现代运行时 |
| **Bun** | globalThis/Bun | ❌ | ✅ (兼容) | CommonJS + ES Modules | 操作系统权限 | 快速开发 |
| **React Native** | global | ❌ | ❌ | CommonJS + ES Modules | 移动设备权限 | 移动应用 |
| **Electron** | window + process | ✅ | ✅ | CommonJS + ES Modules | 可配置 | 桌面应用 |
| **Web Workers** | self | ❌ | ❌ | ES Modules | 同源策略 | 后台任务 |
| **Service Workers** | self | ❌ | ❌ | ES Modules | HTTPS 要求 | PWA、缓存 |

---

## 10. 环境检测方法

### 检测当前运行环境

```javascript
// 检测浏览器环境
function isBrowser() {
  return typeof window !== 'undefined' && typeof document !== 'undefined';
}

// 检测 Node.js 环境
function isNode() {
  return typeof process !== 'undefined' && 
         process.versions != null && 
         process.versions.node != null;
}

// 检测 Deno 环境
function isDeno() {
  return typeof Deno !== 'undefined' && Deno.version != null;
}

// 检测 Bun 环境
function isBun() {
  return typeof Bun !== 'undefined';
}

// 检测 React Native 环境
function isReactNative() {
  return typeof navigator !== 'undefined' && 
         navigator.product === 'ReactNative';
}

// 检测 Electron 环境
function isElectron() {
  return typeof process !== 'undefined' && 
         process.versions != null && 
         process.versions.electron != null;
}

// 检测 Web Worker 环境
function isWebWorker() {
  return typeof importScripts === 'function';
}

// 检测 Service Worker 环境
function isServiceWorker() {
  return typeof self !== 'undefined' && 
         'ServiceWorkerGlobalScope' in self;
}

// 通用环境检测
function detectEnvironment() {
  if (isServiceWorker()) return 'Service Worker';
  if (isWebWorker()) return 'Web Worker';
  if (isElectron()) return 'Electron';
  if (isReactNative()) return 'React Native';
  if (isBun()) return 'Bun';
  if (isDeno()) return 'Deno';
  if (isNode()) return 'Node.js';
  if (isBrowser()) return 'Browser';
  return 'Unknown';
}

console.log(detectEnvironment());
```

---

## 11. 跨环境兼容性处理

### 使用 globalThis

```javascript
// 在所有环境中都可用
const globalObj = globalThis;

// 设置全局变量
globalThis.myGlobal = 'value';
```

### 条件导入

```javascript
// 根据环境动态导入
let fs;
if (typeof require !== 'undefined') {
  fs = require('fs');
} else if (typeof Deno !== 'undefined') {
  // Deno 环境
  const { readFile } = await import('https://deno.land/std/fs/mod.ts');
  fs = { readFile };
}
```

### 特性检测

```javascript
// 检测 API 可用性
if (typeof fetch !== 'undefined') {
  // 使用 fetch
  const data = await fetch('/api/data');
} else if (typeof require !== 'undefined') {
  // 使用 Node.js http 模块
  const http = require('http');
  // ...
}
```

### 使用 polyfill

```javascript
// 为不同环境提供 polyfill
if (typeof Buffer === 'undefined') {
  // 浏览器环境，使用 TextEncoder/TextDecoder 或 ArrayBuffer
  globalThis.Buffer = {
    from: (str) => new TextEncoder().encode(str),
    // ...
  };
}
```

---

## 12. 最佳实践

### 1. 明确环境要求
- 在文档中明确说明支持的环境
- 使用特性检测而非环境检测（更可靠）

### 2. 使用标准 API
- 优先使用 Web 标准 API（fetch, Promise, async/await）
- 这些 API 在多个环境中都有实现

### 3. 模块化设计
- 将环境特定代码分离到不同模块
- 使用适配器模式处理环境差异

### 4. 测试多环境
- 在不同环境中测试代码
- 使用 CI/CD 自动化测试

### 5. 错误处理
- 优雅降级处理环境不支持的特性
- 提供清晰的错误信息

---

## 参考资料

- [MDN Web Docs - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Deno Manual](https://deno.land/manual)
- [Bun Documentation](https://bun.sh/docs)
- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [Electron Documentation](https://www.electronjs.org/docs)
- [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
- [Service Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)


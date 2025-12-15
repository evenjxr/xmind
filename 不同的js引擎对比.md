/* @source cursor @line_count 402  @branch main  */

# JavaScript 引擎对比

## 1. V8 引擎

### 简介
由 Google 开发的开源 JavaScript 引擎，采用 C++ 编写。广泛应用于 Chrome 浏览器、Node.js、Deno、Electron 等平台。

### 优点
- **性能卓越**：采用 JIT（即时编译）技术，执行速度快
- **持续优化**：Google 团队持续优化，性能不断提升
- **生态丰富**：Node.js 生态系统庞大，社区活跃
- **标准支持**：快速支持最新的 ECMAScript 标准
- **工具完善**：提供强大的调试工具（Chrome DevTools）
- **跨平台**：支持 Windows、macOS、Linux、Android 等多个平台

### 缺点
- **内存占用较高**：相比轻量级引擎，内存消耗较大
- **启动时间**：冷启动时间相对较长
- **嵌入成本**：嵌入到其他应用程序时需要额外的适配工作
- **体积较大**：引擎本身体积较大，不适合资源受限环境

### 使用场景
- Chrome/Chromium 浏览器
- Node.js 服务器端开发
- Electron 桌面应用
- Deno 运行时
- Android WebView（部分版本）

### 社区反馈
- ⭐⭐⭐⭐⭐ 性能评价极高，被认为是目前最快的 JS 引擎之一
- 开发者普遍认为 V8 生态系统丰富，文档完善
- 在服务器端开发中占据主导地位
- 内存管理方面存在一定挑战，但持续改进中

---

## 1.1 为什么 Chrome 和 Node.js 都用 V8，但执行会有差异？

虽然 Chrome 和 Node.js 都使用 V8 引擎来执行 JavaScript，但它们在执行时会有显著差异。这是因为 **V8 只是 JavaScript 引擎，而运行环境（Runtime Environment）才是决定差异的关键**。

### 核心差异原因

#### 1. **运行环境不同**
- **Chrome**：浏览器环境，需要处理 DOM、CSS、网络请求等
- **Node.js**：服务器环境，需要处理文件系统、网络服务器、进程管理等

#### 2. **全局对象不同**
```javascript
// Chrome 浏览器
console.log(typeof window);    // "object"
console.log(typeof document);  // "object"
console.log(typeof global);    // "undefined"

// Node.js
console.log(typeof window);    // "undefined"
console.log(typeof document);  // "undefined"
console.log(typeof global);    // "object" (Node.js 18+ 使用 globalThis)
```

#### 3. **API 差异**

**Chrome 提供的 API：**
- DOM API（document, window, navigator 等）
- Web API（fetch, localStorage, sessionStorage 等）
- 浏览器特定 API（WebRTC, WebGL, Web Audio API 等）

**Node.js 提供的 API：**
- 文件系统（fs 模块）
- 网络（http, https, net 模块）
- 进程管理（process, child_process 模块）
- 内置模块（path, crypto, stream 等）

#### 4. **模块系统差异**

**Chrome（浏览器）：**
```javascript
// ES Modules (需要 type="module")
import { something } from './module.js';

// 动态导入
const module = await import('./module.js');
```

**Node.js：**
```javascript
// CommonJS
const fs = require('fs');
module.exports = { ... };

// ES Modules (需要 .mjs 或 package.json 中设置 "type": "module")
import fs from 'fs';
```

#### 5. **安全限制不同**

**Chrome 的安全限制：**
- 同源策略（Same-Origin Policy）
- CORS 限制
- 无法直接访问文件系统
- 无法执行系统命令
- 受限于浏览器沙箱环境

**Node.js 的安全限制：**
- 可以访问文件系统
- 可以执行系统命令
- 可以监听网络端口
- 受限于操作系统权限

#### 6. **事件循环实现差异**

虽然都基于事件循环，但实现细节不同：

**Chrome：**
- 宏任务：setTimeout, setInterval, I/O, UI 渲染
- 微任务：Promise, queueMicrotask, MutationObserver
- 渲染时机：每个宏任务后可能触发渲染

**Node.js：**
- 宏任务：setTimeout, setInterval, I/O 回调
- 微任务：Promise, queueMicrotask, process.nextTick
- 阶段：timers → pending callbacks → idle → poll → check → close callbacks

#### 7. **V8 版本可能不同**

- Chrome 通常使用最新或较新的 V8 版本
- Node.js 可能使用稍旧的 V8 版本（为了稳定性）
- 不同版本的 V8 对 JavaScript 特性的支持可能不同

#### 8. **性能优化策略不同**

**Chrome：**
- 优化重点：页面加载速度、渲染性能
- 内存管理：考虑标签页隔离
- JIT 优化：针对 Web 应用场景

**Node.js：**
- 优化重点：服务器吞吐量、并发处理
- 内存管理：长期运行的服务
- JIT 优化：针对服务器端场景

### 实际示例

#### 示例 1：全局变量访问
```javascript
// Chrome 中
console.log(this === window);  // true (在全局作用域)

// Node.js 中
console.log(this === global);  // false (在模块作用域，this 指向 module.exports)
```

#### 示例 2：模块导入
```javascript
// Chrome 中（需要构建工具或 type="module"）
import { readFile } from './file.js';  // 可能报错，取决于环境

// Node.js 中
const fs = require('fs');  // 可以直接使用
```

#### 示例 3：异步执行顺序
```javascript
// Chrome 和 Node.js 中可能表现不同
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));  // Node.js 特有

// Node.js 输出：nextTick → promise → timeout
// Chrome 输出：promise → timeout
```

#### 示例 4：Buffer 对象
```javascript
// Node.js 中
const buf = Buffer.from('hello');  // 可用

// Chrome 中
const buf = Buffer.from('hello');  // ReferenceError: Buffer is not defined
```

### 总结

| 维度 | Chrome | Node.js |
|------|--------|---------|
| **全局对象** | `window` | `global` / `globalThis` |
| **DOM API** | ✅ 支持 | ❌ 不支持 |
| **文件系统** | ❌ 不支持 | ✅ 支持 |
| **模块系统** | ES Modules | CommonJS + ES Modules |
| **安全限制** | 浏览器沙箱 | 操作系统权限 |
| **事件循环** | 浏览器实现 | libuv 实现 |
| **网络请求** | Fetch API, XMLHttpRequest | http/https 模块 |
| **进程管理** | ❌ 不支持 | ✅ 支持 |

**关键理解**：V8 引擎只负责 JavaScript 代码的解析、编译和执行，而运行环境（Chrome 的 Blink 渲染引擎 + 浏览器 API，Node.js 的 libuv + Node.js API）才是决定差异的根本原因。

---

## 2. SpiderMonkey 引擎

### 简介
由 Mozilla 开发的 JavaScript 引擎，是第一个 JavaScript 引擎的实现。主要用于 Firefox 浏览器。

### 优点
- **标准支持**：严格遵循 ECMAScript 标准
- **调试工具强大**：Firefox DevTools 提供优秀的调试体验
- **开源透明**：完全开源，开发过程透明
- **WebAssembly 支持**：对 WebAssembly 有良好的支持
- **多线程支持**：支持 Worker 线程和 SharedArrayBuffer

### 缺点
- **性能相对较弱**：在某些基准测试中性能不及 V8
- **社区规模较小**：相比 V8，社区和生态系统规模较小
- **使用场景有限**：主要用于 Firefox，其他场景使用较少
- **更新频率**：新特性支持可能稍慢于 V8

### 使用场景
- Firefox 浏览器
- Firefox 扩展开发
- 需要严格标准兼容的场景
- 嵌入式系统（部分场景）

### 社区反馈
- ⭐⭐⭐⭐ 开发者对其标准支持和调试工具表示满意
- 在 Firefox 用户中口碑良好
- 对性能和社区规模有所顾虑
- 在 WebAssembly 领域有不错的表现

---

## 3. JavaScriptCore (Nitro) 引擎

### 简介
由 Apple 开发的 JavaScript 引擎，采用 C++ 编写。主要用于 Safari 浏览器和所有 Apple 平台。

### 优点
- **Apple 生态集成**：与 iOS、macOS 等 Apple 平台深度集成
- **硬件优化**：针对 Apple 芯片（M1/M2/M3）进行优化
- **内存效率**：在某些场景下内存使用更高效
- **性能稳定**：性能表现稳定，特别是在 Apple 设备上
- **WebKit 集成**：与 WebKit 渲染引擎紧密集成

### 缺点
- **跨平台支持有限**：主要针对 Apple 平台优化
- **社区资源较少**：相比 V8，社区资源和文档较少
- **开源但受限**：虽然开源，但主要由 Apple 维护
- **更新节奏**：新特性支持可能慢于 V8

### 使用场景
- Safari 浏览器
- iOS/macOS 应用开发
- WebKit 相关项目
- Bun 运行时（使用 JavaScriptCore）

### 社区反馈
- ⭐⭐⭐⭐ 在 Apple 设备上性能表现优秀
- 开发者对其内存效率表示认可
- 对跨平台支持和社区资源表示担忧
- Bun 选择 JavaScriptCore 作为引擎，提升了其关注度

---

## 4. Hermes 引擎

### 简介
由 Facebook（Meta）开发的 JavaScript 引擎，专门为 React Native 优化。采用 C++ 编写。

### 优点
- **启动速度快**：字节码预编译，启动时间短
- **内存占用低**：针对移动设备优化，内存占用小
- **React Native 优化**：专为 React Native 设计，集成度高
- **字节码支持**：支持字节码预编译，提升性能
- **移动端优化**：针对移动设备的资源限制进行优化

### 缺点
- **使用场景单一**：主要用于 React Native，其他场景支持有限
- **生态较小**：相比 V8，生态系统和社区规模较小
- **调试工具**：调试工具相对较少
- **标准支持**：某些新特性支持可能较慢

### 使用场景
- React Native 应用开发
- 移动端 JavaScript 运行时
- 需要快速启动的应用场景

### 社区反馈
- ⭐⭐⭐⭐ React Native 开发者普遍认可其启动速度和内存效率
- 在移动端性能表现优秀
- 社区希望有更多的工具和文档支持
- 被认为是 React Native 性能提升的关键

---

## 5. QuickJS 引擎

### 简介
由 Fabrice Bellard 开发的轻量级 JavaScript 引擎，采用 C 语言编写。专注于嵌入式和资源受限环境。

### 优点
- **体积小**：引擎体积非常小（约 200KB）
- **内存占用低**：内存占用极小，适合资源受限环境
- **启动快速**：启动速度快
- **易于嵌入**：设计简单，易于嵌入到其他应用
- **ES2020 支持**：支持大部分 ES2020 特性

### 缺点
- **性能一般**：相比 V8 等引擎，性能较弱
- **社区较小**：社区和生态系统规模小
- **工具支持少**：调试和开发工具较少
- **更新频率低**：更新和维护频率相对较低

### 使用场景
- 嵌入式系统
- IoT 设备
- 资源受限环境
- 需要轻量级引擎的场景

### 社区反馈
- ⭐⭐⭐ 开发者对其轻量级特性表示认可
- 在嵌入式场景中有一定应用
- 希望有更好的性能优化和工具支持

---

## 6. Bun 运行时（使用 JavaScriptCore）

### 简介
由 Jarred Sumner 开发的现代 JavaScript 运行时，使用 JavaScriptCore 作为引擎。提供 Node.js 兼容的 API。

### 优点
- **启动速度快**：启动速度比 Node.js 快得多
- **性能优秀**：在某些场景下性能优于 Node.js
- **内置工具**：内置打包器、测试运行器、包管理器
- **TypeScript 支持**：原生支持 TypeScript，无需编译
- **Web API 支持**：支持 Fetch、WebSocket 等 Web API

### 缺点
- **相对较新**：项目较新，生态系统还在发展中
- **兼容性问题**：与 Node.js 的兼容性仍在完善中
- **稳定性**：相比 Node.js，稳定性可能不如成熟方案
- **社区规模**：社区和资源相对较少

### 使用场景
- 需要快速启动的应用
- 新项目开发
- 需要原生 TypeScript 支持的项目
- 性能敏感的应用

### 社区反馈
- ⭐⭐⭐⭐ 开发者对其性能和启动速度表示赞赏
- 社区对其发展前景持乐观态度
- 希望有更好的 Node.js 兼容性和稳定性
- 被认为是 Node.js 的有力竞争者

---

## 7. Chakra 引擎（已废弃）

### 简介
由 Microsoft 开发的 JavaScript 引擎，最初用于 Edge 浏览器。自 Edge 转向 Chromium 后，Chakra 已基本停止开发。

### 状态
- **已废弃**：不再积极维护
- **历史意义**：在 Edge 早期版本中使用
- **多线程支持**：曾经支持多线程并行执行

### 使用场景
- 旧版 Edge 浏览器（已不再使用）
- 历史项目维护

---

## 总结对比表

| 引擎 | 主要使用场景 | 性能 | 内存占用 | 社区规模 | 推荐指数 |
|------|------------|------|---------|---------|---------|
| V8 | Chrome, Node.js | ⭐⭐⭐⭐⭐ | 高 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| SpiderMonkey | Firefox | ⭐⭐⭐⭐ | 中 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| JavaScriptCore | Safari, Bun | ⭐⭐⭐⭐ | 中 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Hermes | React Native | ⭐⭐⭐⭐ | 低 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| QuickJS | 嵌入式 | ⭐⭐⭐ | 极低 | ⭐⭐ | ⭐⭐⭐ |
| Bun | 现代运行时 | ⭐⭐⭐⭐ | 中 | ⭐⭐⭐ | ⭐⭐⭐⭐ |

## 选择建议

1. **Web 开发（浏览器）**：根据目标浏览器选择对应的引擎
2. **Node.js 开发**：V8 引擎（Node.js 默认）
3. **React Native**：Hermes 引擎（推荐）
4. **嵌入式/IoT**：QuickJS 或自定义引擎
5. **新项目/性能敏感**：可以考虑 Bun（使用 JavaScriptCore）
6. **需要最大兼容性**：V8（Node.js 生态系统）

## 参考资料

- V8: https://v8.dev/
- SpiderMonkey: https://spidermonkey.dev/
- JavaScriptCore: https://webkit.org/
- Hermes: https://hermesengine.dev/
- QuickJS: https://bellard.org/quickjs/
- Bun: https://bun.sh/


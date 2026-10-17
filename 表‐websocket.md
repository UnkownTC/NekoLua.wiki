# websocket 表

`websocket` 表用于创建 **WebSocket 客户端**。

**连接是异步建立的**——`websocket.create(url)` 立即返回，不会阻塞主线程。连接成功、收到消息、发生错误、连接关闭都通过**属性式回调**通知。

**受 `Config.EnableNetwork` 控制**——未启用时调用 `websocket.create` 会直接抛异常。

---

## 概述

```lua
local ws = websocket.create("wss://echo.websocket.org")

ws.onOpen = function()
    log.info("已连接")
    ws:send("hello")
end

ws.onMessage = function(text)
    log.info("收到: " .. text)
end

ws.onError = function(msg)
    log.error("错误: " .. msg)
end

ws.onClose = function()
    log.info("连接已关闭")
end
```

---

## `websocket.create(url)`

创建 WebSocket 连接。

```lua
local ws = websocket.create("wss://example.com/socket")
```

**参数**：

| 参数 | 类型 | 说明 |
| -- | -- | -- |
| `url` | string | 完整的 `ws://` 或 `wss://` URL |

**返回**：连接对象（table）

**行为**：

- **异步连接**——函数立即返回，连接在后台进行
- 连接成功后触发 `onOpen`，随后启动接收循环
- 连接失败触发 `onError`，随后自动 `Dispose`（触发 `onClose`）
- 每个 mod 的同时连接数受 `Config.MaxConnectionsPerMod` 限制，超限时 `websocket.create` 抛异常

**错误**：

```lua
websocket.create("https://example.com")
-- error: websocket.create: 需要 ws:// 或 wss:// URL

websocket.create("example.com")
-- error: websocket.create: 需要 ws:// 或 wss:// URL（不是绝对 URL）

-- 如果 Config.EnableNetwork = false：
-- error: websocket.create: 网络功能未启用（Config.EnableNetwork）

-- 超过连接上限：
-- error: websocket.create: 已达连接上限
```

---

## 连接对象

`websocket.create` 返回的连接对象支持**方法**、**只读属性**和**回调属性**。

### 方法

#### 1. `ws:send(text)`

发送文本消息（UTF-8）。

```lua
ws:send("hello")
```

**参数**：

| 参数 | 类型 | 说明 |
| -- | -- | -- |
| `text` | string | 要发送的文本 |

**返回**：

| 结果 | 说明 |
| -- | -- |
| `true` | 已提交 `SendAsync` |
| `false` | 参数不是 string，或连接未处于 `Open` 状态，或发送异常 |

**注意**：

- `send` 是**异步提交**——返回 `true` 只代表 `SendAsync` 已调用，不代表对端已收到
- **参数类型错误 / 状态不是 Open** → 直接返回 `false`，**不触发** `onError`
- **发送过程抛异常** → 返回 `false`，**并触发** `onError`

---

#### 2. `ws:close()`

主动关闭连接。

```lua
ws:close()
```

**行为**：

- 如果连接处于 `Open` 状态，发送 NormalClosure 关闭帧
- 释放底层 `ClientWebSocket`
- 从 mod 的连接记录中移除
- 触发 `onClose` 回调（由接收循环的 `finally` 统一处理）

**返回**：`nil`

**幂等**：重复调用 `close()` 不会抛异常，第二次起直接返回。

---

### 只读属性

#### 1. `ws.isOpen`

连接是否处于打开状态。

```lua
if ws.isOpen then
    ws:send("data")
end
```

**返回**：`boolean`

**语义**：未关闭 **且** 底层 `ClientWebSocket.State == Open`。

---

#### 2. `ws.isClosed`

连接是否已被关闭。

```lua
if ws.isClosed then
    log.info("已关闭")
end
```

**返回**：`boolean`

**语义**：`true` 表示 `Dispose` 已执行——包括主动关闭、对端关闭、异常关闭、连接失败。

---

#### `ws.state`

当前连接状态字符串（小写）。

```lua
log.info(ws.state)   -- "open" / "closed" / ...
```

**返回**：`string`

**可能的值**（对应 .NET `WebSocketState` 枚举的小写形式）：

| 值 | 含义 |
| -- | -- |
| `"none"` | 初始状态 |
| `"connecting"` | 握手中 |
| `"open"` | 已连接 |
| `"closesent"` | 已发送 Close 帧，等待对端确认 |
| `"closereceived"` | 已收到对端的 Close 帧 |
| `"closed"` | 已关闭 |
| `"aborted"` | 异常中止 |

---

### 回调属性

回调通过**赋值**设置：

```lua
ws.onOpen    = function() ... end
ws.onMessage = function(text) ... end
ws.onError   = function(msg) ... end
ws.onClose   = function() ... end
```

| 属性 | 签名 | 触发时机 |
| -- | -- | -- |
| `onOpen` | `function()` | WebSocket 握手成功，连接建立 |
| `onMessage` | `function(text)` | 收到一条**完整**文本消息 |
| `onError` | `function(msg)` | 连接失败、接收异常、发送异常、消息超限 |
| `onClose` | `function()` | 连接关闭（正常关闭、异常断开、连接失败） |

**所有回调都在主线程执行**——通过 `LuaMainThread.Queue` 投递。

**未知字段赋值会抛异常**：

```lua
ws.onFoo = function() end
-- error: websocket: 未知字段 'onFoo'
```

**非函数赋值会被静默清空**（设为 `nil`）：

```lua
ws.onMessage = "not a function"   -- onMessage 被清空，不报错
```

---

## 回调细节

### onMessage 的消息重组

WebSocket 协议允许一条消息被拆分成多个帧（`EndOfMessage = false`）。NekoLua **在框架层自动重组**——`onMessage` 每次拿到的是一条完整消息。

```lua
ws.onMessage = function(text)
    -- text 是完整的一条 WebSocket 消息
end
```

**单条消息上限**：**8 MB**（字符数）。超过上限时：

1. 触发 `onError("消息超过 8MB 上限，连接已关闭")`
2. 自动 `Dispose`
3. 触发 `onClose`

**缓冲区大小**：每次读取 8192 字节。

**未设置 `onMessage` 时**：消息仍会被完整读取、重组、检查上限，但**不会回调**——相当于静默丢弃。

### onError 的触发场景

| 场景 | `msg` 内容 |
| -- | -- |
| 连接失败（拒绝、DNS 失败、握手失败等） | 异常消息 |
| 接收循环异常 | 异常消息 |
| 发送异常 | 异常消息 |
| 消息超过 8 MB 上限 | `"消息超过 8MB 上限，连接已关闭"` |

### onClose 的触发时机

- 调用 `ws:close()` 主动关闭
- 对端发送 Close 帧
- 接收循环异常后自动 `Dispose`
- 连接失败后自动 `Dispose`
- 消息超限后自动 `Dispose`

**`onClose` 在连接失败时也会触发**——失败路径是：`onError` → `Dispose` → `onClose`。

**不会双触发**——`onClose` 与 `Dispose` 统一在接收循环的 `finally` 中处理，主动 `close()` 也不会导致重复回调。

**连接建立前主动 close 的特殊行为**：如果 `close()` 在握手完成前调用，`ConnectAsync` 会因 socket 被释放而抛异常，此时走的是 **`onError`** 路径，而非 `onClose`。

---

## 连接上限

每个 mod 的同时 WebSocket 连接数受 `Config.MaxConnectionsPerMod` 限制（**与 TCP / UDP 共享同一个计数器**）。

```lua
-- 超过上限时：
websocket.create("wss://example.com")
-- error: websocket.create: 已达连接上限
```

**达到上限时不会排队**——直接抛异常。`close()` 或自动 `Dispose` 后释放名额。

---

## 示例

### 简单回显客户端

```lua
local ws = websocket.create("wss://echo.websocket.org")

ws.onOpen = function()
    ws:send("hello")
end

ws.onMessage = function(text)
    log.info("收到: " .. text)
end

ws.onError = function(msg)
    log.error("WebSocket 错误: " .. msg)
end

ws.onClose = function()
    log.info("连接关闭")
end
```

### 状态检查

```lua
ws.onOpen = function()
    log.info("状态: " .. ws.state)   -- "open"
end

ws.onClose = function()
    log.info("状态: " .. ws.state)   -- "closed"
end
```

### 主动关闭

```lua
ws.onMessage = function(text)
    log.info(text)
    if text == "bye" then
        ws:close()
    end
end
```

---

## 与 tcp / udp 表的区别

| 项 | `tcp` | `udp` | `websocket` |
| -- | -- | -- | -- |
| 协议 | 原始 TCP | 原始 UDP | WebSocket（ws/wss） |
| 创建 | `tcp.create(host, port)` | `udp.create([bindPort])` | `websocket.create(url)` |
| 连接方式 | 异步 connect 到固定对端 | 无连接 | 异步握手到固定 URL |
| 发送 | `send(text)` / `sendBytes(bytes)` | `send(host, port, text)` | `send(text)` |
| 接收 | `onReceive(text)` | `onReceive(data, ip, port)` | `onMessage(text)` |
| 消息边界 | **无**（需自行拼包） | **有**（一次 = 一个报文） | **有**（框架自动重组分片） |
| 连接回调 | `onConnect` / `onClose` | **无** | `onOpen` / `onClose` |
| 状态属性 | `isOpen` / `isClosed` | `isOpen` / `isClosed` | `isOpen` / `isClosed` / `state` |
| 网络开关 | `Config.EnableNetwork` | `Config.EnableNetwork` | `Config.EnableNetwork` |

**WebSocket 保留消息边界**——框架层自动重组分片，`onMessage` 每次拿到的是一条完整消息，不需要像 TCP 那样手动拼包。

---

## 常见错误

### 错误 1：设置未定义的回调

```lua
-- ❌ websocket 没有这些回调
ws.onConnect = function() end
ws.onReceive = function() end
```

会抛 `websocket: 未知字段 'onConnect'` / `websocket: 未知字段 'onReceive'`。WebSocket 只有 `onOpen`、`onMessage`、`onError`、`onClose`。

### 错误 2：在 onOpen 之前发送

```lua
local ws = websocket.create("wss://example.com")
ws:send("hello")   -- ❌ 连接未建立，返回 false（不触发 onError）
```

`websocket.create` 是异步的——**发送必须放在 `onOpen` 里**，或者等到 `ws.isOpen` 为 `true`。

### 错误 3：把 send 的返回值当成“对端已收到”

```lua
-- ❌ send 返回 true 只代表已提交
ws:send("important-data")
```

`send` 是异步提交——返回 `true` 只代表 `SendAsync` 已调用，不代表对端已处理。

### 错误 4：消息超过 8 MB

```lua
-- 如果服务器发送 10MB 的单条消息
-- → onError("消息超过 8MB 上限，连接已关闭") → onClose
```

单条消息上限 **8 MB**——超过会触发错误并自动关闭连接。

### 错误 5：回调里抛异常

```lua
ws.onMessage = function(text)
    local data = json.decode(text)   -- ❌ text 可能不是合法 JSON
end
```

回调里抛出的 Lua 异常会被框架捕获并打 `log.error`，**不会让 mod 崩溃**——但应该自己用 `pcall` 包住可能失败的操作。

### 错误 6：忘记检查 EnableNetwork

```lua
-- 如果 Config.EnableNetwork = false
local ws = websocket.create("wss://example.com")
-- error: websocket.create: 网络功能未启用（Config.EnableNetwork）
```

`websocket` 表受全局网络开关控制——部署前确认 `Config.EnableNetwork` 为 `true`。
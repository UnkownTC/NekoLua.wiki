# tcp 表

`tcp` 表用于创建 **TCP 客户端连接**。

**连接是异步建立的**——`tcp.create` 立即返回一个连接对象，不会阻塞主线程。连接成功、收到数据、发生错误、连接关闭都通过**属性式回调**通知。

**受 `Config.EnableNetwork` 控制**——未启用时调用 `tcp.create` 会直接抛异常。

---

## 概述

```lua
local conn = tcp.create("example.com", 8080)

conn.onConnect = function()
    log.info("已连接")
    conn:send("hello\n")
end

conn.onReceive = function(text)
    log.info("收到: " .. text)
end

conn.onError = function(msg)
    log.error("错误: " .. msg)
end

conn.onClose = function()
    log.info("连接已关闭")
end
```

---

## `tcp.create(host, port)`

创建 TCP 连接。

```lua
local conn = tcp.create("example.com", 8080)
```

**参数**：

| 参数 | 类型 | 说明 |
| -- | -- | -- |
| `host` | string | 主机名或 IP 地址 |
| `port` | number | 端口号，1–65535 |

**返回**：连接对象（table）

**行为**：

- **异步连接**——函数立即返回，连接在后台进行
- 连接成功后触发 `onConnect`
- 连接失败触发 `onError`
- 每个 mod 的同时连接数受 `Config.MaxConnectionsPerMod` 限制，超限时 `tcp.create` 抛异常

**错误**：

```lua
tcp.create("example.com", 80)
-- 如果网络功能未启用：
-- error: tcp.create: 网络功能未启用（Config.EnableNetwork）

tcp.create("example.com", 99999)
-- error: tcp.create: port 超范围
```

---

## 连接对象

`tcp.create` 返回的连接对象支持**方法**、**只读属性**和**回调属性**。

### 方法

#### 1. `conn:send(text)`

发送 UTF-8 字符串。

```lua
conn:send("hello\n")
```

**参数**：

| 参数 | 类型 | 说明 |
| -- | -- | -- |
| `text` | string | 要发送的文本 |

**返回**：

| 结果 | 说明 |
| -- | -- |
| `true` | 发送成功 |
| `false` | 连接已关闭，或参数不是 string |

---

#### 2. `conn:sendBytes(bytes)`

发送字节数组。

```lua
conn:sendBytes({0x48, 0x65, 0x6C, 0x6C, 0x6F})
```

**参数**：

| 参数 | 类型 | 说明 |
| -- | -- | -- |
| `bytes` | table | 字节值数组（数字，0–255） |

**返回**：

| 结果 | 说明 |
| -- | -- |
| `true` | 发送成功 |
| `false` | 连接已关闭，或参数不是 table |

**注意**：超出 0–255 范围的值会被截断为字节（`(byte)v.Number`）。

---

#### 3. `conn:close()`

关闭连接。

```lua
conn:close()
```

**行为**：

- 释放底层 socket
- 触发 `onClose` 回调
- 从 mod 的连接记录中移除

**返回**：`nil`

---

### 只读属性

#### 1. `conn.isOpen`

连接是否处于打开状态。

```lua
if conn.isOpen then
    conn:send("data")
end
```

**返回**：`boolean`

**语义**：未关闭 **且** 底层 socket 处于 Connected 状态。

---

#### 2. `conn.isClosed`

连接是否已被关闭。

```lua
if conn.isClosed then
    log.info("连接已关闭")
end
```

**返回**：`boolean`

---

### 回调属性

回调通过**赋值**设置：

```lua
conn.onConnect = function() ... end
conn.onReceive = function(text) ... end
conn.onError   = function(msg) ... end
conn.onClose   = function() ... end
```

| 属性 | 签名 | 触发时机 |
| -- | -- | -- |
| `onConnect` | `function()` | TCP 连接建立成功 |
| `onReceive` | `function(text)` | 收到数据，`text` 为 UTF-8 解码后的字符串 |
| `onError` | `function(msg)` | 连接失败、读取异常、发送异常 |
| `onClose` | `function()` | 连接关闭（正常关闭或异常断开） |

**所有回调都在主线程执行**——通过 `LuaMainThread.Queue` 投递，不会在后台线程直接调用 Lua 函数。

**未知字段赋值会抛异常**：

```lua
conn.foo = function() end
-- error: tcp: 未知字段 'foo'
```

---

## 回调细节

### onReceive 的数据格式

收到的原始字节会**按 UTF-8 解码成字符串**后传给 `onReceive`。

```lua
conn.onReceive = function(text)
    -- text 是字符串
end
```

**缓冲区大小**：每次读取最多 **8192 字节**。

**二进制数据**：如果服务器发送的是非 UTF-8 二进制数据，解码可能产生乱码或替换字符——`tcp` 表**不提供原始字节的接收回调**，接收端统一按 UTF-8 处理。

### onError 的触发场景

| 场景 | `msg` 内容 |
| -- | -- |
| 连接失败（拒绝、DNS 失败等） | 异常消息 |
| 读取循环异常 | 异常消息 |
| 发送异常 | 异常消息 |

**发送失败时**：`send` / `sendBytes` 返回 `false`，同时也会触发 `onError`。

### onClose 的触发时机

- 调用 `conn:close()` 主动关闭
- 服务器关闭连接
- 读取循环异常后自动 `Dispose`
- 连接失败后自动 `Dispose`

**`onClose` 在连接失败时也会触发**——失败路径是：`onError` → `Dispose` → `onClose`。

---

## 连接上限

每个 mod 的同时连接数受 `Config.MaxConnectionsPerMod` 限制。

```lua
-- 超过上限时：
tcp.create("example.com", 80)
-- error: tcp.create: 已达连接上限 (4)
```

**达到上限时不会排队**——直接抛异常。

连接关闭（`close` 或自动 `Dispose`）后会释放名额。

---

## 发送超时

`send` / `sendBytes` 的底层 socket 设置了 **5000 毫秒发送超时**。

发送超时会抛异常，`send` 返回 `false`，并触发 `onError`。

---

## 示例

### 简单请求‐响应

```lua
local conn = tcp.create("example.com", 80)

conn.onConnect = function()
    conn:send("GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
end

conn.onReceive = function(text)
    log.info("收到: " .. text)
end

conn.onError = function(msg)
    log.error("TCP 错误: " .. msg)
end

conn.onClose = function()
    log.info("连接关闭")
end
```

### 发送字节

```lua
conn.onConnect = function()
    conn:sendBytes({0x01, 0x02, 0x03})
end
```

### 主动关闭

```lua
conn.onReceive = function(text)
    log.info(text)
    if string.find(text, "EOF") then
        conn:close()
    end
end
```

---

## 与 http 表的区别

| 项 | `http` | `tcp` |
| -- | -- | -- |
| 协议 | HTTP / HTTPS | 原始 TCP |
| 连接方式 | 每次请求独立 | 长连接，手动管理 |
| 数据格式 | 字符串（UTF-8） | 字符串 + 字节数组发送 |
| 接收 | 响应体一次性返回 | 流式 `onReceive` 回调 |
| 启用条件 | 始终可用 | `Config.EnableNetwork` |

---

## 常见错误

### 错误 1：在 onConnect 之前发送

```lua
local conn = tcp.create("example.com", 80)
conn:send("hello")   -- ❌ 连接可能还没建立
```

`tcp.create` 是异步的——**发送必须放在 `onConnect` 里**，或者等到 `conn.isOpen` 为 `true`。

---

### 错误 2：把 onReceive 当整包回调

```lua
conn.onReceive = function(text)
    -- ❌ 一次 onReceive 不代表收到了完整消息
    -- TCP 是字节流，一次读取可能只有半条消息
end
```

TCP 是**流协议**——`onReceive` 每次拿到的是当前缓冲区里读到的数据，可能是一条消息的一部分，也可能是多条消息拼在一起。需要自己按协议分隔符或长度字段拼包。

---

### 错误 3：回调里抛异常

```lua
conn.onReceive = function(text)
    local data = json.decode(text)   -- ❌ text 可能不是合法 JSON
end
```

回调里抛出的 Lua 异常会被框架捕获并打 `log.error`，**不会让 mod 崩溃**——但应该自己用 `pcall` 包住可能失败的操作。

---

### 错误 4：忘记检查 EnableNetwork

```lua
-- 如果 Config.EnableNetwork = false
local conn = tcp.create("example.com", 80)
-- error: tcp.create: 网络功能未启用（Config.EnableNetwork）
```

`tcp` 表受全局网络开关控制——部署前确认 `Config.EnableNetwork` 为 `true`。

---

### 错误 5：用 tcp 代替 http

```lua
-- ❌ 手动构造 HTTP 请求容易出错
conn:send("GET / HTTP/1.1\r\nHost: ...\r\n\r\n")
```

如果目标是 HTTP 服务，直接用 `http` 表——`tcp` 用于非 HTTP 的原始 TCP 协议。
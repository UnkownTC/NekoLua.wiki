# udp 表

`udp` 表用于创建 **UDP 套接字**。

**无连接**——`udp.create` 只绑定本地端口，不连接任何对端。发送时显式指定目标地址，接收通过 `onReceive` 回调拿到数据和对端地址。

**受 `Config.EnableNetwork` 控制**——未启用时调用 `udp.create` 会直接抛异常。

---

## 概述

```lua
local c = udp.create([bindPort])   -- bindPort 省略时随机绑定

c.onReceive = function(data, ip, port)
    log.info("来自 " .. ip .. ":" .. port .. " -> " .. data)
end

c.onError = function(err)
    log.error("UDP 错误: " .. err)
end

c:send("example.com", 9000, "hello")
c:sendBytes("example.com", 9000, {0x01, 0x02})
```

---

## `udp.create([bindPort])`

创建 UDP 套接字并绑定本地端口。

```lua
local c = udp.create()        -- 随机端口
local c = udp.create(9000)    -- 绑定到 9000
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `bindPort` | number? | 可选，本地绑定端口，0–65535；省略时绑定随机端口 |

**返回**：连接对象（table）

**行为**：

- **同步创建，立即返回**——UDP 没有“连接”过程
- 绑定成功后立即开始后台接收循环
- 绑定失败（端口被占用、权限不足等）时 `udp.create` 抛异常

**错误**：

```lua
udp.create(80)
-- 如果端口被占用：
-- error: udp.create: 访问被拒绝 (80)

udp.create(70000)
-- error: udp.create: port 超范围

-- 如果 Config.EnableNetwork = false：
-- error: udp.create: 网络功能未启用（Config.EnableNetwork）
```

---

## 连接对象

`udp.create` 返回的对象支持**方法**、**只读属性**和**回调属性**。

### 方法

#### 1.`conn:send(host, port, text)`

向指定地址发送 UTF-8 字符串。

```lua
conn:send("example.com", 9000, "hello")
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `host` | string | 目标主机名或 IP |
| `port` | number | 目标端口 |
| `text` | string | 要发送的文本 |

**返回**：

| 结果 | 说明 |
|---|---|
| `true` | 发送成功 |
| `false` | 参数类型不对，或发送时发生异常 |

**注意**：发送失败**不会抛异常**，而是触发 `onError` 并返回 `false`。

---

#### 2.`conn:sendBytes(host, port, bytes)`

向指定地址发送字节数组。

```lua
conn:sendBytes("example.com", 9000, {0x48, 0x65, 0x6C, 0x6C, 0x6F})
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `host` | string | 目标主机名或 IP |
| `port` | number | 目标端口 |
| `bytes` | table | 字节值数组（数字，0–255） |

**返回**：同 `conn:send`

---

#### 3.`conn:close()`

关闭套接字。

```lua
conn:close()
```

**行为**：

- 释放底层 `UdpClient`
- 从 mod 的连接记录中移除
- **不触发任何回调**——UDP 没有 `onClose`

**返回**：`nil`

---

### 只读属性

#### 4.`conn.isOpen`

套接字是否处于打开状态。

```lua
if conn.isOpen then
    conn:send(host, port, "data")
end
```

**返回**：`boolean`（`true` = 未关闭）

#### 5.`conn.isClosed`

套接字是否已被关闭。

```lua
if conn.isClosed then
    log.info("已关闭")
end
```

**返回**：`boolean`

---

### 回调属性

回调通过**赋值**设置：

```lua
conn.onReceive = function(data, ip, port) ... end
conn.onError   = function(err) ... end
```

| 属性 | 签名 | 触发时机 |
|---|---|---|
| `onReceive` | `function(data, ip, port)` | 收到 UDP 报文 |
| `onError` | `function(err)` | 接收循环异常，或发送异常 |

**所有回调都在主线程执行**——通过 `LuaMainThread.Queue` 投递。

**未知字段赋值会抛异常**：

```lua
conn.onConnect = function() end
-- error: udp: 未知字段 'onConnect'
```

UDP 没有 `onConnect` / `onClose`——不要在 `udp` 对象上设置这两个回调。

---

## 回调细节

### 1.`onReceive(data, ip, port)`

| 参数 | 类型 | 说明 |
|---|---|---|
| `data` | string | 报文内容（UTF-8 解码） |
| `ip` | string | 发送方 IP |
| `port` | number | 发送方端口 |

**二进制数据**：原始字节按 UTF-8 解码——非 UTF-8 数据可能产生乱码或替换字符。`udp` 表**不提供原始字节的接收回调**。

### 2.`onError(err)`

| 场景 | `err` 内容 |
|---|---|
| 接收循环异常 | 异常消息 |
| 发送异常 | 异常消息 |

**发送失败时**：`send` / `sendBytes` 返回 `false`，同时触发 `onError`。

**接收循环异常后**：不会自动关闭套接字——`onError` 触发一次后接收循环结束，但 `isOpen` 可能仍为 `true`。需要手动 `close()` 释放资源。

---

## 接收队列与内存保护

UDP 是无连接协议——对端可以随时发数据，NekoLua 在后台持续接收并投递到主线程。

**两个保护机制**：

| 机制 | 值 | 说明 |
|---|---|---|
| 待处理字节上限 | **8 MB** | 所有待回调的报文总字节数上限；超过时**新报文直接丢弃**，不回调 |
| 主线程每帧最多消费 | **64 条回调** | 防止大量报文挤占主线程 |

**丢弃是静默的**——被丢弃的报文不会触发 `onError`，也不会回调 `onReceive`。

**对恶意对端的防护**：如果对端用 64KB 报文灌包，8MB 上限会把驻留内存控制在有限范围，不会无限增长。

---

## 发送行为

`conn:send` / `conn:sendBytes` 是**同步发送**——底层 `UdpClient.Send` 调用完成后返回。

**发送超时**：UDP 是无连接协议，没有 TCP 那样的发送超时——但操作系统 socket 缓冲区满时 `Send` 可能阻塞或抛异常，异常会走 `onError`。

**发送失败返回 `false` 且触发 `onError`**，不会抛异常：

```lua
local ok = conn:send("example.com", 9000, "hello")
if not ok then
    -- 参数错误或发送异常（onError 也会触发）
end
```

---

## 连接上限

每个 mod 的同时 UDP 套接字数量受 `Config.MaxConnectionsPerMod` 限制（与 TCP 共享同一个计数器）。

```lua
-- 超过上限时：
udp.create()
-- error: udp.create: 已达连接上限
```

**达到上限时不会排队**——直接抛异常。`close()` 后释放名额。

---

## 示例

### 发送并接收

```lua
local c = udp.create(9000)

c.onReceive = function(data, ip, port)
    log.info(string.format("来自 %s:%d -> %s", ip, port, data))
end

c.onError = function(err)
    log.error("UDP 错误: " .. err)
end

-- 发送到远端
c:send("example.com", 9001, "ping")
```

### 发送字节

```lua
c:sendBytes("example.com", 9001, {0x01, 0x02, 0x03})
```

### 关闭

```lua
c.onReceive = function(data, ip, port)
    if data == "bye" then
        c:close()
    end
end
```

---

## 与 tcp 表的区别

| 项 | `tcp` | `udp` |
|---|---|---|
| 连接方式 | 异步 `connect` 到固定对端 | 无连接，发送时指定目标 |
| 创建参数 | `tcp.create(host, port)` | `udp.create([bindPort])` |
| 发送 | `send(text)` / `sendBytes(bytes)` | `send(host, port, text)` / `sendBytes(host, port, bytes)` |
| 接收回调 | `onReceive(text)` | `onReceive(data, ip, port)` |
| 连接回调 | `onConnect` / `onClose` | **无** |
| 可靠性 | 字节流，可靠有序 | 报文，可能丢包、乱序、重复 |
| 消息边界 | 无（需自行拼包） | 有（一次 `onReceive` = 一个报文） |

**UDP 保留消息边界**——一次 `onReceive` 对应一个 UDP 报文，不会像 TCP 那样把多个报文拼在一起或拆开。

---

## 常见错误

### 错误 1：设置 onConnect / onClose

```lua
-- ❌ udp 没有这些回调
c.onConnect = function() end
c.onClose = function() end
```

会抛 `udp: 未知字段 'onConnect'` / `udp: 未知字段 'onClose'`。UDP 只有 `onReceive` 和 `onError`。

### 错误 2：把 UDP 当可靠传输

```lua
-- ❌ UDP 不保证送达、不保证顺序、不保证不重复
c:send(host, port, "important-data")
```

如果需要可靠性，在应用层做确认/重传，或者直接用 `tcp`。

### 错误 3：在 onReceive 里做重活

```lua
-- ❌ 主线程每帧最多消费 64 条回调——重活会拖慢整个服务端
c.onReceive = function(data, ip, port)
    for i = 1, 1000000 do end
end
```

`onReceive` 在主线程执行——重活放到定时器或后台队列里。

### 错误 4：发送失败不判返回值

```lua
-- ❌ 发送可能失败（参数错、网络异常）
c:send(host, port, "data")
```

检查返回值：

```lua
if not c:send(host, port, "data") then
    log.warn("发送失败")
end
```

### 错误 5：忘记 close

```lua
-- ❌ 套接字一直占着，直到 mod 卸载或服务端关闭
local c = udp.create(9000)
```

不再使用时调 `c:close()` 释放资源。mod 卸载时 `LuaNetworkManager` 会自动清理，但运行期不应无限创建不关闭的套接字。
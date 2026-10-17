# http 表

`http` 表用于发起 HTTP / HTTPS 请求。

**同步方法会阻塞主线程**，**异步方法立即返回、请求在后台执行、回调在主线程调用**。

只支持 `http` 和 `https` 两种协议。

---

## 概述

```lua
-- 同步（阻塞主线程）
local status, body, err = http.get("https://api.example.com/data")

-- 异步（立即返回，回调在主线程执行）
http.asyncGet("https://api.example.com/data", function(err, status, body)
    if err then
        log.error("请求失败: " .. err)
    else
        log.info("状态码: " .. status)
    end
end)
```

---

## 同步方法

同步方法会**阻塞主线程**直到请求完成，**不要在顶层或高频定时器里使用**。

### 1. `http.get(url)`

```lua
local status, body, err = http.get("https://api.example.com/data")
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `url` | string | 完整的 http/https URL |

**返回**：三个值

| 结果 | 类型 | 说明 |
|---|---|---|
| `status` | number \| nil | HTTP 状态码；失败时为 `nil` |
| `body` | string \| nil | 响应体文本（UTF-8）；失败时为 `nil` |
| `err` | string \| nil | 错误信息；成功时为 `nil` |

---

### 2. `http.post(url, body)`

```lua
local status, body, err = http.post("https://api.example.com/items", '{"name":"test"}')
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `url` | string | 完整的 http/https URL |
| `body` | string? | 请求体；省略或 `nil` 表示无 body |

**返回**：同 `http.get`

---

### 3. `http.put(url, body)`

参数和返回值同 `http.post`。

---

### 4. `http.patch(url, body)`

参数和返回值同 `http.post`。

---

### 5. `http.delete(url, body)`

参数和返回值同 `http.post`。

---

## 异步方法

异步方法**立即返回 `nil`**，请求在后台线程执行，完成后**回调通过主线程队列执行**。

### 1. `http.asyncGet(url, callback)`

```lua
http.asyncGet("https://api.example.com/data", function(err, status, body)
    if err then
        log.error("请求失败: " .. err)
        return
    end
    log.info("状态码: " .. status)
    log.info("响应: " .. body)
end)
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `url` | string | 完整的 http/https URL |
| `callback` | function | 回调，签名 `(err, status, body)` |

**返回**：`nil`

---

### 2. `http.asyncPost(url, body, callback)`

```lua
http.asyncPost("https://api.example.com/items", '{"name":"test"}', function(err, status, body)
    -- ...
end)
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `url` | string | 完整的 http/https URL |
| `body` | string? | 请求体 |
| `callback` | function | 回调，签名 `(err, status, body)` |

**返回**：`nil`

---

### 3. `http.asyncPut(url, body, callback)`

参数和返回值同 `http.asyncPost`。

---

### 4. `http.asyncPatch(url, body, callback)`

参数和返回值同 `http.asyncPost`。

---

### 5. `http.asyncDelete(url, body, callback)`

参数和返回值同 `http.asyncPost`。

---

## 回调签名

所有异步回调统一为 **`(err, status, body)`**：

| 情况 | `err` | `status` | `body` |
|---|---|---|---|
| 成功（包括 HTTP 4xx / 5xx） | `nil` | number（状态码） | string（响应体） |
| 超时 | `"请求超时"` | `nil` | `nil` |
| 其他网络层错误 | string（错误信息） | `nil` | `nil` |

**注意**：HTTP 4xx / 5xx **不是** `err`——只有网络层失败或超时才走 `err`。

```lua
if err then
    log.error("网络错误: " .. err)
elseif status ~= 200 then
    log.warn("HTTP " .. status)
end
```

---

## 请求体

`post` / `put` / `patch` / `delete` 的 `body` 参数：

- **string** → 原样发送，`Content-Type: application/json`
- **nil 或省略** → 无请求体
- **其他类型** → 自动转成字符串（不推荐）

需要发 JSON 时，先 `json.encode`：

```lua
local body = json.encode({ key = "value" })
http.post(url, body)
```

---

## 超时与并发

| 配置 | 位置 | 说明 |
|---|---|---|
| 超时 | `nekolua.config.httpTimeoutSeconds` | 单次请求超时（秒），默认 15 |
| 最大并发 | `nekolua.config.httpMaxConcurrency` | 异步请求同时执行上限，默认 16 |
| 响应体上限 | 硬编码 | **64 MB**，超过抛异常 |

```lua
local cfg = nekolua.config
log.info(cfg.httpTimeoutSeconds)      -- 15
log.info(cfg.httpMaxConcurrency)      -- 16
```

异步请求超过并发上限时**排队等待**，不会失败。

---

## URL 校验

只接受 **http** 和 **https** 协议的**绝对 URL**：

```lua
http.get("ftp://example.com/file")       -- ❌ 抛异常
http.get("example.com/data")             -- ❌ 抛异常（不是绝对 URL）
http.get("https://example.com/data")     -- ✅
```

错误信息：

```text
http: 只支持 http/https URL
```

---

## 与 PathGuard 的关系

`http` 表**不走 PathGuard**——它不碰本地文件系统。

但请求的 **URL 不受 PathGuard 约束**——mod 可以请求任意 http/https 地址。NekoLua 目前没有内置的 URL 白名单。

---

## 示例

### 同步：简单 GET

```lua
local status, body, err = http.get("https://httpbin.org/get")
if err then
    log.error("请求失败: " .. err)
else
    log.info("状态码: " .. status)
    log.info("响应长度: " .. #body)
end
```

### 异步：带错误处理

```lua
http.asyncGet("https://httpbin.org/get", function(err, status, body)
    if err then
        log.error("请求失败: " .. err)
        return
    end

    if status ~= 200 then
        log.warn("非 200 状态码: " .. status)
        return
    end

    local data = json.decode(body)
    log.info("收到数据: " .. tostring(data.url))
end)
```

### 异步：POST JSON

```lua
local payload = json.encode({ name = "test", value = 42 })

http.asyncPost("https://httpbin.org/post", payload, function(err, status, body)
    if err then
        log.error("提交失败: " .. err)
    else
        log.info("提交成功，状态码: " .. status)
    end
end)
```

---

## 常见错误

### 错误 1：在顶层用同步方法

```lua
-- ❌ 阻塞服务端启动
local status, body = http.get("https://slow-api.example.com/data")
```

同步方法会卡住主线程——**只在事件回调或定时器里用同步方法**，或者直接用异步版。

### 错误 2：异步回调里不判 `err`

```lua
-- ❌ body 可能是 nil
http.asyncGet(url, function(err, status, body)
    local data = json.decode(body)
end)
```

回调里抛出的异常会被框架捕获并打 `log.error`，但不会让 mod 崩溃——不过还是应该自己判 `err` 和 `status`。

### 错误 3：把 4xx 当网络错误

```lua
-- ❌ err 是 nil，status 才是 404
http.asyncGet(url, function(err, status, body)
    if err then
        log.error("请求失败")   -- 404 不会走到这里
    end
end)
```

HTTP 错误码（4xx / 5xx）**不是** `err`。

### 错误 4：响应体超过 64 MB

```lua
-- 服务器返回 100MB 时抛异常
http.get("https://example.com/huge-file")
```

响应体上限 **64 MB**——同步方法会把异常包在 `err` 里返回，异步方法会把错误信息传给回调的 `err`。
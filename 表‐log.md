# log 表

> `print` 输出没有 mod 前缀，难以进行追踪，所以使用 log 进行信息发送

## 概述

```lua
log.info("msg")
log.warn("msg")
log.error("msg")
log.debug("msg")            -- 默认静默
log.debug("msg", true)      -- 输出
```

四个方法，对应四种日志级别。输出到服务端控制台，带 `[mod_name]` 前缀。

## 方法

### log.info(msg)

普通信息级日志。

```lua
log.info("mod 已加载")
log.info("回合开始")
log.info("玩家加入: " .. ev.player.nickname)
```

输出格式：

```text
[my_mod] mod 已加载
[my_mod] 回合开始
[my_mod] 玩家加入: Alice
```

用途：mod 正常运行的信息、关键事件记录、初始化完成。

### log.warn(msg)

警告级日志，用于“不影响运行但需要关注”的情况。

```lua
log.warn("配置项 interval 缺失，使用默认值 30")
log.warn("找不到玩家: " .. id)
log.warn("文件不存在，使用空配置: " .. path)
```

输出格式：

```text
[my_mod] 配置项 interval 缺失，使用默认值 30
```

视觉上通常是黄色/橙色（控制台颜色由 LabApi 决定）。

用途：配置异常、资源缺失、非致命错误、可疑状态。

### log.error(msg)

错误级日志，用于“功能失效但 mod 继续运行”的情况。

```lua
log.error("加载配置文件失败: " .. tostring(err))
log.error("无法找到 SCP-049，效果未应用")
```

输出格式：

```text
[my_mod] 加载配置文件失败: ...
```

视觉上通常是红色。

用途：mod 内部错误、异常捕获后的记录、无法恢复的操作失败。

### log.debug(msg[, enabled])

调试级日志，默认静默——只有第二个参数为 `true` 时才输出。

```lua
-- 默认不输出
log.debug("每帧 tick")

-- 显式开启输出
log.debug("玩家坐标: " .. tostring(p.position), true)

-- 显式关闭输出
log.debug("某些内容", false)
```

参数：

| 参数 | 类型 | 说明 |
| -- | -- | -- |
| msg | any | 消息内容，非字符串会自动 tostring |
| enabled | boolean? | 是否输出，省略为 false |

输出格式（`enabled=true` 时）：

```text
[my_mod][debug] 玩家坐标: (10, 5, 0)
```

用途：开发期调试、高频日志、性能敏感场景。

设计意图：`log.debug` 让你可以把所有调试代码留在代码里，发布时只要把 `true` 改成 `false` 或直接删掉第二个参数就能关闭输出——不需要注释掉代码，也不需要额外的开关变量。

## 对比

| 方法 | 默认输出 | 前缀 | 典型用途 |
| -- | -- | -- | -- |
| `log.info` | ✅ | `[mod]` | 正常信息 |
| `log.warn` | ✅ | `[mod]` | 警告 |
| `log.error` | ✅ | `[mod]` | 错误 |
| `log.debug` | ❌ | `[mod][debug]` | 调试（显式开启） |

## 日志级别与输出目标

NekoLua 的 `log` 直接转发到 LabApi 的 Logger，行为一致：

| Lua 调用 | LabApi 方法 |
| -- | -- |
| `log.info` | `LabApi.Features.Console.Logger.Info` |
| `log.warn` | `LabApi.Features.Console.Logger.Warn` |
| `log.error` | `LabApi.Features.Console.Logger.Error` |
| `log.debug` | `LabApi.Features.Console.Logger.Debug` |

## 使用模式

### 模式 1：发布时不输出调试日志

```lua
local DEBUG = false

-- 每次调用都检查
log.debug("玩家位置: " .. tostring(p.position), DEBUG)
```

或者更彻底——用 mod 配置控制：

```lua
mod.registercfg({
    debug = false,
})

-- 使用配置
log.debug("玩家位置: " .. tostring(p.position), mod.config.debug)
```

用户改 `configs/{port}/{mod}.json` 里的 `debug = true` 就能看到调试输出，不需要改代码。

### 模式 2：错误捕获日志

```lua
local ok, err = pcall(function()
    -- 可能失败的操作
    doRiskyThing()
end)

if not ok then
    log.error("操作失败: " .. tostring(err))
end
```

`log.error` 是异常捕获后的落地点——记录了问题但 mod 继续运行。

### 模式 3：分批日志

```lua
-- 遍历大量对象，只打摘要
local count = 0
for _, p in ipairs(player.list()) do
    if p.isSCP then count = count + 1 end
end

log.info("有 " .. count .. " 个 SCP")
```

不要在循环里 `log.info` 每个元素——几百行日志会淹没控制台。聚合后打一行。

### 模式 4：带上下文的结构化日志

```lua
-- 不推荐（字符串拼接难搜索）
log.info("玩家 " .. p.nickname .. " 击杀了 " .. victim.nickname)

-- 更推荐（关键信息靠前）
log.info(string.format("击杀 | killer=%s victim=%s",
    p.nickname, victim.nickname))
```

字段化日志在后期用日志分析工具时更好搜（`grep killer=`）。

## 参数类型

所有方法都接受非字符串参数——内部会做转换：

```lua
log.info(123)                -- [my_mod] 123
log.info(true)               -- [my_mod] true
log.info(nil)                -- [my_mod] nil
log.info({a = 1})            -- [my_mod] table: 0x7f...（不推荐）
```

对象代理表会被转成 `[ClassName: ToString内容]`：

```lua
log.info(player.list()[1])   -- [my_mod] [Player: Nickname=Alice, ...]
```

`table` 类型不可读——要打印内容用 `table.toString`（如果可用）或 `json.encode`：

```lua
log.info(json.encode(someTable))
```

## 常见错误

### 错误 1：在循环里高频打日志

```lua
-- ❌ 每帧打几百行
for _, p in ipairs(player.list()) do
    log.info("玩家: " .. p.nickname)   -- 每帧打一次
end
```

改为：

```lua
-- ✅ 只打摘要
log.info("在线玩家: " .. player.count())
```

或者用 `log.debug`：

```lua
-- ✅ 只在调试时打
log.debug("玩家: " .. p.nickname, mod.config.debug)
```

> ⚠ 声明：SCP:SL 中的日志输出本质使用的是LocalAdmin与游戏建立的Tcp通讯，任何信息通过 `ServerConsole.AddLog` 发送都会堵塞主线程（只不过频率低，堵塞时间短）

### 错误 2：log.error 当 log.info 用

```lua
-- ❌ 把正常信息当错误打
log.error("玩家加入！")
```

`log.error` 应该只用于真正的错误——控制台里红色日志多了会让服主习惯性忽略，掩盖真正的错误。

### 错误 3：log.debug 忘记开

```lua
log.debug("debug消息")   -- 但从来不输出
```

开发期调试日志，记得传 `true`：

```lua
log.debug("debug消息", true)
```

### 错误 4：日志字符串拼接报错

```lua
-- ❌ 如果 p 是 nil，这里会崩
log.info("玩家: " .. p.nickname)
```

用 `tostring` 兜底：

```lua
log.info("玩家: " .. tostring(p and p.nickname))
```

或者用 `string.format`：

```lua
log.info(string.format("玩家: %s", tostring(p and p.nickname)))
```
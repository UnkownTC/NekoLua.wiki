## 概述

`main.lua` 是每个 mod 的唯一入口。加载器只认这个文件，目录里其他所有 `.lua` 文件都必须通过 `require` 被它引用。

### 加载器只扫描 `main.lua`

```text
mods/{port}/my_mod/
├── main.lua          ← 加载器执行这个
├── utils.lua         ← 不会被自动执行
├── config.lua        ← 不会被自动执行
└── data/
    └── items.json    ← 假设存在数据文件
```

**没有 `main.lua` 的目录会被直接跳过**，日志里会出现：

```text
[NekoLua] 跳过 my_mod：缺少 main.lua
```

### 入口执行的时机

| 时机 | 触发 |
| -- | -- |
| 服务端启动 | MainPlugin.Enable → LuaLoader.LoadAll |
| 执行 nekolua refresh | 发现新目录或删除了旧目录 |
| 执行 nekolua reload {name} | 指定重载 |
| 执行 nekolua reload | 全部重载 |

### 全局变量保留

重载时**全局变量保留**，因为 `Script` 实例没有重建：

```lua
-- 第一次加载
state = state or {}          -- 初始化为空表
state.counter = 0

-- 某个事件把 state.counter 加到 10

-- 重载后
log.info(state.counter)      -- 仍然是 10
```

**NekoLua 热重载不会丢失`state`运行时数据**。

> ⚠ 由于目前暂无时间检查热重载丢失运行时数据，v1.0.1版本可能会对其进行二次检查与修复。

### 局部变量重置

```lua
-- 第一次加载
local cachedPlayers = {}

-- 某个事件往 cachedPlayers 里塞数据

-- 重载后
log.info(cachedPlayers)      -- nil（local 变量被重置）
```

**`local` 变量每次重载都会重新初始化**。需要跨重载保留的数据必须放全局（通常是 `state` 表）。

---

## 典型结构

一个规范的 `main.lua` 通常按以下顺序组织：

```lua
-- ============================================================
--  1. 全局状态初始化
-- ============================================================

state = state or {}
state.roundCount = state.roundCount or 0
state.playerCache = state.playerCache or {}

-- ============================================================
--  2. 配置注册
-- ============================================================

mod.registercfg({
    debug = false,
    welcome_msg = "欢迎",
    check_interval = 30,
})

local cfg = mod.config

-- ============================================================
--  3. 引入依赖
-- ============================================================

local utils = require("utils")
local helpers = require("helpers")

-- ============================================================
--  4. 注册命令
-- ============================================================

command.register({
    name = "mycmd",
    desc = "我的命令",
    callback = function(args, sender)
        return true, "OK"
    end,
}, {"remoteAdmin"})

-- ============================================================
--  5. 绑定事件
-- ============================================================

eventhook.bind("player", "Joined", "my_on_join", function(ev)
    if cfg.debug then
        log.info("玩家加入: " .. ev.player.nickname)
    end
end)

eventhook.bind("server", "RoundStarted", "my_round_start", function()
    state.roundCount = state.roundCount + 1
    log.info("第 " .. state.roundCount .. " 回合")
end)

-- ============================================================
--  6. 启动定时任务
-- ============================================================

timer.every(cfg.check_interval, "my_tick", function()
    -- 定期检查
end)

-- ============================================================
--  7. 加载完成日志
-- ============================================================

log.info("[" .. mod.name .. "] 已加载")
```

**这个顺序不是强制的**，但是最稳妥的——每一步都依赖前面步骤的结果。

---

## 常见写法

### 最小可用 mod

```lua
log.info("Hello from " .. mod.name)
```

三行不到的 mod，加载后打一行日志。

### 带配置的 mod

```lua
mod.registercfg({
    greet = "你好",
})

local cfg = mod.config

eventhook.bind("player", "Joined", "greet", function(ev)
    ev.player:sendHint(cfg.greet, 3)
end)
```

### 引入子模块

```lua
local storage = require("storage")
local network = require("network")

storage.init()
network.connect()
```

`require` 加载的模块和 `main.lua` **共享同一个 `Script`**，可以互相访问全局变量。

---

## 执行结果反馈

### 成功

```text
[NekoLua] 发现新 mod: my_mod
[my_mod] 已加载
[NekoLua] 已加载 1 个 Lua mod
```

### 加载失败

`main.lua` 顶层代码抛异常：

```text
[NekoLua] [my_mod] 加载失败: main.lua:(15, 8-22): attempt to index a nil value
[NekoLua] 已加载 0 个 Lua mod
```

**整个 mod 被禁用**，不会加载任何事件或命令。

### 语法错误

`main.lua` 有语法错误：

```text
[NekoLua] [my_mod] 加载失败: main.lua:(8, 12): unexpected symbol near '}'
[NekoLua] 已加载 0 个 Lua mod
```

重载场景下则会保留旧版本：

```text
[NekoLua] [my_mod] 语法错误，保留旧版本: main.lua:(8, 12): unexpected symbol near '}'
[NekoLua] 重载 Lua -> my_mod（实际上没有重载，旧代码继续跑）
```

---

## 常见错误与陷阱

### 陷阱 1：认为 `main.lua` 中存在生命周期钩子

**错误理解**：

```lua
function OnModLoad()

end
function OnModUnload()

end
```

**正确做法**：

```lua
-- 直接在顶层写
mod.registercfg({...})
eventhook.bind(...)
```

> **实际上，我是懒狗**，所以 NekoLua 的选择是直接调用整个 `main.lua` 文件。
> 1.2版本以上可能会进行强制性约束，但保留直接调用 `main.lua` 文件的老版本 mod 支持。

### 陷阱 2：用 `local` 作为持久状态

```lua
-- 第一次加载
local counter = 0

eventhook.bind("player", "Joined", "inc", function()
    counter = counter + 1
end)

-- 重载后，counter 重置为 0
```

**跨重载需要保留的数据放 `state`**：

```lua
state = state or {}
state.counter = state.counter or 0

eventhook.bind("player", "Joined", "inc", function()
    state.counter = state.counter + 1
end)
```

### 陷阱 3：在顶层堵塞主线程

```lua
-- ❌ 加载时阻塞几秒
for i = 1, 1000000 do
    -- 某个初始化循环
end
```

**加载时执行的所有东西都在主线程**，会卡服务端启动。**重活放到事件回调或定时器里**。

### 陷阱 4：在顶层调用可能失败的游戏 API

```lua
-- ❌ 加载时机可能在游戏初始化前
broadcast.send("mod 已加载"， 11)
```

`main.lua` 的加载时机在服务端**启动早期**，此时游戏可能还没准备好一些内容。

> 尤其是Broadcast广播，我在这踩坑了很多次。

**正确做法**：

```lua
-- 等到回合开始再播
eventhook.bind("server", "RoundStarted", "hello", function()
    broadcast.send("mod 已加载"， 11)
end)
```

### 陷阱 5：用 `local` 存跨模块共享的数据

```lua
-- main.lua
local globalConfig = {}

require("other_module")   -- other_module 拿不到 globalConfig
```

**`local` 变量只有当前文件可见**。跨文件共享必须用全局变量或返回值：

```lua
-- main.lua
local globalConfig = {}
_G.sharedConfig = globalConfig   -- 显式暴露

-- other_module.lua
local sharedConfig = _G.sharedConfig
```

或者更规范的：

```lua
-- main.lua
local config = require("config")
config.shared = {...}

-- other_module.lua
local config = require("config")
log.info(config.shared)
```

`require` 的模块会被缓存（同一路径只加载一次），所以共享状态很自然。

### 陷阱 6：重复重载后堆栈爆炸

```lua
-- main.lua 顶层
timer.every(5, "tick", function()
    log.info("tick")
end)
```

每次重载都会**重新注册一个新的 `tick` 定时器**——除非你在加载器里清理了旧的。

**通常情况 NekoLua 的加载器会自动清理**——`LuaTimer.CancelAll(mod)` 会在重载前调。所以你不用担心。

但如果你在**事件回调里**再绑定定时器，就会造成泄漏：

> ⚠ 在v1.0.0版本内 NekoLua 不会自动清理，请开发者在此版本养成自动清理的好习惯！

```lua
eventhook.bind("player", "Joined", "add_tick", function(ev)
    -- ❌ 每个玩家进来都加一个永久定时器
    timer.every(1, "per_player_tick", function()
        -- 这个定时器永远不会被自动清理
    end)
end)
```

需要手动 `timer.cancel("per_player_tick")`，或者用玩家 `userId` 作为 timer id 区分。

---

## 文件命名

- **必须为 `main.lua`**（小写）
- **不能为 `Main.lua` / `MAIN.lua` / `index.lua`**
- 加载器用 `Path.Combine(dir, "main.lua")`，**Windows 上大小写不敏感但 Linux 严格匹配**

其他 `.lua` 文件的名字可以任意，只要 `require` 时的相对路径正确。

---

## 与 `require` 的关系

`main.lua` 是**根模块**，其他模块通过 `require` 加载：

```lua
-- main.lua
local utils   = require("utils")       -- 加载 utils.lua
local other = require("other")     -- 加载 other.lua

utils.run()
other.xxxx()
```

**`require` 的路径解析**：

```text
require("utils")
    ↓
1. 找 {mod目录}/utils.lua
2. 找 {dependencies}/{port}/utils.lua
3. 找 {dependencies}/global/utils.lua
```

**优先当前 mod 目录**，找不到再查共享依赖。
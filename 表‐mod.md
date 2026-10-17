# mod 表

### 字段

| 字段 | 类型 | 说明 |
| -- | -- | -- |
| `mod.name` | string | 当前 mod 的名字（等于目录名） |
| `mod.config` | table | 当前 mod 的配置（来自 `configs/{port}/{name}.json`） |
| `mod.registercfg` | function | 声明默认配置，触发磁盘合并 |

### mod.name

就是当前 mod 所在目录的名字。

```text
mods/{port}/my_mod/     →  mod.name = "my_mod"
mods/global/hello/      →  mod.name = "hello"
```

用途：

- 日志前缀：`log.info("[" .. mod.name .. "] ...")`
- 命令命名前缀：`mod.name .. ".reload"`
- 配置文件名：无需拼，`mod.config` 已经加载好

### mod.config

当前 mod 的配置表，从 `configs/{port}/{mod.name}.json` 加载。

```lua
local cfg = mod.config

log.info(cfg.debug)      -- 从磁盘读到的值
log.info(cfg.interval)   -- 从磁盘读到的值
```

如果磁盘没有配置文件，`mod.config` 会在首次 `registercfg` 时填充默认值。

如果磁盘已有配置文件，`mod.config` 是磁盘值 + 默认值的合并结果。

### mod.registercfg(value)

声明默认配置，同时触发“与磁盘合并 + 落盘”。

#### 参数

| 类型 | 说明 |
| -- | -- |
| table | Lua 表，作为默认配置 |
| string | JSON 字符串，解析后作为默认配置 |

#### 行为

```text
1. 检查参数合法性（必须是 table 或合法 json）
2. 检查保留键（server_port 不能声明）
3. 从磁盘加载现有配置
4. 深合并：默认值做底，磁盘值覆盖
5. 写入磁盘（configs/{scope}/{mod.name}.json）
6. mod.config 更新为合并结果
```

#### 示例：table 形式

```lua
mod.registercfg({
    debug    = false,
    interval = 30,
    welcome  = "欢迎光临",
    features = {
        pvp = true,
        autosave = true,
    },
})

local cfg = mod.config
log.info(cfg.interval)          -- 30（首次），用户改过则读用户的
log.info(cfg.features.pvp)      -- true
```

#### 示例：json 字符串形式

```lua
mod.registercfg([[
{
    "debug": false,
    "interval": 30,
    "welcome": "欢迎光临"
}
]])
```

两种形式效果完全一样。table 形式更 Lua 风格，json 字符串适合从外部拷贝现成配置。

> `mod.config` 是运行期 table，改它只影响内存，不会落盘，只能通过修改文件并进行重载！

## 配置合并机制

这是 NekoLua 配置系统的核心。理解它就不会出现“我改的配置为什么没生效”。

### 场景 1：首次运行

磁盘：无文件

代码：

```lua
mod.registercfg({
    debug = false,
    interval = 30,
    welcome = "你好",
})
```

结果：

```json
-- configs/{port}/my_mod.json （实际上json没有注释，这行只是告知目录，实际开发请忽略掉）
{
    "debug": false,
    "interval": 30,
    "welcome": "你好"
}
```

`mod.config = {debug = false, interval = 30, welcome = "你好"}`

### 场景 2：用户改了值

磁盘（用户手动编辑过）：

```json
{
    "debug": true,
    "interval": 30,
    "welcome": "你好"
}
```

代码不变：

```lua
mod.registercfg({
    debug = false,
    interval = 30,
    welcome = "你好",
})
```

结果：磁盘值优先

```json
{
    "debug": true,
    "interval": 30,
    "welcome": "你好"
}
```

`mod.config.debug = true`（用户值保留）

### 场景 3：升级加了新字段

磁盘（旧版）：

```json
{
    "debug": true,
    "interval": 30
}
```

代码（升级后加 welcome）：

```lua
mod.registercfg({
    debug = false,
    interval = 30,
    welcome = "你好",     -- 新增
})
```

结果：

```json
{
    "debug": true,
    "interval": 30,
    "welcome": "你好"
}
```

`welcome` 从默认值补进来，`debug` 保留用户值。

### 场景 4：嵌套 table 深合并

默认值：

```lua
mod.registercfg({
    features = {
        pvp = true,
        autosave = true,
        maxPlayers = 20,
    },
})
```

磁盘（用户只改了 pvp）：

```json
{
    "features": {
        "pvp": false
    }
}
```

结果（深合并）：

```json
{
    "features": {
        "pvp": false,
        "autosave": true,
        "maxPlayers": 20
    }
}
```

`autosave` 和 `maxPlayers` 从默认值补进来，`pvp` 保留用户值。

### 场景 5：数组不合并，整体覆盖

默认值：

```lua
mod.registercfg({
    admins = { "alice", "bob" },
})
```

磁盘（用户删了 bob，加了 charlie）：

```json
{
    "admins": ["alice", "charlie"]
}
```

结果：完全替换

```json
{
    "admins": ["alice", "charlie"]
}
```

数组不做元素级合并——磁盘值整体替换默认值。

## server_port 是保留键

`mod.registercfg` 里不允许声明 `server_port`：

```lua
-- ❌ 抛异常
mod.registercfg({
    server_port = 7777,
    debug = false,
})
```

错误信息：

```text
mod.registercfg: 'server_port' 是系统保留键，不能由 mod 声明
```

原因：`server_port` 由 NekoLua 根据当前运行端口自动写入，mod 不应该覆盖。

如果你想读当前端口：

```lua
log.info("当前端口: " .. tostring(server.port))
```

也可以用 `nekolua.config` 里的全局配置，但端口独立在 `server.port`。

> ⚠ 1.0.1版本及以上已解除限制，但是想要得知服务器端口号只能使用`server.port`。

## 配置文件位置

| 类型 | 路径 |
| -- | -- |
| 端口专属 mod | `configs/{port}/{mod_name}.json` |
| 全局 mod | 全局配置文件会造成混乱，已被废弃 |

由 mod 所在目录决定：

```text
mods/{port}/my_mod/    →  configs/{port}/my_mod.json
mods/global/my_mod/    →  configs/global/my_mod.json
```

配置文件与 mod 都进行了端口隔离。
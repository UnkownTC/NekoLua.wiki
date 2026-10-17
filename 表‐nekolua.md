# nekolua 表

### 字段

| 字段 | 类型 | 说明 |
| -- | -- | -- |
| `nekolua.name` | string | 插件名，通常是 `"NekoLua"` |
| `nekolua.version` | string | 插件版本，如 `"1.0.0"` |
| `nekolua.author` | string | 作者 |
| `nekolua.description` | string | 插件描述 |
| `nekolua.config` | table | NekoLua 全局配置快照（只读） |

### 用法

```lua
log.info("NekoLua：" .. nekolua.name .. " 版本：v" .. nekolua.version)
log.info("作者：" .. nekolua.author)
log.info("描述：" .. nekolua.description)
```

### nekolua.config

NekoLua 插件自己的配置文件，反射自动扫描 `Config` 类的所有属性，转成 camelCase。

示例内容：

```lua
local cfg = nekolua.config

log.info(cfg.mainThreadQueueLimit)      -- 4096
log.info(cfg.mainThreadTasksPerTick)    -- 64
log.info(cfg.httpTimeoutSeconds)        -- 15
log.info(cfg.httpMaxConcurrency)        -- 16

-- 数组字段
for _, path in ipairs(cfg.blockedPaths) do
    log.info("禁止访问: " .. path)
end

-- 判断 NekoLua 版本是否满足要求
local major, minor = nekolua.version:match("^(%d+)%.(%d+)")
if tonumber(major) < 1 or tonumber(minor) < 2 then
    log.warn("NekoLua 版本过低，建议升级到 1.2+")
end

```
字段列表由 NekoLua 主程序决定，不同版本可能不同。mod 不应该依赖特定字段存在 ——> 即先用 `if cfg.xxx then` 判断。

> ⚠ `nekolua.config` 是只读快照——mod 改了它不影响 C# 侧，也不落盘。要改 NekoLua 自己的配置，让服主手动编辑 `NekoLua/config.json`。
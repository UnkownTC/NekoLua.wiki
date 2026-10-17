# directory 表

`directory` 表用于目录操作。所有路径都过 `PathGuard` 校验——相对路径以 mod 目录为基准，系统关键目录（`C:\Windows` 等）会被拦截。

## 概述

```lua
directory.create("data/cache")
directory.delete("data/old")            -- 递归删除

if directory.exists("data") then
    log.info("子项数: " .. directory.count("data"))
end

local files = directory.listFiles("data")
local info  = directory.info("data")
```

创建 / 删除 / 检查 / 列出——文件系统的基础操作，不涉及文件内容（文件读写用 `file`）。

## 方法

### 1. `directory.create(path)`

递归创建目录（含父级）。

```lua
directory.create("data/cache")
-- 如果 data/ 不存在，也会一并创建
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `path` | string | 目录路径，相对 mod 目录或绝对路径 |

返回值：`true`（永远成功，失败抛异常）

---

### 2. `directory.delete(path)`

递归删除目录及其所有内容。

```lua
directory.delete("data/old")             -- 删除整个目录树
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `path` | string | 目录路径 |

返回值：

| 结果 | 说明 |
| --- | --- |
| `true` | 删除成功 |
| `false` | 目录不存在 |

---

### 3. `directory.exists(path)`

判断目录是否存在。

```lua
if directory.exists("data") then
    log.info("data 目录存在")
end
```

返回：`boolean`

注意：只判断目录——判断文件用 `file.exists`。

---

### 4. `directory.empty(path)`

判断目录是否为空。

```lua
if directory.empty("data/cache") then
    log.info("cache 目录是空的")
end
```

返回：

| 结果 | 说明 |
| --- | --- |
| `true` | 存在且为空 |
| `false` | 不存在，或有内容 |

---

### 5. `directory.count(path)`

统计目录下的直接子项数量（不递归）。

```lua
local n = directory.count("data")
log.info("data 下有 " .. n .. " 个子项")
```

返回：

| 结果 | 说明 |
| --- | --- |
| `number` | 直接子项数（文件 + 目录） |
| `0` | 目录不存在 |

不递归——`data/a/b/c.txt` 对 `data` 的 count 只算 `a` 一个。

---

### 6. `directory.list(path)`

列出目录下所有子项（文件和目录混合）。

```lua
local entries = directory.list("data")
for i = 1, #entries do
    log.info(entries[i])
end
```

返回：

| 结果 | 说明 |
| --- | --- |
| `table` | 子项名字数组（不含路径前缀） |
| `nil` | 目录不存在 |

示例：

```text
data/
├── cache/
├── logs/
└── items.json

directory.list("data")
→ {"cache", "logs", "items.json"}
```

只返回名字，不返回完整路径。需要完整路径用 `path.join` 拼。

---

### 7. `directory.listFiles(path)`

只列文件，不含子目录。

```lua
local files = directory.listFiles("data")
-- {"items.json"}
```

返回：`table` 或 `nil`（目录不存在）

---

### 8. `directory.listDirectories(path)`

只列子目录，不含文件。

```lua
local dirs = directory.listDirectories("data")
-- {"cache", "logs"}
```

返回：`table` 或 `nil`

---

### 9. `directory.info(path)`

获取目录的元信息。

```lua
local info = directory.info("data")
if info then
    log.info("名称: " .. info.name)
    log.info("路径: " .. info.path)
    log.info("创建: " .. info.created)
    log.info("修改: " .. info.modified)
end
```

返回：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | string | 目录名（不含父路径） |
| `path` | string | 完整绝对路径 |
| `created` | string | 创建时间（ISO 8601） |
| `modified` | string | 最后修改时间（ISO 8601） |

`nil` 如果目录不存在。

时间格式示例：`"2026-10-17T15:30:45.1234567+08:00"`

---

### 10. `directory.move(src, dst)`

移动或重命名目录。

```lua
directory.move("data/tmp", "data/archive/tmp")
directory.move("data/old_name", "data/new_name")
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `src` | string | 源目录 |
| `dst` | string | 目标路径 |

返回：

| 结果 | 说明 |
| --- | --- |
| `true` | 移动成功 |
| `false` | 源不存在 |

注意：

- `dst` 的父目录必须存在——`Directory.Move` 不会自动创建父级
- 跨盘符移动会失败——需要改用“复制 + 删除”
- `dst` 已存在会抛异常（.NET 行为）

---

### 11. `directory.copy(src, dst)`

递归复制目录。

```lua
directory.copy("data/template", "data/instance_1")
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `src` | string | 源目录 |
| `dst` | string | 目标目录 |

返回：

| 结果 | 说明 |
| --- | --- |
| `true` | 复制成功 |
| `false` | 源不存在 |

行为：

- `dst` 不存在时自动创建
- 递归复制所有文件、子目录
- 文件已存在会被覆盖

---

## 路径解析

相对路径以 mod 目录为基准：

```lua
-- 假设 mod 目录是 mods/7777/my_mod/
directory.create("data")
-- 实际创建 mods/7777/my_mod/data/

directory.create("data/cache/nested")
-- 实际创建 mods/7777/my_mod/data/cache/nested/
```

绝对路径直接用：

```lua
directory.create("D:\\server\\custom_data")
```

系统目录会被拦截：

```lua
directory.create("C:\\Windows\\System32\\evil")
-- error: directory: 禁止访问系统路径
```

> 拦截规则由 `Config.BlockedPaths` 决定（默认包含 `C:\Windows`、`C:\Program Files`、`/etc` 等）。
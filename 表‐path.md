# path 表

纯路径字符串操作。**不触碰文件系统**——只做字符串变换，不会读盘、不会写盘、不会检查文件是否存在。

**`path` 表的操作不需要 `PathGuard` 校验**——它只是字符串拼接和分解。


## 示例

```lua
local p = path.combine("data", "cache", "items.json")
log.info(p)                              -- "data\cache\items.json"（Windows）

log.info(path.extension("a.txt"))        -- ".txt"
log.info(path.baseName("a.txt"))         -- "a"
log.info(path.parent("data/a.txt"))      -- "data"
```

## 方法

### 1. `path.combine(...)`

拼接路径片段。

```lua
path.combine("data", "cache", "items.json")
-- Windows: "data\cache\items.json"
-- Linux:   "data/cache/items.json"

path.combine("D:\\server", "configs", "app.json")
-- "D:\server\configs\app.json"
```

**参数**：任意数量的 string

**返回**：`string`

**行为**：

- **自动使用平台分隔符**（Windows `\`，Linux `/`）
- **自动处理多余的分隔符**——`path.combine("data/", "/cache")` → `"data/cache"`
- **绝对路径会重置拼接**——`path.combine("a", "D:\\b")` → `"D:\b"`

**等价于 C# `Path.Combine`**。

**禁止**：

```lua
path.combine()                  -- 抛异常（至少 1 个参数）
path.combine("a", 123)          -- 抛异常（参数必须是 string）
```

---

### 2. `path.full(path)`

转为绝对路径。

```lua
path.full("data/items.json")
-- "E:\...\NekoLua\mods\7777\my_mod\data\items.json"
```

**参数**：string

**返回**：`string`

**行为**：

- **相对路径基于当前工作目录**（服务端进程的 CWD，不是 mod 目录）
- **规范化路径**——去掉 `..`、`.`、多余分隔符
- **不检查文件是否存在**

**注意**：想基于 **mod 目录**转绝对路径，用 `mod.dir` + `path.combine`：

```lua
local abs = path.combine(mod.dir, "data/items.json")
```

---

### 3. `path.normalize(path)`

规范化路径字符串（去掉 `..`、`.`、多余分隔符）。

```lua
path.normalize("data/../config/a.txt")
-- "config/a.txt"

path.normalize("a//b///c")
-- "a/b/c"（Linux）
-- "a\b\c"（Windows）
```

**参数**：string

**返回**：`string`

**行为**：

- **不解析到绝对路径**——保留相对语义
- **不检查文件是否存在**
- **保留开头的 `/` 或盘符**

**示例**：

```lua
path.normalize("/a/../b")        -- "/b"
path.normalize("a/../../b")      -- "../b"（保留前导 ..）
path.normalize("")               -- ""
```

---

### 4. `path.extension(path)`

获取扩展名（含 `.`）。

```lua
path.extension("items.json")     -- ".json"
path.extension("a.tar.gz")       -- ".gz"（只取最后一个）
path.extension("README")         -- ""
```

**参数**：string

**返回**：`string`

**空扩展名**：`""`，不是 `nil`。

---

### 5. `path.name(path)`

获取文件名（含扩展名）。

```lua
path.name("data/items.json")     -- "items.json"
path.name("a/b/c")               -- "c"
path.name("a/b/")                -- ""（末尾分隔符视为目录）
```

**参数**：string

**返回**：`string`

---

### 6. `path.baseName(path)`

获取文件名（不含扩展名）。

```lua
path.baseName("items.json")      -- "items"
path.baseName("a.tar.gz")        -- "a.tar"（只去掉最后的 .gz）
path.baseName("README")          -- "README"
```

**参数**：string

**返回**：`string`

---

### 7. `path.parent(path)`

获取父目录路径。

```lua
path.parent("data/cache/items.json")   -- "data/cache"
path.parent("data/items.json")         -- "data"
path.parent("items.json")              -- ""（无父级）
```

**参数**：string

**返回**：`string`

**无父级**：返回 `""`，不是 `nil`。

### 8. `path.root(path)`

获取路径根。

```lua
path.root("C:\\server\\data")     -- "C:\"
path.root("/usr/local/lib")       -- "/"
path.root("data/items.json")      -- ""（相对路径无根）
```

**参数**：string

**返回**：`string`

**相对路径**：返回 `""`。

---

### 9. `path.changeExtension(path, newExt)`

替换扩展名。

```lua
path.changeExtension("a.txt", ".md")    -- "a.md"
path.changeExtension("a.txt", "md")     -- "a.md"（自动补 .）
path.changeExtension("a", ".txt")       -- "a.txt"
path.changeExtension("a.txt", "")       -- "a"
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `path` | string | 原路径 |
| `newExt` | string | 新扩展名，含或不含 `.` 都行 |

**返回**：`string`

---

### 10. `path.isAbsolute(path)`

判断是否为绝对路径。

```lua
path.isAbsolute("C:\\server")     -- true
path.isAbsolute("/usr/local")     -- true
path.isAbsolute("data/items")     -- false
path.isAbsolute("../config")      -- false
```

**参数**：string

**返回**：`boolean`

**平台判断**：

- **Windows**：盘符（`C:\`）或 UNC（`\\server\share`）
- **Linux**：以 `/` 开头

**注意**：非 string 参数返回 `false`（不抛异常）。

### 11. `path.isRooted(path)`

判断是否为"根路径"（.NET `Path.IsPathRooted`）。

```lua
path.isRooted("C:\\server")       -- true
path.isRooted("/usr")             -- true
path.isRooted("\\server")         -- true
path.isRooted("data")             -- false
```

**参数**：string

**返回**：`boolean`

**与 `isAbsolute` 的区别**：

| 路径 | `isRooted` | `isAbsolute` |
|---|---|---|
| `C:\server` | true | true |
| `/usr` | true | true |
| `\server`（Windows 根相对） | true | false |
| `data` | false | false |
| `../x` | false | false |

**`isRooted` 更宽松**——包括"根相对路径"（如 `\foo` 表示当前盘的根）。

---

### 12. `path.temp()`

获取系统临时目录。

```lua
log.info(path.temp())
-- Windows: "C:\Users\xxx\AppData\Local\Temp\"
-- Linux:   "/tmp/"
```

**返回**：`string`（末尾带分隔符）

---

### 13. `path.randomFile()`

生成随机文件名（不创建文件）。

```lua
log.info(path.randomFile())      -- "x8f2k3m9.tmp"
```

**返回**：`string`（8.3 格式的随机名 + `.tmp` 后缀）

**注意**：**只生成名字，不创建文件**。需要用时：

```lua
local tmp = path.combine(path.temp(), path.randomFile())
file.write(tmp, "data")
```

---

### 14. `path.separator`

主路径分隔符（属性，不是方法）。

```lua
log.info(path.separator)         -- "\"（Windows）或 "/"（Linux）
```

---

### 15. `path.altSeparator`

备选分隔符（属性）。

```lua
log.info(path.altSeparator)      -- "/"（Windows）或 "/"（Linux）
```

**用途**：Windows 上正斜杠和反斜杠都合法，但 `DirectorySeparatorChar` 是 `\`，`AltDirectorySeparatorChar` 是 `/`。

---

## 路径解析的边界

`path` 表**不经过 `PathGuard`**——它只做字符串操作，不会碰盘。

```lua
-- ✅ 允许——只是字符串
path.combine("C:\\Windows", "System32")
-- 返回 "C:\Windows\System32"

-- ✅ 允许——只是字符串
path.full("C:\\Windows\\System32\\config\\SAM")
-- 返回 "C:\Windows\System32\config\SAM"

-- ❌ 会拦截——真要读盘
file.read("C:\\Windows\\System32\\config\\SAM")
-- error: file: 禁止访问系统路径
```

**`path` 只是"算出路径"，"用路径"才需要 `PathGuard`**——拦截点在 `file` / `directory` 层。

---

## 平台差异

### Windows

```lua
path.separator        -- "\"
path.altSeparator     -- "/"
path.isAbsolute("C:\\server")   -- true
path.isAbsolute("\\server")     -- false（根相对，不是绝对）
path.isAbsolute("/server")      -- false（但 path.isRooted 返回 true）
```

### Linux

```lua
path.separator        -- "/"
path.altSeparator     -- "/"
path.isAbsolute("/usr")         -- true
path.isAbsolute("C:\\server")   -- false
```

**服务端通常是 Windows**——但如果你在 Linux 环境跑，路径分隔符会切换。

**跨平台写法的建议**：

```lua
-- ❌ 硬编码分隔符
local p = dir .. "\\" .. name

-- ✅ 用 path.combine
local p = path.combine(dir, name)

-- ✅ 或用 /（Windows 和 Linux 都接受）
local p = dir .. "/" .. name

-- ❌ 避免用 \（Linux 上不合法）
local p = dir .. "\\" .. name
```
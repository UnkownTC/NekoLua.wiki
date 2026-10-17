# file 表

文件读写。**合并了缓冲区（buffer）能力**——文本用字符串，二进制用 buffer 对象。

**所有路径都过 `PathGuard` 校验**——相对路径以 mod 目录为基准，系统关键目录会被拦截。

## 概述

```lua
-- 文本读写
file.write("data.txt", "hello\n")
local text = file.read("data.txt")

-- 二进制读写
local buf = file.buffer()
buf:writeInt32(42)
buf:writeString("hi")
file.write("data.bin", buf)

local loaded = file.read("data.bin", "buffer")
log.info(loaded:readInt32())   -- 42
```

**一个表覆盖所有 IO**——不需要单独的 `buffer` 表。

---

## 文件系统

### 1. `file.read(path)`

读取文本文件。

```lua
local text = file.read("data/config.json")
if text then
    log.info("文件长度: " .. #text)
end
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `path` | string | 文件路径 |

**返回**：

| 结果 | 说明 |
|---|---|
| `string` | 文件内容（UTF-8 解码） |
| `nil` | 文件不存在 |

**编码**：默认按 UTF-8 读取。二进制文件请用 `file.read(path, "buffer")`。

---

### 2. `file.read(path, "buffer")`

读取二进制文件到 buffer 对象。

```lua
local buf = file.read("image.png", "buffer")
if buf then
    log.info("大小: " .. buf:length() .. " 字节")
end
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `path` | string | 文件路径 |
| 模式 | string | `"buffer"` / `"bin"` / `"binary"` |

**返回**：

| 结果 | 说明 |
|---|---|
| buffer | 二进制内容 |
| `nil` | 文件不存在 |

---

### 3. `file.write(path, content)`

写入文件（覆盖）。

```lua
-- 文本
file.write("log.txt", "hello\n")

-- 二进制
local buf = file.buffer()
buf:writeInt32(42)
file.write("data.bin", buf)
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `path` | string | 文件路径 |
| `content` | string 或 buffer | 内容 |

**行为**：

- **父目录不存在时自动创建**
- **已存在时覆盖**
- **content 是 string** → `File.WriteAllText`（UTF-8）
- **content 是 buffer** → `File.WriteAllBytes`

**返回**：`true`

---

### 4. `file.append(path, content)`

追加到文件末尾。

```lua
file.append("log.txt", "new line\n")

-- 二进制追加
local buf = file.buffer()
buf:writeString("more data")
file.append("data.bin", buf)
```

**参数**：同 `write`

**行为**：

- **父目录不存在时自动创建**
- **文件不存在时创建**
- **存在时追加到末尾**

**返回**：`true`

---

### 5. `file.exists(path)`

判断**文件**是否存在。

```lua
if file.exists("data/items.json") then
    log.info("文件存在")
end
```

**返回**：`boolean`

---

### 6. `file.delete(path)`

删除文件。

```lua
if file.delete("data/old.txt") then
    log.info("删除成功")
end
```

**返回**：

| 结果 | 说明 |
|---|---|
| `true` | 删除成功 |
| `false` | 文件不存在 |

**注意**：只删**文件**。删除目录用 `directory.delete`。

---

### 7. `file.size(path)`

获取文件大小（字节）。

```lua
local n = file.size("data.bin")
if n then
    log.info("大小: " .. n .. " 字节")
end
```

**返回**：

| 结果 | 说明 |
|---|---|
| `number` | 字节数 |
| `nil` | 文件不存在 |

---

### 8. `file.name(path)`

获取文件名（含扩展名）。

```lua
log.info(file.name("data/items.json"))   -- "items.json"
```

**返回**：`string`

---

### 9. `file.parent(path)`

获取父目录路径。

```lua
log.info(file.parent("data/items.json"))   -- "data"
```

**返回**：`string`（空字符串如果无父级）

---

### 10. `file.join(...)`

拼接路径片段（跨平台分隔符）。

```lua
local p = file.join("data", "cache", "items.json")
-- Windows: "data\\cache\\items.json"
-- Linux:   "data/cache/items.json"
```

**参数**：任意数量的 string

**返回**：`string`

**等价于 C# 的 `Path.Combine`**——自动处理分隔符。

---

## buffer 构造

### 1. `file.buffer([bytesTable])`

创建一个空 buffer 或从字节数组构造。

```lua
-- 空 buffer
local buf = file.buffer()

-- 从字节数组构造
local buf2 = file.buffer({72, 101, 108, 108, 111})   -- "Hello"
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `bytesTable` | table? | 可选，字节值数组（0-255） |

**返回**：buffer 对象

---

### 2. `file.bufferFromHex(hex)`

从十六进制字符串构造。

```lua
local buf = file.bufferFromHex("48656c6c6f")
log.info(buf:readString(5))   -- "Hello"
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `hex` | string | 十六进制字符串（长度必须为偶数） |

**返回**：buffer 对象

---

### 3. `file.bufferFromBase64(b64)`

从 Base64 字符串构造。

```lua
local buf = file.bufferFromBase64("SGVsbG8=")
log.info(buf:readString(5))   -- "Hello"
```

**参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `b64` | string | Base64 字符串 |

**返回**：buffer 对象

**非法 Base64 会抛异常**。

---

## buffer 实例方法

buffer 对象是一张带元表的 Lua 表。以下是它支持的所有方法。

### 写入方法

| 方法 | 参数 | 说明 |
|---|---|---|
| `b:writeByte(n)` | number（0-255） | 写入单字节 |
| `b:writeBytes(table)` | table | 写入字节数组 |
| `b:writeInt16(n)` | number | 写入 16 位有符号整数（大端） |
| `b:writeInt32(n)` | number | 写入 32 位有符号整数（大端） |
| `b:writeInt64(n)` | number | 写入 64 位有符号整数（大端） |
| `b:writeFloat(n)` | number | 写入 32 位浮点数（大端） |
| `b:writeDouble(n)` | number | 写入 64 位浮点数（大端） |
| `b:writeString(s)` | string | 写入 UTF-8 字符串 |

**所有写入方法追加到 buffer 末尾**，不覆盖。

### 读取方法

| 方法 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `b:readByte()` | — | number \| nil | 读单字节，读到末尾返回 nil |
| `b:readBytes(n)` | number | table | 读 n 字节，超出范围抛异常 |
| `b:readInt16()` | — | number | 读 16 位有符号整数 |
| `b:readInt32()` | — | number | 读 32 位有符号整数 |
| `b:readInt64()` | — | number | 读 64 位有符号整数 |
| `b:readFloat()` | — | number | 读 32 位浮点数 |
| `b:readDouble()` | — | number | 读 64 位浮点数 |
| `b:readString(n)` | number | string | 读 n 字节按 UTF-8 解码 |

**所有读取方法从 `position` 开始读，读完后 `position` 自动前进**。

### 转换方法

| 方法 | 返回 | 说明 |
|---|---|---|
| `b:length()` | number | buffer 的总字节数 |
| `b:hex()` | string | 十六进制字符串（小写） |
| `b:base64()` | string | Base64 字符串 |
| `b:bytes()` | table | 字节值数组 |

### 状态方法

| 方法 | 说明 |
|---|---|
| `b:clear()` | 清空内容，重置 position 为 0 |
| `b:reset()` | 只重置 position 为 0，不清空内容 |

### 属性

| 属性 | 类型 | 读写 | 说明 |
|---|---|---|---|
| `b.position` | number | 读写 | 当前读取位置（0-based） |
| `b.size` | number | 只读 | 同 `b:length()` |

---

## 路径解析

**相对路径以 mod 目录为基准**：

```lua
-- 假设 mod 目录是 mods/7777/my_mod/
file.write("data.txt", "hello")
-- 实际写到 mods/7777/my_mod/data.txt

file.write("data/cache/items.json", "{}")
-- 实际写到 mods/7777/my_mod/data/cache/items.json
-- 父目录 data/cache/ 自动创建
```

**绝对路径直接用**：

```lua
file.write("D:\\server\\custom.txt", "hello")
```

**系统目录会被拦截**：

```lua
file.read("C:\\Windows\\System32\\config\\SAM")
-- error: file: 禁止访问系统路径
```

拦截规则由 `Config.BlockedPaths` 决定。
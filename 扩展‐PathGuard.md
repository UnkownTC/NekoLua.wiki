# PathGuard

**所有会触碰文件系统的操作，都要过 PathGuard。**

它回答两个问题：

1. **这个路径应该解析成什么？**——相对路径转绝对、`.` `..` 归一化
2. **这个路径允许访问吗？**——命中黑名单直接拒绝

---

## 为什么需要它

NekoLua 的 mod 是**用户安装的脚本**，不是可信代码。如果什么都不拦，一个 mod 里写一行：

```lua
file.delete("C:\\Windows\\System32\\config\\SAM")
```

整个服务端就废了。

PathGuard 的设计目标：

| 目标 | 手段 |
| --- | --- |
| 防止 mod 越权访问系统文件 | 黑名单拦截 |
| 让 mod 的相对路径有明确基准 | 基于 mod 目录解析 |
| 防止路径逃逸（`../`） | 归一化后二次校验 |
| 让服主能定制禁区 | `BlockedPaths` 配置追加 |

**它不是完整的沙箱**——只拦"已知危险路径"，不限制 mod 访问其他位置。这是"服主自担"设计下的一部分防线。

---

## 两道防线

PathGuard 在同一个入口里做两件事：

```text
输入路径
   ↓
1. 归一化
   ↓
2. 黑名单检查
   ↓
输出绝对路径（或抛异常）
```

### 第一道：归一化

把 mod 传来的任意路径解析成**唯一的绝对路径**。

```text
"data/items.json"
   ↓ 基于 mod 目录拼接
"{mod目录}/data/items.json"
   ↓ GetFullPath 归一化
"E:\...\NekoLua\mods\7777\my_mod\data\items.json"
```

**这一步的关键是 `Path.GetFullPath`**——它会消解所有 `..`、`.`、多重分隔符，输出规范化的绝对路径。归一化之后，无论输入长什么样，黑名单比对才有意义。

带逃逸的路径同样在这里被解析：

```text
"../../../Windows/System32"
   ↓ 基于 mod 目录拼接
"{mod目录}/../../../Windows/System32"
   ↓ GetFullPath 消解 ..
"C:\Windows\System32"    ← 逃出 mod 目录
   ↓ 黑名单检查
拒绝
```

### 第二道：黑名单

归一化后的绝对路径和黑名单做**前缀匹配**。

**匹配规则**：

| 情况 | 结果 |
| --- | --- |
| 完全等于黑名单项 | 拒绝 |
| 以 `黑名单项 + 分隔符` 开头 | 拒绝 |
| 以 `黑名单项` 开头但后面不接分隔符 | 允许 |
| 完全不匹配 | 允许 |

**举例**（黑名单包含 `C:\Windows`）：

| 输入路径 | 结果 | 原因 |
| --- | --- | --- |
| `C:\Windows` | ❌ 拒绝 | 完全匹配 |
| `C:\Windows\System32` | ❌ 拒绝 | 前缀 + `\` |
| `C:\WindowsBackup` | ✅ 允许 | 不是 `C:\Windows\` 前缀 |
| `C:\Users\admin` | ✅ 允许 | 不在黑名单 |
| `/etc/passwd`（Linux） | ❌ 拒绝 | 黑名单里有 `/etc` |

**为什么不只做字符串 `StartsWith`？**

```text
"C:\WindowsBackup".StartsWith("C:\Windows")   → true   ← 会误拦
```

必须加上分隔符才算"真实前缀"，否则 `C:\WindowsBackup` 这种合法路径会被误杀。

---

## 路径来源

归一化的**起点**（相对路径基于哪）来自 mod 的目录：

```text
mods/{port}/my_mod/     ← 这是基准
mods/global/my_mod/     ← 全局 mod 也有自己的基准
```

**每个 mod 的相对路径都以自己的目录为根**——mod 之间不共享"相对"的含义。

```lua
-- my_mod 里
file.read("data.json")    -- 解析成 mods/7777/my_mod/data.json

-- other_mod 里
file.read("data.json")    -- 解析成 mods/7777/other_mod/data.json
```

同一个相对路径，不同 mod 得到不同结果——这是**目录即插件**的体现。

---

## 黑名单来源

黑名单由两部分合并：

### 内置系统路径

防止 mod 访问操作系统关键目录。默认包含：

| Windows | Linux |
| --- | --- |
| `C:\Windows` | `/etc` |
| `C:\Program Files` | `/boot` |
| `C:\Program Files (x86)` | `/sys` |
| `C:\ProgramData` | `/proc` |
| | `/root` |

**具体列表由 `Config.BlockedPaths` 决定，不硬编码**——服主可以在配置文件里看到完整内容。

### 服主自定义

**`NekoLua/config.yaml`**（注意：**YAML 格式**，不是 JSON）：

```yaml
BlockedPaths:
  - C:\Windows
  - C:\Program Files
  - C:\ProgramData
  - /etc
  - D:\SensitiveData          # 追加：D 盘机密目录
  - E:\Backups                # 追加：备份盘
```

**追加的内容会拼到内置列表后面**——不是覆盖，是合并。

**完全放开**：

```yaml
blocked_paths: []
```

清空列表 = 不拦任何路径。NekoLua 不会阻止你这么做，但风险自负。

---

## 哪些操作走 PathGuard

### 走校验的

| 操作 | 说明 |
| --- | --- |
| `file.read` / `write` / `append` / `delete` / `exists` / `size` | 文件操作 |
| `directory.create` / `delete` / `exists` / `list` / `listFiles` / `listDirectories` / `move` / `copy` | 目录操作 |
| `require` | Lua 模块加载 |

**判断标准**：操作只要涉及到读取/写入/更改任何文件或目录，都会经过走 PathGuard。

```lua
path.combine("C:\\Windows", "System32")           -- 只是字符串，允许
file.read(path.combine("C:\\Windows", "System32")) -- 真要读盘，PathGuard 拦
```

## 路径逃逸防护

除了黑名单，PathGuard 对部分操作还有**逃逸检查**——防止 mod 通过 `..` 跑出允许范围。

```text
mod 目录: E:\...\NekoLua\mods\7777\my_mod\
输入:     "../../../other_mod/secret.txt"
   ↓ 归一化
E:\...\NekoLua\mods\other_mod\secret.txt   ← 跑出了 7777 目录
```

这**不是系统路径**——黑名单可能拦不住。

**在路径解析时额外做二次校验**：

```text
归一化后的绝对路径
   ↓ 是否以 {允许的根目录} 开头？
是 → 允许
否 → 拒绝
```

**每类操作的"允许根目录"不同**：

| 操作 | 允许范围 |
| --- | --- |
| `require` | 当前 mod 目录 + `dependencies/{port}` + `dependencies/global` |
| `file` / `directory` | **不限**（只受黑名单约束） |

**只对 `require` 做目录限制**——Lua 模块加载必须隔离，否则 mod A 能 `require` 到 mod B 的私有模块，破坏封装。`file` / `directory` 不做逃逸限制是有意为之，因为 mod 可能就是需要读服务器的其他数据。

---

## 归一化的具体步骤

```text
1. 判空
   "  " 或 ""  → 抛异常

2. 判断相对/绝对
   相对 → 拼上 mod.ModDir
   绝对 → 原样使用

3. GetFullPath 归一化
   - 消解 . 和 ..
   - 统一分隔符（Windows 上是 \）
   - 去掉末尾多余分隔符

4. 黑名单前缀检查
   命中 → 抛异常 "禁止访问系统路径"
   未命中 → 返回归一化路径

5. （仅 require）目录逃逸检查
   超出允许根 → 抛异常
```

**步骤 2 是"基于 mod 目录"的核心**——相对路径的语义由这一步决定。

---

## 服主视角

### 追加黑名单

比如服主在 `D:\Backups` 放数据库备份，不想 mod 碰：

```yaml
blocked_paths:
  - C:\Windows
  - C:\ProgramData
  - /etc
  - D:\Backups
```

重启服务端生效。

### 常见拦截场景

日志出现：

```text
[my_mod] 操作失败: file: 禁止访问系统路径
```

说明 mod 想访问黑名单路径。可能情况：

| 情况 | 处理 |
| --- | --- |
| mod 代码写错了路径 | 修 mod |
| mod 确实需要访问该路径 | 从黑名单移除（谨慎） |
| mod 是恶意代码 | 删除 mod |

### 完全放开

```yaml
_blocked_paths: []
```

**只在完全信任 mod 时使用**——重启后所有 mod 可以访问任何路径，包括 `C:\Windows\System32`。

## 边界与限制

PathGuard **不是万能的**——以下情况它拦不住：

### 1. 符号链接绕过

mod 在允许目录创建指向黑名单的软链，再通过软链访问：

```lua
file.read("data/link/System32/config/SAM")
```

`GetFullPath` **不解析软链**——只把路径归一化为绝对字符串，**不检查最终指向哪里**。NekoLua 没有做 `LinkTarget` 检查，信任 mod 的前提下不需要。

### 2. `subst` 虚拟盘

管理员用 `subst X: C:\Windows` 创建虚拟盘，mod 访问 `X:\System32`——路径字符串不匹配黑名单里的 `C:\Windows`。这是管理员自己搞的事，PathGuard 管不了。

### 3. UNC 路径

`\\server\share\file` 这类网络路径**默认不拦**——除非服主手动加入黑名单。这是设计选择，因为游戏服不一定知道该拦哪个网络位置。

### 4. Windows 保留路径

`CON`、`PRN`、`NUL`、`COM1` 这类设备路径不受普通路径检查——它们根本不是文件。**不是安全风险**，但要知道 PathGuard 检查的只是"路径字符串"。

> ⚠ 这些情况只在理论上存在，如果这些情况发生了，你应该**让你的技术人员卷铺盖走人**。


## 为什么不做完整沙箱

为什么不做成"mod 只能访问自己目录"的硬限制？

因为**很多 mod 需要访问服务器级数据**：

| 需求 | 需要访问的位置 |
| --- | --- |
| 读服务器日志做分析 | `SCP Secret Laboratory/` 下的日志目录 |
| 管理共享配置 | 服务器根目录下的 `config/` |
| 处理用户上传的文件 | 指定上传目录 |

**强制限制在 mod 目录**，这些场景全废。

> ⚠ 奉劝不要盲目信任他人的代码，再强大的防御机制始终无法防住因疏忽大意造成的问题。
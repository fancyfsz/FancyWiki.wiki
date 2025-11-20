# HexDump 工具总结（HexDump Summary）

## 1. HexDump 是什么

**HexDump** 是用于以**十六进制（Hex）与 ASCII 双格式**展示二进制文件内容的工具。
它能让开发者直接查看文件的底层字节结构，常用于：

* 逆向分析
* 二进制协议排查
* 调试 Unity Addressables / AssetBundle / Catalog 文件
* 检查隐藏字段、版本号、魔数（Magic）等元数据
* 比对不同版本的二进制内容差异

HexDump 本质上并不“理解”文件格式，只是以人类可读的方式打印出文件的原始内容，帮助定位问题。

特点：

* 内容精准，不会被任何解释层影响
* 适用于几乎所有操作系统
* 输出格式统一，易阅读、易比对

---

## 3. 常见分析方法（用于排查 Catalog / 二进制文件）

以下是使用 hexdump 分析 Addressables Catalog、Unity 生成的二进制文件等时最常见的方法：

---

### **① 搜索“魔数”（Magic Number）或头部标识**

很多 Unity 资源文件都有固定格式。
例：

* `00 00 00 00 00` 开头的可能是未压缩结构
* `55 6E 69 74 79`（“Unity”）可在若干文件中出现
* Catalog 的头通常包含一堆静态字段（版本号、entry 数量等）

可用 grep 或直接观察：

```
hexdump -C catalog.bin | grep Unity
```

---

### **② 查找版本号或格式号（Format Version）**

Unity Addressables Catalog 常包含类似：

* `01 00 00 00`
* `02 00 00 00`
* `10 00 00 00`

这些整数往往是版本号（int32）。
如果你知道旧 catalog 的版本号，可以直接对比字节差异。

---

### **③ 对比两个文件的差异（Diff）**

在排查“为什么 provider count 异常”、“为什么 entries 不一致”等错误时非常有用：

```
diff <(hexdump -C old.bin) <(hexdump -C new.bin)
```

你能看到改变的字节区间，从而定位：

* 是否 Unity 升级了 Addressables 版本
* 是否 catalog 内容结构变了
* 是否被意外写入了多余字段

---

### **④ 定位某字段的偏移（Offset）**

用于验证 “到底是不是读错 offset 了”。

例如你怀疑 entries 数量应在 offset 0x20：

```
hexdump -C catalog.bin | sed -n '1,20p'
```

直接看十六进制字节是否合理。

---

### **⑤ 从 Hex 恢复可读字符串**

Catalog 中常包含 provider 名、地址、路径等 UTF-8 字符串。

例如搜索文本：

```
hexdump -C catalog.bin | grep "provider"
```

---

### **⑥ 验证文件是否截断（Truncation）**

如果 provider count 十几万、却文件大小小于 1MB，明显不合理。

用：

```
wc -c catalog.bin
```

结合 hexdump 可判断文件是否损坏、结构是否对不上。

---

### **⑦ 确认数据是否对齐（Alignment）**

Unity 常按 4 字节对齐。
如果 hexdump 输出中某些值不是 4 的倍数边界，通常意味着结构解析错了（例如多读/少读）。

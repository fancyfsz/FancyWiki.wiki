在Shell中，数字1代表标准输出（stdout）数字2代表标准错误输出（stderr）<br>
因此使用`2>/dev/null`可以把标准错误输出（stderr）重定向到/dev/null设备，/dev/null是一个特殊设备文件，将所有写入它的数据都丢弃，而不进行显示或存储。

代码行数统计，以统计c#为例：
```
find path/to/project -name '*.cs' -exec grep -v '^\s*$\|^\s*//' {} \; | grep -v '^\s*$' | wc -l
```
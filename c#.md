c# 8.0 features
* using
> 在 C# 8.0 中，使用 `using` 可以更方便地声明和使用 `IDisposable` 类型的对象。

传统上，在使用 `IDisposable` 的对象时，需要手动在代码的适当位置调用 `Dispose` 方法来释放资源。例如：

```
var stream = new FileStream("file.txt", FileMode.Open);
try {
    // use stream...
}
finally {
    stream.Dispose();
}
```

使用 C# 8.0 中的 `using` 特性，可以将上述代码简化为：

```
using var stream = new FileStream("file.txt", FileMode.Open);
// use stream...
```

这样，在 `using` 块结束时，编译器会自动调用 `stream.Dispose()` 方法来释放资源。这个特性在使用 `IDisposable` 对象时，可以让代码更简洁、更易读、更安全。
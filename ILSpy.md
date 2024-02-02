Mac下安装方式：

命令行执行
```
brew install --cask ilspy
```

之后即可在Application下出现`ILSpy`的应用

如果打开应用报错`"ILSpy"已损坏，无法打开。 你应该将它移到废纸篓。`

再命令行执行如下命令即可

```
xattr -rd com.apple.quarantine /Applications/ILSpy.app
```


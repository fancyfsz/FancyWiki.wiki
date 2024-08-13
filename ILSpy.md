Mac下安装方式：

命令行执行
```
brew install --cask ilspy
```

之后即可在Application下出现`ILSpy`的应用

如果打开应用报错`"ILSpy"已损坏，无法打开。 你应该将它移到废纸篓。`

执行以下命令即可解决：

```
xattr -rd com.apple.quarantine /Applications/ILSpy.app
```

使用

以反编译DLL为例![ILSpyWindow](./pic/ILSpyWindow.png)

1. 打开ILSpy

2. 打开对应的DLL

3. 选中DLL右键点击`Save Code`（反编译的结果将存放在你选择的文件夹中）

   > 注意有个语言的选择，选C#即可，其备注也能知道含义，Select language to decompile to，即选择反编译结果的语言。

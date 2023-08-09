从Unity导出一个带OBB的Android Studio工程：
* Checking prerequisites
* Detect java Development Kit
* Detecting Android SDK
* Detect Android NDK
* Trying to find a suitable Android device
* Creating staging area
* Generating Build Id
* Preparing Unity Resources
* Managed Stripping
* Splitting assets
* Processing OBB assets
* Preparing Unity libraries
* Processing resources
* Preparing APK resources
* Processing plugins
* Processing Android libraries
* Creating Android manifest
* Compiling resources
* IL2CPP
* Build native Unity binary
* Zipping symbols 
* Performance Reporting Symbol Upload
* Preparing streaming assets
* AAPT: Compiling all assets into one archive
* Exporting project

遇到的问题：
```
Error: Failed to create the apk
Error: Failed to read zip file 'xxx/rawobb.ap_'.
```
原因：导出的OBB超过2G的限制了。参考文档：https://developer.android.com/google/play/expansion-files?hl=zh-cn

`Application.isBatchMode` <br>
如果从命令行以 `-batchmode` 标志启动了 Unity，则返回 true <br>
在 Unity 中，命令行标志（Command Line Flags）是用来在启动 Unity 编辑器时传递参数的选项。其中，-batchmode 是一个命令行标志，用于在没有图形界面的情况下启动 Unity 编辑器。这意味着 Unity 会在命令行模式下运行，不会显示图形用户界面（GUI）。

使用 `-batchmode` 标志启动 Unity 通常用于自动化任务、持续集成和批处理处理。例如，你可以通过命令行调用 Unity 来执行构建、导出资源、运行测试等操作，而无需手动打开 Unity 编辑器界面。
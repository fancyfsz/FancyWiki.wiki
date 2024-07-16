Android Version与API level对应关系<br>
https://source.android.com/docs/setup/reference/build-numbers

NDK<br>
https://developer.android.com/ndk/downloads<br>
https://github.com/android/ndk/wiki/Unsupported-Downloads

PlatformTools<br>
https://developer.android.com/studio/releases/platform-tools
> Android SDK Platform-Tools 是 Android SDK 的一个组件。它包含与 Android 平台进行交互的工具，主要是 [adb](https://developer.android.com/studio/command-line/adb?hl=zh-cn) 和 [fastboot](https://android.googlesource.com/platform/system/core/+/master/fastboot/#fastboot)。如果您想直接从命令行使用 adb 并且未安装 Studio，此项下载非常有用。（如果您安装了 Studio，建议您仅使用 Studio 安装的副本，因为 Studio 会自动对其进行更新。）

JDK<br>
https://www.oracle.com/hk/java/technologies/downloads/<br>
https://www.oracle.com/hk/java/technologies/downloads/archive/
> 使用`/usr/libexec/java_home -V`查看当前系统可用的 JDK 版本和路径;当前生效的 JDK 版本会以 "选中"（选定）标记显示。打开终端的配置文件（例如，.bash_profile 或 .zshrc）。查看当前使用的终端，使用`echo $SHELL`。在配置文件中添加或修改 JAVA_HOME 环境变量，并将其值设置为你复制的 JDK 完整路径。比如export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_302.jdk/Contents/Home

GRADLE<br>
https://gradle.org/releases/

Android文件传输<br>
Mac连接Android真机，提示"此电脑不能读取您插入的磁盘" <br>
解决：安装一个[Android File Transfer](https://dl.google.com/dl/androidjumper/mtp/current/AndroidFileTransfer.dmg)
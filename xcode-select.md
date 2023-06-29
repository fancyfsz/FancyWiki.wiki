1.xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance

xcode-select的路径指引不对。<br>
可用`xcode-select --print-path` 查看当前路径。<br>

修改路径 `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` <br>

参考链接: https://stackoverflow.com/questions/17980759/xcode-select-active-developer-directory-error

2.为了节省磁盘空间，打包机卸载了Xcode.app，在用Python脚本上传Google包的时候报错:<br>
xcrun: error: active developer path ("/Applications/Xcode.app/Contents/Developer") does not exist <br>
命令行工具存在的情况下，解决方案：`sudo xcode-select --reset`将路径重置到`/Library/Developer/CommandLineTools`<br>
不存在的情况，`xcode-select --install`安装一下。

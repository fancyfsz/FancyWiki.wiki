xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance

xcode-select的路径指引不对。<br>
可用`xcode-select --print-path` 查看当前路径。<br>

修改路径 `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` <br>

参考链接: https://stackoverflow.com/questions/17980759/xcode-select-active-developer-directory-error
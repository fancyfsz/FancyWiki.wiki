Xcode all release versions can be obtained from the following address: <br> https://xcodereleases.com/

Xcode iOS device support files can be obtained from the following GitHub repository: <br>https://github.com/iGhibli/iOS-DeviceSupport<br>
https://github.com/filsv/iOSDeviceSupport [更新得更及时]<br>

DeviceSupport Path:<br>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/DeviceSupport<br>

Provisioning Profile Path:<br> ~/Library/MobileDevice/Provisioning Profiles/

Example of viewing the content of a .mobileprovision file:<br>
security cms -D -i example.mobileprovision |  grep -A40 "Entitlements" <br>
grep UUID -A1 -a example.mobileprovision

SwiftFormat 参考链接：https://juejin.cn/post/7019111525759582215
```
1. brew install swiftformat
2. brew install --cask swiftformat-for-xcode
3. open SwiftFormat For Xcode.app
```

XCFormat 参考链接：https://juejin.cn/post/6844904068733894670<br>
`Xcode -> Xcode Extensions` find XCFormat then install it.

clang-format 参考链接：https://www.515code.com/posts/yp0k4y6g/
```shell
# 安装clang-format
brew install clang-format
# 查看安装的版本
clang-format --version
# 查看安装位置
whereis clang-format
```

clang-format的配置 <br>

打开 `Automator.app `(自动操作应用) <br>

选择`快速操作` <br>

再选择 `资源库 - 运行Shell脚本` <br>

选择位于 `Xcode`，务必勾选 `用输出内容替换所选文本`

填写脚本内容为 <br>

```shell
export PATH=/opt/homebrew/bin:$PATH
clang-format
```

保存名字为`xcode_format`，点击右上角的运行。<br>

然后配置 `.clang-format` 文件 <br>

```shell
touch ~/.clang-format
```

具体内容参考 https://clang.llvm.org/docs/ClangFormatStyleOptions.html <br>

使用：Xcode选中代码 `右键 -> Services -> xcode_format` <br>



Invalid code signature problem<br>
Settings -> General -> Device Management and "trust" yourself as developer.<br>

Missing package product<br>
Reopen your Xcode, then `File -> Packages -> Reset Package Caches`<br>
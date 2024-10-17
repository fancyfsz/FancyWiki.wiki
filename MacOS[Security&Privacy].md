解决MacOs 无法打开xxx ，因为无法验证开发者的问题

After upgrading the macOS system, the option to allow downloading apps from any source in the Security & Privacy pane of System Preferences is missing. You can resolve this issue by running the following command in the command line: <br> 
```
sudo spctl --master-disable
```

将隐藏的文件夹显示出来(执行以下命令后重启Finder即可)：
```
defaults write com.apple.finder AppleShowAllFiles -bool true
```

重启Finder可以使用命令行
```
killall Finder
```

启动台不见了怎么办 <br>
从Finder的应用程序里面找到`启动台`长按将其拖动到程序坞即可
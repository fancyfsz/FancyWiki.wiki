解决MacOs 无法打开xxx ，因为无法验证开发者的问题

After upgrading the macOS system, the option to allow downloading apps from any source in the Security & Privacy pane of System Preferences is missing. You can resolve this issue by running the following command in the command line: <br> 
```
sudo spctl --master-disable
```
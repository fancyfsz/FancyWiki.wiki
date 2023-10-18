Issue: <br>
<b>INSTALL_FAILED_ALREADY_EXISTS</b>

Solution: <br>
Add `-r` paramter, just like below <br>
<b>adb install -r</b>

[用<b>logcat</b>查看日志](https://developer.android.com/studio/debug/logcat?hl=zh-cn)
> 一个比较实用的技巧是过滤掉不想看的日志，使用语法 `-tag:` 即可
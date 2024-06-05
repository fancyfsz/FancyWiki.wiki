应用在中国市场的market store（比如华为、小米商城等）进行审核时，通常会检测：用户在同意Privacy（隐私协议）前不能收集用户信息。如果有违反的情况，则一律拒审。
对于Unity开发的应用来说，通常会收到如下的一个被拒堆栈信息：
```
at android.provider.Settings$Secure.getStringForUser(Settings.java:5282)
at android.provider.Settings$Secure.getString(Settings.java:5275)
at com.unity3d.player.UnityPlayer.nativeRender(null:-2)
at com.unity3d.player.UnityPlayer.c(null:0)
at com.unity3d.player.UnityPlayer$e$1.handleMessage(null:95)
at android.os.Handler.dispatchMessage(Handler.java:103)
at android.os.Looper.loop(Looper.java:214)
at com.unity3d.player.UnityPlayer$e.run(null:20)
```
代表着在用户未授权前就收集了android id信息。
开发者可以排查以下几个方面：

1.主动的代码调用

比如java层的
```
Settings.Secure.getString(
                activity.getApplicationContext().getContentResolver(),
                Settings.Secure.ANDROID_ID);
```
比如c#层的
```
SystemInfo.deviceUniqueIdentifier
```

2.接入的第三方SDK、插件等，比如Bugly的初始化最好放在接受隐私协议之后。

3.Unity Analytics的配置，对应配置文件`UnityConnectSetttings.asset`

需要把里面所有m_Enabled: 1 都改为 m_Enabled: 0

子开关里面任一为m_Enabled: 1 都会导致总开关在打包时自动变成m_Enabled: 1，因此要特别注意

作为开发者，肯定不能依赖于每次修改完直接送审去检测是否还有问题，因此搭建一个自检环境是很有必要的事情。

以下已`Windows系统+MuMu模拟器`为开发环境为例，详解如何搭建自检环境
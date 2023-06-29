* AIHelp
* AppsFlyer
* Bugly
* Facebook
* Firebase
* Google/AppStore
* <a href="https://developers.google.cn/admob/unity/quick-start?hl=zh-cn">Unity Ads</a>

> Google 移动广告 SDK 有时会在与 Unity 主线程不同的线程上引发事件。在与从 Google 移动广告 SDK 分派的事件中的 Unity 对象互动时，这可能会导致问题。如需解决此问题，您可能需要添加代码，以将移动广告 SDK 事件与 Unity 主线程同步。如果您希望移动广告 SDK 为您处理此线程问题，请将 MobileAds.RaiseAdEventsOnUnityMainThread 设置为 true。这会强制移动广告 SDK 引发 Unity 主线程上的所有事件和回调。
```c#
// 在 Unity 主线程上引发广告事件
using GoogleMobileAds.Api;
public class GoogleMobileAdsDemoScript : MonoBehaviour
{
    public void Start()
    {
        // When true all events raised by GoogleMobileAds will be raised
        // on the Unity main thread. The default value is false.
        MobileAds.RaiseAdEventsOnUnityMainThread = true;
    }
}
```

> 可见如果不设置RaiseAdEventsOnUnityMainThread为true，它的默认值则是false，就不能保证事件是在Unity的主线程进行处理的。因此就可能遇到以下的报错：other thread is trapped; signum = 11和Application uncaught exception in thread "main"从而造成应用崩溃。
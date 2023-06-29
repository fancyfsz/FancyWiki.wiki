* AIHelp
* AppsFlyer
* Bugly
* Facebook
* Firebase
* Google/AppStore
* <a href="https://developers.google.cn/admob/unity/quick-start?hl=zh-cn">Unity Ads</a>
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
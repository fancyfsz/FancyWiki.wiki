从Unity导出一个带OBB的Android Studio工程：
* Checking prerequisites
* Detect java Development Kit
* Detecting Android SDK
* Detect Android NDK
* Trying to find a suitable Android device
* Creating staging area
* Generating Build Id
* Preparing Unity Resources
* Managed Stripping
* Splitting assets
* Processing OBB assets
* Preparing Unity libraries
* Processing resources
* Preparing APK resources
* Processing plugins
* Processing Android libraries
* Creating Android manifest
* Compiling resources
* IL2CPP
* Build native Unity binary
* Zipping symbols 
* Performance Reporting Symbol Upload
* Preparing streaming assets
* AAPT: Compiling all assets into one archive
* Exporting project

遇到的问题：
```
Error: Failed to create the apk
Error: Failed to read zip file 'xxx/rawobb.ap_'.
```
原因：导出的OBB超过2G的限制了。参考文档：https://developer.android.com/google/play/expansion-files?hl=zh-cn
SpringBoard	Applications did fail to install: (
    "<LSApplicationProxy: 0x2837e24c0> yourAppBundleId file:///private/var/containers/Bundle/Application/963D2CC2-58FF-40F7-A27A-1C45CF70CF41/yourAppName.app/ <yourAppBundleId <placeholder >:1>"
) (appInfos: (null))

streaming_zip_conduit	Failed to install application at <private> : Error Domain=IXUserPresentableErrorDomain Code=14 UserInfo={NSLocalizedDescription=<private>, NSLocalizedFailureReason=<private>, NSLocalizedRecoverySuggestion=<private>, NSUnderlyingError=0xae0b176d0 {Error Domain=MIInstallerErrorDomain Code=13 UserInfo={LibMISErrorNumber=-402620395, LegacyErrorString=<private>, SourceFileLine=78, FunctionName=<private>, NSLocalizedDescription=<private>}}}

mobile_installation_proxy	No active persona/ system persona detected for system persona app

原因：设备的udid未在苹果后台的设备列表中添加，因此也不在provisioning profile文件里面。
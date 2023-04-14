Xcode all release versions can be obtained from the following address: <br> https://xcodereleases.com/

Xcode iOS device support files can be obtained from the following GitHub repository: <br>https://github.com/iGhibli/iOS-DeviceSupport

Provisioning Profile Path:<br> ~/Library/MobileDevice/Provisioning Profiles/

Example of viewing the content of a .mobileprovision file:<br>
security cms -D -i example.mobileprovision |  grep -A40 "Entitlements" <br>
grep UUID -A1 -a example.mobileprovision
Warning:<br> The CFBundleVersion of an app extension must match that of its containing parent app

Solution:<br>
`agvtool new-version -all "$your-new-version-number"`

`agvtool new-marketing-version "$your-new-marketing-version-number"`

`sed -i '' "s/MARKETING_VERSION = [^;]*;/MARKETING_VERSION = $your-new-marketing-version-number;/g" "$your-pbxproj-path"`

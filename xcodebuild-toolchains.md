## start archive
`xcodebuild -project "$your-xcodeproj-path" -scheme "$your-main-scheme-name" -configuration "$MODE" clean archive -archivePath "$your-archive-destination-path" -destination generic/platform=iOS`

## start export
`xcodebuild -exportArchive -exportOptionsPlist "$your-options-plist-path" -archivePath "$your-archive-destination-path" -exportPath "your-export-path"`
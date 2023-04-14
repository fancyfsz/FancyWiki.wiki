Issue:<br>
Players with iOS system version 12 and below experience crashes when trying to enter the game.

Log:<br>
dyld: Library not loaded: /System/Library/Frameworks/SwiftUI.framework/SwiftUI
 Referenced from: /var/containers/Bundle/Application/69A4256B-876F-4923-8247-68F291A8F3CB/appstore.app/appstore
 Reason: image not found
Message from debugger: Terminated due to signal 6

Fix:<br>
Reference link: <br>
https://developer.apple.com/forums/thread/126506

Solution:
1. In the Xcode Project navigator, select your project file (blue Xcode icon, topmost in the tree).
2. In the editor that opens, ensure your app target is selected (or whichever target you're using SwiftUI from).
3. Select the “Build Phases” tab.
4. Pop open the “Link Binary With Libraries” section.
5. Click the + button under the list that appears.
6. Type “SwiftUI” into the search field of the popup sheet, select “SwiftUI.framework,” and click “Add.”
7. On the new row in the table, click the “Required” popup button in the last column.
8. Change the value to “Optional.”

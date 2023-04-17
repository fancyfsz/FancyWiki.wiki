Issue:<br>
When I use ssh to remote login machine, enter some directories, execute ls, but it tips ls . operation is not permitted.
If I just execute these commands on that machine locally, everything seems all good.

Solution:<br>
Open System Preferences > Security & Privacy > Privacy > Full Disk Access<br>
Select the checkbox next to Terminal and iTerm<br>
Then I noticed here exists an item named sshd-keygen-wrapper. After Googling it, I know that in macOS, sshd-keygen-wrapper is activated when you connect your Mac remotely.<br>
So the final solution is unchecking sshd-keygen-wrapper. Happy!!! All annoying stuffs disappeared as expected.
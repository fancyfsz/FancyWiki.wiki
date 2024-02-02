git查看一个commit属于哪一个分支 <br>
`git branch -r --contains COMMIT_ID` (COMMIT_ID替换成你要查询的提交sha即可)

> 来自ChatGPT的小帖士：git branch --contains <commit-SHA> 命令默认检查的是本地分支。如果 commit 不在任何本地分支上，该命令不会返回结果。<br>
如果你想要查看远程分支是否包含该 commit，可以使用 git branch -r --contains <commit-SHA>。这样会查看远程跟踪分支。<br>
如果你想要查看所有分支（包括本地和远程），可以使用 git branch -a --contains <commit-SHA>。<br>

划重点：`-a`参数代表all查所有分支，`-r`参数代表remote查远程分支，而不带参数的话默认只检查本地分支哦～


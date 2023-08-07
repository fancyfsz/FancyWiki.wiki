`git cherry-pick SHA`<br>

> 当遴选一条修改到分支的时候，可能会发生冲突，这个时候需要手动解决冲突并进行git add操作，再执行 `git cherry-pick --continue` <br>
如果没有对冲突文件进行妥善处理而是直接丢弃修改的话，则使用`git pull`拉取该分支的话会报以下的错误: <br>
You have not concluded your cherry-pick (CHERRY_PICK_HEAD exists).Please, commit your changes <br>
那我们就可以使用以下命令放弃git cherry-pick的变更: <br>
`git cherry-pick --abort`<br>
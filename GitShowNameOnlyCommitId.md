由于改了资源的导入脚本，reimport all之后有很多meta文件发生了变化需要提交到git。<br>
因此发生了一次很多文件都被修改了的提交，如果我们想快速知道这次提交涉及到了多少文件，就可以使用 <br>
`git show --name-only <commit-hash> > result.txt | wc -l` 有个粗略的了解
> 这里的commit-hash替换成提交的sha, 有哪些文件被修改查看重定向的result.txt的内容。
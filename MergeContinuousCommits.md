`git checkout your-branch-name`<br>
`git rebase -i <commit-hash>` 
commit-hash here is the previous commit of those commits you wanna merge.<br>

then git will open vim and show something as below:

```
pick <commit1-hash> <commit1-message>
pick <commit2-hash> <commit2-message>
pick <commit3-hash> <commit3-message>
```

Modify file just like this
```
pick <commit1-hash> <commit1-message>
squash <commit2-hash> <commit2-message>
squash <commit3-hash> <commit3-message>
```
or

```
pick <commit1-hash> <commit1-message>
fixup <commit2-hash> <commit2-message>
fixup <commit3-hash> <commit3-message>
```
You can also use `s` stands for `squash` or `f` stands for `fixup`.<br>
You can also modify commit message. Write and Save.

Last step, you need use `git push` to push those modifications to remote.

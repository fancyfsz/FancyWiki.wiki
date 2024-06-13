按提交次数统计一下大家对项目的贡献度
```
git log --pretty='%aN' | sort | uniq -c | sort -k1 -n -r
```
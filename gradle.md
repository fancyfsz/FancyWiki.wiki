gradle各版本下载地址 <br>
https://gradle.org/releases/

gradle常用操作 <br>

生成gradlew文件

```shell
gradle wrapper
```



gradle打包可能会遇到的问题列表 <br>
1.[It is currently in use by another Gradle instance](https://stackoverflow.com/questions/21523508/it-is-currently-in-use-by-another-gradle-instance)

被lock的情况，删掉lock文件即可
```shell
find ~/.gradle -type f -name "*.lock" -delete
```
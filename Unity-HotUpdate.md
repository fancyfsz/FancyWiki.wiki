<a href="https://github.com/Tencent/InjectFix/tree/master">InjectFix</a>
1. 编译
* Window下打开源码包的Source\VSProj\build_for_unity.bat，UNITY_HOME变量的值修改为指向本机unity安装目录
运行`build_for_unity.bat` <br>(如何修改:通过文本编辑器打开这个bat文件，修改其第一行代码为@set UNITY_HOME=C:\Program Files\Unity 2021.3.13f1，也就是你的UNITY的安装目录即可)<br>
如果Plugins文件夹下出现了IFix.Core.dll就说明是成功了，否则只有一个IFix.Core.dll.meta文件在那。
2. 复制
* IFixToolKit拷贝到Unity项目的Assets同级目录
* Assets/IFix，Assets/Plugins拷贝到Unity项目的Assets下
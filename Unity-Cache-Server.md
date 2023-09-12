这里是指老的cache server, 仅仅适用于使用Assets Import Pipeline v1的Unity使用。现在官方主推的是`accelerator`, 后者在unity的下载界面即可下载，本文不做讨论。<br>
[github](https://github.com/Unity-Technologies/unity-cache-server/blob/34acb75e46d4139f4f7104b2e995e4aff39a6ae8/README.md#install-from-npm-registry)
- 这里使用nodejs的方式进行安装, 首先安装符合版本的node, 安装完毕后可以用 `node -v`和 `npm -v`来检测版本。
- 再执行命令`npm install -g unity-cache-server`即可全局安装unity cache server, 同样可以用`unity-cache-server -V`来检测版本。
- [自定义配置](https://john.js.org/2020/06/04/Old-Unity-CacheServer-build-and-use/) -> 这里需要注意的是配置里面的.cache_fs的路径一定要真实存在，没有的话记得mkdir一个创建出来。
- 最后执行 `unity-cache-server`即启动了服务。

检查是否成功：<br>
`Unity Editor -> Preference -> Cache Server`, 因为我们是搭建在专门的机器上的，因此`Cache Server Mode`选择`Remote`, `IP Address`填写对应的IP和Port，然后敲一下回车。点一下`Check Connection`, 如果没有问题则可以看见Connection successful，否则会显示Connection failed。

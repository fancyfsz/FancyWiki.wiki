如果通过Homebrew来安装cocoapods，有以下两种方式<br>
参考链接如下:<br>
https://formulae.brew.sh/formula/cocoapods<br>
https://formulae.brew.sh/cask/cocoapods

直观的区别是通过 `brew install --cask cocoapods`，会生成一个CocoaPods.app并被添加到了我们的应用程序。目前的版本是`1.5.2`。<br>
而通过 `brew install cocoapods`, 则不会生成对应的应用程序。目前的版本是`1.12.1`。<br>
无论通过它们哪种方式安装，都会生成软链，位于`/opt/homebrew/bin/pod`(通过执行`which pod`可得知), 举个例子我们右键查看`/opt/homebrew/bin/pod`的原项目位置，如果我们是通过公式安装即`brew install cocoapods`的方式，会发现pod的实际位置是`/opt/homebrew/Cellar/cocoapods/1.12.1/bin/pod`。<br>

卸载也很简单，如果是cask安装的，则执行`brew uninstall --cask cocoapods`，反之，通过formula安装的，执行`brew uninstall cocoapods`。

想要查看实际生效的pod版本，执行`pod --version`

# 在安卓设备上使用 Chrome 远程调试功能

[Google 中国开发者 | Google Developers](https://developers.google.cn/)

[chrome devtools document](https://developer.chrome.com/devtools/index)

[goole developers web tools document](https://developers.google.com/web/tools/setup/)

网页内容在移动设备上的体验可能和电脑上完全不同。Chrome DevTools 提供了远程调试功能，这让你可以在安卓设备上实时调试开发的内容。

![remote-debug-banner](./images/chrome/947566-7da7d04a9847a38a.png)

安卓远程调试支持：

+  在浏览器选项卡中调试网站。

+  在原生安卓应用中调试网页内容。

+  将屏幕从你的安卓设备上投影到你的开发机器上。

+  使用端口转发和虚拟主机映射来让安卓设备访问开发使用的服务器。

要开始远程调试，你需要：

+  安装 Chrome 32 或者之后的版本。

+  连接安卓设备用的 USB 线缆。

+  对于通过浏览器调试：安卓 4.0 以上并且安装了 [Chrome for Android](https://play.google.com/store/apps/details?id=com.android.chrome&hl=en)。

+  对于通过应用调试：安卓 4.4 以上并且应用包括[可用于调试的WenView 组件](https://developer.chrome.com/devtools/docs/remote-debugging#debugging-webviews)。

>提示：远程调试需要你电脑端的 Chrome 版本要高于安卓端的版本。想更好地使用此功能，请使用电脑端的 Chrome Canary（Mac/Windows） 或者 Dev channel发行版（Linux）。
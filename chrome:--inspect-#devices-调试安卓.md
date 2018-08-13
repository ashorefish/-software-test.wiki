chrome://inspect/#devices

查看Chome浏览器的DNS缓存

在地址栏中输入: chrome://dns，就可以查看Chome的DNS缓存了。

清空电脑的DNS缓存

按"Win+R"系统热键打开"运行"窗口，输入"ipconfig /flushdns"命令后按回车，就可以清空电脑的DNS缓存。

清除Chrome浏览器的DNS缓存

在地址栏中输入: chrome://net-internals/#dns，然后点"Clear host cache"按钮。


清除套接字缓存

在地址栏中输入: chrome://net-internals/#sockets，然后点"Clear idle sockets"按钮和"Flush socket pools"按钮。


清除浏览缓存

有时候还需要清除浏览缓存。在地址栏中输入: chrome://settings/clearBrowserData，选择"浏览记录"和"缓存的图片和文件"两项内容，点"清除浏览缓存"按钮。


开启新的隐身窗口

开启新的隐身窗口后，新的DNS映射就会立即生效。


强制刷新页面，也会更新DNS。参考下面经验"Chrome浏览器如何强制刷新页面(不使用缓存)？"，强制刷新页面。

网页可能暂时无法连接，或者它已永久性地移动到了新网址

错误代码:ERR_FAILED

按下Win+R，打开运行对话框，输入"cmd"，回车打开命令行程序，确认命令行程序运行在管理员模式(标题中有"管理员"字样)。在命令行程序中输入netsh winsock reset，然后重启电脑。
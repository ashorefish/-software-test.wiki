使用chrome remote debug时打开inspect时出现一片空白
chrome-devtools 
chrome://inspect/#devices
能够在pc chrome调试 Android wechat 的页面

条件：
1，能够访问google.com
2，手机开启usb调试模式
3，允许电脑访问手机

否则chrome://inspect/#devices出现空白页
但是，chrome://inspect/#devices出现空白页的情况不止上面的原因
可以试一下chrome://appcache-internals/#清除一下这里的缓存，基本解决
配置hosts
74.125.25.141 chrome-devtools-frontend.appspot.com
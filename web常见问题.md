- 1 	web访问不支持http访问吗？

chrome不支持，我们也没办法。
- 2 	支持什么浏览器？

目前支持chrome最新版，请升级chrome.
- 3 	demo打不开摄像头？

https://webrtc.github.io/samples/src/content/getusermedia/gum/  访问这个看看是不是正常。

- 4  现在有安卓端和web端一对一语音通话的例子吗,web端好像只能视频通话

没有,但是改一下代码很好实现，createStream的时候，传入一个参数，{ "video": false, "audio": { deviceId: { ideal: ["default"] } } }
- 5	本地开发必须部署web服务器吗？
 
不用，可以直接拖到浏览器里面就行。

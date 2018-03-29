
## 网易云音乐是一款专注于发现与分享的音乐产品...（官网摘的）

## 干正事：
网易云音乐有些曲目听是可以的，但是下载需要VIP，不出意外，是可以拿到试听地址添加到下载地址上的。

### 下载歌曲：
数据模型：downloadUrlInfo、playUrlInfo；
我们悄悄的把downloadUrlInfo 换成 playUrlInfo
当然还要处理一些BOOL值，例如：canDownloadMusic之类。

### 去除广告...
NMAppDelegate里面有一些初始化广告的动作... 

### 检测版本...
也是在NMAppDelegate里面，如果懂汉语拼音很容易猜出来

网易云有包名检测，不正确的包名会登录不了

还有其他的，我忘记了

附上可以直接运行的工程：https://github.com/sunweiliang/NeteaseMusicCrack/wiki

## 最后，希望大家可以多多支持网易云。



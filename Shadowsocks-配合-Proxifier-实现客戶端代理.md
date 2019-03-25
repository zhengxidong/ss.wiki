# Shadowsocks 配合 Proxifier 实现客戶端代理

## 什么是 Proxifier

Proxifier 是一款功能非常強大的 socks5 客戶端，可以让不支持通过代理服务器工作的网络程序能通过 HTTPS 或 SOCKS 代理或代理连。支持64位系統，支持 XP，Vista，Win7，macOS, 支持 socks4，socks5，http 代理协议，支持 TCP，UDP 协议，可以指定端口，指定 IP，指定域名,指定程序等运行模式，兼容性非常好，和 SOCKSCAP 属于同类软件，不過 SOCKSCAP 已经很久沒更新了，不支持64位系統。有许多网络应用程序不支持通过代理服务器工作，Proxifier 解決了這些问题和所有限制，让您有机会不受任何限制使用你喜爱的软件。此外，它让你获得了額外的网络安全控制，创建代理隧道，並添加使用更多网络功能的权力。

## 使用方法

### Proxifier 下載

官网下载地址：[点击这里](http://www.proxifier.com/download.htm)

#### Windows 版本

软件分为 Standard Edition 和 Portable Edition 版本，请自行购买注册码

#### macOS 版本

请自行购买注册码

若系统为 10.11，请下载[Beta版 ](https://www.proxifier.com/distr/ProxifierMacBeta.zip)

若 Yosemite 下 Proxifier 不能运行，打开 终端 应用，運行下面的命令然後重啟

```
sudo nvram boot-args="kext-dev-mode=1"
```

#### 詳細使用方法：

因為 Windows 和 macOS 的使用方式是一樣的，這裡就只演示 macOS 下的使用方法

首先點擊 `proxies` > `add`

在其中填寫 `socks5` 的代理地址 `127.0.0.1:1080` 請確保與圖中一致

![](https://ooo.0o0.ooo/2015/11/30/565c75c39e2fa.jpg)
![](https://ooo.0o0.ooo/2015/11/30/565c78968c9e6.jpg)

接下來填寫代理規則

![](https://ooo.0o0.ooo/2015/11/30/565c75ed71e81.jpg)

中最重要的就是請將 Shadowsocks 客戶端設置為全局模式

如圖，點擊*+* 添加 APP，再在 `Action` 中選擇 `Direct`

![](https://ooo.0o0.ooo/2015/11/30/565c768b83f1d.jpg)

此時就可以添加其他 APP 了，比如讓 Steam 和 CS:GO 走 Shadowsocks 以降低延遲，那麼如圖：

![](https://ooo.0o0.ooo/2015/11/30/565c75451538a.jpg)

確保選擇的是走 `socks5` 就可以了

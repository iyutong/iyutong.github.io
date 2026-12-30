---
time_warning: false
medium_zoom: false
outline:
  - 1
  - 3
title: 思绪思维导图VIP破解
description: 从刷新会员状态时的网络请求入手，解包 Electron 桌面客户端，记录我分析思绪思维导图 VIP 判断逻辑的过程。
tags:
  - 教程
  - 思维导图
  - 破解
  - 思绪思维导图
  - VIP
categories:
  - 教程
  - 破解
abbrlink: b8f5a6aa
date: '2025-05-25T20:23:04+08:00'
---

## 一、介绍

思绪思维导图是一款开源的思维导图软件。画图、整理想法这些功能可以免费用，不过我在桌面版里发现，有几个功能要开通 VIP 才能用。

![思绪思维导图桌面版主界面](/images/sxswdtvippj/yt00.webp)

点开会员页，里面有个「刷新会员状态」的入口。我有点好奇，点一下刷新，软件是怎么知道这台电脑有没有开通 VIP 的？

![思绪思维导图的会员说明和刷新入口](/images/sxswdtvippj/yt01.webp)

<!-- more -->

## 二、破解

### 1. 网络分析

我先抓了一下刷新会员状态时的网络请求。本来以为服务器会直接告诉客户端这台电脑是不是 VIP，结果返回的数据里有一串机器码。

![刷新会员状态时收到的响应](/images/sxswdtvippj/yt02.webp)

看完响应，我猜这个版本把 VIP 用户的机器码列表发到了本地，再由客户端判断自己的机器码在不在里面。

为了验证这个猜想，我在本机做了一次对照实验。下面两张图分别是当时的测试响应，以及刷新后客户端显示的会员状态。

![本机对照实验中的响应内容](/images/sxswdtvippj/yt03.webp)

![刷新后客户端显示的 VIP 状态](/images/sxswdtvippj/yt04.webp)

实验结果和猜想一致。接下来就去安装目录里找找，这段判断到底写在哪儿。

### 2. 分析并解包软件

打开安装目录，看到下面这几个文件，基本就能认出这是个 `Electron` 应用了。

![思绪桌面版的安装目录](/images/sxswdtvippj/yt05.webp)

再打开 `resources` 文件夹，里面有一个 `app.asar`，客户端的代码就打包在这里。

![resources 目录下的 app.asar](/images/sxswdtvippj/yt06.webp)

当时用的是 `asar` 工具。下面是我安装工具时用的命令。

```shell
npm install --engine-strict asar
```

![安装 asar 工具](/images/sxswdtvippj/yt07.webp)

安装后，我在 `app.asar` 所在的目录里解包，得到了一个名叫 `app` 的文件夹。

```shell
asar e app.asar app
```

![解包得到的 app 文件夹](/images/sxswdtvippj/yt08.webp)

### 3. 分析并修改代码

文件这么多，从哪儿看起？刚才抓包时已经拿到了请求地址，我就拿它在编辑器里全局搜索。

![在编辑器里搜索会员请求地址](/images/sxswdtvippj/yt09.webp)

顺着搜索结果往下看，终于找到了处理响应的地方。客户端收到列表后，会检查里面有没有本机的机器码，把判断结果保存成一个布尔值。

![处理会员数据的代码](/images/sxswdtvippj/yt10.webp)

![本机机器码与返回列表的比对逻辑](/images/sxswdtvippj/yt11.webp)

这里和前面的抓包结果就对上了。我在本地副本里改了第一处判断，继续往下找，又发现了一处相同的逻辑。下面是当时两处修改前后的记录。

![第一处本地修改记录](/images/sxswdtvippj/yt12.webp)

![第二处会员状态判断](/images/sxswdtvippj/yt13.webp)

![第二处本地修改记录](/images/sxswdtvippj/yt14.webp)

### 4. 打包并替换

改完以后，我把 `app` 文件夹重新打包成了 `app.asar`。

```shell
asar p app app.asar
```

![重新打包应用归档](/images/sxswdtvippj/yt15.webp)

最后用新生成的归档替换了本机安装目录里的同名文件。

![替换 resources 下的同名文件](/images/sxswdtvippj/yt16.webp)

### 5. 完成

重新打开思绪，再看右上角的会员入口和会员页，本机已经显示为 VIP。

![重新启动后工作区里的会员入口](/images/sxswdtvippj/yt17.webp)

![实验结束时客户端显示的会员状态](/images/sxswdtvippj/yt18.webp)

这次最有意思的地方，是一开始在网络面板里看到的那串机器码。抓包时只是猜测，直到在解包后的代码里看到那两处判断，才弄清楚这个版本是怎么决定本机会员状态的。

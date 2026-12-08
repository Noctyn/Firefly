---
title: Bili IP：给 B 站网页版补上全站 IP 属地显示和悬浮名片 UID
published: 2026-12-08
pinned: false
description: 给 B 站网页版补齐视频、评论区、动态、个人主页与悬浮名片 IP 属地显示，同时支持悬浮名片 UID 一键复制，提供独立油猴脚本与 Bilibili-Evolved 原生组件两种版本。
tags: [Bilibili, 油猴脚本, Bilibili-Evolved, IP属地, Tampermonkey]
category: 实用工具
slug: bili-ip
image: ./images/bili-ip/video.jpg
---

## 背景

刷 B 站的时候，手机 App 里随处都能看到账号和内容的 IP 属地，个人资料里也直接挂着 UID；一回到网页版，能直接看到 IP 属地的地方少了不少，想顺手复制个 UID 也常常得点进主页才行。

于是就写了 **Bili IP**。一开始做成了一个零依赖的独立油猴脚本，后来顺手也做成了 **Bilibili-Evolved** 的原生组件，两边功能完全一致：把网页版缺少的 IP 属地尽量补齐，同时在用户悬浮名片里按 B 站 App 的样式加了属地行和可点击复制的 UID。

## 实际效果与支持位置

### 1. 视频详情页

在视频播放量与发布时间旁显示投稿时的 IP 属地，**无需扫码授权**，装上就能直接看到。

![视频详情页](./images/bili-ip/video.jpg)

### 2. 评论区与楼中楼

在主评论和楼中楼回复的时间后方显示发表评论时的 IP 属地（需要网页版处于登录状态，兼容 B 站新版 Shadow DOM 评论区与旧版评论结构）。

![评论区与楼中楼](./images/bili-ip/comments.jpg)

### 3. 动态与用户悬浮名片

- **动态流、动态详情与 Opus 专栏**：在发布时间后方显示动态发布地（视频动态免扫码授权，图文动态需扫码授权）。
- **用户悬浮名片**：无论是在评论区、动态页，还是视频页 UP 主名片，签名下方都统一样式展示无框 `[IP] IP属地` 和可点击复制的 `[UID]`（点击后提示 `已复制`），并用固定高度占位减少异步加载时的卡片跳动。

![动态与悬浮名片](./images/bili-ip/dynamic-and-hover.jpg)

### 4. 个人主页与顶栏头像卡片

- **个人主页**：在空间头部用户名右侧显示该账号的近期常用 IP 属地标签。
- **顶栏个人头像卡片**：展开后会在硬币与 B 币数量右侧同行显示当前账号的 IP 属地。

![个人主页](./images/bili-ip/space-header.jpg)

### 5. 内置设置与扫码授权弹窗

面板里提供 6 个独立功能开关（个人主页、视频详情页、评论区、动态与专栏、用户悬浮名片、悬浮名片显示 UID），以及 TV 端扫码获取 `access_key`、本地缓存清理和有效期校验。弹窗会自动识别当前页面明暗色主题，在 Bilibili-Evolved 开启深色模式（`body.dark`）时也会同步切换。

![设置与扫码弹窗](./images/bili-ip/settings-modal.jpg)

## 安装方式

按自己的使用习惯二选一即可：

### 方式一：独立油猴脚本版

适合没有安装 Bilibili-Evolved、只想单独启用这个功能的用户，单文件零外部依赖。

1. 浏览器安装 **Tampermonkey** 或同类用户脚本管理器（Chrome / Edge 记得在扩展详情页开启「允许运行用户脚本」）。
2. 前往 [Greasy Fork 脚本页](https://greasyfork.org/zh-CN/scripts/609741) 安装，或者直接打开 [bili-ip.user.js](https://raw.githubusercontent.com/Noctyn/bili-ip/main/bili-ip.user.js) 一键安装。

### 方式二：Bilibili-Evolved 原生组件版

如果浏览器里已经在用 **Bilibili-Evolved**，直接导入组件 `biliIp` 就好，不用多挂一个脚本：

1. 打开 Bilibili-Evolved 的 **设置 → 组件 → 添加 → 输入链接**。
2. 粘贴组件直链即可导入：

```text
https://raw.githubusercontent.com/Noctyn/Bilibili-Evolved/master/registry/dist/components/utils/bili-ip.js
```

导入后可以在侧边功能面板看到「IP 属地设置」入口，也支持 Bilibili-Evolved 正常的开关、热重载和卸载清理。

## 关于扫码授权与隐私

因为 B 站网页端接口并不会直接返回账号主页属地、部分图文动态发布地以及名片接口里的属地字段，所以不同位置对授权的要求不太一样：

- **免扫码即可使用**：视频投稿属地、视频动态属地；网页端已登录即可显示评论区与楼中楼属地；悬浮名片中的 UID 本身也不依赖扫码。
- **需要扫码授权（`access_key`）**：个人主页 IP、用户悬浮名片 IP、顶栏头像卡片 IP、图文动态/专栏 IP。点击页面上的 `点击扫码授权` / `需授权` 提示，或从油猴菜单/组件面板打开设置弹窗，用哔哩哔哩手机端扫码即可。

关于本地数据：
- `access_key` 只保存在你本地浏览器/油猴存储中，只会发往 B 站官方接口，不会上传到任何第三方服务器。
- 请求 App 端 gRPC 动态详情时用到的设备标识 `buvid`，会在本地按 B 站 Android 规则随机生成并缓存复用，不会收集真实设备指纹，也不会让所有用户共用同一串固定 `buvid`。

## 项目地址

独立油猴脚本版和 Bilibili-Evolved 组件版源码均已开源：

::github{repo="Noctyn/bili-ip"}

::github{repo="Noctyn/Bilibili-Evolved"}

- Greasy Fork 脚本页：<https://greasyfork.org/zh-CN/scripts/609741>
- 遇到页面改版错位、适配问题或有建议，欢迎到 [GitHub Issues](https://github.com/Noctyn/bili-ip/issues) 反馈

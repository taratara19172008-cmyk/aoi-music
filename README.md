# あおいミュージック AoiMusic 🎵

> **项目定位：网页版 Apple Music 播放器**（`aoi-music`）。本仓库是网页版，不是 App 版，也不是 BiliLive。
>
> 三个项目已分开：网页版 Apple Music 播放器 = [aoi-music](https://github.com/taratara19172008-cmyk/aoi-music)（本仓库）；App 版 Apple Music 播放器（GPT 重写版）= [aoi-music-rebuilt](https://github.com/taratara19172008-cmyk/aoi-music-rebuilt)；App 版旧版存档 = [aoi-music-native](https://github.com/taratara19172008-cmyk/aoi-music-native)；BiliLive 只听直播 App = [bililive](https://github.com/taratara19172008-cmyk/bililive)（代码目前仍在 `aoi-music-rebuilt/BilibiliLiveApp/`，通过 Codemagic 在那里构建）。

第三方 Apple Music 网页客户端。界面按 iOS 原版 Apple Music 复刻，功能栏在**左侧**，全部按键为液态玻璃（Liquid Glass）风格，主色调可在设置里更换。

## ✨ 功能

- 🏠 首页：热门歌曲 / 专辑 / 精选歌单（实时来自 Apple Music 曲库）
- 🔍 搜索：全曲库搜歌、专辑
- ▶️ 播放界面：照 iOS 原版布局——大封面（支持专辑**动态封面**，没有动态封面时是静态封面缓推效果）、进度条、玻璃控制键、音量、同步歌词
- 🔐 连接 Apple 账户：在设置里点「连接 Apple 账户」，在苹果官方弹窗登录（本页接触不到密码）。连接有订阅的账户后播放**完整歌曲**并可查看你的资料库/歌单；未连接时为 30 秒试听
- 🎨 设置里可换主题色（7 种预设 + 自定义），自动记住

## 🛠️ 技术说明

- 播放与曲库走 **MusicKit JS**（苹果官方网页播放 SDK）
- `config.js` 里是开发者令牌，取自苹果网页播放器的公开令牌（不是任何人的账户凭证）；它会过期（当前这枚到 2027-01），过期后重新提取替换即可
- 你的账户用户令牌只存在你自己浏览器的 MusicKit 里，不经过任何服务器、不写进本仓库

## 🚀 使用

打开 GitHub Pages 地址即可用，也可「添加到主屏幕」当 App 用（图标已按 Liquid Glass 全出血规范适配）。

本地预览：

```bash
cd aoi-music
python3 -m http.server 8000
# http://localhost:8000
```

## 📖 项目介绍

`aoi-music`（あおいミュージック AoiMusic）是**网页版 Apple Music 播放器**：一个在浏览器里打开就能用的第三方 Apple Music 网页客户端，无需安装 App。界面按 iOS 原版 Apple Music 复刻，功能栏在左侧，全部按键为液态玻璃（Liquid Glass）风格，主色调可在设置里更换（7 种预设 + 自定义，自动记住）。

主要功能：首页热门歌曲 / 专辑 / 精选歌单（实时来自 Apple Music 曲库）、全曲库搜索歌曲与专辑、照 iOS 原版布局的播放界面（大封面、专辑动态封面、进度条、玻璃控制键、音量、同步歌词）。在设置里点「连接 Apple 账户」会打开苹果官方登录弹窗（本页接触不到密码）；连接有订阅的账户后可播放完整歌曲并查看你的资料库 / 歌单，未连接时为 30 秒试听。播放与曲库走 MusicKit JS（苹果官方网页播放 SDK），你的账户用户令牌只存在你自己浏览器的 MusicKit 里，不经过任何服务器、不写进本仓库。

本项目与另外两个项目分开维护：App 版 Apple Music 播放器（GPT 重写版）在 [aoi-music-rebuilt](https://github.com/taratara19172008-cmyk/aoi-music-rebuilt)，App 版旧版存档在 [aoi-music-native](https://github.com/taratara19172008-cmyk/aoi-music-native)，BiliLive 只听直播 App 在 [bililive](https://github.com/taratara19172008-cmyk/bililive)。

## ⬇️ 下载链接

- **在线使用（网页版，无需下载安装）：<https://taratara19172008-cmyk.github.io/aoi-music/>**
- 打开上面的链接即可在浏览器里使用，也可「添加到主屏幕」当 App 用（图标已按 Liquid Glass 全出血规范适配）。
- 源码仓库：<https://github.com/taratara19172008-cmyk/aoi-music>
- 说明：本仓库是网页版，没有 IPA 安装包；需要 iOS App 版请看 [aoi-music-rebuilt 的 Releases](https://github.com/taratara19172008-cmyk/aoi-music-rebuilt/releases)。

# 2026.12.31晚上跨年夜更新，修复一些已知bug
# 欢迎大家一起更新，早日实现纯粹的音乐软件
# LenoMusic 3.2

简洁的手机音乐播放器，已适配 Android、iPhone 和鸿蒙。打开就是歌单和下载，搜歌、导歌单、听每日推荐都很顺手。有问题欢迎在 [Issues](https://github.com/oweninfra/LenoMusic/issues) 反馈。

## 界面预览

| 歌单主页 | 热度搜索 | 播放页 | 同步歌词 |
| :---: | :---: | :---: | :---: |
| ![](screenshots/home.png) | ![](screenshots/search.png) | ![](screenshots/player.png) | ![](screenshots/lyrics.png) |

| 歌单导入 | 歌单详情 | 我的下载 |
| :---: | :---: | :---: |
| ![](screenshots/import_netease.png) | ![](screenshots/playlist.png) | ![](screenshots/downloads.png) |

## 安装

- **Android 10+**：下载 [release/LenoMusic.apk](release/LenoMusic.apk) 或前往 [Releases](https://github.com/oweninfra/LenoMusic/releases) 安装。签名一致才能覆盖安装，卸载会清空本地歌单。
- **iPhone（iOS 16+）**：用 Xcode 打开 [ios/LenoMusic.xcodeproj](ios/LenoMusic.xcodeproj)，选自己的团队和 Bundle ID 后真机运行（暂未提供签名 IPA）。
- **HarmonyOS NEXT 5.0+**：用 DevEco Studio 打开 [harmony](harmony)，配置签名后安装到真机。

## v3.2 更新

- **歌单导入修复**：网易云切到 `v6` 详情接口，100+ 首用户歌单不再只抓到前 10 首；新增酷狗 `m.kugou.com/songlist/gcid_...` 分享链接解析，自动提取歌单标题与完整曲目。
- **搜索更完整**：单页拉取提升到网易云/酷我/酷狗各 100 首、QQ 60 首、音乐库 30 首，并新增底部「加载更多结果」翻页，搜歌手能翻完整。
- **热度排名**：搜索结果支持「热度 / 综合」切换，结合平台真实热度字段（网易云 `pop`、酷狗 `ownercount` 等）与关键词匹配度排序，前三名标出 `TOP 1/2/3`。
- **界面重构**：换用深色黑曜石 + 珊瑚渐变配色，底部改为悬浮胶囊导航栏（带渐变滑块切换），迷你播放条、播放页、歌词与弹窗同步升级。
- **歌词交互**：播放页支持左右滑动跟手切换封面和歌词，顶部 `歌曲 / 歌词` 标签和点击封面同样走滑动过渡。

## 功能

- 播放模式：顺序播放、随机播放（每轮打乱不重复，上一首按历史回退）、列表循环、单曲循环，自动记住上次选择。
- 多源搜歌：网易云、酷我、QQ 音乐、酷狗、音乐库并行搜索，原来源不可用时自动跨源匹配同录音（保留 Live 等标记）。
- 歌单导入：支持 QQ 音乐、网易云、酷狗、酷我、Apple Music、Spotify、YouTube Music 公开链接，以及 TXT / CSV / M3U / M3U8 / JSON 文件和逐行 `歌手 - 歌名`。
- 每日推荐、同步歌词（播放页左右滑动或点封面/标签切换，点哪句跳哪句）、长按多选批量删除、离线下载（安卓存 `Music/LenoMusic`，iOS 与鸿蒙存应用内，播放优先读本地）。

## 构建与测试

### Android

配置 JDK、Android SDK Platform 35 与 Build Tools 35.0.0，设好 `JAVA_HOME` 和 `ANDROID_HOME` 后运行：

```powershell
.\build.ps1
# 离线测试（需先启动模拟器）
$env:ANDROID_SERIAL = 'emulator-5554'
.\test\run.ps1
```

产物在 `build/LenoMusic.apk`。

### iPhone

在 Mac（Xcode）下运行 `bash ios/check.sh`，先跑逻辑测试再编译模拟器包。

### HarmonyOS

进入 `harmony` 执行 `ohpm install` 和 `hvigorw assembleHap --mode module -p product=default -p module=entry@default`；离线测试用 Node.js 24 运行 `node harmony/test/check.mjs`。

## 许可

采用 [Apache-2.0](LICENSE) 协议，仅供个人学习交流，音频版权归各平台与权利人所有。

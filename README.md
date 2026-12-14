# Playerui

Windows 桌面的本地视频播放器。**解码与画面交给 libmpv，窗口外壳全部自绘**：无边框窗口、标题栏、控制条、进度条、媒体库、播单、右键菜单都是我们自己画的；mpv 直接把画面画进窗口自己那张 D3D11 纹理，和界面在同一次合成里上屏——所以只有一个窗口，不存在"界面盖在另一个窗口上、跟不上画面"那一类问题。

## 构建

需要（下列版本是这台机上跑通的）：

| 依赖 | 版本 |
|---|---|
| 系统 | Windows 10/11 x64 |
| Qt | 6.11.2，MSVC 2022 64-bit；用到 Quick、QuickControls2、Svg、Sql、QuickDialogs2、Network |
| ffmpeg（投屏用） | 8.0 essentials 在这台机上跑通。它不在构建链里，是投屏的**运行时**外部程序：先找 `Player.exe` 同目录的 `ffmpeg.exe`，再退回 PATH。不投屏就不需要它 |
| 工具链 | Visual Studio 2022 的 C++ 工具链 + CMake ≥ 3.22 + Ninja |
| libmpv | mpv `v0.41.0-1186-ga2cd83c56`（render API：client API 2.6），头文件与 `libmpv-2.dll` 放在 `vendor/libmpv/`，地址见下 |

### 前置依赖的下载地址

| 依赖 | 从哪拿 |
|---|---|
| **libmpv**（本项目在用的这颗） | 发布页 <https://github.com/shinchiro/mpv-winbuild-cmake/releases/tag/20261016>，资产 [`mpv-dev-x86_64-20261016-git-a2cd83c56d.7z`](https://github.com/shinchiro/mpv-winbuild-cmake/releases/download/20261016/mpv-dev-x86_64-20261016-git-a2cd83c56d.7z)（31,570,004 字节）；CPU 是 Haswell 及更新的话可以用同 tag 的 [`mpv-dev-x86_64-v3-….7z`](https://github.com/shinchiro/mpv-winbuild-cmake/releases/download/20261016/mpv-dev-x86_64-v3-20261016-git-a2cd83c56d.7z)（32,818,105 字节）。要最新构建看 [releases/latest](https://github.com/shinchiro/mpv-winbuild-cmake/releases/latest) |
| **Qt 6.11.2** | 官方安装器页 <https://www.qt.io/download-qt-installer>；归档目录 <https://download.qt.io/official_releases/qt/6.11/>（下有 6.11.0 / 6.11.1 / 6.11.2）；命令行安装用 `pip install aqtinstall` 之后 `aqt install-qt windows desktop 6.11.2 win64_msvc2022_64 -O D:\Program\Qt` |
| **CMake** | <https://cmake.org/download/> |
| **Ninja** | <https://github.com/ninja-build/ninja/releases> |
| **Visual Studio 2022** | <https://visualstudio.microsoft.com/downloads/>，只勾"使用 C++ 的桌面开发"工作负载 |

几点交代：

- 上面每个链接都请求过一遍：Qt / CMake / VS 那几个直接 200；GitHub 的几个在这台机上**直连不通、走本地代理才 200**（`curl` 直连返回 000）。国内网络卡 GitHub 时同理，换个代理或镜像再下。
- 本项目 `vendor/libmpv/libmpv-2.dll` 的版本串就是 `v0.41.0-1186-ga2cd83c56`，对应上面那个 20261016 的 tag；`vendor/libmpv-1015/` 留的是上一天 20261015 的同一资产，用来做前后对照。
- 解压后把 `include/`、`libmpv-2.dll`、`libmpv-2.lib` 放到 `vendor/libmpv/`——这份构建只读这三样（`CMakeLists.txt` 里的 `target_include_directories`、`target_link_libraries` 和构建后拷贝各用其一），`vendor/libmpv/` 里其余文件它不碰。
- `aqt` 那条是这台机当初装 Qt 用的方式（日志里是 aqtinstall 3.3.0）；这次**没有重跑它**，参数写法以 aqt 文档为准。

`vendor/` 不入库（libmpv 的 DLL 121 MB）。补齐之后：

```bat
call "D:\Program\VisualStudio\VC\Auxiliary\Build\vcvars64.bat"
cmake -S player -B player/build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
       -DCMAKE_PREFIX_PATH=D:\Program\Qt\6.11.2\msvc2022_64
cmake --build player/build
```

构建的最后一步会把 `libmpv-2.dll` 拷到 exe 旁边。Qt 自己的 DLL 不会自动过去，跑之前二选一：

```bat
set PATH=D:\Program\Qt\6.11.2\msvc2022_64\bin;%PATH%
player\build\Player.exe

rem 或者把 Qt 的 DLL 与 QML/插件一次性拷到 exe 旁边，之后双击即可
D:\Program\Qt\6.11.2\msvc2022_64\bin\windeployqt.exe player\build\Player.exe
```

### 打成成品

发布那份构建要翻成 GUI 子系统（`-DSHIP_WIN32=ON`，双击不弹控制台）；开发构建照旧带控制台，qml 报错才落得到终端。

```bat
cmake -S player -B player/build-release -G Ninja -DCMAKE_BUILD_TYPE=Release ^
       -DSHIP_WIN32=ON -DCMAKE_PREFIX_PATH=D:\Program\Qt\6.11.2\msvc2022_64
cmake --build player/build-release
```

把 exe 与 `libmpv-2.dll` 连同 README、LICENSE 放进 `dist\Player-<版本>\`，跑一次 `windeployqt --release --qmldir player\qml`，再补三颗 VC 运行库 DLL，然后用 Inno Setup 编 `player\packaging\playerui.iss` 就出 `Player-Setup-<版本>.exe`。装到 `%LOCALAPPDATA%\Programs\Player`，per-user，不要管理员。

`windeployqt` 只看 Player.exe，另外三颗它不会替你放：

```bat
rem 下载与投屏的引擎：没有它，磁力、网盘、投屏三块都起不来
cd downloader && go build -o ..\dist\Player-<版本>\PlayerDown.exe . && cd ..
rem 海报是 webp：这台机的 Qt 安装里没有 imageformats\qwebp.dll，只有 Qt Creator 那份带它
copy D:\Program\Qt\Tools\QtCreator\bin\plugins\imageformats\qwebp.dll dist\Player-<版本>\imageformats\
rem ffmpeg 不进包（它是 GPL 分支的外部程序）：要投屏的人自己把 ffmpeg.exe 放到同一目录
```

`[Files]` 那行是递归整目录，所以文件放进 `dist\Player-<版本>\` 就进了安装包，`.iss` 不用改。海报那张 webp 靠 Qt 的 imageformats 插件解，插件不在就解不出来——站点的缩略图全是 webp，所以这一颗不能省。

## 命令行开关

主要给量具和"指哪播哪"用，日常双击启动不需要任何参数。

| 开关 | 作用 |
|---|---|
| `--open <路径>` | 启动时载入这个媒体文件；给蓝光 `BDMV` 目录也行（会自己找主片段） |
| `--start <秒>` | 从第 N 秒开始播 |
| `--paused` | 停在第一帧（量界面和过渡时用） |
| `--size <WxH>` / `--at <X,Y>` | 启动尺寸与屏幕位置（默认在工作区居中） |
| `--mode <player\|library>` | 启动落在播放页还是媒体库页 |
| `--fullscreen` | 启动即全屏 |
| `--db <路径>` | 换一份目录库（默认是用户目录下的那份） |
| `--root <路径>` / `--roots-file <路径>` | 指定要编目的媒体根目录（可重复 / 一行一个） |
| `--scan-only` | 只扫描、打印统计后退出 |
| `--duration-of <文件>` | 打印这个文件的容器时长后退出 |
| `--diag` | 显示 mpv 诊断行 |
| `--shot <文件>` | 抓一张界面后退出 |
| `--shot-at <毫秒>` | 窗口出现后过 N 毫秒再抓：量启动那 ~320 ms 里屏上到底是什么 |

再开第二个实例时，它把自己的文件交给已经开着的那个窗口然后退出（`--db`、`--scan-only` 这类量具路径例外）。

## 界面上有的

- **播放控制**：播放/暂停、后退/前进 10 秒、上一/下一章、音量与静音、进度条拖动与预览缩略图
- **音轨与字幕**：切换音频轨、切换/关闭字幕轨
- **画面**：倍速 8 档（0.5 / 0.75 / 1 / 1.25 / 1.5 / 1.75 / 2 / 3）、画面比例 5 档（自动 / 16:9 / 4:3 / 2.35:1 / 2.40:1）、旋转 4 档（0° / 90° / 180° / 270°）
- **窗口**：全屏、置顶小窗（mini）、最大化/还原、四条边和右下角的自绘抓取带、自绘标题栏三颗按钮
- **媒体库**：按根目录扫描入库、时长回填、缩略图、重命名、隐藏
- **续播**：跑动中每 1 秒、暂停时和关闭时记下看到哪，下次启动自动打开那部并停在断点；开片的那几百毫秒先铺"你离开时那一帧"（从同一张纹理拷出来的静帧，实测 6-8 ms），等画面里真的有内容才撤，所以不再闪黑屏；媒体库卡片底边画同一条进度并在角标带百分比；播到片尾把记录和静帧一起清掉，下次从头
- **我的播单**：从媒体库或磁盘加入、排序、改名、删除、播完自动接下一条、片尾再点播放从头播
- **右键菜单**：与控制条同源（菜单项直接从控制条的分档顺序生成，所以不会出现"菜单里有、控制条这档没有"的命令）
- **蓝光**：读 `BDMV/PLAYLIST` 的 `.mpls` 配上 `BDMV/STREAM` 的 `.m2ts`，挑出主片段再交给 mpv
- **投屏**：控制条那颗（快捷键 `T`）把正在播的这部发到局域网，不经任何第三方服务器。一条 ffmpeg 读一遍源、同时出两路：`HLS` 给 iOS Safari 和另一台 Player，`fMP4 分片 + MSE` 给 Chrome / Edge / 安卓浏览器。按下时邀请地址进剪贴板，气泡里显示地址和在看人数（两路都数：低延迟那路按打开的分片连接，HLS 那路按 3 个段长之内回读过播放列表的局域网地址，所以同一台机器开两个 HLS 页签只算一个人）；`R` 在"取字节"和"实时"之间换，换的时候地址重新进剪贴板、气泡写着当前是哪条；宿主的暂停、拖动、换片都跟着走；反过来不成立，投屏这一侧从不碰播放器。关掉播放器 = 投屏也结束：引擎盯着宿主的 pid，宿主崩了或被任务管理器杀掉时它自己把 ffmpeg 一起带走。礼貌退出（`/quit`，应用里关投屏走的就是这条）也一样把两颗孩子放下：`stop()` 在锁里置 `quitting` 并同步 Kill copy 那颗、再 `rtcStop()`，而 `runOnce()` 在**同一把锁里**先看 `quitting` 才 `Start` —— 原来"杀掉上一颗"和"重启循环又起一颗"是并行的，实测 quit 之后 30 秒还能看到一颗新出生的 copy ffmpeg（父进程已走、它自己占着源文件），按 pid+父进程认身份才抓出来；三次拖动再退出复验，之后每 2 秒采一次，`ffmpeg` 恒为 0

## 技术栈

- 内核：**libmpv**（`vo=libmpv` + gpu-next + D3D11），mpv 渲染进窗口自己的 D3D11 纹理（`QNativeInterface::QSGD3D11Texture`，只接受 `R8G8B8A8_UNORM`）
- 界面：**Qt 6 Quick / QML**，场景图 threaded render loop，界面与画面在同一次 present 合成
- 窗口管理：Win32 + DWM（`DwmSetWindowAttribute`、`DwmFlush`、`WM_SETCURSOR` 由宿主自答光标、全屏切换用分层幕窗遮罩过渡——过程与四条死路记在 `docs/最大化过渡.md`）
- 存储：Qt SQL + SQLite（`roots` / `media` / `files` / `playlists` / `playlist_items` 五张表：媒体库、播单、隐藏标记）
- 图标：`player/icons/`，由 `player/icons/make.py` 用无头 Chromium 系浏览器把 SVG 原生光栅成各档 `.ico` 帧

## 目录

```
player/src/    C++：main / playercore(mpv) / videoitem(纹理与渲染) / videohost(窗口外壳)
               library(SQLite) / thumbstrip(预览) / duration / bluray / singleinstance
player/qml/    界面：Main / ControlRow / ScrubBar / CaptionButtons / LibraryPage
               Playlist / ContextMenu / Picker / Tip / HoverCard / Icon / Theme
player/icons/  图标源（SVG）、app.ico 与重生成脚本
docs/          实测记录
vendor/        libmpv（不入库）
```

## 已知边界

- **投屏只走局域网，且不发字幕**：视频按源码率 copy、音频一律转 AAC（蓝光那类 DTS / DTS-HD MA 浏览器和 Safari 都不解），内封的 SRT 与 PGS 都不进这条流。
- **投屏两路的延迟不是一个量级，而且低延迟那路的上限是片源自带的**：分片只能在关键帧处切，所以"落后多少"由源的关键帧间隔决定，不是我们能定的。合成夹具（`-g 25` = 1.0 s）量出来的 ~1 s 是最好情况。真片实测：一部 1080p 蓝光 AVC 的 GOP 中位 0.959 s（端到端落后 0.92 s）；而一部 2160p x265 10bit 蓝光 REMUX 的分片实测 **1.5–14.9 s**（中位 ~4.8 s），观看页到边缘的距离在 **2.4–26 s 之间锯齿**，65 秒里 `追赶` 跳了 4 次、缓冲常年在 0.05–0.18 s —— 也就是它靠"向前跳"贴边，代价是跳过内容。**同一部片在手机上两条都量了**（红米 K30 Ultra 的 Chrome）：低延迟那路认 `hev1.2.20000000.H153.90`，出画、`dropped=0`、起播 3.589 s，但 90 秒里 `落后` 读 12.74 / 1.62 / 0.24 / 12.26 s 而 `追赶` 一直停在 2 —— 跳数不变却摆 ±12 秒，说明这个摆动是量具（那栏算的是 `edge + frag_ms`，而 `frag_ms` 在这部片上就是 1.5–15 s），不是观众；缓冲确实掉到过一次 0.06 s（源码率 30 Mbps，靠 WiFi 拉是紧的）。实时那一路在同一部片上：起播 0.875 s（`/keep` 预热吃掉了 4K 那 12.5 秒的第一包）、抖动缓冲 102–160 ms、`落后` 在 -2.80 到 +1.82 s 之间，宿主多花 **2.88 个核**。HLS 那路的落后基本等于窗口长度（4 段 × 2 s，实测 Player 收到 7.0 s），因为观众从窗口里最旧的那段起播。边缘推进的实时性：合成夹具上量到 1.00054 倍（149.8 s、750 个心跳回归）；那部 4K 真片上两把尺子给出 0.937（按边缘）与 1.067（按分片时长累加），而**两者的误差都正好是一个分片的量级**，所以在这部片上判不出是否严格 1×，只能说 ±7% 以内。
- **混着看时慢端的评论对快端必然迟到**：消息锚在内容时间上，快端没法把一条评论显示在"过去"，只能立即显示并标出它来自几秒前；房间语音不做这个对齐。
- **投屏依赖外部 ffmpeg**：找不到它时那颗芯片会说明原因，其余功能照常。
- **投屏还有第三条路，但它不是默认**：`R`（或地址上的 `?rtc=1`）让观看页先要 WebRTC（宿主里 pion 自研，`POST /whep` 收 offer 回 answer，页面每 5 秒 `GET /keep` 让宿主知道它还开着；不额外装任何服务）。同一条 1080p 源上实测：接收端稳态只攥 **68–71 ms** 的抖动缓冲（音频 ~12 ms，126 秒内零丢包、零 NACK、零 PLI、零丢帧），比 MSE 那路 ~1.0 s 的前向缓冲短一个量级；代价是宿主多花 **0.29–0.47 个核**、码率被 `-cast-rtc-b`（默认 6 M）封顶不像另两路原样搬运，以及起播 648 ms（页开着 33–45 秒后再点也还是这个数；不预热则 1101–1134 ms，因为 ffmpeg 的 `-re` 在第一个包前固定等 ~700 ms——同一条命令去掉 `-re` 是 59–69 ms，两个片源的 `start_time` 都是 0.000000，所以那是定速器自己的冷启动，不是文件的问题）。最关键的一条边界：**这条路不能取字节**——带 B 帧的源按 copy 进 WebRTC 时，Chrome 收了 27 MB 却组出 0 帧、连发 274 个 PLI，因为 RTP 视频载荷没法表达"先解后显"（量具：`has_b_frames=2`，RTP 时间戳在包序上倒退 ±7200/90000 秒），所以这颗编码器必须 `-bf 0` 并重编码。
- **编码族这一关按字节说话，不再猜**：宿主把 init 段里那份 `avcC` / `hvcC` 读出来报给页面（`/status` 的 `codec`、`/init.mp4` 的 `X-Codec`），因为浏览器只认完整的串——实测这台机的 Chrome 156：`isTypeSupported('video/mp4;codecs="hvc1"')` = false，`'video/mp4'`（干脆不带 codecs）也 false 且 `addSourceBuffer` 抛 NotSupportedError，只有 `hvc1.1.60000000.L93.90` 这种全 qualifier 才 true。原来这里写死兜底 `avc1.640028`，于是 HEVC 源在低延迟那路上是永久黑屏：Chrome 的解复用器明说 `Video stream codec hevc doesn't match SourceBuffer codecs`，页面还把连续三次失败误判成"宿主在走"无限重挂。改后同一部 HEVC 720p 出画（1280x720、起播 1.80 s、落后 0.93–1.11 s、零 demuxer 错误），h264 那部对照一个数没变（0.952 s、1.33–2.34 s）；**手机上也量了**：红米 K30 Ultra 的 Chrome 认这个串，画面里的时钟 `72.640000` 对同一瞬宿主 `edge_ms = 72.8 s`（Δ0.16 s），起播 1.531 s、落后 1.30 s、3.4 Mbps。
- **观众的设备解不了源编码时，页面换那一路不需要它的解码器**：三条失败合成一道闸——`isTypeSupported` 说不要、宿主报不出串、解复用器拒收追加——都落到重编码那一路（`startC`），且一次接入只换一次。改前实测的死路：拒绝 `hvc1` 时页面停在 `readyState 0`、`0x0`，屏幕上挂着"不支持 …"那行字，`isTypeSupported` 被重问了两次而引擎纹丝不动。三条各演一遍（前两条靠注入：改 `Headers.get` 谎报 `X-Codec`、改 `MediaSource.isTypeSupported` 拒绝 hvc1）：全部 `mode=c`、`1280x720`、`播放中`，谎报那条的日志链完整（`lie → addSourceBuffer 一次 → sb.error → video.error=4 → 换引擎`）。这条闸顺带把 **VP9 / AV1 从"没救"变成"走重编码"**：宿主不读 `vpcC` / `av1C`、报不出串，实测 VP9 源因此直接落到 `实时 · WebRTC` 并出画（1280x720、起播 306 ms），不必再加第三个解析器——代价就是那一路本来的代价（宿主多 0.3–0.5 个核、码率被 `-cast-rtc-b` 封顶）。`copy` 那两路只搬字节，所以这台机的 Chrome 放 TS 里的 HEVC 仍是 `currentTime` 照走、`videoWidth=0`（有声无画），VP9 同样 0x0。
- **晚来的人落在宿主脚下**：`R` 那条原来从"按下投屏那一刻"的位置起编码器（`-ss` 取的是冻结的 `spec.At`），而 `-re` 把它钉在实时上，所以永远追不上——实测房间 56 秒时接入的人画面在 9 秒。改成按宿主已产出的边缘加 `-ss`，并用会走字的时钟夹具在像素上验：接入那刻画面 `121.240000`、同一瞬宿主 `edge_ms = 121.0 s`（Δ0.24 s）；拖到 200 s 之后再看是 `212.280000` 对 200 + 13.0 = 213.0 s（Δ0.72 s，一片之内）。预热了但还没点播放的那台编码器也一起退休——原来 `peers == 0` 就直接返回，宿主拖动后第一个点进来的人拿到的是拖动之前的画面。
- **10-bit 源以前会把实时那一路弄成"已接入但永远没画面"**：那颗重编码写死 `-profile:v high`，而 High 只有 8-bit——实测一部 2160p x265 10bit REMUX：`x264 [error]: high profile doesn't support a bit depth of 10`，ffmpeg 在 `Start` 之后 **8.245 秒**才退出（4K 解到第一帧就这么慢），而房间一路上报 `peers:1`、观看页停在 `0x0` 不动、日志里一句原因都没有。修两处：编码器加 `-pix_fmt yuv420p`（降到浏览器唯一认得的 8-bit High），以及 `stop()` 里同步放下这颗编码器（原来靠一个监听 Quit 的 goroutine 去 Kill，而进程在这条返回时就走了，抢不过它——实测 `/quit` 之后那颗还活着，白烧 **3.24 个核**并一直占着源文件）。修后同一部片 `3840x1598` 出画；4K 重编码在这台机上是 **3.93 倍实时**（跟得住）、代价 **3.24 个核**（1080p 那组数是 0.29–0.47）、第一个视频包在 **12.5 秒**之后（720p 夹具是 859 ms）。
- **观看页照参考图做齐，浮层那个钟和帧号对得上画面**：满幅舞台（高度 = 视口减去其余部分，2.40:1 的片子铺满，16:9 的源左右留黑——不裁你的画）；左上 LIVE + `00:21:10.352 | #30458` + 当前哪一路；右上码率胶囊与齿轮；一条自绘走带（播放/暂停、`21:10 / 148:08`、影片进度、音量、房间消息、画面铺满、全屏，原生 `controls` 撤了，图标全是画的 SVG）；六格玻璃统计（延迟带评级、缓冲带小条、追赶、流式边缘、码率、状态，每格色相按图里那一格采）；聊天行。几何与颜色都是量的：顶行逐格对图 Δ1–3、底行 Δ1–7、发送蓝 `#287afb` Δ0，在同一张图的尺寸（1247x687）上按条带对：舞台底 **Δ3 px**、格顶 **Δ2**、格底 **Δ6**、输入框顶 **Δ2**；输入框高度还差 **Δ15**（我按 44 设计单位做，图里那条更接近 53），这一处没对上，挂着。整套尺寸用 `--u = min(100vh/831, 100vw/1494)` 等比——那两张参考图是同一套设计在 1494x831 与 1247x687 上的缩放（其余部分 213 与 176 同比例），用固定像素永远对不齐。总时长和帧率这次从播放器接过来（mpv 的 `duration` 与 `video-fps`，经 `-cast-duration` / `-cast-fps` 进房间），所以 `148:08` 和 `#30458` 是真数：1270.35 s × 23.976 = 30458 ✓。**时间码原来是估的**：`base` 用“接入那一刻的宿主边缘 + 墙钟外推”，实测比真正在放那一帧早 **0.82 秒**（聊天消息跟着偏）；改成用刚完成那片自己的媒体时间做原点，对夹具烧进去的钟复量 **Δ0.006 秒**。做齐的路上撞出两条真的时间轴错误：`base` 是绝对量而 `edge` 是本轮相对量，两者直接相减——`at=0` 时永远看不出来，房间开在 20 分钟处就读出 **-1190.53 秒**；而房间 socket 那条消息一直拿相对量覆盖 `edge`，所以整页统一到影片的绝对秒数（`pollStatus` 与 socket 两处一起改）。校准的触发条件也从“第二次追加且播放头动过”改成“第一个真分片追加完”——这部片一个分片 9–15 秒，旧条件要等十几秒，那段时间码停在 `00:00:00.000`、延迟格拿 `null` 当 0 算。评级与延迟格子并成同一次读数（分开时出现过 `1.91 s` 配绿色“优秀”），分档写死 **<1 s 优秀 / <3 s 良好 / 其余偏高**。进度条只在已收到的那段里可拖，点到没收到的地方是不动，不是假装跳转：这条时间轴归宿主，观众跳就等于替所有人跳。
- **蓝光只到"找到主片段"**：读目录结构，不解 AACS 加密盘。
- **画面按 SDR 合成**（`R8G8B8A8`），没有 HDR 直通。
- **界面文字目前只有中文**，没有语言开关。
- 仓库里 `probe/` 那一大堆是本机的量具和它的输出，零跟踪，不是产品的一部分。

## 许可证

本仓库自有的代码与图标以 **CC0 1.0 Universal** 发布，全文见 [`LICENSE`](LICENSE)。

第三方组件各自沿用自己的许可，不因本仓库的 CC0 而改变：

- **Qt 6**：开源版按 Qt 官方许可（LGPL v3 / GPL v2 / GPL v3），见 Qt 安装目录的 `Licenses/`
- **mpv / libmpv**：上游 `mpv/Copyright` 写明整体默认 GPLv2+，只有在构建时不含 GPL-only 文件才是 LGPLv2.1+；本项目链接的是 `vendor/libmpv/` 里那颗预编译 DLL，其许可以其上游发布物为准（静态进去的 FFmpeg 等组件同理）
- **SQLite**：公有领域
- **Inno Setup**：只用于编安装包（`player/packaging/playerui.iss`），其运行时随安装程序分发，按 Inno Setup 自己的许可（版权声明保留在生成的 setup 里）
- **简体中文向导文案**：`player/packaging/lang/ChineseSimplified.isl` 是社区翻译，MIT 许可，作者与条款见同目录 `LICENSE-ChineseSimplified.txt`
- **ffmpeg**：投屏时由 `PlayerDown.exe` 作为外部程序调用，本仓库不含它、也不静态链接它；它内嵌的 FFmpeg 组件按 LGPL/GPL 分支许可，随你用的那颗构建走（本项目测的是 gyan.dev 的 8.0 essentials 版）

## 声明

- 本项目不带任何媒体文件、字幕、字体或片源，也不提供在线资源。
- 投屏只在你的局域网里建立连接：画面由本机直接发给同一网段的设备，不经过本项目的任何服务器，也没有云端中转。邀请地址就是本机地址，发给谁、谁能看，由使用者自己决定。
- 使用者对自己播放、传播的内容自行负责；请只在有权使用的前提下播放影片。
- 本软件按"现状"提供，作者不承担任何明示或默示的保证。

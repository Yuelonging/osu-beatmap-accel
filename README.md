# BeatmapAccel

`BeatmapAccel` 是一个面向 `osu!lazer` 的谱面下载加速 ruleset。（Vibe Coding）

目标：

- 通过三段式测速（TCP 连通性 → `osu.ppy.sh` HTTP 复测剔除 4xx → 真实吞吐测速）为 `osu!lazer` 选择当前更快的 Cloudflare 优选 IP（支持 IPv4 与 IPv6）
- 让谱面下载走优选 IP，而不是默认 DNS 解析结果
- 在不修改 `osu!` 主工程的前提下，通过 ruleset 注入覆盖更多下载入口

当前适配版本：`osu!lazer 2026.1223.1-lazer`（Ruleset API `2026.818.0`，`.NET 10`）

当前提供两种模式：

- **预览弹窗模式**：播放谱面预览音频后，在右上角弹出下载按钮
- **全局接管模式**：尝试接管当前界面的谱面下载按钮、自动缺谱面下载和部分下载状态追踪

![右上角弹窗](imgs/image.png)
![设置](imgs/image-1.png)

## 安装

### 方式一：直接使用发布产物（推荐）

1. 在 GitHub 右侧 [Releases](https://github.com/Yuelonging/osu-beatmap-accel/releases) 下载最新版本的 `osu.Game.Rulesets.BeatmapAccel.dll`（或直接取本仓库根目录的 `osu.Game.Rulesets.BeatmapAccel.dll`）。
2. 将该 `.dll` 文件放入 `osu!lazer` 数据目录的 `rulesets` 文件夹内（在游戏设置 → 打开 osu! 文件夹 → `rulesets`）。
3. 重启 `osu!lazer`。点击顶栏的 `BeatmapAccel` 图标会自动跳转至插件设置页。

> 注意：请确保使用的插件版本与当前 `osu!lazer` 客户端版本匹配；若游戏大版本更新后出现 `Method not found` 等报错，请更新插件或按下方步骤针对本机客户端重新编译。

### 方式二：本地构建

见下方 [本地构建](#本地构建) 章节。

## 功能与模式说明

### 预览弹窗模式

- 默认开启
- 播放谱面预览后在右上角显示 BeatmapAccel 下载弹窗
- 点击后使用当前优选 IP 下载谱面（支持含视频 / 无视频）

### 全局接管模式

- 默认关闭（可在设置页开启）
- 尝试接管曲库卡片、谱面详情页、更新按钮、多人 / 排位 / 每日挑战 / 旁观自动缺谱面下载及回放缺谱面通知
- 同步尊重 osu! 原生的「优先下载无视频（`PreferNoVideo`）」设置
- 兼容性风险高于预览弹窗模式

### 优选 IP 测速与下载特性

- **三段式筛选**：TCP 探测 → `osu.ppy.sh` HTTP 复测（自动淘汰 4xx / 403 节点并识别 `CF-RAY` 落地机房）→ 真实吞吐测速（按实测速度选优）
- **启动缓存复用**：12 小时内的健康缓存 IP 直接快速复检沿用，避免每次启动重复全网扫描
- **规则模式代理兼容**：默认开启「检测到系统代理时仍使用优选 IP」，避免 Clash / v2rayN 规则模式误伤直连优选；若你处于全局 / TUN 代理模式，可在设置中关闭该项
- **空闲超时机制**：30 秒无新字节才判定链路卡死并触发重测速，配合 15 分钟绝对上限，避免大谱面或高并发慢速传输被误杀
- **IPv6 候选**：默认开启，与 IPv4 一起按实测吞吐竞争

## 已知限制

- 本项目不修改 `osu!` 主工程，而是通过 ruleset 注入实现
- 全局接管模式依赖反射和运行时 patch，兼容性天然弱于主工程改造
- 全局接管模式在极少数页面可能出现掉帧、下载状态显示与原生不一致或随 `osu!lazer` 更新失效的情况
- 如果手动填写了在当前网络环境下不可用或较慢的 Cloudflare IP，可能导致下载更慢或失败

## 本地构建

环境要求：`.NET 10 SDK`（`net10.0`）

工程文件 [osu.Game.Rulesets.BeatmapAccel.csproj](osu.Game.Rulesets.BeatmapAccel.csproj) 支持两种引用模式，均不会修改 osu! 主工程。

### 模式一：引用已安装 osu!lazer 客户端程序集（默认，推荐）

直接针对本机已安装的 `osu!lazer` 编译，产物与运行环境 100% 一致，无需下载 `ppy/osu` 源码。

默认自动探测 `%LOCALAPPDATA%\osulazer\current`：

```powershell
dotnet build .\osu.Game.Rulesets.BeatmapAccel.csproj -c Release
```

如果 `osu!lazer` 安装在自定义目录，可用 `-p:OsuLazerDir` 指定包含 `osu.Game.dll` 的目录：

```powershell
dotnet build .\osu.Game.Rulesets.BeatmapAccel.csproj -c Release -p:OsuLazerDir="D:\path\to\osulazer\current"
```

### 模式二：引用 osu! 源码工程

如果你本地有对应版本的 [ppy/osu](https://github.com/ppy/osu) 源码，可启用源码模式：

```powershell
dotnet build .\osu.Game.Rulesets.BeatmapAccel.csproj -c Release -p:OsuUseSource=true -p:OsuSourceDir="D:\path\to\osu"
```

### 输出文件

构建完成后产物位于：

- `bin\Release\osu.Game.Rulesets.BeatmapAccel.dll`

将该文件复制到 `osu!lazer` 的 `rulesets` 目录即可。

## 实现说明

项目主要由以下模块组成：

- `CloudflareSpeedTestManager`
  - 负责三段式测速、落地节点筛选、缓存复用与失败恢复切换
- `PreviewTrackHandler`
  - 负责预览音频触发后的右上角下载弹窗
- `BeatmapAccelBeatmapModelDownloader`
  - 负责通过当前优选 IP 发起下载、空闲超时检测、谱面导入与失败恢复
- `GlobalBeatmapDownloadInterceptor`
  - 负责在全局接管模式下接管各类下载按钮、自动下载链路与状态追踪桥接
- `Compatibility`
  - 负责 Windows / Android 平台的优选 IP 直连与代理判定适配

## 变更日志

- 完整变更历史见 [CHANGELOG.md](CHANGELOG.md)
- 最新版本详细说明见 [CHANGELOG-v1.1.2.md](CHANGELOG-v1.1.2.md)

## 备注

谱面预览弹出下载按钮参照了 [LLin](https://github.com/MATRIX-feather/LLin)。

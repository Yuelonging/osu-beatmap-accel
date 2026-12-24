# Changelog

All notable changes to BeatmapAccel will be documented in this file.

## [v1.1.2]

适配 `osu!lazer 2026.1223.1-lazer`（`ppy/osu@fbbb469a`），修复上游 `BeatmapModelDownloader` 重构导致的注入失败与部分接管失效问题。

### Fixed

- **修复注入时 `MissingMethodException` 崩溃**：
  上游 `BeatmapModelDownloader` 构造函数签名由 `(IModelImporter<BeatmapSetInfo>, IAPIProvider)` 变更为 `(BeatmapManager, IAPIProvider)`，且基类 `ModelDownloader<TModel, T>` 移除了 `CreateDownloadRequest` 并改为虚方法 `Download(IBeatmapSetInfo, bool, bool?)`。
  已同步更新 `BeatmapAccelDownloadRuntime.EnsureInitialized` 与 `DisabledBeatmapModelDownloader`，避免注入初始化阶段报错 `Failed to inject proxy preview handler: Method not found`。
- **修复全局接管模式下的多处隐藏反射失效**：
  上游将「优先下载无视频（`PreferNoVideo`）」统一收口至 `BeatmapModelDownloader.PreferNoVideo`，并移除了 `BeatmapDownloadButton.noVideoSetting`、`BeatmapCard.preferNoVideo`、`PanelUpdateBeatmapButton.preferNoVideo` 与 `MissingBeatmapNotification.noVideoSetting`。
  - 修复 `patchBeatmapDownloadButton` 因旧字段缺失而提前返回、导致按钮无法被接管的问题。
  - 修复卡片下载、Shift+点击下载、谱面更新按钮、回放缺谱面通知及各类自动下载链路忽略无视频偏好的问题，统一改为优先读取 `BeatmapModelDownloader.PreferNoVideo` 并回退到 `OsuSetting.PreferNoVideo`。

### Docs

- 更新 `README.md` 中的安装路径、本地构建命令（客户端程序集模式 / 源码模式）、输出路径及功能说明。
- 补全 `CHANGELOG.md` 历史版本记录并新增 `CHANGELOG-v1.1.2.md`。

详细说明见 [CHANGELOG-v1.1.2.md](CHANGELOG-v1.1.2.md)。

---

## [v1.1.1]

修复「高并发 / 大谱面下载中途静默中断」。

### Fixed

- **下载超时从「60 秒总时长」改为「30 秒空闲超时」**：连续 30 秒未收到新字节才判定链路死亡，进度回调每次收到数据即重置计时器，并设 15 分钟绝对上限防止僵尸连接永久占坑。
- **超时不再被当作「用户取消」静默吞掉**：新增独立异常类型 `PreferredIpDownloadTimeoutException`，超时会写入 `[DIAG]` 日志、弹出重测速提示并触发 `BeginFailureRecoverySpeedTest()`。
- **吞吐测速样本提升至 3 MB（采集窗口 4 秒）**：避免 512 KB 小样本受 TCP 慢启动突发窗口影响导致测速虚高。

### Changed

- 明确不限制下载并发数，保留 osu! 原有并发下载行为。
- 强化 `[DIAG]` 诊断日志，区分 `stalled` / `exceeded hard limit` / 真实异常。

详细说明见 [CHANGELOG-v1.1.1.md](CHANGELOG-v1.1.1.md)。

---

## [v1.1.0]

升级至 `.NET 10`（`net10.0`），并重做「优选 IP」筛选逻辑与系统代理兼容策略。

### Changed

- **构建模式升级**：目标框架升级至 `net10.0`，默认支持直接引用本机已安装 `osu!lazer` 客户端程序集编译，同时保留源码编译模式。
- **三段式优选 IP 测速流水线**：TCP 可达性探测 → `osu.ppy.sh` HTTP 复测（淘汰 ≥ 400 / 403 节点并识别 `CF-RAY` 落地机房）→ 真实吞吐测速，排序键由 TTFB 改为实测吞吐（KB/s）。
- **启动缓存快路径**：12 小时内且复检健康的缓存优选 IP 直接沿用，大幅缩短启动测速耗时。
- **系统代理规则模式兼容**：新增「检测到系统代理时仍使用优选 IP」（默认开启），探测与直连下载显式设置 `UseProxy = false`，避免 Clash / v2rayN 规则模式误伤直连优选。
- **默认开启 IPv6 候选测速**：与 IPv4 候选共同按实测吞吐竞争。
- 设置页新增「最近一次测速」摘要、系统代理状态说明及「吞吐测速地址（高级）」配置项。

---

## [v1.0.6]

- 适配 osu! `2026.819.0-tachyon`，修复设置页面 API 变更导致规则集无法加载的问题。

## [v1.0.5]

- 修复单人旁观时将谱面集 ID 当作难度谱面 ID，导致本地已有谱面仍重复下载的问题[#3](https://github.com/2710165659/osu-beatmap-accel/issues/3)。
- 修复同一 ID 混用导致谱面导入完成后本地可用性确认无效的问题。

## [v1.0.4]

- 修复好友观战自动下载不可用的问题
- 检测到开代理后自动不接管谱面下载

## [v1.0.3]

- 修复了tachyon709更新引起的报错
- 优化下载出错自动测速切换逻辑

## [v1.0.2]

- 修复了多人房间内下载歌曲无限卡死在导入环节的问题[#1](https://github.com/2710165659/osu-beatmap-accel/issues/1)。

## [v1.0.1]

### Fixed
- 适配 osu! `2026.618.0-tachyon`：修复 `BeatmapManager.IsAvailableLocally(BeatmapSetInfo)` 改为抛异常后导致的下载完成确认报错。改用 `IBeatmapInfo` 重载。

## [Previous]

### Changed
- 性能优化：轮询改事件驱动
- 构建发布流程优化
- 好友观战自动下载接管
- 修复 lazer 423 更新后 rank play 自动下载失效问题
- 兼容层增加、安卓兼容性改进

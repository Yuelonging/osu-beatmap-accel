# Changelog — v1.1.2

## [v1.1.2]

适配 `osu!lazer 2026.1223.1-lazer`（`ppy/osu@fbbb469a`），修复上游重构 `BeatmapModelDownloader` 后导致的插件注入崩溃与全局接管无视频偏好失效问题。

仍然不改动 osu! 主工程任何一个文件。

---

### 背景

`ppy/osu` 在 `2026.1223.1-lazer` 中对谱面下载器进行了两项关键重构：

1. `BeatmapModelDownloader` 构造函数参数从 `(IModelImporter<BeatmapSetInfo>, IAPIProvider)` 改为 `(BeatmapManager, IAPIProvider)`，并移除了基类 `ModelDownloader<TModel, T>` 上的 `CreateDownloadRequest`，改为提供虚方法 `Download(IBeatmapSetInfo model, bool isAutomaticDownload = false, bool? noVideoOverride = null)`。
   - 导致旧版插件在注入阶段初始化 `DisabledBeatmapModelDownloader` 时抛出 `MissingMethodException`（弹窗显示 `[BeatmapAccel] Failed to inject proxy preview handler: Method not found: 'Void osu.Game.Beatmaps.BeatmapModelDownloader..ctor(...)'`）。
2. 「优先下载无视频」配置被统一收口到 `BeatmapModelDownloader.PreferNoVideo`，多个 UI 与通知组件上的私有字段（`BeatmapDownloadButton.noVideoSetting`、`BeatmapCard.preferNoVideo`、`PanelUpdateBeatmapButton.preferNoVideo`、`MissingBeatmapNotification.noVideoSetting`）被移除。
   - 导致 `GlobalBeatmapDownloadInterceptor` 中依赖这些字段的反射接管失效或始终回落为 `false`。

---

### 修复

- **`Features/Download/BeatmapAccelDownloadRuntime.cs`**
  - 将 `BeatmapAccelDownloadRuntime.EnsureInitialized` 与 `DisabledBeatmapModelDownloader` 构造函数参数类型更新为 `BeatmapManager`，匹配新的 `BeatmapModelDownloader(BeatmapManager, IAPIProvider)`。
  - 移除已失效的 `CreateDownloadRequest` 重写，改为重写 `Download(IBeatmapSetInfo, bool, bool?)` 为空实现，确保被禁用的原生下载器不会触发任何下载或弹窗。

- **`Features/Download/GlobalBeatmapDownloadInterceptor.cs`**
  - 新增 `getPreferNoVideo()`，优先读取 `originalDownloader.PreferNoVideo.Value`，回退到 `osuConfig.Get<bool>(OsuSetting.PreferNoVideo)`。
  - 修复 `patchBeatmapDownloadButton`：不再因 `noVideoSetting` 字段不存在而提前 `return`，恢复按钮接管并正确应用无视频偏好。
  - 修复 `patchCardDownloadButton`、`patchBeatmapCard`、`patchPanelUpdateBeatmapButton`、`handleMissingBeatmapNotification` 以及单人旁观、每日挑战、匹配 / 排位、多人旁观等自动下载链路，在旧字段移除后统一通过 `getPreferNoVideo()` 继承用户的无视频设置。

- **文档与工程元数据**
  - 更新 `osu.Game.Rulesets.BeatmapAccel.csproj` 适配版本注释至 `2026.1223.1-lazer / ruleset API 2026.818.0`。
  - 全面更新 `README.md`（修正工程与构建输出路径，补充客户端程序集模式 / 源码模式说明与当前特性列表）与 `CHANGELOG.md`。

---

### 兼容性与验证

- 适配客户端：`osu!lazer 2026.1223.1-lazer`（Ruleset API `2026.818.0`，目标框架 `net10.0`）。
- 编译：`dotnet build -c Release` **0 错误 0 警告**。
- 加载与 JIT 校验：针对本地 `osu.Game.dll (2026.1223.1.0)` 枚举全部 150 个类型成功、JIT 预编译校验 908 个方法/构造函数 0 错误，`BeatmapAccelRuleset` / `DisabledBeatmapModelDownloader` / 全部注入处理器实例化通过。
- 反射校验：拦截器与预览处理器依赖的 44/44 个 `osu.Game` 成员校验全部通过。

### 产物

- `osu.Game.Rulesets.BeatmapAccel.dll`
- 大小：198,144 字节
- MD5：`ac0ab341f46eb2f8f48b19abd1d4f7b6`

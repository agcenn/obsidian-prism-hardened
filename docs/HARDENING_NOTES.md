# Obsidian Prism · 低风险默认配置版（非官方 Fork）

> **重要提示**：本仓库为基于上游开源项目制作的**非官方低风险默认配置修改版（Unofficial Hardened-Default Fork）**，仅调整了全新安装时的 6 项默认配置值，不代表原作者立场或官方发布，也不构成任何形式的官方认可或合规承诺。

---

## 1. 原作者署名与上游溯源

依据 GNU GPL v3.0（`GPL-3.0-only`）及上游 [`NOTICE`](../NOTICE) 第 1(b)、1(c) 条要求，完整保留原始版权、署名与溯源信息：

- **上游项目**：Obsidian Prism（黑曜棱镜）
- **原作者**：`RMvdesi`
- **上游仓库**：<https://github.com/RMvdesi/obsidian-prism>
- **基线版本**：`v1.1.1`
- **本 Fork 仓库**：<https://github.com/agcenn/obsidian-prism-hardened>
- **修改日期**：`2026-12-21`
- **开源协议**：继续完整遵循 [`GPL-3.0-only`](../LICENSE)，完整保留根目录 [`LICENSE`](../LICENSE)、[`NOTICE`](../NOTICE)、[`CITATION.cff`](../CITATION.cff) 与 [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md)

---

## 2. 精确改动清单

本 Fork 仅修改了 **1 个源码文件**：[`src/config/schema.cjs`](../src/config/schema.cjs) 中的 `createFreshInstallConfig()` 函数，在全新安装（Fresh Install）默认配置中新增以下 **6 项低风险默认值**（未改动核心注入逻辑、安全校验逻辑、原生 `CdpClient.cs` / `CdpClient.swift` 或 `DEFAULT_CONFIG`）：

| 配置项 | 上游默认（继承自 `DEFAULT_CONFIG`） | 本 Fork 全新安装默认值 | 调整原因 |
| :--- | :--- | :--- | :--- |
| `telemetryModule` | `'auto'` | `'off'` | 默认关闭 Ch13 遥测与额度栏，停止初始化 `MetricsStore`、避免发起 `GetUserStatus` 及常态用量账本轮询 |
| `telemetryPassiveQuotaOnly` | `false` | `true` | 作为双保险；即使后续手动启用遥测，也阻断 `forceRefresh` 与主动调用 `cloudCodeService.retrieveUserQuotaSummary(...)` |
| `themeAutoUpdate` | `true` | `false` | 关闭已安装主题 DLC 的后台静默下载与自动覆盖更新 |
| `autoPromptCdpRelaunch` | `true` | `false` | 关闭未检测到 CDP 端口时的自动重启弹窗提示 |
| `storageGuard` | `'on'` | `'off'` | 关闭存储守卫的后台定时任务（默认每 5 分钟），避免定时 `lstat` 扫描本地会话/脑图目录及调用 `GetAllCascadeTrajectories` / `CheckHostIdleState` |
| `showDownloadableContent` | `true` | `false` | 关闭 Prism Dock 中的远端可下载内容目录展示，避免打开主题画廊、工作区或模块页签时自动请求远端 `dlc/manifest.json` |

> **说明**：
> - Ch5 思考翻译（`thoughtTranslate: 'off'`）与 Ch11 提示词建议（`features.ai: false`、`hiddenDockTabs: 'wallpaper,mascot,ai'`）在上游基线 `createFreshInstallConfig()` 中已默认关闭，本 Fork 保持不变。
> - **生效前提**：`createFreshInstallConfig()` 仅在**全新安装**（宿主机尚无既有插件 `config.json` 或备份文件）时生成默认配置。若宿主机已存在旧版 `config.json` 或备份，安装脚本会保留既有用户配置，需按上表手动核对修改。

---

## 3. 界面参考配图与待补充实测截图清单

> 路径合规说明：`assets/screenshots/` 目录已在 [`src/utils/sync-manifest.cjs`](../src/utils/sync-manifest.cjs) 的 `EXCLUDED_SYNC_PREFIXES` 中显式排除，不会被同步或打包进插件运行载荷，也不受仓库根目录文件白名单限制。

### 当前仓库已有展示图（上游基线）

<p align="center">
  <img src="../assets/screenshots/prism-dock-gallery.webp" width="100%" alt="Prism Dock 与主题画廊视图（上游基线展示图）" />
</p>
<p align="center"><sub>图 1：Prism Dock 右侧面板与主题画廊界面（上游基线展示图）。在本 Fork 全新安装默认配置下，可下载内容目录（<code>showDownloadableContent</code>）与主题自动更新（<code>themeAutoUpdate</code>）默认关闭。</sub></p>

<p align="center">
  <img src="../assets/screenshots/codex-flow-diff.webp" width="100%" alt="对话流与内联差异视图（上游基线展示图）" />
</p>
<p align="center"><sub>图 2：纯界面视觉与内联 Diff 展示（上游基线展示图）。关闭遥测与后台存储守卫后，仅停用额外数据采集与后台巡检，保留界面样式增强能力。</sub></p>

### 待补充的本机自测配图清单

当前 `assets/screenshots/` 中仅包含上游原有展示图，尚未放入本 Fork 的新增实测截图。如需补充个人实测图，可直接放入 `assets/screenshots/` 并替换为对应相对路径引用（以下为建议文件名，尚未创建）：

- `assets/screenshots/hardened-dock-system.png` — Prism Dock → System 页签默认开关状态截图（脱敏，无路径/账号信息）
- `assets/screenshots/hardened-schema-diff.png` — `git diff src/config/schema.cjs` 最小改动截图
- `assets/screenshots/hardened-gate-tests.png` — 本地静态安全门禁测试通过输出截图

---

## 4. 已知边界、残余触发条件与免责声明

### 4.1 架构边界

1. **仍依赖本地 CDP 调试端口挂载**：本项目核心机制仍通过向宿主快捷方式追加 `--remote-debugging-port=0` 并在本机回环地址使用 CDP `Page.*` / `Runtime.*` / `Target.*` 注入前端样式与脚本。
2. **快捷方式同步行为**：`autoPromptCdpRelaunch: false` 仅关闭无端口时的弹窗重启提示，**不会**停止守护进程检查或修补桌面/开始菜单快捷方式；如需关闭快捷方式修补，可在安装时传入 `--no-shortcuts` 或在运行环境中设置 `PRISM_DISABLE_SHORTCUT_SYNC=1`。
3. **本机安全门禁边界**：静态安全门禁可验证本仓库源码不修改 `app.asar` / 宿主二进制、不打开宿主 SQLite 数据库（如 `state.vscdb` 或 `conversations/*.db`）、不读写 OAuth 凭证、本地 HTTP 服务仅绑定 `127.0.0.1`。

### 4.2 残余触发条件（基于当前版本静态代码核实）

在 6 项低风险默认值均已生效的情况下，以下**非常态后台**路径在特定人工操作下仍可能触发对应行为：

1. **手动触发存储归档时的日志快照**：
   - 在用户**手动执行** `prepare-archive` 或 `archive-and-restart` 且存在未缓存的待归档会话时，`src/daemon/storage-guard-actions.mjs` 中的 `snapshotUsageBeforeArchive()` 未检查 `telemetryModule === 'off'`，仍可能调用 `fetchUsageRollupBatch` 并流式读取本地 `brain/<uuid>/.system_generated/logs/transcript.jsonl`（常态后台运行下因 `storageGuard: 'off'` 与 `telemetryModule: 'off'` 均不会触发）。
2. **首次打开 Prism Dock 的 `System → About` 页签**：
   - 前端打开 About 页签时会发送带显式 `channel` 参数的 `update-status` 请求；在 `src/daemon/repo-update-coordinator.mjs` 中，当本次会话尚未记录过检查时间时，会绕过 `autoUpdate: 'off'` 执行一次 `runUpdateCheck`（请求 GitHub Releases API；若为 Git 仓库还会执行 `git fetch`），并连带调用 `checkAndAutoUpdateThemes` 拉取远端 `dlc/manifest.json`（但因 `themeAutoUpdate: false` 不会自动下载或安装主题包）。
3. **其他显式手动触发的外联路径**：
   - 手动点击「检查更新 / 应用更新」、手动点击安装远程 DLC/主题、或手动开启翻译与 AI 模块并填写自定义接口地址时，会按对应功能发起 HTTPS 请求。
4. **本地封面缺失时的远端回退**：
   - 打开主题画廊加载封面时优先读取仓库自带的本地 `assets/covers/*.webp`；仅当本地封面文件缺失且存在官方 `coverUrls` 时才会回退拉取远端封面。

### 4.3 免责声明

- 本 Fork 仅旨在从技术配置层面减少非必要的后台轮询、本地目录元数据扫描与自动外联请求。
- 本项目与 Google LLC、Antigravity 团队无任何隶属、赞助或背书关系，亦非上游作者 `RMvdesi` 的官方发布版本。
- 静态代码审查与本地测试无法替代宿主官方服务条款解释，**不构成合规保证，亦不能保证避免任何上游条款争议、客户端兼容变更或平台风控限制**。
- 本项目按 GPL-3.0-only 以“按现状（AS IS）”提供，不附带任何明示或默示担保，使用者需自行评估并承担使用风险。

---

## 5. 本地门禁校验命令

在仓库根目录使用 Node.js 内置测试运行器直接执行静态安全、架构、仓库卫生与 Schema 契约门禁：

```powershell
node --test test/gates/security-redteam.test.mjs test/gates/architecture-fitness.test.mjs test/gates/repo-hygiene.test.mjs test/channel-registry-and-schema.test.mjs
```

# FreeToken Hub

> 本地优先的 AI 免费额度管理中心  
> A local-first dashboard for managing free AI quotas

[中文](#中文) · [English](#english)

**版本 / Version:** 1.0.0 (1)  
**包名 / Package:** `com.freetokenhub.app`  
**系统 / Android:** 8.0+ (minSdk 26 / targetSdk 34)  
**大小 / Size:** ~12.1 MB  
**下载 / Download:** [FreeToken Hub_1.0.0.apk](./FreeToken%20Hub_1.0.0.apk)  
**SHA-256:** `e0fdd142766255390218b61b851866516171394328ae913b70df7160058075f3`

---

## 中文

### 简介

FreeToken Hub 是一个本地优先的 AI 免费额度管理工具。它把 WorkBuddy、CodeBuddy 等平台的多个账号集中在一个 App 里：用浏览器完成官方授权，查看各平台积分和额度变化，记录每日领取结果，并在本机启动一个 OpenAI 兼容网关，把已授权的平台能力提供给 DSH GO 或其他兼容客户端使用。

应用不要求你把账号密码填进来，也不提供账号密码登录；授权通过平台官方登录页完成，凭证用 Android Keystore 加密保存在设备上。

### 功能

- **多平台多账号**：内置 WorkBuddy（国内/国际）与 CodeBuddy（国内/国际），支持一个平台添加多个账号，并可备注、删除和重新授权。
- **浏览器官方授权**：打开平台官方登录页，授权完成后自动接收结果并保存；支持检查授权状态、更新凭证和撤销本地授权。
- **积分 / 额度看板**：按平台和原始单位分别展示余额，不把积分、Credits、Tokens 和请求次数强行换算；支持到期日、7 天内到期提醒以及历史变化记录。
- **每日自动领取**：对已核实官方领取接口的平台执行自动签到，使用 WorkManager 定时调度；只把接口明确返回成功的结果记为成功，未核实接口的平台不会伪造结果。
- **本地 OpenAI 兼容网关**：手动启动后监听 `127.0.0.1`，提供 `/v1/models` 与 `/v1/chat/completions`，用本机已授权的 WorkBuddy / CodeBuddy 账号代理对话请求。
- **API Key 管理**：访问 Key 在本机生成，使用 Android Keystore 加密保存，完整 Key 只显示一次；请求日志只记录方法、路径、状态码和耗时，不记录 Key 或正文。
- **备份与恢复**：导出、导入账号备注、余额记录、领取历史与设置；备份不包含凭证和 API Key，恢复后需要重新授权。
- **后台服务**：前台服务运行本地网关，WorkManager 负责定时任务，并支持开机恢复调度。

### 适用场景

- 同时使用 WorkBuddy / CodeBuddy 的多个账号，希望在一个地方看每天还剩多少额度。
- 想随时记录和核对各平台积分，而不是靠记忆或手工表格。
- 希望把已授权的模型能力通过本机 OpenAI 接口接给 DSH GO 或其他客户端。
- 想把本机额度数据做定期备份，但不希望把凭证写进备份文件。

### 使用方法

1. 安装 APK（需要允许安装未知来源应用）。
2. 打开「平台」页，选择平台并添加账号，在浏览器中完成官方登录和授权。
3. 在「积分」页查看已同步的余额，或按提示手动记录真实数据；到期时间可单独填写。
4. 需要自动领取时，在「自动领取」页开启对应平台任务，并确认系统允许后台运行。
5. 需要调用接口时，到「API 管理」：
   - 生成并保存 API Key（只显示一次）；
   - 设置监听端口并启动本地服务；
   - 在 DSH GO 或兼容客户端中填写 Base URL `http://127.0.0.1:<端口>/v1`，填入刚生成的 Key，获取模型列表后保存。
6. 在设置页导出备份，或清空全部本地数据（不可恢复，需谨慎）。

### 数据与隐私

- 账号凭证使用 Android Keystore 加密后保存在本机，不写入普通数据库明文。
- API Key 同样加密保存，界面仅显示尾号。
- 调用日志只包含方法、路径、状态码和耗时，不记录 Key 或请求正文。
- 备份文件不包含凭证与 API Key；恢复备份会覆盖当前数据并清空已保存凭证。
- 本地网关默认只监听本机回环地址，手动启动后才会开放端口。

### 常见问题

**Q：为什么有的平台只能手动领取？**  
A：只有确认过官方公开接口的平台才会启用自动领取。接口不明确或未公开的平台只保留手动记录，避免应用编造成功结果。

**Q：为什么不同平台的积分不能合计？**  
A：积分、Credits、Tokens、请求次数的单位和价值不同，应用会按平台和原始单位独立展示，不做换算。

**Q：DSH GO 里怎么配置？**  
A：在模型设置中添加渠道，协议选 OpenAI 兼容，Base URL 填 `http://127.0.0.1:<端口>/v1`，API Key 填本应用生成的 Key，然后获取并勾选模型。

**Q：自动任务没有按时间执行？**  
A：后台任务由 WorkManager 调度，系统省电策略和冻结机制可能延迟执行；应用内也会提示不要保证精确时间。

### 权限说明

| 权限 | 用途 |
|---|---|
| `INTERNET` / `ACCESS_NETWORK_STATE` | 访问平台官方接口、检查网络状态 |
| `POST_NOTIFICATIONS` | 本地网关和后台任务通知 |
| `RECEIVE_BOOT_COMPLETED` | 开机后恢复定时任务 |
| `WAKE_LOCK` | 后台任务执行期间保持运行 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` | 本地 API 服务前台运行 |

### 版本信息

- 版本：1.0.0（versionCode 1）
- 包名：`com.freetokenhub.app`
- APK：`FreeToken Hub_1.0.0.apk`
- APK 大小：12,090,784 字节（约 12.1 MB）
- SHA-256：`e0fdd142766255390218b61b851866516171394328ae913b70df7160058075f3`

---

## English

### Overview

FreeToken Hub is a local-first dashboard for managing free AI quotas. It keeps multiple WorkBuddy and CodeBuddy accounts in one Android app: authorization is completed on each platform's official login page, balances and daily claims are tracked locally, and an optional OpenAI-compatible gateway exposes your authorized platform accounts to DSH GO or any other compatible client.

You never enter your account password into the app. Credentials are encrypted on-device with Android Keystore, and the app only opens the platform's official authorization page.

### Features

- **Multiple platforms and accounts**: built-in support for WorkBuddy (China/Global) and CodeBuddy (China/Global), with multiple accounts per platform, notes, removal, and re-authorization.
- **Official browser authorization**: complete login and consent on the platform's official page, then return to the app. Authorization can be checked, refreshed, or revoked locally.
- **Balance dashboard**: balances are shown per platform and in their original units; credits, tokens, and request counts are never forced into a single number. Supports expiry dates, a "expiring within 7 days" reminder, and balance history.
- **Daily auto-claim**: automatic check-in runs only for platforms with verified official endpoints, scheduled through WorkManager. Results are counted as successful only when the API explicitly confirms them; unverified platforms are never faked.
- **Local OpenAI-compatible gateway**: starts manually on `127.0.0.1` and serves `/v1/models` and `/v1/chat/completions`, proxying requests through your authorized WorkBuddy / CodeBuddy accounts.
- **API key management**: access keys are generated on-device, encrypted with Android Keystore, and shown in full only once. Request logs contain method, path, status, and latency — never keys or request bodies.
- **Backup and restore**: export/import account notes, balance history, claim history, and settings. Credentials and API keys are excluded; after restoring, accounts must be authorized again.
- **Background operation**: a foreground service runs the local gateway, WorkManager handles scheduled tasks, and scheduling can be restored after reboot.

### Who it is for

- People using several WorkBuddy / CodeBuddy accounts who want one place to check remaining quotas.
- Anyone who wants to record and verify balances instead of keeping notes by hand.
- Users who want to expose authorized models through a local OpenAI interface for DSH GO or another client.
- Users who want periodic local backups without putting credentials in the backup file.

### Getting started

1. Install the APK (allow installation from unknown sources if prompted).
2. Open the Platforms page, add an account, and complete login/consent in the browser.
3. Open the Balance page to view synced balances or record real data manually; expiry dates can be set per entry.
4. For automatic claims, enable the platform task on the Auto Claim page and allow background execution.
5. To use the gateway, open API Management:
   - generate and store an API key (shown once);
   - set the port and start the local service;
   - in DSH GO or another OpenAI-compatible client, use Base URL `http://127.0.0.1:<port>/v1`, enter the generated key, then fetch and select models.
6. Use Settings to export a backup or clear all local data (irreversible — use with care).

### Data and privacy

- Account credentials are encrypted with Android Keystore and stay on the device.
- API keys are encrypted as well; the UI only shows the last characters.
- Gateway logs contain method, path, status, and latency only — never keys or request bodies.
- Backups exclude credentials and API keys. Restoring a backup replaces current data and clears saved credentials.
- The local gateway binds to loopback and only starts when you start it manually.

### FAQ

**Q: Why can some platforms only be claimed manually?**  
A: Automatic claims are enabled only where an official, verified public endpoint exists. Platforms without one keep manual tracking, so the app never fabricates a successful result.

**Q: Why are balances from different platforms not added together?**  
A: Credits, tokens, and request counts have different units and value. The app shows each platform in its own original unit.

**Q: How do I configure DSH GO?**  
A: Add an OpenAI-compatible channel, set Base URL to `http://127.0.0.1:<port>/v1`, enter the API key generated by this app, then fetch and select models.

**Q: Why did the scheduled task not run on time?**  
A: WorkManager schedules are subject to Android battery optimizations and app freezing. Timing is best-effort, not exact.

### Permissions

| Permission | Purpose |
|---|---|
| `INTERNET` / `ACCESS_NETWORK_STATE` | Call official platform APIs and check connectivity |
| `POST_NOTIFICATIONS` | Gateway and background task notifications |
| `RECEIVE_BOOT_COMPLETED` | Restore scheduled work after reboot |
| `WAKE_LOCK` | Keep processing during background tasks |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` | Run the local API gateway as a foreground service |

### Build information

- Version: 1.0.0 (versionCode 1)
- Package: `com.freetokenhub.app`
- APK: `FreeToken Hub_1.0.0.apk`
- APK size: 12,090,784 bytes (~12.1 MB)
- SHA-256: `e0fdd142766255390218b61b851866516171394328ae913b70df7160058075f3`

---

> 功能说明基于 APK 解包信息整理，未修改应用二进制。 / Feature descriptions are based on APK inspection; the app binary is unmodified.

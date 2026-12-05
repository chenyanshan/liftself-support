# LiftSelf — 离线力量训练日志

**为自己而练。**

LiftSelf 是 HIHIHIAI Studio 开发的 iOS 和 Android 力量训练日志，以本地存储为主，无广告，无需注册 LiftSelf 账号。核心记录可离线使用，支持兼容的 Strong / Hevy 训练历史 CSV，Pro 为可选一次性买断，无订阅。

本仓库由开发者维护，提供 [LiftSelf](https://hihihiai.com/zh/liftself) 的使用说明与反馈入口。

LiftSelf Android 版已可从[官网下载](https://hihihiai.com/zh/liftself#download)：正式签名 ARM64 APK，版本 1.0.2 (22)，要求 Android 7.0 或更高版本。此直装包暂不提供 Pro 购买，也不代表已在 Google Play 上架。

iOS 版已在 App Store 上线，包含 Apple Watch 配套应用；Wear OS 版暂未公开提供下载。最新版本与各平台状态以官网下载页为准。

- 免费：无限训练记录、历史与模板，7 个自建动作，30 天图表，导入导出及完整备份。
- Pro：无限自建动作和 12 周／一年／全历史分析，一次性买断。
- 计划美区价格：首次公开上架后 30 天内 $14.90，之后 $19.90，以商店当地结算价格为准。这不是每位用户安装后的 30 天试用。
- 存储：本机为主；iPhone 私人 iCloud 同步包含已保存的模板和已完成训练历史，默认开启，可关闭。使用同一 Apple 账号的新 iPhone 可自动恢复已同步的记录。Android 无 iCloud / Google Drive 同步，使用文件导入导出。
- 迁移：先保留原 CSV，再在“设置 → 我的数据 → 备份与恢复 → 导入数据”预览日期、动作类型、单位与时区，确认后检查历史。CSV 不迁移原账号、完整模板库或所有附件。导入后可选择一次训练，编辑并保存为模板。
- 社交：没有动态、关注、点赞和排行榜；可自行选择分享训练图片。

## 换 iPhone，需要先手动导出吗？

已同步的记录不需要。先让旧 iPhone 联网完成 LiftSelf iCloud 同步；在新 iPhone 登录同一 Apple 账号、允许 LiftSelf 使用 iCloud，打开更新后的 App 并保持同步开启。等待已上传的模板和已完成训练历史自动恢复，包括训练名称、日期、组记录、重量和次数。清除旧手机前，先核对新手机上的记录。同步需要网络和可用的 iCloud 空间。

JSON 可作为额外恢复副本，并迁移照片、训练备注等仅保存在本机的日志内容。尚未上传的修改、Android、跨平台迁移，以及关闭或无法使用 iCloud 同步时，需要文件导出与导入。具体同步范围见[数据与备份说明](guides/data-and-backups.md#moving-to-a-new-iphone)。

## 从原测试版迁移

如果用过之前的测试版，请保留原 App，把完整 JSON 备份存到 App 之外。用 LiftSelf 预览并恢复该文件，核对训练记录和模板后再移除旧安装。购买权益仍绑定原 App 与原商店账号。

[英文完整迁移指南](guides/strong-hevy-import.md) · [数据与备份说明](guides/data-and-backups.md) · [中文支持](https://hihihiai.com/zh/liftself/support) · [隐私政策](https://hihihiai.com/zh/liftself/privacy)

公开 Issue 请提供版本、机型、复现步骤、预期与实际结果，只使用虚构样本或已遮盖截图。不要上传完整训练导出、备份、购买凭据、账号或健康信息。私密问题联系 support@hihihiai.com，先提供问题描述，不要直接发送完整日志。

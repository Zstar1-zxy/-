# YouTube观看一分钟就卡着不动？Revanced Manager打补丁五分钟修复
https://blog.zstarone.cc/posts/youtube-revanced-gmscore-spoof-video-streams-v2/   也可去这个网址看

## 案发现场：你是不是也遇到了这个"一秒功退"的画面？

每次看视频正起劲，进度条一分钟不到，画面就突然停住，怎么点都不继续播放。

这不是你的错，也不是家里的 WiFi 不行，而是 YouTube 针对第三方客户端的兼容性策略变化，导致视频流在一分钟左右中断。

![](images/case-buffering.webp)

本指南将手把手带你用最新的补丁工具，把"阵亡"的 YouTube 重新救活。

---

## 第一步：清扫战场与准备物料（核心避坑区）

在开始操作前，准备工作不能省。

**清理旧应用**：如已过时的 YouTube ReVanced 或旧版 Vanced / microG，确保设备干净，为安装第三方客户端腾出空间，避免和旧版本产生冲突。

### 下载核心工具（请认准官方渠道！）

1. **ReVanced Manager**（打补丁工具）
   https://revanced.app/download

2. **GmsCore**（最新稳定版）
   https://github.com/ReVanced/GmsCore/releases

3. **YouTube 原版 APK**
   前往 https://www.apkmirror.com/ 搜索下载（具体版本号见下文）

---

## 第二步：地基铺设（GmsCore 配置）

1. 安装刚才下载的 GmsCore 并打开，登录你的 Google 账号。
2. 防止国产系统"自我优化"清理进程：
   进入手机设置 → 电池/电量管理 → 找到 GmsCore → 允许"无限制"/"允许后台运行" → 关闭电量优化保护。

---

## 第三步：核心手术（版本对照与打补丁）

1. **查看 Manager 推荐的版本号**
   打开 ReVanced Manager → Patcher（补丁器）→ Select an application（选择应用），看右上角推荐的目标版本（Suggested: vXX.XX.XX）。

   ![](images/suggested-version.webp)

2. **去 APKMirror 精准下载（避坑关键）**
   在 APKMirror 搜索刚才看到的版本号：
   - ❌ 千万别下：带 `bundle` 或 `APKs` 字样的组合包
   - ✅ 一定要下：`APK` 格式的纯净安装包

   ![](images/apkmirror.webp)

3. **打补丁**
   下载完成后回到 Manager，点击右下角 Storage（存储），导入下载好的 YouTube APK。

   ![](images/import-apk.webp)
   进入补丁列表（Patches），除了默认勾选的选项，**必须新增勾选**：
   - GmsCore support（GmsCore 支持）
   - Spoof client（伪装客户端）
   - Spoof video streams（伪装视频流）

   点击 Done 开始打补丁，稍等两三分钟，完成后点击 Install 安装应用。

---

## 第四步：后续微调（最重要的设置）

应用安装后，第一步立即打开设置进行调整：

1. 打开新安装的 YouTube ReVanced，依次进入 `Settings` → `ReVanced Settings` → 下拉找到 `Miscellaneous`（杂项）。
2. 找到 **Spoof client** 选项，把 Default Client（默认客户端）改为 **Android VR**。

   ![](images/spoof-streams.webp)
3. 保存设置，强制杀掉后台并重启应用。
4. 正常使用一段时间，观察是否恢复稳定播放。

---

## 疑难解答与关联

Google 和 ReVanced 之间的攻防是长期拉锯战。如果本篇教程失效，大概率是版本更新导致适配问题，建议关注开发者仓库的最新 issues。

如遇到无法登录 / 闪退等问题，欢迎在本仓库提交 [Issue](../../issues) 反馈。

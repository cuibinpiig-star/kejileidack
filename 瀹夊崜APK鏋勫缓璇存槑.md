# 科技突破雷达 Android APK 构建说明

## 先说明当前版本范围
这是 Android 原生客户端原型：包含 RSS 信息刷新、主题筛选、规则信号评分、WorkManager 周期检查和本地通知。

它还不是完整的全球科技投资情报系统：目前没有接入原参考项目的全部 7 个采集器，也没有完成论文/专利/临床试验数据库、上市公司供应链映射、财务敏感性模型或实时行情分析。当前分数是关键词规则，不是 AI 事实核验或买卖建议。

## 用 GitHub Actions 云端生成 APK（无需本地 Android Studio）
1. 在 GitHub 新建一个空的 Public 或 Private 仓库，例如 `tech-breakthrough-radar-android`。
2. 将本压缩包解压，进入其中的 `TechBreakthroughRadar` 文件夹。
3. 把该文件夹内的全部内容上传到仓库根目录。必须保留 `.github/workflows/build-apk.yml` 路径。
4. 上传完成后打开仓库的 **Actions** 页面。
5. 选择 **Build Android APK** 工作流，点击 **Run workflow**。
6. 等待任务完成，打开绿色成功的运行记录，在 **Artifacts** 区域下载 `TechBreakthroughRadar-debug-apk`。
7. 解压下载的 artifact，得到 `app-debug.apk`，发送到安卓手机安装。

## 直接在电脑构建
- 安装 Android Studio 稳定版、JDK 17、Android SDK 35。
- 用 Android Studio 打开本项目根目录（含 `settings.gradle.kts` 的目录）。
- 等待 Gradle Sync，执行 `:app:assembleDebug`。
- APK 输出路径：`app/build/outputs/apk/debug/app-debug.apk`。

## 手机安装提示
- Android 安装时允许该来源安装未知应用。
- 首次启动允许通知权限。
- 如需后台提醒，在系统设置中允许通知，并视手机省电策略允许后台运行。
- WorkManager 的周期任务受 Android 系统调度影响，最短周期通常约 15 分钟，不保证秒级实时或必达。

## 项目技术参考
参考仓库： https://github.com/OrangeViolin/tech-radar
该仓库是 Node.js 采集脚本 + Claude Code Skill，并非 Android 工程；本客户端是独立 Android 原型，尚未将原仓库全部采集器移植进来。

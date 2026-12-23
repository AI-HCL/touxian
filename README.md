# 偷闲 · Touxian

> 这么说，你也想偷一下闲。

## 一个懒人的自白

事情的起因很简单：**我太懒了，实在不想手机里装一堆 App 了。**

- 想看漫画，要翻漫画软件；想起刚才看到哪，还得先找图标；
- 想看个视频，退出漫画，点开另一个；
- 耳朵想听有声书了，关掉视频，再开一个；
- 手还想放首歌当背景——对不起，图标找不着了。

图标越攒越多，桌面的页数也越来越厚，看十分钟内容，光切换 App 就花了两分钟。**这不是娱乐，这是在做应用间的折返跑。**

于是干脆写了一个叫「偷闲」的东西：把 **漫画、视频、有声书、音乐** 四件事塞进同一个 App 里。目标很朴素——**少装一个 App，多偷一分钟闲；少点一次图标，少操一份心。**

## 正经介绍一下（就一句）

**偷闲（Touxian）** 是一个开源的 Android 四合一聚合应用。它和「阅读（Legado）」「洛雪音乐（LX Music）」是同一类软件：**应用本身只是一个阅读器 / 播放器外壳，不生产、不存储、不分发任何内容；你在这里看到什么，由你所启用的「源（Source）」决定。** 源失效了就换一个源，应用本身照常使用——人可以不勤快，源不能不多备几个。

[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4)](https://developer.android.com/jetpack/compose)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 功能特性

- **四合一，模块相互独立**：漫画、视频、有声书、音乐各自独立成 feature 模块，互不依赖；底层共用统一的模型、数据层和源接口。
- **源驱动（Source-driven）**：所有站点适配都收敛到统一的 `Source` 接口（`search` / `detail` / `chapters` / `pages`），上层只认数据、不认站点。
- **源管理**：在「我的 → 源管理」里查看、启停、排序和切换各分区的源；源清单一处维护，界面自动同步。
- **多源聚合搜索与兜底**：有声书等分区支持多源同时搜索、结果按耗时与优先级排序去重；收藏或历史里的条目在原源失效时，可跨源补全候选再播。
- **漫画阅读器**：支持大图解码与缩放（SubsamplingScaleImageView + image-decoder）、章节浏览与本地记录。
- **视频与音频播放**：基于 **Media3（ExoPlayer）**，支持 HLS 流、续播进度、播放队列与媒体会话；播放归属隔离，避免不同分区间“串台”。
- **下载与投屏**：内置离线下载模块与 DLNA 投屏模块（UPnPCast）。
- **本地数据持久化**：使用 **Room** 保存历史、进度、收藏与偏好，带显式数据库迁移。
- **现代化 UI 与性能**：**Jetpack Compose + Material 3** 界面，内置 Baseline Profile 与 Macrobenchmark 性能基准。

## 关于「源」

源分两类：

| 类型 | 状态 | 说明 |
|---|---|---|
| 内置源（Kotlin 实现） | 已实现 | 编译进 APK，直接继承 `Source` 基类，用 Kotlin 写搜索、详情、章节、解析逻辑，速度最快 |
| 外挂 JS 脚本源 | 规划中（设计定案） | 目标是手机上直接导入 `.js` 脚本加源、不用重新编译；代码尚未落地，欢迎参与 |

**加内置源的方式**：

1. 在 `core/source` 下实现一个继承 `Source` 的类（参考 `sites/` 目录下已有实现）；
2. 在 `app/.../SourceCatalog.kt` 里把工厂加进对应分区的列表——这是全 App 唯一维护源清单的地方，加完源管理页和计数自动生效。

源码中还有一个命令行自检工具（`core/source/.../cli/`），可以在电脑上批量跑源的自测，验证解析链路是否正常。

> 提示：第三方站点随时可能改版或关停，源失效是这类软件的常态。本仓库欢迎提交源的修复 PR，但 **仓库与 README 不为具体第三方站点的可用性作保证，也不直接附带未经授权的聚合源链接**。

## 版本说明

工程内置两个 flavor（维度 `edition`）：

- **`free`**：精简版（应用内版本号后缀标为 `-free`），保留基础源，界面与源管理更克制，适合作为公开发布版本。
- **`full`**：自用完整版，包含完整的自用源配置，主要用于作者日常使用和开发调试。

两者核心代码一致，区别只在 `SourceCatalog` 与相关偏好注入。

## 下载与安装

- **系统要求**：Android 8.0（API 26）及以上；发布包默认针对 `arm64-v8a` 真机。
- **APK 获取**：后续会在 [GitHub Releases](../../releases) 提供打包好的安装包；当前仓库处于初期整理阶段，也可按下文自行编译。

## 从源码构建

环境要求：**JDK 17+**、Android SDK（compileSdk / targetSdk 37），Gradle 版本由仓库 Wrapper 指定。

```bash
# 精简版调试包（模拟器/真机通用）
./gradlew :app:assembleFreeDebug

# 精简版发布包（开启 R8 混淆与资源收缩；未配置 release 密钥库时回退 debug 签名）
./gradlew :app:assembleFreeRelease

# 自用完整版
./gradlew :app:assembleFullDebug
```

### 模块结构

```text
app                 壳层与界面装配、源目录、聚合搜索
core/model          统一数据模型（Content / Chapter / Kind 等，纯 Kotlin）
core/data           Room 数据库、书架/进度/偏好持久化
core/source         源接口与内置源实现、网络请求与解析工具、CLI 自检
core/extract        媒体地址提取辅助
core/parse          解析辅助
feature/comic       漫画模块
feature/video       视频模块
feature/audio       有声书与音乐模块
feature/download    离线下载模块
feature/cast        DLNA 投屏模块
benchmark           Macrobenchmark 性能测试
baselineprofile     Baseline Profile 生成
```

## 路线图

- [x] 四区基础功能与模块化拆分
- [x] 多源管理、聚合搜索、跨源进度与播放隔离
- [x] 下载与 DLNA 投屏模块
- [ ] 开源仓库整理、GitHub Releases 发布安装包
- [ ] 外挂 JS 脚本源导入（手机免编译加源）
- [ ] 更完善的漫画书架入口与跨设备数据备份

## 免责声明

1. 本项目是一个开源的阅读器 / 播放器框架，**不存储、不上传、不分发任何漫画、视频、音频或文字内容**，也不提供内容资源。
2. 所有内容均来自第三方公开网络页面或接口，由用户自行启用和维护的「源」解析获得；源的规则与第三方站点的版权归属由各自权利人所有。
3. 本项目仅供学习与技术交流使用，请勿用于商业盈利或任何违反当地法律法规的用途。
4. 如果某个源指向的内容侵犯到了您的商业权益或其他合法权益，或者您对项目有任何想法、意见或建议，**都可以直接给作者留言**：在 [GitHub Issues](../../issues) 开个帖子即可，作者看到会跟进处理，确认侵权的源会在代码中移除；由第三方源本身造成的纠纷与作者无关。
5. 使用第三方源可能产生网络流量、访问限制或内容失效等问题，风险由使用者自行承担。

## 开源协议与致谢

- 本项目采用 **MIT License** 开源（见 [LICENSE](LICENSE)）。
- 主要依赖：Jetpack Compose、Room、Media3、OkHttp、Jsoup、SubsamplingScaleImageView、image-decoder（Tachiyomi 图像解码库）、UPnPCast 等，各库遵循其原有许可证。
- 「空壳 + 源」的思路受到开源社区优秀项目 **阅读（Legado）**、**洛雪音乐（LX Music）** 等作品的启发，在此致谢。

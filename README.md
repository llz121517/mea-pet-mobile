# MeaPet —— 梅尔桌宠

Android 上的 Live2D AI 桌宠

本项目由 [suan-11/mea-pet-public](https://github.com/suan-11/mea-pet-public) 衍生。

Wish Coding 项目

推荐使用功能更加丰富的[社区版本](https://gitee.com/flexiatom/mea-pet-mobile-fork-fo-pr)，支持单向数据导入。

---

## 功能

- **Live2D 模型** — Cubism SDK 渲染，支持触摸交互、视角跟随与分区语音反馈
- **AI 聊天** — OpenAI 兼容 API（可自建中转），多轮对话、System Prompt、记忆上下文注入；助手回复支持 Markdown / LaTeX 渲染，气泡文字可长按选择复制；聊天记录本地持久化、分页加载，工具轮次可连续回复、插队发送或停止，发送给模型的上下文可按容量压缩。
- **本地记忆** — 自动 / 工具模式下由模型使用记忆工具检索与管理记忆，工具写入按轮次暂存处理，删除支持撤销；不支持工具调用的端点会回退到只读关键词注入。只读模式只做关键词注入，关闭模式不注入。启用自动摘要时，仅在工具模式的成功轮次后独立触发。
- **联网工具** — 可选启用网页搜索与正文读取，默认关闭；支持 DeepSeek、AnySearch 或自动选择，Auto 在服务请求失败或超时时尝试下一家。更多配置与隐私说明见 [联网工具实现参考](docs/archive/design/2026-11-19-web-search-plan.md)。
- **本地语音合成（TTS）** — 梅尔音色端侧离线朗读，完全不走云端；模型按需下载或从本地 zip 资源包导入，主界面 / 悬浮窗可独立开关，支持语速调节与喇叭快捷静音
- **背景壁纸** — 主界面聊天背景支持相册选图与模糊调节（仅主界面生效，悬浮窗保持透明）
- **聊天气泡透明度** — 主页气泡透明度可调（20%–100%）
- **多主题配色** — Material You 动态取色 + 多套预设色板，支持浅色 / 深色 / 跟随系统；浅色配色已通过 WCAG 对比度校验
- **悬浮窗模式** — 前台 Service 浮窗常驻，拖拽 / 捏合缩放；双击唤起悬浮菜单（关闭悬浮窗 / 唤起输入 / 锁定 / 透明度），快速三击直接关闭；悬浮窗内可直接输入聊天，AI 回复以带尾巴的气泡显示在人物旁，配色跟随主题
- **检测更新** — 启动静默检查 GitHub Releases；关于页可手动检测
- **隐私合规** — 首次启动授权弹窗；可查看隐私政策、导出日志、取消数据采集授权

## 开始使用

### 前置要求

| 项目 | 要求 |
|------|------|
| **Android 版本** | 8.0（API 26）或更高 |
| **API 端点** | 一个 OpenAI 兼容的 API 端点（可自部署或使用第三方服务） |
| **Live2D Cubism Core** | 需自行下载（见下方说明） |
| **构建工具**（手动编译需要） | JDK 21+、Android SDK 36+、Gradle（可使用 wrapper） |

### 获取方式

#### 方式一：下载发行版（推荐）

从 [Releases](https://github.com/llz121517/mea-pet-mobile/releases) 页面下载最新的 APK 直接安装，无需自行编译。

#### 方式二：手动编译

**1. 克隆仓库**

```bash
git clone https://github.com/llz121517/mea-pet-mobile.git
cd mea-pet-mobile
```

**2. 下载 Live2D Cubism Core**

MeaPet 依赖 Live2D Cubism Core 原生库，受 Live2D 专有软件许可协议保护，**不随仓库分发**。你需要手动下载并放入项目：

1. 前往 [Live2D 官方下载页](https://www.live2d.com/download/cubism-sdk/download-java/) 下载 **Cubism 5 Java SDK**
2. 解压后找到 `Core/android/Live2DCubismCore.aar`
3. 将 `Live2DCubismCore.aar` 复制到本项目的 `app/libs/` 目录

```
MeaPet/
└── app/
    └── libs/
        └── Live2DCubismCore.aar   ← 手动放入
```

**3. 编译 APK**

```bash
./gradlew assembleDebug
```

**4. 安装**

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### 配置

应用安装后，在设置页按分组配置。设置页采用二级导航：根页为「提供商 / 对话 / 外观 / 语音 / 关于」五个功能域入口（每项显示当前状态摘要，如模型名、主题、发声开关、版本号），点入对应子页进行详细设置；隐私政策全文在「关于」再往里一层。

#### 提供商

**API 配置**：

| 字段 | 说明 |
|------|------|
| **API Key** | API 密钥。**可留空**——本地模型（Ollama / LM Studio 等）无需鉴权；云端服务缺 Key 会在请求时提示填写 |
| **API 地址** | OpenAI 兼容的 API 基础 URL（含版本路径，如 `/v1`、`/v4`；地址原样使用，不自动附加版本号） |

**模型参数**：

| 选项 | 说明 |
|------|------|
| **模型** | 使用的模型名称（如 `gpt-4o-mini`）；也可点「获取模型列表」从端点拉取后点选 |
| **Temperature** | 生成温度 (0.0–2.0) |
| **最大 Token** | 单次响应最大 Token 数 |
| **上下文窗口（Token）** | 模型一次请求可容纳的输入与输出总量。留空自动探测；手动值优先于探测结果，无法探测时使用兜底值。实际使用约为填写值的 85%，本地推理服务请按实际加载的窗口填写。可点「重新检测」清除手动值并重新探测；下方显示当前生效值与来源（手动 / 探测 / 兜底）。 |

**联网搜索**：默认关闭。联网开关与记忆设置相互独立：只要开启且聊天端点支持 function calling，模型即可使用 `web_search` 搜索公开网页、用 `web_fetch` 读取正文，无论记忆检索方式是自动 / 工具 / 只读 / 关闭，也无论记忆总开关是否打开（记忆关闭时只是不注入记忆）。可选自动 / DeepSeek / AnySearch；可配置独立 API Key，Auto 在服务请求失败或超时时按顺序尝试下一家。DeepSeek Key 留空时，符合条件的官方聊天端点可安全复用聊天 Key；AnySearch Key 留空时使用匿名模式。详细行为见 [联网工具实现参考](docs/archive/design/2026-11-19-web-search-plan.md)。

#### 对话

**System Prompt**：编辑人设提示词；「恢复默认」一键还原内置人设（二次确认）。

**记忆系统**：

| 选项 | 说明 |
|------|------|
| **启用记忆** | 总开关。关闭后不注入或检索记忆；已保存的记忆和对话不会删除。 |
| **检索方式：自动 / 工具** | 模型按需调用记忆工具；端点不支持工具调用时，两种模式都会退回只读关键词注入。工具写入按轮次暂存处理，删除支持撤销。 |
| **检索方式：只读** | 内部模式名 `TEXT`（兼容旧配置）。按关键词向发给模型的用户消息副本注入相关记忆，只读，不创建、更新或删除记忆；注入内容不写入会话历史。 |
| **检索方式：关闭** | 不向模型注入或检索记忆。 |
| **自动摘要** | 在工具模式成功完成的对话轮次后，按设定间隔独立整理短期记忆为长期记忆；只读模式、关闭模式及端点回退不触发自动摘要。 |
| **摘要轮次** | 自动摘要的间隔（3–30，默认 10）。 |

> 事实与特质类记忆会作为稳定的人设参考保留。旧数据迁移时，历史记录中已废弃的记忆操作字段会被忽略；升级不会清空现有记忆或会话。

#### 外观

**背景壁纸**：从相册选一张图片作为主界面聊天背景（实时生效；仅主界面生效，悬浮窗保持透明）；「恢复默认」回到主题纯色。同一小节提供 **背景模糊** 滑杆（0–100%），GL 内实时模糊，缩略图预览同步。
**聊天气泡透明度**：滑杆调节用户 / 助手 / 系统气泡透明度（20%–100%，默认不透明）。
**主题**：

| 选项 | 说明 |
|------|------|
| **主题模式** | 跟随系统 / 浅色 / 深色 |
| **使用系统动态颜色** | Android 12+ 可用 Material You 动态取色；关闭后可选预设主题色 |
| **颜色预设** | 多套预设主题色板 |

#### 语音（TTS）

本地 VITS 语音合成，回复以梅尔音色端侧朗读（离线、不走云端）。模型不打包进 APK，首次使用需先就绪语音模型。

**语音模型**（状态卡）：6 个文件、约 84MB —— `model.onnx` / `tokens.txt` / `lexicon.txt` / `fsts/{phone,date,number}.fst`。

| 操作 | 说明 |
|------|------|
| **下载模型** | 从 GitHub Releases 拉取上述 6 个文件（约 84MB；ONNX Runtime 原生库随 APK 打包，无需下载），支持断点续传 |
| **从本地导入** | 网络受限无法访问 GitHub 时，从本地 zip 资源包导入（详见下文「本地导入」）。导入完成后自动切换为就绪状态 |
| **删除模型** | 已就绪时显示，删除模型释放空间（会同时关闭语音开关） |

**发声**（模型就绪后开放，未就绪置灰）：

| 选项 | 说明 |
|------|------|
| **主界面语音** | 对话回复在主界面朗读 |
| **悬浮窗语音** | 悬浮窗回复朗读 |
| **语速** | 滑杆调节朗读速度 0.5x–2.0x（半速 / 原速 / 双倍速） |

**在线下载**：远端以**平铺文件名**上传（GitHub Release 里是 `model.onnx`、`lexicon.txt`、`tokens.txt`、`phone.fst`、`date.fst`、`number.fst`），App 下载后落到 `filesDir/tts_model/`，3 个 `.fst` 仍保留在 `fsts/` 子目录。

**本地导入**：从 [Releases · tts-resource-pack](https://github.com/llz121517/mea-pet-mobile/releases/tag/tts-resource-pack) 下载 `tts-model-v1.zip` 到手机后选择导入。

资源包 zip 约定格式（**保持 `fsts/` 目录结构**）：

```
model.onnx  tokens.txt  lexicon.txt  fsts/phone.fst  fsts/date.fst  fsts/number.fst
```

导入规则：**6 个文件全量导入**；兼容条目平铺，或整体套一层顶层目录（如 `tts-model-v1/`）两种打包方式。原生库（`libonnxruntime.so` 等）随 APK 分发，资源包无需携带。

> 升级提示：1.7.x 的旧版 4-ONNX 模型包升级到 1.8.0 后会在 App 启动时被自动清理（同时关闭主界面与悬浮窗两个语音开关），必须重新下载 / 导入（约 84MB）。

#### 关于

「关于」子页集中了应用信息、更新与隐私入口：

- **应用信息** — 版本号与构建时间（构建时注入）、技术栈等。自动构建的版本号末尾带 9 位提交短哈希（如 `1.9.0-1a2b3c4d5`），便于对照具体提交。
- **更新** — 启动时静默检测新版本，发现更新才提示（可在子页关闭）；此处也可手动「检查更新」（按钮 + 进度 + 结果文案与发布页链接）。
- **隐私与数据** — 查看隐私政策全文（再往里一层）；导出日志（含设备 / 版本头信息、native 崩溃 tombstone、logcat），便于反馈问题；友盟统计 SDK 授权管理（可查看授权状态，取消授权后立即退出，确保停止上报）。

## 发布（GitHub Actions 自动打包与签名）

推 `v<版本>` tag 即自动构建签名并发布 Release，标题形如 **`v<版本> / <tag 日期>`**（如 `v1.9.0 / 2026.11.22`）。
构建复用 [`tools/build-release.sh`](tools/build-release.sh)，与本地产物同名同规则。

**版本号与构建时间**：`tools/build-release.sh` / `tools/build-release.ps1` 会把当前提交的 9 位短哈希通过 `-PversionSuffix` 传给 gradle，拼到 `versionName` 末尾（形如 `1.9.0-1a2b3c4d5`），便于从安装包反查提交；`dist/` 产物命名保持 `MeaPet-v<基础版本>-<ABI>.APK` 不变。手动构建（Android Studio / `gradlew assembleDebug`）不带该属性，`versionName` 保持 `1.9.0`。构建时间由 `app/build.gradle.kts` 以 epoch 毫秒时间戳注入 `BuildConfig.BUILD_TIME`，在「关于」页版本号下方按设备当前时区展示。

**一次性配置**：Settings → Environments 新建 **`keystore`**，加 secrets：

| Secret | 内容 |
| --- | --- |
| `KEYSTORE_BASE64` | 签名 keystore 文件的单行 base64（见下方命令） |
| `KEYSTORE_PASSWORD` | keystore 主密码（`storePassword`） |
| `KEY_ALIAS` | 签名 key 别名（`keyAlias`） |
| `KEY_PASSWORD` | 签名 key 密码（`keyPassword`） |

```bash
base64 -w0 release.keystore    # Linux / macOS / Git Bash
```

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes('release.keystore'))   # Windows PowerShell
```

`local.properties` 不入库，CI 以 `local.properties.example` 为模板生成，改公共配置请直接改模板。
CI 不再注入友盟 AppKey，且友盟门控默认关闭（`umeng.enabled=false`），CI 产物不含统计 SDK；需要统计构建时请显式传 `-Pumeng.enabled=true` 并自行提供 AppKey。

**发布**：`git tag v<版本> && git push origin v<版本>`（如 `git tag v1.9.0`）

- tag 须在 `main` 上、且与 `versionName` 一致，否则不发布；`versionCode` 建议递增（未递增只告警）。
- 带后缀的 tag（如 `v1.9.0-beta1`）照常发布，但标为 pre-release：不占 Latest，也不影响「检测更新」。
- 重跑幂等（已存在的 Release 更新标题/正文并覆盖 APK）。
- 本地预览正文 / 自检：`python tools/release_meta.py --tag v<版本> --notes-file -`、`python tools/test-release-meta.py`

## 文档

| 内容 | 位置 |
|------|------|
| 文档地图（**先看这里**） | [`docs/README.md`](docs/README.md) |
| 待办与代码审查遗留项 | [`docs/TODO.md`](docs/TODO.md) |
| 语音合成（TTS）设计、模型包与生成管线 | [`docs/tts/`](docs/tts/) · [`tools/tts/README.md`](tools/tts/README.md) |
| 1.8.0 真机验收记录（已归档） | [`docs/archive/checklists/2026-11-15-tts-device-test-1.8.0.md`](docs/archive/checklists/2026-11-15-tts-device-test-1.8.0.md) |
| 旧版本迁移（1.7.x → 1.8.0）说明与移除计划 | [`docs/legacy-compat.md`](docs/legacy-compat.md) |
| 变更记录 | [`CHANGELOG.md`](CHANGELOG.md) |
| 第三方组件许可与署名 | [`NOTICE.md`](NOTICE.md) |

## 技术栈

```
Live2D Cubism  ·  Jetpack Compose  ·  Ktor  ·  Markwon  ·  Coroutines  ·  GLSurfaceView
sherpa-onnx  ·  Kotlin 2.2 / AGP 9.3 / minSdk 26
```

## Live2D 模型来源

应用内展示的梅尔 Live2D 模型资源来自社区作品，原始出处：

- [Bilibili — [Live2D模型分享 - 梅娅]](https://www.bilibili.com/video/BV1AoX7BXEaN)

使用该模型时请遵循原作者的发布说明与授权要求。模型版权归原作者所有，与本仓库 MIT 许可证无关。

## 许可证

本项目基于 [MIT](LICENSE) 许可证开源。

本项目包含 Live2D 等第三方组件，其许可证条款详见 [NOTICE.md](NOTICE.md)。使用 Live2D Cubism Core 需要单独下载并接受 Live2D 专有软件许可协议。应用内 Live2D 角色模型来源见上文「Live2D 模型来源」。

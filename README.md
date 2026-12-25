# NexCut Android

NexCut 1.4.4（versionCode 3）是一套 Android 工程，提供图片编辑、白板、G-code 生成与设备控制。Android 构建直接打包仓库中的白板静态文件，无需在日常构建时运行 Node.js。

## 项目结构

| 路径 | 用途 |
| --- | --- |
| `settings.gradle`、`gradle/libs.versions.toml` | 模块、仓库与依赖版本 |
| `app/` | 应用模块，最低 Android API 26，编译和目标 API 35 |
| `app/src/main/java/com/example/opencv/` | 主界面、图像处理、设备通信与 WebView 桥接 |
| `app/src/main/assets/whiteboard/` | WebView 实际加载的完整网页包 |
| `app/whiteboardlib/` | 原生 Android 库模块 `:app:whiteboardlib`，最低 API 24 |
| `app/libs/fotoapparat-2.7.0.jar` | 应用直接依赖的本地 JAR，随源码保留 |

## 准备和构建

用 Android Studio 打开包含 `settings.gradle` 的根目录。可使用 JDK 21（已验证 JBR 21）、Android SDK Platform 35 和对应 Build Tools。用 `ANDROID_HOME` 或本机 `local.properties` 的 `sdk.dir` 指向 SDK。不要提交本机路径、签名文件或密钥。

使用仓库的 Gradle 8.11.1 Wrapper，Android Gradle Plugin 为 8.9.1。首次构建需能访问项目声明的 Google Maven、Maven Central、Gradle Plugin Portal 和 JitPack。Windows PowerShell 下执行

```powershell
.\gradlew.bat --no-scan :app:assembleDebug :app:whiteboardlib:assembleDebug
.\gradlew.bat --no-scan :app:testDebugUnitTest :app:whiteboardlib:testDebugUnitTest
```

macOS 或 Linux 可将启动命令替换为 `sh ./gradlew`。依赖已缓存时可加 `--offline`。Debug APK 位于 `app/build/outputs/apk/debug/app-debug.apk`，库 AAR 位于 `app/whiteboardlib/build/outputs/aar/`。各模块的单测报告位于模块下的 `build/reports/tests/testDebugUnitTest/index.html`。以上任务不需要连接设备。

## 白板来源与复现

`WebWhiteBoardActivity` 通过 `file:///android_asset/whiteboard/index.html` 加载页面，使用哈希路由。Android 应用只维护这一套网页包。库模块默认读取 `src/main/assets`，不要向模块根目录的 `assets/` 复制网页。

本次核对的 [白板上游 main 快照](https://github.com/yukikaze0413/Nexcut-whiteboard/tree/0aa4f09e9fc117da5cf9827cf7500182e4aa8709) 可以复现当前 4 个文件。此结论说明产物一致，不能确定历史打包来源或后续分支状态。

在独立白板工作区固定上述提交，使用 Node.js 24.11.1、npm 11.6.2 和该提交的 `package-lock.json`（Vite 6.3.5）。检查构建脚本和依赖源，使用不含密钥的环境。为复现此版本，构建前将白板仓根 `index.html` 检出为 CRLF。执行 `npm ci --ignore-scripts --no-audit --no-fund` 和 `npm run build`。Vite 的相对基址为 `./`。使用 LF 输入时，本次验证只有输出 HTML 的换行字节不同。

| 相对路径 | 当前文件 SHA-256 |
| --- | --- |
| `index.html` | `d0aabff36f02144069caefb40c8493352f38b2ba8cca91f6981ab0858d3602e1` |
| `assets/index-DYpSJAxr.js` | `e1cf8f62a881e762c6b21f1dcede0f839c3b52325851070641d4ec1cf9352b0d` |
| `opencv.js` | `4d7b85e2e12ea0bd088f491c311d620a45b53d1489b7f065b4492a230bda243a` |
| `tailwindcss3.4.17.js` | `176e894661aa9cdc9a5cba6c720044cbbf7b8bd80d1c9a142a7c24b1b6c50d15` |

### 更新和回滚

1. 在白板仓选定提交，记录锁文件、工具链、换行策略与 WebView 桥接接口要求。建议每版发布完整 dist 包及逐文件 SHA-256 清单。
2. 在临时目录检查 HTML 引用、资源相对路径及 Android 调用接口。校验后整体替换应用的 `whiteboard/` 目录，移除上一版失效的哈希文件。不要覆盖同级其他资源。
3. 更新来源和哈希表，单独提交。构建 Debug，按 ZIP 解压 APK，对比 `assets/whiteboard/` 与 dist 的相对路径集合和每个文件的 SHA-256。PowerShell 可用 `Get-ChildItem -File -Recurse | Get-FileHash -Algorithm SHA256`。同时检查缺失和多余文件。
4. 在获准的测试环境验证页面加载、语言、导入导出、桥接回调和认证分支。回滚时还原整次白板更新提交，重新构建核验。

## 已知限制

- 主页加号经 `BaseActivity.editImage` 检查 `IsOfficial`，默认关闭。设置和设备详情页的点击方法没有相同检查。该标志不能证明当前在线或登录成功，不能据此承诺离线可用。
- 当前 HTML 引用的 `/vite.svg`、`/index.css` 未随网页包提供。原生素材选择器会枚举 `assets/img`，当前 Debug APK 缺少此目录。库中 `src/main/res/assets/img` 的原图仍保留，该路径不会自动成为 AssetManager 的资源目录。
- 仓库中有零字节图片，构建还会提示相机声明重复和 API 弃用。两模块现有 JVM 单测各一条，仅验证示例算术，不能覆盖白板、设备认证、通信或加工结果。

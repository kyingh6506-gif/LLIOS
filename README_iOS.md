# LL iOS 工程包（Xcode / GitHub Actions）

本工程内置最新 `LL.html`，使用原生 Swift `WKWebView` 封装，已配置好：
- 摄像头 / 麦克风权限描述（支持 WebRTC 视频与语音通话）
- 相册权限（支持发送图片和文件）
- `AVAudioSession` 语音通话与拨号音扬声器播放
- 切回前台自动重连远程网络

## 方式一：GitHub Actions 云端生成未签名 `.ipa`
1. 将本压缩包解压后的全部文件上传到一个 GitHub 仓库。
2. 进入仓库 **Actions** → 左侧选择 **Build LL iOS IPA** → 点击 **Run workflow**。
3. 构建完成后（约 2～4 分钟），在底部 **Artifacts** 下载 **`LL-ios-unsigned-ipa`** 并解压得到 **`LL-unsigned.ipa`**。
4. 使用 **Sideloadly** 或 **AltStore**（免费 Apple ID 即可，每 7 天续签一次）签名安装到 iPhone。

## 方式二：在 Mac 上用 Xcode 直接安装
1. 安装 XcodeGen（`brew install xcodegen`），在本目录运行 `xcodegen generate` 生成 `LL.xcodeproj`。
2. 用 Xcode 打开 `LL.xcodeproj`，在 `Signing & Capabilities` 中选择你的 Apple ID / Team。
3. 用数据线连接 iPhone，点击左上角运行按钮即可直接安装到手机。

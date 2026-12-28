# 记账 iOS App（Capacitor 壳 + 已完成的网页版界面）

- `www/index.html`：应用全部界面与逻辑（单文件，离线可用，数据存 localStorage）。
- `ios/`：Capacitor 生成的 Xcode 工程（已注册自定义链接 `xiaozhangben://import?d=<Base64>`，竖屏，自带图标与启动图）。
- `.github/workflows/ios-build.yml`：GitHub 云端 macOS 编译，产出未签名 `xiaozhangben-unsigned.ipa`（Artifacts 下载）。
- 详细安装步骤见交付的《小账本App_云编译安装手册.md》。

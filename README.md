# iOS 软件聚合源

在支持 AltStore 软件源格式的签名工具中添加以下地址：

```text
https://raw.githubusercontent.com/sounfury/ios-app-source/main/apps.json
```

当前收录 StillPoets、PiliPlus、[PiliPlus Claw](https://github.com/sounfury/PiliPlus/releases/latest)、sounfury 的 JHenTai fork、[STS2 Mobile 汉化版](https://github.com/sounfury/sts2-ios-launcher-public/releases/latest) 和 [Swipt Nightly](https://github.com/swipt-automation/swipt/releases/tag/nightly)。

- STS2 Mobile 仅包含《杀戮尖塔 2》启动器，需登录已购买游戏的 Steam 账号下载游戏。
- Swipt 跟随官方 Nightly 构建。非越狱设备自签安装需 iOS 17 或更高版本，首次使用请按[官方指南](https://swipt.io)完成配对并配置回环 VPN。

应用的 IPA 下载链接来自各自的软件源。应用列表由 `sources.txt` 管理，每次修改会触发合并，GitHub Actions 也会每 6 小时检查更新。

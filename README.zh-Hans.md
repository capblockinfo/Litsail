<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>VPN 与代理订阅客户端</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <strong>简体中文</strong> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">跟随浏览器 ↗</a> · <a href="https://gfan.io/?lang=zh-Hans#platforms">下载</a> · <a href="https://gfan.io/support.html?lang=zh-Hans">帮助中心</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">合作与资助</a></p>

[下载客户端](#下载客户端)　·　[本机代理工具](#本机代理工具)　·　[功能与兼容性](#功能与兼容性)　·　[订阅合作与资助](#订阅合作与资助)

Litsail 把订阅、节点和分流规则放在一起管理。导入服务商提供的配置，选好节点，就可以按规则连接。你可以保存多个来源，在它们之间切换，或单独刷新其中一个。

**开始前请准备自己的订阅链接、配置文件或节点。** Litsail 提供客户端，服务器、流量和订阅有效期由你选择的服务商提供。

## 下载客户端

| 设备 | 官方下载 | 选择建议 |
| --- | --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) | 可在手机或平板上导入订阅 |
| Android 手机 / 平板 | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) | 直装包要求 Android 8+ 和 ARM64 |
| Windows | [EXE 2.1.3](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) | x64 安装程序 |
| Mac | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) | macOS 13+ · Intel / Apple silicon · Pro |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) | 在电视上搜索 Litsail，可用手机辅助导入 |
| Android TV | [APK 1.0.19](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) | 与手机版共用安装包，系统须支持 64 位 ARM 应用及 Android 8+ |

[官网最新下载](https://gfan.io/?lang=zh-Hans#platforms) · [20261215 版直装文件 SHA-256 校验清单](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

如果只知道电视的处理器型号，请再确认系统是否支持 64 位应用。64 位芯片也可能运行 32 位 Android 系统。商店可用地区、购买要求与功能以对应设备上的版本为准。

### 在 macOS 独立版中恢复 Pro 购买

DMG 版需要 Pro，支持运行 macOS 13 或更高版本的 Intel 和 Apple 芯片 Mac。

1. 使用购买 Pro 时的 Apple 账户登录，并开启 iCloud 钥匙串。
2. 打开从 Mac App Store 安装的 Litsail，进入**设置 → 恢复购买**。即使已显示永久 Pro，也请执行这一步。
3. 打开 **Litsail Direct**。如果仍显示解锁页面，再点一次**恢复购买**。

每 7 天至少打开一次 Mac App Store 版以更新授权。永久 Pro 仍然有效，无需重复购买。

## 本机代理工具

**0.1.0 预览版** 适合只想让同一台设备上的某个应用使用代理的用户。选择设备架构，下载相应的压缩包。

| 系统 | 形式 | Intel / AMD | 64 位 ARM |
| --- | --- | --- | --- |
| Linux | 命令行工具 | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | 便携包，含 procd 和 UCI 示例 | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | Docker 镜像 | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

从本地订阅文件中选择一个节点，在需要代理的应用里填写本机 SOCKS5 地址。预览版仅监听 `127.0.0.1`，仅支持 TCP，不接管系统或局域网流量，也不执行订阅策略组和分流规则。OpenWrt 和 NAS 尚未完成硬件实测。

[查看安装、选节点与启动步骤 →](https://gfan.io/local-clients.html?lang=zh-Hans)

## 功能与兼容性

### 导入和管理订阅

- **从现有配置开始**。按设备选择粘贴链接、扫码、导入文件或添加单个节点。Apple TV 可在电视上显示二维码，用手机协助传入配置，减少遥控器输入。
- **区分多个来源**。在本机管理来源、节点数量和当前选择。服务商返回用量和有效期时，可以直接查看剩余流量与到期时间。
- **保留可用配置**。在支持缓存保护的版本中，刷新失败时保留上一份有效内容。遇到一次性链接过期，可向服务商获取新地址，无需先删除原订阅。
- **调整单个节点**。可按协议查看或修改别名、传输方式、TLS、SNI 和 ALPN 等参数。请以服务商提供的配置为准。

### 同一份订阅，如何选择连接方式

| 手里的内容 | 建议操作 |
| --- | --- |
| 带策略组和规则的 Clash YAML | 导入完整配置，使用规则模式。支持的策略组和规则会随配置一起保留。 |
| 带路由的 sing-box JSON | 导入后检查出站和路由的识别结果。部分高级选项因平台和版本而异。 |
| 只有节点的链接、Base64 列表或单个节点 | 在提供内置分流的版本中选用预设，或选择全局代理。需要服务商自定义分流时，请索取完整配置。 |

例如，想让本地服务直连、其他流量走选中的节点，可以使用相应的地区分流预设。选择直连后，目标服务能看到你的本地网络出口。若已有完整规则，请先检查对应域名命中的策略组。

原生客户端使用 Rust 核心。常见节点类型包括 Shadowsocks、VMess、VLESS、Trojan、TUIC 和 Hysteria 2。支持 Hysteria v1 的新版本可使用标准 QUIC 单端口配置。协议、传输组合和导入入口因版本而异，导入时请查看不支持项提示。

## 第一次连接

1. 安装对应平台的客户端，打开订阅管理，添加自己的配置。
2. 检查节点、策略组和规则数量，选定节点和连接模式。只有节点时，规则数量可能为零。
3. 点击连接，按系统提示允许建立 VPN。打开一个新网页验证连接。
4. 切换 Wi-Fi 或移动网络后，如网页没有恢复，先确认当前网络可用，再检查节点状态和订阅有效期。

**购买与恢复**　iOS 版可一次性购买 Pro 移除广告。恢复购买请使用原购买账号。Mac 独立版的恢复步骤见上方下载区。Pro 不包含第三方订阅或流量。

## 订阅合作与资助

### XBoard 合作厂商插件 · 0.2.0

登录厂商会员中心，点击「导入 Litsail 并授权免广告」。应用会保存完整订阅，不会自动连接。套餐有效时，连接该订阅已核验的节点即可免广告。 切换厂商、断开或到期后恢复原有广告策略。永久 Pro 不受影响，用户可随时解除授权。

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [使用指南](https://gfan.io/xboard.html?lang=zh-Hans) · [XBoard (EN / 中文)](XBoard.md)

无需登记厂商域名。面板、接口与订阅须使用相同的 HTTPS 域名和端口，不能重定向。需要 Litsail iOS 版 1.1.10 或 Android 版 1.0.21 及以上。请勿分享私人订阅链接或令牌。


欢迎订阅服务商、面板开发者和社区维护者参与兼容性测试，也欢迎个人与企业资助 Litsail。

| 联系方向 | 来信可以包含 |
| --- | --- |
| [订阅链接与格式合作](mailto:info@gfan.io?subject=Litsail%20%7C%20Subscription%20partnership) | 服务名称、公开主页、导出格式、目标设备、预期的节点和规则表现，以及去除凭据的最小样例 |
| [项目资助与设备支持](mailto:info@gfan.io?subject=Litsail%20%7C%20Sponsorship) | 个人或机构名称、希望支持的方向和联系方式。欢迎支持协议兼容、真机测试、翻译和文档。 |

直接来信 **[info@gfan.io](mailto:info@gfan.io)**，主题请注明「订阅合作」或「项目资助」。请先通过官方邮箱确认资助方式。

## 反馈与隐私

[提交问题](https://github.com/capblockinfo/Litsail/issues/new) 时请写明设备、系统版本、Litsail 版本、导入方式、预期结果与实际提示。**公开讨论中请勿贴出真实订阅链接、二维码、令牌、密码或未脱敏日志。** 涉及账号、购买或隐私的问题请使用[帮助中心](https://gfan.io/support.html?lang=zh-Hans)。

[隐私政策](https://gfan.io/privacy-policy.html) · [服务条款](https://gfan.io/service-terms.html) · [官方网站](https://gfan.io/)

本仓库公开产品说明、下载入口与问题反馈。Litsail 客户端及核心源码未公开。

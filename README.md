<p align="center"><img src="assets/icon.png" width="96" height="96" alt="轻渡 QINGDU 图标"></p>

# 轻渡 QINGDU for Android

**Android 代理客户端 · 节点与订阅管理 · 规则分流 · 基于 sing-box 内核**

轻渡 QINGDU 将节点导入、HTTPS 订阅、连接检测和 VPN 连接集中在一个 Android 应用中，适合已有代理节点或订阅、希望在手机上统一管理连接的用户。此前公开名称为路镜 RouteLens；包名仍为 `com.winston.routelens`，安装包文件名仍为 `RouteLens.apk`。

[![最新版本](https://img.shields.io/github/v/release/nicegoodnight/routelens-android-releases?label=Release)](https://github.com/nicegoodnight/routelens-android-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#系统要求)
[![下载 APK](https://img.shields.io/badge/下载-Android_APK-1769E0)](https://github.com/nicegoodnight/routelens-android-releases/releases/latest/download/RouteLens.apk)

**[64 位手机本站下载](https://nicegoodnight.github.io/routelens-android-releases/downloads/RouteLens-2.0.0-arm64-v8a.apk)** · **[GitHub 通用 APK](https://github.com/nicegoodnight/routelens-android-releases/releases/latest/download/RouteLens.apk)** · **[手机安装页](https://nicegoodnight.github.io/routelens-android-releases/)** · [历史版本](https://github.com/nicegoodnight/routelens-android-releases/releases) · [问题反馈](https://github.com/nicegoodnight/routelens-android-releases/issues) · [English](README.en.md)

> 当前为 2.0.0 开发预览版。轻渡是连接工具，需要自行准备可用节点或订阅；下载安装包不包含免费线路或服务套餐。本仓库用于 Android 安装包分发与使用说明，不是完整应用源码仓库。

## 本次更新 · 2.0.0

- 订阅刷新后，若当前节点配置变化，正在运行的 VPN 会立即重载新配置。
- 规则分流下淘宝、支付宝按应用和相关域名直连，减少休眠或切换网络后访问变慢。
- 规则分流会在代理通路正常时继续检查国内直连路径；国内路径失败时重置连接，不因此切换节点。
- 公开名称仍为轻渡 QINGDU；包名与签名保持不变，可从官方旧版覆盖升级。覆盖升级后请重新连接 VPN。
- 连接、节点、服务、设置四个主界面保持 2.0 布局，首页提供线路控制台、连接状态、会话计时和路由模式切换。
- 启动时和设置页可检查 GitHub 新版本，确认后可在应用内下载、校验并安装更新。
- 继续支持原有节点导入、HTTPS 订阅、规则分流和本地凭据保护。

## 功能介绍

| 功能 | 说明 |
| --- | --- |
| 多协议节点 | 支持 SOCKS5、HTTP CONNECT、Shadowsocks AEAD、Trojan、AnyTLS、Hysteria2 的手动添加及对应 URI 导入 |
| 订阅导入 | 通过 HTTPS 获取明文 URI 列表、Base64 URI 列表和 Clash YAML 的 `proxies`；不等于支持完整 Clash / mihomo 配置的所有字段 |
| 节点管理 | 节点搜索与分组、订阅刷新、TCP 建连耗时检测；TCP 耗时不代表实际网速或协议握手成功 |
| 连接与分流 | 基于 sing-box Libbox 与 Android VpnService，提供规则分流、全局代理、全部直连、自定义域名规则和 UDP 转发开关 |
| 国内直连 | 规则模式支持国内域名 / IP、局域网、部分国内视频应用，以及淘宝、支付宝直连；连接效果受规则、节点与网络影响 |
| 本地凭据保护 | 用户主配置使用系统密钥库加密保存，关闭自动备份；配置预览默认脱敏 |
| 应用内更新 | 根据 GitHub Releases 和安装页版本信息检查更新；下载后校验文件，再请求系统安装 |
| 服务使用引导 | 提供应用内操作视频；支持已适配服务商订阅弹窗的自动导入，其他来源可手动导入 |
| 账号用量 | 支持订阅返回的用量信息；可选配置 Webshare API Key 查询账号用量 |

## 下载与安装

电脑上查看本页时，可用 Android 手机扫码打开安装页：

<img src="assets/install-qr.png" width="200" height="200" alt="扫码打开轻渡 Android 安装页">

若 GitHub 下载显示 Forbidden 或连接中断，可使用 [64 位手机版本站下载](https://nicegoodnight.github.io/routelens-android-releases/downloads/RouteLens-2.0.0-arm64-v8a.apk) 或 [32 位旧手机版本站下载](https://nicegoodnight.github.io/routelens-android-releases/downloads/RouteLens-2.0.0-armeabi-v7a.apk)，与官方 2.0.0 同签名。本站也可能受网络影响，不保证所有网络可达。

1. 用 Android 手机浏览器打开 [手机安装页](https://nicegoodnight.github.io/routelens-android-releases/)，或点击 [直接下载 RouteLens.apk](https://github.com/nicegoodnight/routelens-android-releases/releases/latest/download/RouteLens.apk)。
2. 下载完成后打开 APK；如系统提示，在设置中允许当前浏览器或文件管理器“安装未知应用”。
3. 安装并打开轻渡，导入自己的节点 URI 或 HTTPS 订阅，选择节点与路由模式。
4. 点击连接，阅读并确认 Android 系统 VPN 授权。其他 VPN 应用可能与本连接冲突。

**在 GitHub Releases 页面请下载 Assets 中的 `RouteLens.apk`。`Source code (zip)` 和 `Source code (tar.gz)` 是分发仓库的文件快照，不能安装到手机。**

安装页和仓库二维码使用固定地址，更新后原二维码仍可打开最新版安装页；每个版本的 APK 直链不同。iOS 和 Android 各有独立安装页及二维码。

升级时直接安装新 APK。同一签名、同一包名且版本号更高时通常可以覆盖升级；不要为了解决升级问题先卸载，以免丢失本地配置。从官方 0.1.x 升级到 2.0.0 时，桌面名称会显示为轻渡。安装包较大，建议使用 Wi-Fi 下载。

## 系统要求

- Android 8.0（API 26）及以上。
- 通用 APK 包含 arm64-v8a、armeabi-v7a、x86_64。
- 支持安装 Android APK 的手机和平板；纯鸿蒙 HarmonyOS NEXT 无法直接安装此 APK。
- 小米、荣耀等设备若出现后台断连，可检查系统电池策略、自启动 / 应用启动管理和 VPN 设置；设置名称以设备系统为准。

## 常见问题

**下载失败或很慢？** 先检查是否能访问 GitHub Releases，再通过浏览器重新下载。避免来路不明的重新签名包。仓库不提供未经核验的第三方镜像。

**下载后提示无法安装？** 确认系统版本、文件是否下载完整、安装权限以及剩余空间。可将文件 SHA-256 与该版本附带的 `SHA256SUMS.txt` 比较。哈希用于检查文件一致性，不能替代来源及签名验证。若手机上已安装调试包或重新签名包，需要先处理签名不一致，不能直接覆盖官方包。

**导入订阅后无法连接？** 检查订阅有效期、节点协议、账号凭据、网络可达性以及系统 VPN 授权。TCP 检测成功不保证代理认证或实际流量正常。不要在 Issue 中公开订阅链接、二维码或密码。

**会自动更新订阅吗？** 当前会在恢复主页面时检查到期订阅；尚未实现独立后台定时刷新。

**是否提供免费节点？** 不提供内置免费线路。应用内服务页包含第三方服务和推广入口，购买由用户自行决定，服务及费用由相应提供方决定。

**是否与 sing-box / Clash 官方有关？** 轻渡是独立应用，使用 sing-box 内核并解析部分 Clash 订阅格式，不代表上述项目官方产品或背书。

**应用内更新失败怎么办？** 可改用安装页或本页下载最新 `RouteLens.apk` 后手动安装。首次使用应用内安装时，需要允许轻渡安装未知应用。

## 隐私与第三方服务

节点凭据、订阅地址和可选 Webshare API Key 的主配置在本机加密保存。此前版本已禁用内核配置诊断快照，并清理旧快照及相关诊断报告；配置预览默认脱敏。运行时连接仍需使用凭据，不能防止 Root 或运行时注入读取，用户主动复制或分享的凭据也不属于加密存储范围。订阅刷新会连接对应订阅服务器，VPN 连接会连接你选择的节点，Webshare 查询会访问其官方 API。检查更新会访问 GitHub 与安装页。

应用接入 Firebase Analytics 与 Crashlytics，用于使用情况分析及崩溃诊断；当前包含自动采集及服务页相关固定事件。应用自行上报的这些事件不包含订阅地址、节点密码、网站 Cookie、订单金额或流量内容。**本应用包含统计与崩溃采集，不能理解为零数据收集。**

应用内第三方网站独立处理登录、订单和支付，适用对应网站的隐私条款；推广入口可能带来推荐收益。反馈时请先遮挡个人信息与订阅凭据。

## 预览版范围

真实节点握手、网络切换、DNS 泄漏、断线恢复，以及不同厂商系统的后台行为仍需持续进行真机验证；不承诺所有设备和节点兼容。Tailscale 真实登录及流量也尚待验证，完整诊断和独立后台订阅刷新未完成。应用内更新依赖 GitHub 与安装页网络可达性，部分网络仍可能需要改用本站手机安装包。

## 反馈与分享

请在 [GitHub Issues](https://github.com/nicegoodnight/routelens-android-releases/issues) 中提供设备型号、Android 版本、轻渡版本、复现步骤和脱敏截图。不要上传真实订阅、密码、API Key、支付信息或未脱敏的完整日志。

欢迎把 [仓库](https://github.com/nicegoodnight/routelens-android-releases) 或 [手机安装页](https://nicegoodnight.github.io/routelens-android-releases/) 分享给需要 Android 代理客户端、sing-box 客户端、Trojan / Hysteria2 客户端或订阅管理工具的朋友。请分享官方链接，方便获得后续版本。

## 许可与致谢

轻渡 QINGDU 使用 GPL-3.0-or-later；条款见 [LICENSE](LICENSE)。sing-box Libbox 及其依赖保留各自许可，参见 [内核许可](THIRD_PARTY/sing-box-LICENSE.txt) 和 [sing-box 项目](https://github.com/SagerNet/sing-box)。规则数据来自 [sing-geosite](https://github.com/SagerNet/sing-geosite)、[sing-geoip](https://github.com/SagerNet/sing-geoip) 及其上游。

本分发仓库的自动生成 Source code 压缩包不包含完整 Android 应用源码。源码获取与许可事项请通过 Issues 联系维护者。

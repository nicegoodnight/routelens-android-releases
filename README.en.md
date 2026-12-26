# QINGDU for Android

**An Android proxy client powered by sing-box, with subscription management and rule-based routing.**

[Download APK](https://github.com/nicegoodnight/routelens-android-releases/releases/latest/download/RouteLens.apk) · [Install page](https://nicegoodnight.github.io/routelens-android-releases/) · [All releases](https://github.com/nicegoodnight/routelens-android-releases/releases) · [Report an issue](https://github.com/nicegoodnight/routelens-android-releases/issues) · [中文](README.md)

QINGDU, previously published as RouteLens, combines proxy node imports, HTTPS subscriptions, TCP connection checks and Android VPN connections. The package name remains `com.winston.routelens`, and the universal APK filename remains `RouteLens.apk`. You must supply your own working nodes or subscription. The app does not include free proxy servers or a service plan.

## Features

- Manually add or import SOCKS5, HTTP CONNECT, Shadowsocks AEAD, Trojan, AnyTLS and Hysteria2 nodes.
- Import HTTPS subscriptions containing plain URI lists, Base64 URI lists or Clash YAML `proxies`. This does not imply full support for every Clash / mihomo configuration field.
- Search and group nodes, refresh subscriptions and measure TCP connection time. TCP latency is not a throughput test or a proxy authentication check.
- Use rule-based routing, global proxy or direct mode, with custom domain rules and a UDP forwarding toggle.
- Check GitHub for updates on launch and from Settings, then download, verify and install a newer APK in the app.
- Encrypt the main saved configuration using the system keystore; automatic backup is disabled and configuration previews redact sensitive fields.
- Follow the in-app video guide and import subscriptions from supported provider dialogs; use manual import for other sources.

## Install

If GitHub asset downloads fail, try the installation site’s [64-bit phone APK](https://nicegoodnight.github.io/routelens-android-releases/downloads/RouteLens-2.0.0-arm64-v8a.apk) or [32-bit phone APK](https://nicegoodnight.github.io/routelens-android-releases/downloads/RouteLens-2.0.0-armeabi-v7a.apk). Both have the official 2.0.0 signing certificate. Availability still depends on your network.

Scan this QR code with your Android phone to open the install page:

<img src="assets/install-qr.png" width="200" height="200" alt="QR code for the QINGDU Android install page">

Requires **Android 8.0 or later**. The universal APK includes arm64-v8a, armeabi-v7a and x86_64. HarmonyOS NEXT cannot directly install this Android APK.

1. Open the [install page](https://nicegoodnight.github.io/routelens-android-releases/) on your Android device or [download RouteLens.apk](https://github.com/nicegoodnight/routelens-android-releases/releases/latest/download/RouteLens.apk).
2. Open the downloaded file and allow your browser or file manager to install unknown apps when Android asks.
3. Import your own node or HTTPS subscription, choose a node and routing mode, then connect and accept the Android VPN permission prompt.

Download **`RouteLens.apk` under Assets**, not the automatically generated Source code archives. Those archives contain the distribution repository, not an installable app or the complete Android application source.

For updates, install the newer APK over the existing app when its signing key and package name match. Avoid uninstalling first, as that can remove local settings. Official 0.1.x installs can upgrade in place to 2.0.0; the launcher name becomes QINGDU. The universal APK is large; Wi-Fi is recommended. Compare the downloaded file with the release's `SHA256SUMS.txt` to check file consistency.

## Preview status

Version 2.0.0 is a development preview. It refreshes the connection, node, service and settings screens, adds optional first-run guidance, light and dark appearance, and in-app update checks. Real-device protocol handshakes, DNS leaks, network changes, reconnection and vendor-specific background behavior require further validation. Real Tailscale login and traffic remain unverified. Independent background subscription refresh and full diagnostics are not implemented; expired subscriptions are checked when the main screen resumes.

## Privacy and third-party services

Subscription refreshes contact your subscription server, VPN connections contact your selected node, and optional Webshare usage queries contact its official API. Update checks contact GitHub and the install page. Credentials and the optional Webshare API Key are encrypted in the main saved configuration. Earlier releases disabled core configuration snapshots and removed legacy snapshots and associated diagnostic reports. Runtime connections still require credentials; this does not prevent root or runtime injection from reading them, nor protect user-initiated plaintext copies or shares.

The app includes **Firebase Analytics and Crashlytics**, with automatic collection and fixed service-page events for usage analysis and crash diagnosis. The app's custom events do not include subscription URLs, node passwords, website cookies, order amounts or traffic contents. This is not a zero-data-collection app.

The service page includes third-party websites and referral links that may generate referral revenue. Purchases are optional; the provider controls its service, pricing, login and payment processing under its own terms.

## Feedback and sharing

[Open an issue](https://github.com/nicegoodnight/routelens-android-releases/issues) with your device model, Android version, app version, reproduction steps and redacted screenshots. Never post subscription URLs, passwords, API keys, payment details or unredacted logs.

Share the [repository](https://github.com/nicegoodnight/routelens-android-releases) or [install page](https://nicegoodnight.github.io/routelens-android-releases/) to help users find current downloads. QINGDU is an independent project and is not an official sing-box or Clash product.

## License and acknowledgements

QINGDU is licensed under GPL-3.0-or-later; see [LICENSE](LICENSE). See the [sing-box license](THIRD_PARTY/sing-box-LICENSE.txt) and [upstream project](https://github.com/SagerNet/sing-box) for the core. Rule data comes from [sing-geosite](https://github.com/SagerNet/sing-geosite), [sing-geoip](https://github.com/SagerNet/sing-geoip) and their upstream sources.

This is an APK distribution repository, not the complete application source repository. Contact the maintainer through Issues for source availability and licensing questions.

## Update 2.0.0

This 2.0.0 build reloads the running VPN after a subscription refresh when the selected node changes, keeps Taobao and Alipay on the direct path in rule mode, and resets connections if the domestic path fails while the proxy path is still healthy. Package name, signing key and `RouteLens.apk` filename stay the same so official older installs can upgrade in place. Reconnect the VPN after upgrading. Android 8.0+, bring your own nodes or subscription.

<h1 align="center">Moskey Agents — Official Releases</h1>
<div align="center">
<a href="https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases"><img src="https://img.shields.io/static/v1?label=Signed%20Releases&message=Base%20App%20%26%20Plugins&style=flat&color=2b9348" alt="Signed Releases Badge"/></a>
<a href="https://play.google.com/store/apps/details?id=moskey.agents"><img src="https://img.shields.io/static/v1?label=Google%20Play&message=moskey.agents&style=flat&color=0f9d58" alt="Google Play Badge"/></a>
<a href="https://www.moskey.in/legal/moskey-agents/privacy-policy"><img src="https://img.shields.io/static/v1?label=Privacy&message=Policy&style=flat&color=3b82f6" alt="Privacy Policy Badge"/></a>
<br>

<i>Public distribution repository for verified, signed releases of <b>Moskey Agents</b> and its official Android plugins.</i>

<a href="https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/stargazers"><img src="https://img.shields.io/github/stars/naveenpoddar/Moskey-Agents-Official-Plugins" alt="Stars Badge"/></a>
<a href="https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/issues"><img src="https://img.shields.io/github/issues/naveenpoddar/Moskey-Agents-Official-Plugins" alt="Issues Badge"/></a>
<a href="https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases"><img src="https://img.shields.io/github/downloads/naveenpoddar/Moskey-Agents-Official-Plugins/total?color=2b9348" alt="Downloads Badge"/></a>
<a href="https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases/latest"><img src="https://img.shields.io/github/v/release/naveenpoddar/Moskey-Agents-Official-Plugins?label=latest&color=2b9348" alt="Latest Release Badge"/></a>
<br><br>

<i>Source code is maintained privately; signed APKs and changelogs are published under <a href="https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases">Releases</a>.</i>

</div>

### Contents:
- [Available Releases 📦](#available-releases-)
- [How to Install 📲](#how-to-install-)
- [Signature Verification 🔐](#signature-verification-)
- [Disclaimer ⚠️](#disclaimer-)
- [Support 🛡️](#support-)

---

## Available Releases 📦

| Release | Package | Current Tag | APK Asset | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Moskey Agents** | `moskey.agents` | [`v2026.12.15.2`](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases/tag/moskey-agents-v2026.12.15.2) | `moskey-agents-v2026.12.15.2-universal.apk` | Self-contained universal host APK bundling the on-device ARM64 runtime environment (`rootfs.tgz`), Keystore credential vault, MCP servers, companion pet overlay, and AIDL plugin host. |
| **Chess Brain** | `moskey.agents.chessbrain` | [`v1.0.1`](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases/tag/chess-brain-plugin-v1.0.1) | `chess-brain-plugin-v1.0.1-release.apk` | On-device **Stockfish 19 (NNUE)** chess engine plugin (`arm64-v8a`) for in-chat/voice play, multi-PV coaching, 2D board rendering, and Phone Control auto-play. |
| **Phone Control Plugin** | `moskey.agents.virtualinput` | [`v1.0.2`](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases/tag/virtual-input-plugin-v1.0.2) | `virtual-input-plugin-v1.0.2-release.apk` | Optional on-device UI inspection, verified click delivery with coordinate fallback, WebView direct tapping, overlay isolation, corner-clamped gestures, and virtual keyboard input powered by Android Accessibility. |

> [!NOTE]
> - The **Integrations** tab in Moskey Agents appears automatically once a compatible plugin is installed.
> - Older builds marked `[DEPRECATED / UNAVAILABLE]` on the [**Releases**](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases) page are superseded — always download the latest tag for each package.

### Latest APK Checksums

| APK Asset | Size (bytes) | SHA-256 |
| :--- | ---: | :--- |
| `moskey-agents-v2026.12.15.2-universal.apk` | `298581964` | `334A185622472C6EFA56BCA5FE0CBB0D4373F53C8B9AA03861020B56F381C565` |
| `chess-brain-plugin-v1.0.1-release.apk` | `100462917` | `7CF780FF41474BB884FE2FD2E7D71E726A8BE519302000CE5CCDA388D7B5915` |
| `virtual-input-plugin-v1.0.2-release.apk` | `555914` | `C9D58EF2F4D79FF83F3BE5D893EEBC01B8C91D5C739CE561172EBB7DFFC34A67` |

---

## How to Install 📲

1. Install **Moskey Agents** via [**Google Play**](https://play.google.com/store/apps/details?id=moskey.agents) or download `moskey-agents-v2026.12.15.2-universal.apk` from [**Releases**](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases).
2. Download the latest signed `.apk` for any plugin you want (such as `chess-brain-plugin-v1.0.1-release.apk` or `virtual-input-plugin-v1.0.2-release.apk`).
3. Open each downloaded `.apk` on your Android device and approve installation.
   - *Android 13+ note:* If a plugin uses Accessibility and Android shows **Restricted setting**, open **Settings → Apps → [Plugin Name] → ⋮ → Allow restricted settings**, then enable it.
4. Return to **Moskey Agents → Skills & MCP → Integrations** to configure and enable installed plugins.

---

## Signature Verification 🔐

Official releases are cryptographically verified by Moskey Agents before auto-enabling. You can verify any downloaded APK matches one of the official SHA-256 signing fingerprints:

| Build Channel | SHA-256 Fingerprint |
| :--- | :--- |
| **GitHub Release** | `48:5C:B9:D6:C0:81:A4:CB:84:0F:11:3D:4D:DC:E8:5C:8A:90:A2:A6:E1:11:EC:85:6D:AE:61:3E:6F:69:DF:23` |
| **Google Play Signing #1** | `82:CF:0B:7D:EA:A9:6F:52:32:8C:EC:A0:A4:1D:9D:1E:CD:39:F7:77:3D:1C:79:47:8F:13:EC:69:74:BE:90:ED` |
| **Google Play Signing #2** | `56:04:E2:4C:3D:58:8E:42:C0:70:C9:2E:DD:02:8A:F0:AB:7C:6F:B9:B2:EE:36:42:90:B0:23:50:3F:72:F6:CE` |

Verify locally with `apksigner`:

```bash
apksigner verify --print-certs <package>.apk
```

If a plugin's signing certificate ever changes unexpectedly, Moskey Agents automatically disables it and prompts you to review before re-enabling.

---

## Disclaimer ⚠️

> **Use at your own risk.**
>
> All apps and plugins distributed in this repository are provided strictly for **educational, research, and personal experimental purposes** on an **"AS IS"** basis, without warranty of any kind, express or implied.
>
> - You are solely responsible for how you install, configure, and use any build or plugin, including complying with applicable laws and the **Terms of Service** of third-party apps, APIs, or accounts you connect.
> - **Moskey Technologies** and its maintainers are **not responsible or liable** for any damages, data loss, account restrictions, suspensions, bans, or other consequences resulting from your use or misuse of these releases.
> - Do not install plugins you do not trust or do not understand the permissions for.

---

## Support 🛡️

- **Privacy Policy:** https://www.moskey.in/legal/moskey-agents/privacy-policy
- **Support:** support@moskey.in

© Moskey Technologies

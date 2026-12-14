# Moskey Agents — Official Plugins

Public distribution repository for **official, signed plugin releases** for [Moskey Agents](https://play.google.com/store/apps/details?id=moskey.agents).

Plugin source code is maintained in a private repository; signed release APKs and release notes are published here under [**Releases**](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases).

---

## Available Plugins

| Plugin | Package | Distribution | Description |
| :--- | :--- | :--- | :--- |
| **Phone Control Plugin** | `moskey.agents.virtualinput` | GitHub Releases | Optional on-device UI inspection, tap/swipe/scroll, and virtual keyboard input powered by Android Accessibility. |

> The **Integrations** tab in Moskey Agents appears automatically once a compatible plugin is installed.

---

## How to Install

1. Install **Moskey Agents** on your Android device.
2. Open [**Releases**](https://github.com/naveenpoddar/Moskey-Agents-Official-Plugins/releases) and download the latest signed `.apk` for the plugin you want.
3. Open the downloaded `.apk` on your device and approve installation.
   - *Android 13+ note:* If a plugin uses Accessibility and Android shows **Restricted setting**, open **Settings → Apps → [Plugin Name] → ⋮ → Allow restricted settings**, then enable it.
4. Return to **Moskey Agents → Skills & MCP → Integrations** to configure and enable the plugin.

---

## Signature Verification

Official releases are cryptographically verified by Moskey Agents before auto-enabling. You can verify any downloaded APK matches one of the official SHA-256 signing fingerprints:

| Build Channel | SHA-256 Fingerprint |
| :--- | :--- |
| **GitHub Release** | `48:5C:B9:D6:C0:81:A4:CB:84:0F:11:3D:4D:DC:E8:5C:8A:90:A2:A6:E1:11:EC:85:6D:AE:61:3E:6F:69:DF:23` |
| **Google Play Signing #1** | `82:CF:0B:7D:EA:A9:6F:52:32:8C:EC:A0:A4:1D:9D:1E:CD:39:F7:77:3D:1C:79:47:8F:13:EC:69:74:BE:90:ED` |
| **Google Play Signing #2** | `56:04:E2:4C:3D:58:8E:42:C0:70:C9:2E:DD:02:8A:F0:AB:7C:6F:B9:B2:EE:36:42:90:B0:23:50:3F:72:F6:CE` |

To verify locally using `apksigner`:

```bash
apksigner verify --print-certs <plugin>.apk
```

If a plugin's signing certificate ever changes unexpectedly, Moskey Agents will automatically disable it and prompt you to review before re-enabling.

---

## Disclaimer & Educational Use

> **Use at your own risk.**
>
> All plugins distributed in this repository are provided strictly for **educational, research, and personal experimental purposes** on an **"AS IS"** basis, without warranty of any kind, express or implied.
>
> - You are solely responsible for how you install, configure, and use any plugin, including ensuring your usage complies with applicable laws and the **Terms of Service** of any third-party apps, APIs, or accounts you connect.
> - **Moskey Technologies** and its maintainers are **not responsible or liable** for any damages, data loss, account restrictions, suspensions, bans, or other consequences resulting from your use or misuse of these plugins.
> - Do not install plugins you do not trust or do not understand the permissions for.

---

## Support & Security

- **Privacy Policy:** https://www.moskey.in/legal/moskey-agents/privacy-policy
- **Support:** support@moskey.in

© Moskey Technologies

<p align="center">
  <img src="https://kloda.app/kloda-logo-512.png" alt="Kloda Logo" width="72" height="72" />
</p>

<h1 align="center">Kloda Documentation</h1>

<p align="center">
  <strong>Local-first, end-to-end encrypted, open-source photo and file backup platform for Android, iOS, macOS, and Windows 11.</strong><br/>
  Version: <code>V1 (1.0.0)</code> · License: <code>GNU AGPL-3.0</code> · Web: <a href="https://kloda.app/docs/">kloda.app/docs</a><br/>
  <strong>English</strong> · <a href="Home">Türkçe</a>
</p>

> [!NOTE]
> Your media and documents transfer directly between your devices and your own storage destinations — with zero central servers storing your files, credentials, or keys.

---

## 1. Architecture & Security Model

Kloda operates on a **zero-central-server** model with no central file server, user database, or OAuth token broker. Your photos, videos, destination credentials, and pairing keys are never sent to or stored on developer servers.

### Direct PC Pairing: LAN-First & Optional Remote PC Access

Mobile and Desktop establish mutual trust via QR code pairing and **SPKI-pinned TLS 1.3 mTLS** (`packages/pairing-native`).

```mermaid
flowchart LR
  subgraph LAN["Local Network Mode (LAN-First — Default)"]
    M1["Kloda Mobile"] -->|"Direct SPKI-pinned TLS 1.3 mTLS"| R1["Local Wi-Fi / Router"]
    R1 -->|"Zero internet hops"| D1["Kloda Desktop"]
  end

  subgraph REMOTE["Remote PC Access (Optional)"]
    M2["Kloda Mobile"] -->|"Encrypted WebRTC DataChannel + TLS 1.3 mTLS"| CF["Cloudflare Signaling / TURN"]
    CF -->|"Relay nodes cannot inspect contents"| D2["Kloda Desktop"]
  end
```

<details open>
<summary><strong>Local Network (LAN-First) Details</strong></summary>

- When on the same Wi-Fi/local network, media and files transfer directly at local network speed.
- QR pairing pins peer certificates (**SPKI-pinned TLS 1.3 mTLS**) so observers on the network cannot inspect traffic.
- Disable `Settings → Remote PC Access` at any time for strict **LAN-only** operation with zero Cloudflare requests.

</details>

<details>
<summary><strong>Remote PC Access (Optional — Cloudflare TURN) Details</strong></summary>

- Ephemeral session descriptors encrypted with your paired peer key are exchanged via Cloudflare signaling.
- If direct P2P traversal fails, Cloudflare TURN relays traffic that remains end-to-end encrypted (**WebRTC DataChannel + rustls TLS 1.3 mTLS**); relay nodes cannot inspect file contents.
- You can disable `Settings → Remote PC Access` anytime on Mobile and Desktop to return to strict **LAN-only** mode.

</details>

### Human-Readable Desktop Backups

Kloda never traps your library inside an opaque proprietary container. Incoming transfers stage atomically first, deduplicate cleanly, and publish as standard files you can browse in Finder or File Explorer:

```text
<BackupRoot>/
└── <Device>/
    ├── .kloda/
    │   ├── staging/    # 1. Atomic staging (protects against interrupted uploads)
    │   └── objects/    # 2. Hardlink deduplication & durability
    ├── Photos/         # 3. Clean, human-readable photo library
    └── Files/          # 3. Clean, human-readable documents & folders
```

> [!IMPORTANT]
> **Non-overwriting protection:** Existing files are never overwritten; name collisions automatically publish with numbered suffixes such as `name (2).ext`.

### OS-Backed Key Custody

| Platform | Secure Vault | Protection Detail |
| :--- | :--- | :--- |
| **Android** | Android Keystore | Isolated in `noBackupFilesDir` outside cloud backups |
| **iOS** | Apple Keychain | Protected by Apple Keychain and Secure Enclave |
| **macOS** | macOS Keychain | Native Keychain storage for pairing keys and credentials |
| **Windows 11** | Windows TPM / CNG | Hardware-backed TPM / Cryptography Next Generation vault |

---

## 2. Installation

Official desktop releases (**Mac App Store**, **Microsoft Store**, and signed direct installers) are free to use and contain **no advertising SDKs, analytics, or third-party tracking**.

<details open>
<summary><strong>macOS (Apple Silicon — macOS 13 Ventura or later)</strong></summary>

1. **Install from the Mac App Store or DMG:** Install Kloda with one click from the Mac App Store, or download [Kloda-1.0.0-macos-arm64.dmg](https://github.com/ayhanblt/kloda/releases/download/v1.0.0/Kloda-1.0.0-macos-arm64.dmg) and drag `Kloda.app` into your `Applications` folder.
2. **Launch Kloda:** Open Kloda from `Applications` or Launchpad.
3. **Start at login (Optional):** Enable *"Start Kloda at login"* in Settings so your Mac stays ready to receive backups in the background.

**SHA-256 Verification (Terminal):**
```bash
shasum -a 256 ~/Downloads/Kloda-1.0.0-macos-arm64.dmg
# Expected (v1.0.0): 493f8b8fe74462ecb6cd24acb1237a9bcd12f068238f758f26b430029f88ba08
```

> [!TIP]
> Even after you close the desktop window, the receiver stays quietly active in the macOS menu bar tray.

</details>

<details>
<summary><strong>Windows 11 (64-bit — TPM 2.0)</strong></summary>

1. **Install from the Microsoft Store or Setup EXE:** Install Kloda directly from the Microsoft Store, or run [Kloda-1.0.0-windows-x64-setup.exe](https://github.com/ayhanblt/kloda/releases/download/v1.0.0/Kloda-1.0.0-windows-x64-setup.exe) and accept the Terms of Use & License.
2. **Complete installation:** If using the direct installer, choose whether to create a Desktop shortcut and complete setup.
3. **Launch Kloda:** Open Kloda from the Start Menu or your Desktop shortcut.

**SHA-256 Verification (PowerShell):**
```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Kloda-1.0.0-windows-x64-setup.exe" -Algorithm SHA256
# Expected (v1.0.0): d4717e17cb6371cfb26c36fa4e59812df2d14819fe40b0eed89672c83f27a59e
```

All release checksums: [SHA256SUMS.txt](https://github.com/ayhanblt/kloda/releases/download/v1.0.0/SHA256SUMS.txt)

</details>

<details>
<summary><strong>Android & iOS (Mobile Apps)</strong></summary>

1. **Install from your app store:** Download Kloda from Google Play (Android) or the Apple App Store (iOS).
2. **Grant selected permissions:** Approve only the photo library or folder permissions needed for your chosen backup sources.
3. **Connect a destination:** Pair with your computer via QR code or add any NAS, router, or cloud destination.

> [!NOTE]
> Official free mobile store releases include non-intrusive Google AdMob interstitial ads (no banner ads, strict cooldown and daily caps) shown only after completed actions. Desktop releases contain no advertising.

</details>

---

## 3. Quick Start

1. **Select Sources (Mobile):** Open `Sources` in Kloda Mobile and pick your Full Photo Library, specific albums, or device folders.
2. **Choose Schedule:**
   - **Live Sync:** Automatic background sync whenever Wi-Fi and device conditions are eligible.
   - **Scheduled (12h / 24h):** Runs every 12 or 24 hours at your chosen local start time.
3. **Add a Destination:**
   - **PC Desktop:** Open Kloda on Mac/Windows, go to `Pairing`, scan the QR code from Mobile, and approve the backup folder on Desktop.
   - **NAS / Router / Cloud:** Go to `Connections → Add` and configure any supported V1 destination.
4. **Save Your Recovery Code:** Open `Settings → Recovery Code` (protected by biometrics/passcode) and store it safely offline.

> [!WARNING]
> Because Kloda has no central server, your offline **Recovery Code** is the only way to recover local credentials.

---

## 4. Supported V1 Destinations (9 Destinations)

| Destination | Category | Transport / Auth | Technical Notes |
| :--- | :--- | :--- | :--- |
| **PC Desktop (LAN / Remote)** | Desktop & LAN | `TLS 1.3 mTLS / WebRTC` | Direct TLS 1.3 mTLS on local network; optional end-to-end encrypted WebRTC remote fallback |
| **SMB (SMB3)** | Desktop & LAN | `Encrypted SMB3` | Encrypted local network share backup and restore for NAS units and home file servers |
| **WebDAV** | Server Protocol | `HTTP(S) WebDAV` | Supports root shares (empty path) and automatic `MKCOL` folder creation (router/NAS friendly) |
| **SFTP** | Server Protocol | `SSH Key / Password` | SSH key or password authentication with server host-key fingerprint probing |
| **FTPS** | Server Protocol | `Explicit / Implicit TLS` | Explicit and Implicit TLS with certificate pinning and verification |
| **Nextcloud** | Server Protocol | `Native WebDAV` | Native Nextcloud WebDAV integration for self-hosted or managed instances |
| **Dropbox** | Cloud (PKCE) | `OAuth 2.0 PKCE` | Public client OAuth 2.0 PKCE supporting app-folder and user backup & restore |
| **Microsoft OneDrive** | Cloud (PKCE) | `OAuth 2.0 PKCE` | Chunked upload sessions with post-upload SHA-256 integrity verification |
| **Yandex Disk** | Cloud (PKCE) | `OAuth 2.0 PKCE` | Non-overwriting uploads and asynchronous status polling |

---

## 5. Privacy, Network & Background Behavior

### Cellular Data Policy (Wi-Fi Only by Default)
Mobile data backups are disabled by default to protect your data plan. Opt in manually anytime via `Settings → Cellular backup`.

### Screen-Locked Backups (`AfterFirstUnlock`)

```mermaid
flowchart LR
  S1["1. Device Reboots<br/>Vaults stay locked"] --> S2["2. First Unlock<br/>AfterFirstUnlock granted"]
  S2 --> S3["3. Screen-Locked Sync<br/>Live & 12h/24h run cleanly"]
  S3 --> S4["4. Recovery Code<br/>Always biometric/passcode gated"]
```

### PII-Free Error Reporting
Kloda never uploads telemetry silently. Before you manually decide to share a diagnostic report, sensitive fields are automatically redacted:

| Field | Raw Local Context | Sanitized Diagnostic Preview |
| :--- | :--- | :--- |
| Home Path | `/Users/alex/Photos/2026` | `<HOME>/Photos/2026` |
| Local IP | `192.168.1.42:8443` | `[REDACTED_IP]:8443` |
| Email Address | `user@example.com` | `[REDACTED_EMAIL]` |
| Tokens & Queries | `Authorization: Bearer eyJ... ?code=91a4` | `Authorization: [REDACTED] ?[REDACTED]` |

---

## 6. Troubleshooting & FAQ

<details>
<summary><strong>PC shows offline when away from home</strong></summary>

- **Likely Cause:** Remote PC Access (Cloudflare / TURN) may be disabled on Mobile or Desktop, or Kloda Desktop is not running in the tray/menu bar.
- **Resolution:**
  1. Verify `Settings → Remote PC Access (Cloudflare / TURN)` is enabled on both Kloda Mobile and Kloda Desktop.
  2. Ensure Kloda Desktop is running in the macOS menu bar tray or Windows system tray.
  3. Confirm the host computer is awake and connected to the internet.

</details>

<details>
<summary><strong>Router WebDAV returns 404 or 412</strong></summary>

- **Likely Cause:** The router WebDAV daemon may expect the share root or lack `MKCOL` directory creation permissions for the configured user.
- **Resolution:**
  1. Leave the target path field empty to back up directly to the WebDAV share root.
  2. If using a custom subdirectory, verify in your router admin UI that the WebDAV user has `MKCOL` write permissions.
  3. Re-run the connection test to confirm directory access.

</details>

<details>
<summary><strong>Need to move to a fresh install on iOS</strong></summary>

- **Likely Cause:** Stale iOS Keychain items can persist across reinstalls on iOS; Kloda handles cleanup automatically.
- **Resolution:**
  1. Uninstall Kloda from your iOS device and reinstall it from the Apple App Store.
  2. On first launch, Kloda automatically clears stale Keychain entries to establish a clean pairing state.
  3. Pair your desktop again by scanning a fresh QR code from Kloda Desktop.

</details>

---

## 7. License & Support

- **License:** [LICENSE (GNU AGPLv3 + Section 7)](https://github.com/ayhanblt/kloda/blob/main/LICENSE)
- **Notices & Trademarks:** [TRADEMARK.md](https://github.com/ayhanblt/kloda/blob/main/TRADEMARK.md)
- **Security Disclosure:** [SECURITY.md](https://github.com/ayhanblt/kloda/blob/main/SECURITY.md)
- **Privacy Policy:** [kloda.app/privacy](https://kloda.app/privacy/)
- **Terms of Use:** [kloda.app/terms](https://kloda.app/terms/)
- **Support & Bug Reports:** [GitHub Issues](https://github.com/ayhanblt/kloda/issues) · [kloda.app/support](https://kloda.app/support/) · `ayhanbulut91@gmail.com`
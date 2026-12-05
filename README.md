# Chord

<p align="center">
  <img src="icon_256x256.png" width="128" height="128" alt="Chord App Icon">
</p>

<p align="center">
  <strong>A native macOS &amp; iOS AI workspace for controlling your Mac, Linux servers, and remote Macs — anywhere, with zero server-side install.</strong>
</p>

<p align="center">
  <a href="https://github.com/tvytlx/chord-releases/releases/latest">
    <img src="https://img.shields.io/badge/Download-macOS%20Latest-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="Download Latest Release">
  </a>
  <a href="https://chord.yez.llc">
    <img src="https://img.shields.io/badge/Website-chord.yez.llc-161618?style=for-the-badge" alt="Website">
  </a>
  <a href="https://github.com/tvytlx/chord-releases/issues">
    <img src="https://img.shields.io/badge/Issues-Report%20Bug-2EA043?style=for-the-badge" alt="Issues">
  </a>
</p>

---

**Chord** turns your Mac into a fast, native SwiftUI hub that orchestrates multiple AI coding agents (**OpenAI Codex**, **Anthropic Claude Code**, and **Antigravity**) across **This Mac** and all of your **Linux servers, Mac minis, and other Macs** — and lets you monitor, chat, and approve actions remotely from **Chord for iPhone** over direct Wi-Fi, Tailscale, or zero-trust end-to-end encrypted relay.

## Install (macOS)

**[⬇️ Download the latest release (`Chord-x.x.x.dmg`)](https://github.com/tvytlx/chord-releases/releases/latest)**

1. Download `Chord-x.x.x.dmg` from the latest release (Universal binary: Apple Silicon & Intel).
2. Open the DMG and drag **Chord.app** into your **Applications** folder.
3. Launch **Chord** — it automatically detects your installed official CLIs and guides you through connecting your AI accounts, SSH servers, and iPhone.

### Requirements

- **macOS 13.5 (Ventura) or later**
- At least one official local AI CLI installed on your Mac (BYO subscription or API key):
  - **OpenAI Codex CLI** — `brew install --cask codex` or `npm i -g @openai/codex`
  - **Anthropic Claude Code** — `curl -fsSL https://claude.ai/install.sh | bash`
  - **Antigravity CLI** (`agy`) — official Antigravity CLI with ACP support

---

## How Chord Works

```mermaid
flowchart LR
    Phone["iPhone · Chord iOS"]
    Link["LAN · Tailscale P2P · E2EE Blind Relay"]
    Mac["Your Mac · Chord Hub\nCodex · Claude Code · Antigravity"]
    Linux["Linux Servers\n(SSH · Zero Install)"]
    Mini["Mac mini\n(SSH · Zero Install)"]
    Other["Other Macs\n(SSH · Zero Install)"]

    Phone <-->|"CryptoKit E2EE"| Link
    Link <-->|"CryptoKit E2EE"| Mac
    Mac <-->|"OpenSSH Multiplexed"| Linux
    Mac <-->|"OpenSSH Multiplexed"| Mini
    Mac <-->|"OpenSSH Multiplexed"| Other
```

---

## Features

### Multi-Provider AI Workspace (Official CLIs Only)
- **OpenAI Codex** (`codex app-server`), **Anthropic Claude Code** (`claude` stream-json), and **Antigravity** (`agy acp`) in one unified native workspace.
- **Account-safe by design**: communicates strictly with official, unmodified local CLIs over stdio protocols — never spoofs OAuth HTTP requests or scrapes cookies.
- **Multi-account isolation**: supports isolated `CODEX_HOME` and `CLAUDE_CONFIG_DIR` profiles per account.
- **Live quota tracking**: real-time remaining allowance visibility across providers, including dual **5-hour + 7-day** subscription windows for Codex and Claude Code.

### Agentless Remote Server & Multi-Mac Control
- Manage Linux servers, Mac minis, and other Macs with **zero daemon or agent installed on remote machines**.
- Uses macOS's native OpenSSH with `ControlMaster` connection multiplexing, SSH Agent / private key files, macOS Keychain passwords, and one-click `~/.ssh/config` import.
- Interactive remote folder browser when pinning projects to remote servers.
- Built-in local MCP SSH bridge brings remote command execution and file tools cleanly to Codex, Claude Code, and Antigravity alike.

### Native iOS Companion & Zero-Trust E2EE Sync
- Control your Mac hub and server fleet from **iPhone** over **LAN (Bonjour)**, **Tailscale peer-to-peer** (zero cloud traffic), or **End-to-End Encrypted Cloud Relay** on any Wi-Fi or 5G network.
- Every frame between iPhone and Mac is encrypted on-device using Apple CryptoKit (**Ed25519** key pinning + **X25519** forward secrecy + **ChaCha20-Poly1305** AEAD).
- Approve or decline shell commands and file edits directly from your Mac or iPhone with per-session **Ask** and **Auto** execution policies.

### Native macOS Craft & Auto Updates
- Built in Swift & SwiftUI with `⌘K` Quick Jump palette, real-time Markdown & tool activity cards, menu bar access, and per-project multi-session history.
- Signed and **Apple Notarized** with `Developer ID Application`, plus cryptographically verified **Sparkle EdDSA** automatic updates.

---

## Security, Trust & Privacy

- **Apple Developer ID Signed & Notarized** — verified by Apple Gatekeeper for safe distribution outside the Mac App Store.
- **Sparkle EdDSA Signed Updates** — every automatic update is cryptographically signed and tamper-evident.
- **Local-First & Zero-Trust** — chat history, projects, SSH keys, and AI credentials stay strictly on your Mac (`~/Library/Application Support/Chord/` and Apple Keychain). Our optional Cloud Relay routes only opaque ciphertext in memory and stores zero message contents.

Read the full [Privacy Policy](https://chord.yez.llc/privacy) and [Support Guide](https://chord.yez.llc/support).

---

## FAQ

### Does Chord require installing anything on my Linux servers or remote Macs?
**No.** Chord connects over standard OpenSSH from your Mac hub. Remote targets only need normal SSH access.

### Are my AI subscriptions safe to use with Chord?
**Yes.** Chord exclusively invokes your locally installed official CLIs (`codex`, `claude`, `agy`) over their official protocols without modifying binaries or spoofing OAuth requests.

### How do I report a bug or request a feature?
Open an issue in [GitHub Issues](https://github.com/tvytlx/chord-releases/issues) or visit [chord.yez.llc/support](https://chord.yez.llc/support).

---

<p align="center">
  Built by <a href="https://yez.llc">Yez LLC</a> · <a href="https://chord.yez.llc">chord.yez.llc</a>
</p>

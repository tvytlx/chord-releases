# Chord

<p align="center">
  <img src="icon_256x256.png" width="128" height="128" alt="Chord Logo">
</p>

<p align="center">
  <strong>A native macOS app for managing your local AI agent</strong>
</p>

<p align="center">
  <a href="https://github.com/tvytlx/chord/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge" alt="Download">
  </a>
</p>

---

Chord is a **free** macOS desktop application that provides a convenient graphical interface to manage your local personal AI agent.
<p align="center">
<img width="45%"  alt="CleanShot 2026-01-27 at 03 25 03@2x" src="https://github.com/user-attachments/assets/0215367f-4c87-486f-b87e-510388203c99" />
<img width="45%"  alt="CleanShot 2026-01-27 at 03 24 16@2x" src="https://github.com/user-attachments/assets/c926ac28-503c-42b3-b472-a0b0909029a2" />
</p>

## Install

**[⬇️ Download the latest release from GitHub Releases](https://github.com/tvytlx/chord-releases/releases/latest)**

1. Download `Chord-x.x.x.dmg` from the latest release
2. Open `Chord-x.x.x.dmg` and drag `Chord.app` to your Applications folder
3. Launch Chord — the app will guide you through setup

### Requirements

- macOS 13.0 (Ventura) or later
- Node.js 18+ (the app will help you set this up)

---

## Security & Trust

We take security seriously. Here's how we ensure Chord is safe to use:

### Apple Notarization

- ✅ **Developer ID Signed** — The app is signed with an Apple Developer ID certificate
- ✅ **Apple Notarized** — Apple has scanned the app for malware and approved it for distribution
- ✅ **Gatekeeper Compatible** — macOS recognizes the app as safe

### Automatic Updates

- ✅ **Sparkle Framework** — Industry-standard update mechanism used by thousands of Mac apps
- ✅ **EdDSA Signed Updates** — Every update is cryptographically signed
- ✅ **Tamper-proof** — Updates cannot be modified without detection

### AI-Powered Security Audit

The underlying agent framework includes a built-in security layer that protects your system from potentially dangerous AI-generated commands:

- 🛡️ **Real-time Analysis** — Every shell command is analyzed by AI before execution
- 🚦 **Risk Classification** — Commands are classified as `none`, `low`, or `critical` risk
- ⚠️ **User Confirmation** — Critical operations (destructive commands, credential access, privilege escalation) require your explicit approval via chat message
- 📝 **Audit Logging** — All tool calls are logged for review
- ✅ **Whitelist Support** — Define trusted command patterns to skip analysis

Safe operations (read, ls, grep) pass through instantly. Risky commands wait for your approval — you stay in control.

```mermaid
flowchart TD
    ToolCall[Tool Call Event] --> WhitelistCheck{Regex Whitelist Check}
    WhitelistCheck -->|Matches Whitelist| Pass[Pass Through]
    WhitelistCheck -->|No Match| AIAnalysis[AI Security Analysis]
    AIAnalysis --> RiskLevel{Risk Level}
    RiskLevel -->|None / Low Risk| LogAndPass[Log & Pass]
    RiskLevel -->|Critical Risk| Block[Block Execution]
    Block --> TelegramAsk[Send Telegram Confirmation]
    TelegramAsk --> UserChoice{User Choice}
    UserChoice -->|Approve| Resume[Continue Execution]
    UserChoice -->|Stop| Abort[Abort Session]
    Pass --> AuditLog[Write to Audit Log]
    LogAndPass --> AuditLog
    Resume --> AuditLog
    Abort --> AuditLog
```

For example, when the coding agent tried to send your .env file to a public GitHub Gist which is very risky, the security layer will catch it immediately.  
<img width="1000" height="800" alt="image" src="security_audit_demo.png" />

---

## Privacy

**Your conversations, bot tokens, and API keys stay on your device — we never see them.**

We collect anonymous usage statistics (app version, session duration, region) to improve the product. You can opt out anytime in Settings. We never collect your identity, chat content, or credentials.

---

## Features

### 🚀 Easy Setup

- Guided onboarding to configure your Telegram bot
- Automatic Node.js and tg-agent detection
- One-click installation of dependencies

### 📊 Dashboard

- Start/stop tg-agent with a single click
- Real-time process logs
- View active chat sessions

### ⚙️ Settings

- Telegram bot configuration
- Proxy support (auto-detect system proxy or manual)
- Workspace directory configuration
- LLM provider management (via Telegram commands)

### 🔄 Auto Updates

- Automatic update checks
- Secure, signed updates via Sparkle
- Never miss a new feature

### 📌 Menu Bar Mode

- Runs quietly in your menu bar
- Quick access to start/stop
- Close window without quitting — tg-agent keeps running

### ☁️ iCloud Sync (Optional)

- Sync config across your Macs
- Backup your settings to iCloud Drive
- Full control — enable only if you want it

---

## FAQ

### Is Chord free?

**Yes, completely free.**

### Is my data safe?

Yes. All your personal data (conversations, bot tokens, API keys) is stored locally on your Mac and never transmitted. We collect only anonymous usage statistics (which you can opt out of) — we never see your identity or chat content.

### Why does macOS warn me about the app?

Because Chord is distributed outside the Mac App Store. The app is fully signed and notarized by Apple, which means Apple has verified it doesn't contain malware. You can safely open it by right-clicking and selecting "Open".

### What is tg-agent?

[tg-agent](https://www.npmjs.com/package/tg-agent) is the underlying AI agent framework that powers Chord. Chord is a graphical manager for tg-agent — it handles starting, stopping, and configuring the agent without you needing to use the terminal.

---


<p align="center">
  Made with ❤️ for the AI community
</p>

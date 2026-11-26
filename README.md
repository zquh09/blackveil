<div align="center">

```text
                      #################
               ######    :#:#:##:#:#    ######
           #### . . .  :##:#:##:#:#:##  . . . ####
       ### . . . . .  ::#:###   ++##:##  . . . . . ###
    ### . . . . . . .::###+       +:::##. . . . . . . ###
  ###. . . . . . . . ####+         +#### . . . . . . . .###
     ###. . . . . . .##:::+       +###::. . . . . . .###
         ####. . . .  ##:##++   ++#:#::  . . . .####
              #######  ##:#:#:##:#:##:  #######
                       ###############
```

# 🧿 B L A C K V E I L

### 👀 See what your PC is really doing.

🛡 Open-source transparency and security console for **Windows 11**.<br>
🦀 Written in **Rust**. 🔒 Local-only. 🚫 No telemetry. 🔦 No black boxes.

![Rust](https://img.shields.io/badge/Rust-stable-D00020?style=flat-square&logo=rust&logoColor=white&labelColor=08090C)
![Platform](https://img.shields.io/badge/Windows-11-D00020?style=flat-square&logo=windows11&logoColor=white&labelColor=08090C)
![License](https://img.shields.io/badge/License-MIT-D00020?style=flat-square&labelColor=08090C)
![Status](https://img.shields.io/badge/Status-early%20development-FF2A48?style=flat-square&labelColor=08090C)
![Telemetry](https://img.shields.io/badge/Telemetry-none-34B26E?style=flat-square&labelColor=08090C)

[🎯 Why](#-why-blackveil) · [🧿 The Eye](#-the-eye) · [🧩 Modules](#-modules) · [📜 Principles](#-principles) · [🔨 Build](#-build-from-source) · [🚀 Roadmap](#-roadmap) · [🤝 Contributing](#-contributing)

</div>

---

## 🎯 Why BLACKVEIL

Most security tools give you one word: *clean* or *infected*. You are asked to trust it. 🤷

BLACKVEIL gives you the **evidence** 🔎. It shows which process opened which connection, what changed in Windows since yesterday, and exactly **why** something looks suspicious, so you can decide for yourself 🧠.

|  | Typical antivirus | BLACKVEIL |
|---|---|---|
| 💬 Answer | "Threat found" | ✅ The reasons and the proof behind it |
| ✍️ Unsigned file | Often flagged | ✅ One signal among many, never a verdict alone |
| ⚙️ Actions | Automatic, opaque | ✅ Confirmed by you, logged, undoable where possible |
| 💾 Data | Cloud accounts, telemetry | ✅ Stays on your PC (SQLite) |
| 📖 Source | Closed | ✅ Open, MIT |

> ⚠️ **BLACKVEIL is not a replacement for Windows Defender.** It does not ship its own kernel driver or a signature engine. It is an extra pair of eyes: visibility, audit and explanation on top of the protection you already have.

## 🧿 The Eye

The face of the app is **THE EYE**: a mechanical eye drawn entirely from `#` characters, rendered in real time with egui. It is not decoration. It reflects what the system is actually doing.

| State | What you see | When |
|---|---|---|
| 💤 **Idle** | Slow blinks, follows your cursor | Everything is calm |
| ⏳ **Loading** | Iris assembles segment by segment | Modules are starting |
| 🔍 **Scanning** | Gaze sweeps, scan line crosses the eye | A scan is running |
| 🚨 **Alert** | Snaps toward the source, lids narrow, stops blinking | A real finding needs attention |
| 🌑 **Offline** | Eye closed | Protection is switched off |

🔋 Animation runs at a low frame rate when idle and stops when the window is hidden. 🧪 Demo data never triggers Alert.

## 🧩 Modules

| Module | What it does | Status |
|---|---|---|
| 🏠 **Dashboard** | The Eye, status of protection, network and privacy, recent events | 🎨 Design ready |
| 🕸 **TRACE** | Process → parent → file → signature → network connection map | 📝 Planned |
| 📜 **CHRONICLE** | Snapshots of startup items, services, tasks, `hosts`, firewall rules and the diff between them | 📝 Planned |
| ⚖️ **TRUST ENGINE** | Explainable trust report: every factor with weight, reason and evidence | 📝 Planned |
| 🔧 **HARDENING** | Read-only audit: UAC, Secure Boot, TPM, BitLocker, SMB1, RDP, Defender settings | 📝 Planned |
| 🌐 **NETWORK** | Your own connections, devices on your own LAN, DNS and DoH check | 📝 Planned |
| 🔬 **SCANNER** | On-demand hashing and YARA-X rule matching | 📝 Planned |
| 🔒 **QUARANTINE** | Encrypted, verifiable, restorable | 📝 Planned |
| 🕶 **PRIVACY** | Local audit of browser privacy settings, DNS and leak checks | 📝 Planned |
| 🛠 **RESPONSE** | Confirmed actions with an undo journal | 📝 Planned |
| 📊 **REPORTS** | JSON and HTML export | 📝 Planned |
| 🧩 **Browser extension** | Manifest V3, temporary sessions, tracker blocking | 📝 Planned |

## 📜 Principles

These rules are part of the project, not marketing:

1. 👀 **Read first.** Everything starts as read-only observation.
2. 💡 **Explain, don't score.** No opaque "AI rating". Each conclusion lists its reasons.
3. ⚖️ **No single signal convicts.** Missing signature alone is never "malware".
4. ↩️ **Every action is confirmed and logged.** If it can be undone, there is an Undo button.
5. 🏠 **Local only.** No telemetry, no accounts. Network calls happen only when you ask (for example a VirusTotal hash lookup).
6. 🧪 **No fake data.** Demo values are always labelled **DEMO** and never counted as threats.
7. 🔑 **No secrets in code.** API keys live outside the repository.
8. 🤝 **Honest limits.** BLACKVEIL does not promise absolute security or anonymity.

## 📸 Screenshots

> Coming with the first runnable build. Place images in `docs/screenshots/`.

A browser preview of the planned look is in [`docs/design/index.html`](docs/design/index.html).

## 🧱 Architecture

One Rust crate, built step by step.

```text
src/
├── core/         engine, events, config, module manager, scheduler
├── platform/     all unsafe code and Windows API calls
├── ui/           theme, THE EYE, dashboard, screens
├── monitoring/   processes, connections, network, DNS, startup
├── analysis/     trust engine, change detector
├── security/     scanner, YARA-X, quarantine, hardening, response
├── privacy/      browser and DNS privacy audit
├── storage/      SQLite, migrations, snapshots, history
├── reporting/    JSON and HTML export
└── integrations/ VirusTotal (hash lookup only)
```

**🧰 Stack:** 🦀 Rust · 🎨 egui / eframe · 💾 SQLite · 🪟 Windows API.

**⚡ Performance goals** (targets, to be measured and published with each release): low idle CPU, modest RAM, no constant background scanning, bounded event queues, configurable polling.

## 🔨 Build from source

Requirements: Windows 11, [Rust](https://rustup.rs) (stable, MSVC toolchain), Visual Studio Build Tools with *Desktop development with C++*, Git.

```powershell
git clone https://github.com/zquh09/blackveil.git
cd blackveil
cargo run --release
```

Checks:

```powershell
cargo check
cargo clippy --all-targets
cargo test
```

Some features will need administrator rights (for example ETW). BLACKVEIL will say so before asking.

## 🚀 Roadmap

- [x] 🎨 Visual identity and design reference
- [x] 🧿 THE EYE widget
- [x] 🏠 Dashboard screen
- [ ] 🌱 **v0.1**: window, Eye, dashboard, SQLite storage, everything compiles
- [ ] 🌿 **v0.5**: TRACE and CHRONICLE on real Windows data
- [ ] 🌳 **v1.0**: TRUST ENGINE, HARDENING, QUARANTINE, tests, first signed-checksum release
- [ ] 🧩 Browser extension, 🧬 YARA-X rules, 📡 Sigma rules

## 🚨 Responsible use

Use BLACKVEIL only on devices and networks you own or are authorised to inspect. Network features are limited to your own connections and local network.

## 🤝 Contributing

Issues and pull requests are welcome 🙌: bug reports, ideas, docs, code. Please read `CONTRIBUTING.md` first. One rule for contributors: no fake features, no demo data presented as real, no new dependency without a reason.

## 🔐 Security

🐞 Found a vulnerability? Please **do not** open a public issue. Use GitHub's *Report a vulnerability* button on the Security tab. See `SECURITY.md`.

## 📄 License

MIT. See [`LICENSE`](LICENSE).

<div align="center">

```text
 👁  watching  👁
```

</div>

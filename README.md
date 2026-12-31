# FynTime Keeper — Official Releases, Checksums & Documentation

**FynTime™** ([www.fyntime.com](https://www.fyntime.com)) is a parental control and family safety platform for **Windows 10 & Windows 11 PCs**, **Macs**, and **mobile devices**, built by [FynEtiq LLC](https://www.fynetiq.com).

It helps parents and kids agree on daily screen time budgets, shared gaming pools (across Roblox, Minecraft, Fortnite, and Steam), bedtime curfews, and safe web browsing across Google Chrome and Microsoft Edge.

FynTime works as a **companion for Microsoft Family Safety** (preventing tampering and fixing browser/app gaps) or as a **complete replacement** on standard local Windows user accounts.

---

## Official Links

- **Website**: [https://www.fyntime.com](https://www.fyntime.com)
- **Windows 10 & 11 Protection Overview**: [https://www.fyntime.com/windows](https://www.fyntime.com/windows)
- **Windows Installer Downloads**: [https://www.fyntime.com/downloads](https://www.fyntime.com/downloads)
- **Android Parent App (Google Play)**: [FynTime Keeper: Family Safety](https://play.google.com/store/apps/details?id=com.fyntime.keeper.parent)
- **Parent Setup & Troubleshooting Guides**: [https://www.fyntime.com/guides](https://www.fyntime.com/guides)
- **Frequently Asked Questions**: [https://www.fyntime.com/faq](https://www.fyntime.com/faq)
- **Transparency & Data Minimization Policy**: [https://www.fyntime.com/what-it-does](https://www.fyntime.com/what-it-does)
- **Privacy Policy**: [https://www.fyntime.com/privacy](https://www.fyntime.com/privacy)

---

## Latest Production Release: `v1.1.4` (Windows 10 & 11, macOS)

FynTime Keeper 1.1.4 counts app and group time more accurately.

An app that stays running in the background with no open window no longer uses up its group's time. On Windows, a minimized Microsoft Store app, such as Calculator, no longer uses up its group's time.

On Windows, time spent in Steam's own window now counts under Steam. For new setups and newly added kids, Steam is no longer placed in the Games group. If Steam is already in Games in your family, it stays there.

On Windows, when your kid has a blocked app to ask about, "Ask a Parent" now appears at the top of the FynTime Keeper window. If you finish Windows setup offline, FynTime Keeper no longer shows the PC as connected until it links your kid online.

On a Mac, when you block an app, the notice now tells your kid that a parent blocked it. Long status messages in your kid's FynTime Keeper window now show in full instead of being cut off. FynTime Web Guard now shows the FynTime icon in Launchpad. Staying on one website on a Mac without switching away now counts as one visit. FynTime now alerts you if a Mac's lock screen and time warnings stop working.

During Mac setup, FynTime Keeper now shows a message while it checks the Mac's accounts. If your own Mac account is already logged in, setup now opens there or tells you how to continue.

In FynTime summary emails, "Most used" now counts only active app time on computers. The "New apps" list no longer includes system files or FynTime's own apps. FynTime's own apps also no longer appear in Observed Apps. On fyntime.com, the Apps tab no longer shows Windows examples for kids who only use a Mac.

This update also brings stronger protection on Windows and Mac.

To get 1.1.4 now, download it from fyntime.com/downloads and install it on your kid's computer.

All installers are attached to this repo's [GitHub release](https://github.com/fynelz/fyntime-release/releases/tag/v1.1.4). Verify any of them against the SHA-256 checksums below:

| Package | Platform | Download URL | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| `FynTimeSetup-1.1.4+8821baa.exe` | Windows 64-bit (`x64`) | [Download EXE](https://github.com/fynelz/fyntime-release/releases/download/v1.1.4/FynTimeSetup-1.1.4+8821baa.exe) | `8821baa128f40509b082232bbe711edd7cf47e7f027fb15b3ae4682dc4429d14` |
| `FynTimeSetup-1.1.4+81fac2c-arm64.exe` | Windows ARM64 (`arm64`) | [Download ARM64 EXE](https://github.com/fynelz/fyntime-release/releases/download/v1.1.4/FynTimeSetup-1.1.4+81fac2c-arm64.exe) | `81fac2ceb9342e333e58ebe090a5196c0cb91fc87cb277d708ebcd8298c4d8a4` |
| `FynTimeSetup-1.1.4+2e80c12-macos.pkg` | macOS | [Download PKG](https://github.com/fynelz/fyntime-release/releases/download/v1.1.4/FynTimeSetup-1.1.4+2e80c12-macos.pkg) | `2e80c129f2bb7546a3599775e8bfb7b3ede3dc4ea4174b0d237c20dcead7c43d` |

### Verify Checksum

PowerShell (Windows):

```powershell
Get-FileHash .\FynTimeSetup-1.1.4+8821baa.exe -Algorithm SHA256
```

Terminal (macOS):

```bash
shasum -a 256 FynTimeSetup-1.1.4+2e80c12-macos.pkg
```

---

## FynTime Keeper vs. Microsoft Family Safety

| Capability | Microsoft Family Safety | FynTime Keeper |
| :--- | :--- | :--- |
| **Browser Filtering** | Microsoft Edge only (forces blocking Chrome) | Enforces domain limits and safe search across **Chrome & Edge** |
| **Gaming Budgets** | Separate per-app timers (kids hop between games) | **Shared App Groups** pool Roblox, Minecraft & Steam into one budget |
| **Tamper Resistance** | Single `WpcMonSvc` service | Dual interlocking LocalSystem services (`Keeper MR` & `Keeper RS`) |
| **Offline Enforcement** | Requires cloud sync to lock or update | **100% offline encrypted local cache** |
| **Countdown Warnings** | Sudden screen lock mid-game | Polite **15, 10, 5, 2, and 1-minute warnings** + 1-click bonus time request |
| **Windows Account Type** | Requires cloud Microsoft child account | Works with **local standard Windows accounts** or Microsoft accounts |
| **Privacy & Trust** | Extensive cloud activity telemetry | Visible tray icon, **zero keystroke logging**, **zero screenshots**, domain-only web logs |

---

## Parent Guides & Troubleshooting

1. [Microsoft Family Safety Screen Time Not Working on Windows 11? Causes & Permanent Fix](https://www.fyntime.com/guides/microsoft-family-safety-screen-time-not-working)
2. [How to Filter Chrome, Edge & Alternate Browsers on a Child Windows PC](https://www.fyntime.com/guides/block-chrome-brave-browsers-microsoft-family-safety)
3. [How to Set One Shared Daily Gaming Limit Across Roblox, Minecraft & Steam on Windows](https://www.fyntime.com/guides/shared-gaming-time-limit-roblox-minecraft-steam)
4. [How Kids Bypass Windows Parental Controls (Task Manager & Clock Tricks) & How to Stop It](https://www.fyntime.com/guides/stop-task-manager-clock-bypass-windows-parental-controls)
5. [Best Microsoft Family Safety Alternatives for Windows 10 & 11 PCs (2026 Comparison)](https://www.fyntime.com/guides/microsoft-family-safety-alternatives-windows)

---

© 2026 [FynEtiq LLC](https://www.fynetiq.com). All rights reserved.

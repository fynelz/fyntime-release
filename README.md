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

## Latest Production Release: `v1.1.3` (Windows 10 & 11, macOS)

FynTime Keeper 1.1.3 counts screen time and group time more accurately.

The last minutes before midnight could be missing from a day's screen time. FynTime now shows each past day's full time. If the computer was off or offline at midnight, those minutes show up the next time it is online and in use.

A minimized browser, such as Edge or Chrome, no longer uses up its group's time.

On Windows, signed games in C:\Riot Games now run like other installed apps. Steam is no longer blocked when it is installed on another drive.

On a Mac, Minecraft now goes into the Games group. If Minecraft is already under Other in your family, it stays there.

After you install 1.1.3, "Check for updates" finds each new version as soon as it is out.

To get 1.1.3 now, download it from fyntime.com/downloads and install it on your kid's computer.

All installers are attached to this repo's [GitHub release](https://github.com/fynelz/fyntime-release/releases/tag/v1.1.3). Verify any of them against the SHA-256 checksums below:

| Package | Platform | Download URL | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| `FynTimeSetup-1.1.3+15a068b.exe` | Windows 64-bit (`x64`) | [Download EXE](https://github.com/fynelz/fyntime-release/releases/download/v1.1.3/FynTimeSetup-1.1.3+15a068b.exe) | `15a068b3ec65838d787f9de0381685e53f52e47fd25d3174a038c264727108cb` |
| `FynTimeSetup-1.1.3+cfae07a-arm64.exe` | Windows ARM64 (`arm64`) | [Download ARM64 EXE](https://github.com/fynelz/fyntime-release/releases/download/v1.1.3/FynTimeSetup-1.1.3+cfae07a-arm64.exe) | `cfae07aeb50d2f1be7de2bdc4ead184f3b15db259688c4598314627880e8e935` |
| `FynTimeSetup-1.1.3+4173dc4-macos.pkg` | macOS | [Download PKG](https://github.com/fynelz/fyntime-release/releases/download/v1.1.3/FynTimeSetup-1.1.3+4173dc4-macos.pkg) | `4173dc467758bd405fc01f059f1a6a26d1dbf6ce84a9c0fee2c7a8938068f43a` |

### Verify Checksum

PowerShell (Windows):

```powershell
Get-FileHash .\FynTimeSetup-1.1.3+15a068b.exe -Algorithm SHA256
```

Terminal (macOS):

```bash
shasum -a 256 FynTimeSetup-1.1.3+4173dc4-macos.pkg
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

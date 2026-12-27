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

## Latest Production Release: `v1.1.0` (Windows 10 & 11, macOS)

**Apps**
- Pick your kid's apps in FynTime Keeper on their computer. One tick picks all games.
- Each app is one line now, with today's time, its group and its limit.
- After that, a new app your kid installs in the usual place runs at once and shows up in FynTime. You can limit or block it there.
- On a Windows PC, FynTime stops some new programs by itself. Your kid can ask you for most of them. The request shows the program's name, and its maker if known.
- Is the program outside the usual folders, such as in Downloads? Then your yes is for today only.

**Limits**
- Give an app or a group a different limit for each day of the week, and its own available times.
- Give an available time its own minutes, such as 30 minutes between 7 and 8.
- Block a whole group for one kid with one tap.
- Always Allowed: an app, such as one for homework, keeps working when its group's time is over. Screen time still counts.
- Unlimited today: lift screen time for one day. Tomorrow the limits are back by themselves.
- Screen time is now counted in full on days with no limit too.

**On a Mac**
- When screen time is over, the Mac locks and your kid's programs stay open behind the lock.
- On a Mac, FynTime Keeper now checks every program your child has open. Before, it could miss programs that had been open for a while. After this update, a program that isn't allowed may close. If your child needs it, allow it in the FynTime app.

All installers are attached to this repo's [GitHub release](https://github.com/fynelz/fyntime-release/releases/tag/v1.1.0). Verify any of them against the SHA-256 checksums below:

| Package | Platform | Download URL | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| `FynTimeSetup-1.1.0+ddcbe33.exe` | Windows 64-bit (`x64`) | [Download EXE](https://github.com/fynelz/fyntime-release/releases/download/v1.1.0/FynTimeSetup-1.1.0+ddcbe33.exe) | `ddcbe33fbe4179dd295e91247c72df5cb6c929b053b3f9b3763247d11696baaa` |
| `FynTimeSetup-1.1.0+48e00c9-arm64.exe` | Windows ARM64 (`arm64`) | [Download ARM64 EXE](https://github.com/fynelz/fyntime-release/releases/download/v1.1.0/FynTimeSetup-1.1.0+48e00c9-arm64.exe) | `48e00c96f3b3028c2435142ce856d052407c71d9678779b080e86e569c77ec58` |
| `FynTimeSetup-1.1.0+4d05e3d-macos.pkg` | macOS | [Download PKG](https://github.com/fynelz/fyntime-release/releases/download/v1.1.0/FynTimeSetup-1.1.0+4d05e3d-macos.pkg) | `4d05e3dfe61034df493fd75d391094239e0eabe872a4e17d5094e1b4f386f194` |

### Verify Checksum

PowerShell (Windows):

```powershell
Get-FileHash .\FynTimeSetup-1.1.0+ddcbe33.exe -Algorithm SHA256
```

Terminal (macOS):

```bash
shasum -a 256 FynTimeSetup-1.1.0+4d05e3d-macos.pkg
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

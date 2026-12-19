# DWUT - Darko's Windows Utility Tool

One app for tuning, cleaning, repairing and tidying up a Windows 10 / 11 PC. DWUT is an Electron app (the UI) on top of a Python
backend (all the real logic, PowerShell scripts included). Electron talks to the backend over a JSON pipe (`backend/server.py`).
Windows only, 64-bit / 32-bit / ARM64. Most features need Administrator.

## VT SCAN (VIRUS TOTAL)
https://www.virustotal.com/gui/file/73ec267764601fe9fe8b6ef881da052a26c31ba5eaa926fbb9b29c6682426f1d

## Install / run
* **One-liner** (PowerShell, any window):
  `irm https://raw.githubusercontent.com/supportpantheon-sys/Darkos-Windows-Utility-Tool-DWUT/main/bootstrap.ps1 | iex`
* **From this folder:** double-click `run.bat` (or right-click `bootstrap.ps1` > Run with PowerShell). It elevates itself, installs what is
  missing (Python 3.10+, the pip packages, the Electron runtime with a SHA-256 check), makes a desktop shortcut and launches DWUT.
  Run it again any time to repair or update an install. Everything lives in `%LOCALAPPDATA%\DWUT`.
* **Dev:** `npm install`, `npm start` (needs Python 3.10+ and `pip install -r requirements.txt`).
* **Lost internet after a crash while a VPN / proxy was on?** Run `Repair-Internet.bat`, or use the red "Restore Internet" button.

## What's inside

**Sidebar pages:** Dashboard, Optimizer, Gaming, Debloat, Proxy Center, VPN, Network Monitor, USB Flasher, VM Builder, Tools, Cleaner, Settings.

### DWUT 1 CLICK BUTTON (Dashboard, tray)
The whole tune-up in one run, in a safe order: restore point, debloat, clean + optimize every drive, free RAM / CPU / GPU, tweaks,
TBOK-style system optimizations, Windows Recall off (Windows 11), extra safe cleanups, DISM, SFC, High CPU Power Config repair,
every app on the high-performance GPU, power mode, visual effects, and a network stack reset last. You only decide five things, each in a
popup that looks like the real page: apps to remove, tweaks, system optimizations (55 individual switches), power mode, visual effects.
Live step list and log, "Stop after current step", and a tray notification when it finishes. Takes about 20 - 60 minutes (mostly DISM and SFC).
Xbox apps and services are never touched. Service start modes are saved to `%LOCALAPPDATA%\DWUT\Backups` before they change.

### TBOK (CORPORATE AND BUSINESS) (Dashboard, tray)
Runs The Beard of Knowledge's TBOK Windows Performance Optimizer v1.6.2, bundled unmodified in `backend/vendor/tbok`, in its own console window.
A warning popup explains who it is for first, and a credits popup + notification links to the author's repository. Credit and thanks to
TheBeardOfKnowledge: https://github.com/TheBeardofKnowledge/TBOK-Win11Optimizer

### Optimizer
Repairs (DISM / SFC and more), Config Tools (Command Prompt, PowerShell, Group Policy, Local Security, Performance Options with a
"DWUT recommended" preset), Updates (Windows Update and WinGet app updates where you tick exactly which apps), Performance Plans
(Ultimate and Extreme Performance with verified activation).

### Gaming
Game Booster: closes background apps you choose (an exclusion popup opens first), power plan, process priority, auto-detects the running game
(130+ known games). FPS Unlocker for Roblox (every install, incl. Store, Bloxstrap, Fishstrap, Voidstrap), Fortnite and Minecraft Java by
editing config files only - nothing touches game memory.

### Debloat
Pick the apps and features to remove, with a restore point first.

### VPN and Proxy Center
* **VPN:** "Automatic" carries the whole PC through a full-system tunnel with a kill switch and DNS protection; choosing a country uses the
  shared-server pool. Change country while connected. Everything it changes is recorded in `%LOCALAPPDATA%\DWUT\vpn_state.json` and undone
  on disconnect, on exit and on the next start after a crash.
* **Proxy Center:** checker (ping, jitter, YouTube, Discord, real speed per proxy), a local failover relay (HTTP / SOCKS4 / SOCKS5), and a
  proxy-based VPN mode with kill switch, DNS-leak, IPv6 and WebRTC protection. Free proxies are free-proxy speed.

### Network Monitor
Live per-app network use.

### USB Flasher and VM Builder
* **USB Flasher:** flash a stick (pick drive, pick OS, automatic download + checksum + write + verify), Ventoy multi-boot, restore a stick to
  normal, back up to `.img`, ISO library. Windows 10/11 (official ISO), Ubuntu, Mint, Fedora, Debian, Arch, openSUSE, Alpine, Kali, Parrot,
  Tails, Hiren's PE and more, or your own ISO. Only USB disks are shown and nothing is erased until the download is verified.
* **VM Builder:** pick drive, OS, specs. VirtualBox is installed silently and the VM created (unattended install where the ISO supports it);
  VMware gets the ISO plus a step-by-step guide.

### Cleaner and Tools
Disk Cleanup (every event-log channel, temp files, per-file freed-space numbers), Deep Clean (downloads and runs malware scanners, then removes
everything it installed; "Protect programs" popup and DWUT's own processes are always protected), registry cleaner, startup manager and a
tool launcher. "Check Tool Links" reports which download links are alive.

### Tools > Health
A real health scan of the whole PC, with a score bar per component (full and green = healthy, short and red = problem) and one overall score.
Nothing is simulated: every reading comes from Windows (WMI / CIM), the drives' own SMART data, the Windows event log (last 30 days),
NVIDIA's NVML, and LibreHardwareMonitor sensors when that is running. Checked: **CPU** (temperature, load, clock, hardware-error reports,
firmware throttling), **memory** (use, commit, paging, out-of-memory events, last Windows Memory Diagnostic, RAM speed), **every drive**
(Windows health, SMART failure prediction, SSD wear, temperature, uncorrectable errors, disk-error events, free space), **GPU** (temperature,
thermal throttling, driver crashes, VRAM, PCIe link), **battery** (wear, cycles), **cooling** (thermal zones, throttle limit, fans),
**network** (per adapter: link speed, error/drop rate, router and internet loss / latency / jitter, DNS, Wi-Fi signal),
**motherboard and firmware** (board and BIOS identity, UEFI / Secure Boot / TPM, CPU virtualization, memory slots, power-rail voltages),
**drivers and devices** (Device Manager errors, unsigned and old drivers) and **Windows** (unexpected shutdowns, blue screens, DISM
component-store check, antivirus, firewall, update age, boot time). Every card shows who made the part and its exact model (CPU, each RAM stick with its part number, each drive with its firmware, GPU with its
PCI ID and card maker, motherboard and BIOS, network adapters, battery, monitors, audio, OS), and a "Your hardware" list sums it all up. A brand that
had to be worked out from a part number or PCI ID says so next to it; serial numbers and MAC addresses are never collected. A reading the PC cannot give (sensor not exposed, needs Administrator)
shows "Not available" with the reason and is left out of the score - it is never guessed. "Copy report" puts the full report on the clipboard.
Motherboard / BIOS detection lives in its own module (`backend/modules/health/motherboard.py`, RPC `health.motherboard`) so a BIOS category can reuse it.

### Built-in windows and tray
* **DWUT Task Manager** (Ctrl+Shift+Esc) and **Run** window (Win+R): DWUT-themed replacements, can be turned off in Settings.
* **Command Prompt / PowerShell windows** wrapped around the real shell (ConPTY), with an "open as administrator?" choice.
* **Tray menu:** Open DWUT, Task Manager, Command Prompt, PowerShell, 1 CLICK, TBOK, Quick Optimize / Clean / SFC + DISM / Game Boost,
  Network Monitor, VPN controls, Exit. Closing the window hides DWUT to the tray; **Exit** ends DWUT completely.
* **Personalization:** themes, music-reactive backgrounds (live beat detection from what your speakers play), particles.
* One shared sampler feeds CPU, RAM, GPU, disk activity, network and temperatures, so every page shows the same numbers.

## Exiting
Tray > Exit, the Task Manager's End Task, or closing the console DWUT was started from all shut down the backend, terminal helpers and VPN /
proxy changes. If an earlier run ever gets stuck, the next launch detects it after about 8 seconds, ends it and starts fresh. Tools DWUT
launched for you (the TBOK window, DISM / SFC runs, Windows tools) are left running on purpose.

## Requirements
Windows 10 (1809+) or 11, Python 3.10+, internet for installing and for downloads. Python packages are in `requirements.txt` (psutil, pywin32,
requests, wmi, nvidia-ml-py, PySocks required; pycaw, numpy, PyAudioWPatch, pywinpty optional and installed automatically when used).

## Honest limits
* The VPN's proxy-based modes only cover apps that follow Windows proxy settings (browsers, Discord, Store apps, most clients), not games or apps
  using raw UDP; the kill switch still blocks leaks, so those apps will not work while it is on.
* FPS Unlocker only offers games that have a config-file cap. Valorant, Apex and similar have none, so they are not offered.
* Parts of DWUT were tested with Windows APIs simulated. Real-hardware behaviour (powercfg, DISM, UAC, tool downloads) can differ, so if
  something misbehaves check `%APPDATA%\DWUT\logs` and `%LOCALAPPDATA%\DWUT\logs`.

## Version history
Full per-round notes are in `CHANGES-V9.md`. Short version:
* **v10:** Efficiency pass: the Task Manager backend worker is demand-driven and hidden / minimised windows stop their timers and animation loops, so idle CPU / GPU use is much lower. Theme-aware visual polish layer and animation engine across every page, redesigned Health tab. Refined darker gradient aesthetics with deep contrast tones, tactile button-styled sliders, enlarged high-legibility console toggle switches, fixed transparency control, interactive mascot Game Booster shortcut, dynamic telemetry alerts with themed disk status, and enhanced game overlay with multi-key shortcuts (Ctrl+Shift+O / F4).
* **v9:** Tools > Health scan, DWUT 1 CLICK BUTTON, TBOK button, system optimizations popup, DWUT Task Manager + Run window, terminal windows, shared performance
  sampler, new beat detection, tray VPN fixes, clean-exit fix.
* **v6:** VPN as its own category, VM Builder, 130+ games in the Game Booster, Deep Clean protection popup.
* **v5:** USB Flasher, VPN location changer, rewritten power plans, update toast.
* **v4:** Proxy VPN mode with kill switch.  **v3:** proxy failover relay.  **v1 - v2:** Electron rewrite of the original CustomTkinter app,
  Disk Cleanup, Game Booster, FPS Unlocker and Deep Clean fixes.

## DASHBOARD
<img width="1558" height="825" alt="image" src="https://github.com/user-attachments/assets/c7f1505a-c916-40e8-a6c4-7388de487012" />

## OPTIMIZER
<img width="1566" height="829" alt="image" src="https://github.com/user-attachments/assets/618d2943-ad82-4f08-bdcf-4f633de972ff" />

## GAMING
<img width="1561" height="827" alt="image" src="https://github.com/user-attachments/assets/ce64e0d3-4462-4989-87b5-ae514c2ef14b" />

## DEBLOAT
<img width="1562" height="828" alt="image" src="https://github.com/user-attachments/assets/577dee1d-a985-4c19-b6b9-ce6e80d34aa4" />

## VPN
<img width="1563" height="831" alt="VPN2" src="https://github.com/user-attachments/assets/82eb51f8-a659-4922-9b69-a9139d7273e6" />

## NETWORK MONITOR
<img width="1556" height="826" alt="NETWORKMONITOR" src="https://github.com/user-attachments/assets/a9d2a260-db6b-47b6-88ef-17ee1034ea89" />

## USB FLASHER
<img width="1561" height="825" alt="image" src="https://github.com/user-attachments/assets/39d4af20-5721-47d7-8faf-39ad4f68fa0c" />

## VM BUILDER
<img width="1562" height="828" alt="image" src="https://github.com/user-attachments/assets/0af3b8f8-bfab-4867-b4ec-fa964f893bf8" />

## TOOLS
<img width="1567" height="831" alt="image" src="https://github.com/user-attachments/assets/92bb6f6b-cbf5-4c77-99f2-46fb06564f9c" />

## CLEANER
<img width="1567" height="826" alt="image" src="https://github.com/user-attachments/assets/05a50703-388c-42f0-8761-c62e087de74d" />

## BIOS
<img width="1564" height="827" alt="image" src="https://github.com/user-attachments/assets/2d66f1a5-b177-425b-92c7-143fae620b7f" />

## PROFILES
<img width="1565" height="828" alt="image" src="https://github.com/user-attachments/assets/1c58e868-d128-4037-bb48-5d1388b697cb" />

## SETTINGS
<img width="1567" height="830" alt="image" src="https://github.com/user-attachments/assets/730fe036-1fbb-47a3-8661-64ae0cddec68" />

## TASK MANAGER
<img width="1275" height="878" alt="image" src="https://github.com/user-attachments/assets/56f722c1-1f0f-43d1-b77a-89051af7299c" />
<img width="1279" height="880" alt="image" src="https://github.com/user-attachments/assets/1194bae2-e72f-4a4a-95d8-4e8c6e3ec7f6" />
<img width="1276" height="875" alt="image" src="https://github.com/user-attachments/assets/c452d232-c265-46c7-bae8-48a39e55ea23" />
<img width="1275" height="874" alt="image" src="https://github.com/user-attachments/assets/3c98af4f-62d6-4d7f-82fd-3c127c63d619" />


## GAME OVERLAY
<img width="1916" height="1030" alt="image" src="https://github.com/user-attachments/assets/8952b343-0ce2-458f-9a5b-48a0ca2cc58f" />
<img width="1276" height="876" alt="image" src="https://github.com/user-attachments/assets/8701a394-7409-4c3a-80b4-c2944e5fed18" />



---
Copyright © 2026 Darko / Darko-Development

## Darko's Windows Utility Tool — Non-Commercial, No-Rebranding License and End-User License Agreement

**License identifier:** `LicenseRef-DWUT-NC-1.0`
**Version:** 1.0
**Effective date:** January 1, 2026
**Copyright:** © 2026 Darko / Darko.Dev
**Official project repository:** <https://github.com/Darko-Development/Darkos-Windows-Utility-Tool-DWUT>

> **Important classification:** This is a custom, source-available license. It is **not** the GNU General Public License, is not GPL-3.0, and is not an OSI-approved Open Source license. It deliberately prohibits commercial use and rebranding. Do not describe DWUT as GPL-licensed or OSI-approved open-source software.

Please read this agreement before downloading, installing, copying, modifying, forking, sharing, or using Darko's Windows Utility Tool ("DWUT" or the "Software"). By doing any of those things, you agree to these terms. If you do not agree, do not use, copy, modify, or distribute the Software.

### 1. Permission to use, copy, and modify

Subject to every condition in this agreement, Darko / Darko.Dev grants you a limited, non-exclusive, worldwide, royalty-free permission to:

- Download, install, and use DWUT for personal, educational, community, and other strictly non-commercial purposes.
- Install and use DWUT on multiple devices.
- Inspect, copy, modify, fork, and create derivative versions of the Software.
- Share unmodified copies and modified versions with other people, provided that the copies are given away at no charge and comply with this agreement.

This agreement does not transfer ownership of DWUT or any copyright, trademark, or other intellectual-property rights.

### 2. DWUT must keep its name and attribution

Every copy, fork, modified version, or derivative build of DWUT that you share or distribute must:

1. Retain the product name **Darko's Windows Utility Tool (DWUT)**. You may not rename, rebrand, white-label, or remove the DWUT identity to present the Software as an unrelated product.
2. Preserve the original copyright, author, repository, license, and other attribution notices included with the Software.
3. Keep a clear attribution to **Darko / Darko.Dev** and link to the official repository: <https://github.com/Darko-Development/Darkos-Windows-Utility-Tool-DWUT>.
4. Clearly identify your changes and identify the build as a **modified community build of DWUT**, including the modifier's name and the modification date. This notice must not imply that Darko / Darko.Dev created, reviewed, endorsed, or supports your modified build.

You may add your own contributor or maintainer credit, but it must be additional to—not a replacement for—the DWUT name and original attribution.

### 3. No commercial use or profit

DWUT and any copy, fork, modification, or derivative version may be used, shared, or distributed **only for non-commercial purposes**. You may not use the Software to obtain direct or indirect commercial or financial benefit.

Without limiting that rule, you may not:

- Sell, rent, lease, license, or otherwise charge money for DWUT or any copy, fork, modified version, installer, access key, feature, or download.
- Put DWUT or any of its functionality behind a paywall, subscription, membership, paid tier, or other payment requirement.
- Bundle DWUT with a paid product, paid service, paid support package, or commercial offering.
- Monetize a DWUT download, distribution channel, build, or service through advertising, sponsorship, affiliate links, paid placement, donations, tips, or other compensation connected with DWUT.
- Offer paid installation, hosting, support, maintenance, customization, or derivative-build services based on DWUT.
- Use DWUT as part of a business or commercial operation, or to promote, operate, or deliver a product or service for commercial advantage, even where the DWUT download itself is free.

A person or organization may not avoid this section by describing a payment as a donation, contribution, service fee, bundle price, sponsorship, or another label.

### 4. Modified versions must remain freely available with source

If you share, publish, or distribute a modified version of DWUT, you must:

- Make the complete corresponding source code for that version publicly available at no charge, including your modifications, build scripts, and files needed to understand and rebuild the distributed version.
- Keep the source readable and unobfuscated. Do not intentionally hide, withhold, encrypt, or make the source unavailable to recipients.
- Make the modified version and its source available under this same **DWUT Non-Commercial, No-Rebranding License (DWUT-NC-1.0)**.
- Include a copy of this agreement and preserve all applicable third-party license and attribution notices.

You may keep changes private when you do not share or distribute the modified version to anyone else. This section does not require you to publish unrelated software that is not based on or derived from DWUT.

### 5. Third-party software, assets, and upstream licenses

DWUT may include, bundle, link to, or download third-party software, libraries, fonts, artwork, scripts, and other materials. Those components are **not relicensed by this agreement**. They remain governed by their own copyright notices, license files, and terms.

Where a third-party component's license grants rights that differ from this agreement, that third-party license controls for that component only. Nothing here removes rights already granted by a third-party rights holder, and nothing here authorizes you to violate a third-party license. You are responsible for reviewing and complying with those terms when redistributing a component.

The official DWUT repository includes acknowledgements and component notices. In particular, the project credits TheBeardOfKnowledge for the bundled TBOK Windows Performance Optimizer: <https://github.com/TheBeardOfKnowledge/TBOK-Win11Optimizer>. That upstream project and its contents remain subject to their own applicable terms.

### 6. Ownership and attribution

Darko / Darko.Dev and the respective contributors retain ownership of their original contributions to DWUT. All original notices must remain intact in every copy and modified version. This agreement grants only the permissions expressly stated above.

The DWUT name, branding, mascot, visual identity, and related marks may not be used to suggest that a modified build is an official Darko / Darko.Dev release or is endorsed by Darko / Darko.Dev. The requirement to retain the DWUT product name is an attribution and identification condition; it is not permission to impersonate the official project.

### 7. Compliance and termination

Your permissions under this agreement continue only while you comply with all of its terms. A violation—including rebranding DWUT, removing required attribution, charging for a copy, monetizing a DWUT-based offering, or distributing modified builds without the required source—automatically terminates your permissions under this agreement.

If you stop the violating activity and fully correct the violation, your permissions may be reinstated by the rights holder. Unless and until reinstatement occurs, you must stop using, sharing, and distributing copies or modified versions that rely on the terminated permissions. This section does not affect rights that apply independently under a third-party component's license.

### 8. No warranty

DWUT is provided **"AS IS"**, without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, accuracy, availability, uptime, compatibility, security, or non-infringement.

System maintenance, debloating, registry changes, disk and partition operations, USB flashing, VPN/proxy changes, repairs, driver operations, and other administrative actions can affect your device, data, network, or operating system. You are responsible for reviewing each operation, maintaining backups, and deciding whether to proceed. No result or compatibility is guaranteed.

### 9. Limitation of liability

To the maximum extent permitted by applicable law, Darko / Darko.Dev, the authors, and contributors will not be liable for any direct, indirect, incidental, special, exemplary, consequential, or punitive damages, or for any loss of data, files, revenue, profits, business, access, network connectivity, device functionality, or other losses arising from or related to the Software or this agreement, regardless of the legal theory.

Nothing in this agreement excludes or limits liability where applicable law does not permit that exclusion or limitation.

### 10. No endorsement of modified builds

Modified and community builds are made by their respective modifiers. They are not official DWUT releases. Darko / Darko.Dev has no obligation to provide support, updates, security fixes, review, or maintenance for a modified build and does not endorse it unless expressly stated in writing.

### 11. Entire agreement and severability

This agreement governs the permissions granted by Darko / Darko.Dev for the original DWUT materials covered by it. If a provision is held unenforceable, it will be limited only to the minimum extent necessary, and the remaining provisions will continue to apply to the extent permitted by law. Third-party licenses remain separate and take precedence for their respective components.

### 12. Questions and official source

For the official source, notices, updates, and project contact route, use the DWUT repository:

<https://github.com/Darko-Development/Darkos-Windows-Utility-Tool-DWUT>

**Copyright © 2026 Darko / Darko.Dev. All rights reserved except for the limited permissions expressly granted by this agreement.**

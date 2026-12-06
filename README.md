# DISABLE THERMAL UNIVARSAL

**Universal (best-effort) Magisk / KernelSU module to disable thermal controls on Android**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#compatibility)
[![Root](https://img.shields.io/badge/Root-Magisk%20%2F%20KernelSU-7c3aed?style=for-the-badge)](#installation)
[![Version](https://img.shields.io/badge/Version-1.15-7c3aed?style=for-the-badge)](#changelog)

> **Important warning**
>
> Disabling thermal controls can cause **overheating**, abnormal throttling behavior, reduced battery lifespan, or **hardware damage**.  
> Use this module at your own risk. You are fully responsible for any outcome.

---

## Overview

**DISABLE THERMAL UNIVARSAL** is a Magisk/KernelSU module that attempts to disable thermal engines, thermal zones, and related thermal services on Android devices during boot. It also includes a built-in **WebUI** for monitoring thermal status and running manual disable commands.

## Features

- **Disable thermal zones** (`/sys/class/thermal/thermal_zone*/mode`) (best-effort).
- **Disable common MSM thermal parameters** (best-effort).
- **Stop common thermal services** (e.g. `thermal-engine`, `thermald`, `mi_thermald`, thermal HAL services, etc.).
- **Built-in WebUI** to:
  - View thermal zone status (type/temperature/mode)
  - View thermal properties (`getprop | grep thermal`)
  - Run manual thermal disable
  - Check thermal services
- **Action button (`action.sh`)** to generate a status snapshot and run a local WebUI server (busybox httpd).

## Compatibility

- **Root manager:** Magisk / KernelSU (and similar variants supporting the same module structure)
- **Devices:** Universal (best-effort)
- **Note:** Thermal service names, paths, and driver behavior vary by device/ROM/vendor. This module does **not** guarantee all thermal mechanisms on every device can be fully disabled.

## Installation

1. Download the latest ZIP from [Releases](https://github.com/Hafiezanarman/DISABLE-THERMAL-UNIVARSAL/releases).
2. Open **Magisk** / **KernelSU**.
3. Install the module ZIP.
4. Reboot your device.
5. (Optional) Open the module **WebUI** to check status.

## WebUI Usage

### 1. Open from the Manager WebUI (Recommended)
Open the module from the **WebUI** menu in KernelSU/Magisk. This is the recommended mode because the WebUI uses the `ksu.exec` API to read status and execute commands.

What the WebUI shows:
- **Thermal Zones:** zone list (type, temperature, mode/policy)
- **Quick Actions:** *Disable Thermal* and *Check Services*
- **Thermal Properties:** output from `getprop | grep thermal`
- **Execution Log:** command/action output

### 2. Action Button (Alternative / Snapshot)
The module **Action** button runs `action.sh`, which:
- Creates a thermal status snapshot to `webroot/status.txt`
- Tries to start a local server at `http://127.0.0.1:8765/` (if `busybox httpd` is available)
- Press Action again to stop the server

> If the WebUI is opened in a regular browser, live shell execution may be limited. Use the snapshot (`status.txt`) or open the page from the manager WebUI.

## Module Structure (Summary)

```text
.
├── module.prop
├── update.json
├── CHANGELOG.md
├── README.md
├── customize.sh
├── install.sh
├── action.sh
├── common/
│   ├── service.sh
│   ├── post-fs-data.sh
│   └── uninstall.sh
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── banner.png
└── system/...
```

## Magisk Update Channel

This module includes `updateJson` in `module.prop`:

```prop
updateJson=https://raw.githubusercontent.com/Hafiezanarman/DISABLE-THERMAL-UNIVARSAL/main/update.json
```

For update notifications to work:
1. `update.json` and `CHANGELOG.md` must be available in the GitHub repo `main` branch.
2. The release/tag and ZIP file must match the URL in `update.json`.
3. The installed module `versionCode` must be lower than the one in `update.json`.

## Important Notes

- This module uses a **universal best-effort** approach; results vary by device.
- Some thermal services may be restarted by vendor services or ROM behavior.
- If you experience bootloops, overheating, or abnormal behavior, disable/remove the module via safe mode / recovery / module manager.
- Use only if you understand the risks.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

## Credits

- **Author:** CJ7
- **YouTube:** https://www.youtube.com/@CJ7xGAM1NG

## Disclaimer

This software is provided "as is", without warranty of any kind. Use it wisely. All risks are the user's responsibility.

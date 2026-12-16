# Stonewards FOVPlus

**Extend Stonewards' built-in FOV slider from 100° to 150° without changing the game's settings interface.**

## ✨ Features

- **Wider FOV** — raise the maximum of the original FOV slider from **100° to 150°**.
- **Native settings** — adjust and save your FOV using Stonewards' existing controls, with no new menu or hotkeys.
- **Client-side** — only players who want a wider FOV need to install FOVPlus.

## 🎮 How to use

1. Launch Stonewards with FOVPlus enabled.
2. Open **Settings → Game → FOV**.
3. Move the built-in slider to your preferred FOV, up to **150°**.

The mod works automatically; there are no additional settings or keybinds.

**Before uninstalling:** set FOV back to **100° or lower** so the saved value is within the unmodded game's range.

## 📦 Installation

### Mod manager

Install [FOVPlus](https://thunderstore.io/c/stonewards/p/thereisnouser/FOVPlus/) using **r2modman** or another compatible Thunderstore mod manager, then launch Stonewards through **Start modded**. The package declares **BepInExPack 5** as a dependency.

If you have an old **FOVControl** development build installed, disable or remove it to avoid duplicate patches.

## 🛠️ Development

### Build from source

Requires **.NET SDK 8 or newer**, **PowerShell**, an installed copy of Stonewards, and a mod-manager profile with **BepInEx 5** installed.

```powershell
git clone https://github.com/thereisnouser/stonewards-fov-plus.git
cd stonewards-fov-plus

$gameDir = 'C:\path\to\Stonewards'
$profileDir = Join-Path $env:APPDATA 'r2modmanPlus-local\Stonewards\profiles\stonewards-fov-plus'

powershell -NoProfile -ExecutionPolicy Bypass -File .\build-and-install.ps1 `
  -GameDir $gameDir `
  -ProfileDir $profileDir
```

Replace the example game directory and profile path with your actual locations. Close the game before installing a locally built plugin.

### Implementation

FOVPlus is a **BepInEx 5** plugin targeting **.NET Standard 2.1**. A Harmony postfix raises the value returned by `GameSettingsControllerSO.get_FPSFovMax()` to at least 150; the game continues to manage the settings slider, camera, and saved FOV.

To build a Thunderstore upload archive with the same `$gameDir` and `$profileDir` values:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\package-thunderstore.ps1 `
  -GameDir $gameDir `
  -ProfileDir $profileDir
```

The script validates the release metadata and 256×256 PNG icon, builds the plugin, and creates `dist/FOVPlus-0.1.2.zip` containing the compiled DLL and Thunderstore files. It does not upload the archive.

## 🔗 Links

[Thunderstore](https://thunderstore.io/c/stonewards/p/thereisnouser/FOVPlus/) · [Report an issue](https://github.com/thereisnouser/stonewards-fov-plus/issues) · [Changelog](thunderstore/CHANGELOG.md)

---

*Made by thereisnouser*

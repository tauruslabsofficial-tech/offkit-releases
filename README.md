# offkit-releases

Official releases for **Offkit**, the offline file toolkit by Taurus Labs. Convert, compress, merge, split and lock PDFs, Word, Excel, slides and images on your own computer. Nothing is uploaded.

**[Download the latest version →](https://github.com/tauruslabsofficial-tech/offkit-releases/releases/latest)**

| Your computer | File |
| --- | --- |
| Mac with Apple Silicon (M1 and later) | [`Offkit-mac-arm64.dmg`](https://github.com/tauruslabsofficial-tech/offkit-releases/releases/latest/download/Offkit-mac-arm64.dmg) |
| Mac with Intel | [`Offkit-mac-x64.dmg`](https://github.com/tauruslabsofficial-tech/offkit-releases/releases/latest/download/Offkit-mac-x64.dmg) |
| Windows 10 / 11, 64-bit | [`Offkit-windows-x64-setup.exe`](https://github.com/tauruslabsofficial-tech/offkit-releases/releases/latest/download/Offkit-windows-x64-setup.exe) |

## Installing

**macOS:** open the `.dmg` and drag Offkit into Applications. Offkit isn't notarised by Apple yet, so the first time you open it macOS can't check it: click **Done**, then go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

**Windows:** run the installer (no administrator rights needed). If SmartScreen appears, click **More info → Run anyway**; the installer isn't code-signed yet.

Each release also lists `SHA256SUMS.txt` to check your download.

## Using it

Offkit lives in the menu bar (macOS) or system tray (Windows).

- **Mac:** drag any file and hold it still for a moment. The ring opens under your cursor; let go on an action.
- **Anywhere:** press **⌥ Option + ⇧ Shift + Space** (Windows: **Alt + Shift + Space**) and type what you want, like `convert word to pdf`.

---

This repository only hosts the installers. Builds are published here automatically from the private source repository.

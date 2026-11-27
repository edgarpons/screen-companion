# Screen Companion — PC app

Your World of Warcraft map, quests and bags on your phone or tablet, live, while you play on your PC.

This is the PC half of **Screen Companion**. You also need the addon, from CurseForge.

## Download

Get the latest version from **[Releases](../../releases)**:

| System | File |
| --- | --- |
| Windows 10/11 (64-bit) | `ScreenCompanion-windows-x64.zip` |
| macOS 13+ (Apple Silicon) | `ScreenCompanion-macos-arm64.zip` |

You don't need to install anything else: each download has everything it needs inside.

## Setup

1. Install the Screen Companion addon and log in to the game.
2. Unzip the download and open **Screen Companion**.
3. Your browser opens the app's page. Choose how your phone connects:
   - **Local network:** your phone and PC are on the same Wi-Fi. This is the simplest option.
   - **Tailscale:** works from anywhere and is encrypted end to end. You need [Tailscale](https://tailscale.com) installed on both the PC and the phone.
4. Scan the QR code with your phone.
5. The first time, the app measures your screen and may ask you to type `/reload` in the game. After that, the strip shrinks to the smallest size your screen reads reliably (often 2 pixels per block).

To stop the app, click **Quit** on its page (on Windows, closing the app's window also works).

## First-run warnings

The app is not code-signed yet, so your system will warn you the first time you open it.

- **Windows:**
  - SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.
  - In local network mode, Windows Firewall asks whether to allow access. Allow it on **private** networks.
- **macOS:**
  1. Open the app once. macOS refuses to open it.
  2. Go to *System Settings → Privacy & Security* and click **Open Anyway**.
  3. Allow **Screen Recording** for "Screen Companion Reader", then open the app again.

## What it does and doesn't do

Addons cannot use the network, so the addon draws a small strip of colored pixels in the top-left corner of the game. The app captures **only that corner** of the game window, decodes it and sends the data to your phone.

The app never sends anything to the game: no keys, no clicks, no automation. It runs only on your PC and your own network (or your Tailscale network), with no cloud server in between.

## Status

This is a **beta** release:
- The macOS app has been tested.
- The Windows app is new and has not yet been tested on many PCs.

If something doesn't work, please [open an issue](../../issues).

## Checksums (v0.1.1, SHA-256)

```
02bdcc2378073e8b486dd3d7679eb8f6e010a4df9174afc633f9c2e9d713eb9a  ScreenCompanion-windows-x64.zip
08ad7aadb1dd49e43b9f1bf010dac9bb188798fde31d0d2e347a331d8b65db1d  ScreenCompanion-macos-arm64.zip
```

World of Warcraft is a trademark of Blizzard Entertainment. Screen Companion is not affiliated with or endorsed by Blizzard.

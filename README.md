# GITADORA Arena Fix

[简体中文](README.zh-CN.md)

Run **GuitarFreaks** or **DrumMania** on one monitor or route the cabinet screens to separate displays. Arena Fix adds smoother note movement and corrects animation speed above 60 Hz.

Tested on GITADORA Delta `M32-007-2025122301` with spice2x on Windows x64.

[Local two-player GuitarFreaks](docs/guitar-two-player.md) is experimental and off by default.

## Download

Open the latest successful [Windows build on main](https://github.com/JamesLewisLiu/gd-arena-fix/actions/workflows/build.yml?query=branch%3Amain) and download the artifact ending in **`-binary.zip`**.

## Start

1. Extract the ZIP beside `spice64.exe` (usually in `contents`). Merge the `modules` folder. **Keep your existing `modules/gd-arena-fix.ini` when upgrading.**
2. Open **`gd-arena.exe`** and choose your game. For a single display, leave only **Center monitor** enabled.
3. Click **Center monitor** and match **Game refresh rate** to your display. The default is **4K at 120 Hz**. Try 1080p if the frame rate drops.
4. For single-monitor login and PIN entry, turn on **Key Bindings → Enable keyboard navigation**. Click **Start Game** or **Save & Start**.

Settings save automatically and take effect on the next launch. If your batch file uses extra flags, add them under [Launch Options](docs/config-gui.md#start-game). Keep passwords in SpiceCfg.

| GuitarFreaks | DrumMania |
| --- | --- |
| ![GuitarFreaks with the touch screen disabled](docs/images/guitarfreaks.png) | ![DrumMania with all four screens enabled](docs/images/drummania.png) |

## AutoPlay

Set `AutoPlay=1` under `[display]` in `modules/gd-arena-fix.ini` for automatic Perfect hits, DrumMania chart sounds, GuitarFreaks long notes and Wailing. The Wailing delay stays at 250 ms (15 ticks at 60 Hz) even at higher refresh rates.

If spice2x applies the complete `AUTOPLAY` patch for `M32-69435e80_ec980` at startup, leave `AutoPlay=0` (the default). The plugin recognizes that patch automatically. Restart the game after changing either setting.

## Help

- **Launch problems?** Save a copy of `modules/gd-arena-fix.log` before restarting. Each launch starts a fresh log. The launcher requires [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).
- **Low FPS?** Play a song, then open [Settings → Display Diagnostics](docs/config-gui.md#display-diagnostics).

[Controls](docs/keyboard-navigation.md) · [Displays](docs/output-routing.md) · [Backgrounds](docs/config-gui.md#backgrounds) · [Characters](docs/config-gui.md#characters-experimental) · [INI settings](gd-arena-fix.ini) · [Build and test](docs/development.md#build)

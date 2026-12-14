# GITADORA Arena Fix

[English](README.md)

用一台显示器玩 **GuitarFreaks** 或 **DrumMania**，也可以把机台的四路画面分配到不同显示器。刷新率高于 60 Hz 时，插件可修正动画速度，让音符移动更平滑。

已在 Windows x64 上使用 spice2x 和 GITADORA Delta `M32-007-2025122301` 测试。

[本地双人 GuitarFreaks](docs/guitar-two-player.md) 是实验性功能，默认关闭。

## 下载

打开 [main 分支的 Windows 构建](https://github.com/JamesLewisLiu/gd-arena-fix/actions/workflows/build.yml?query=branch%3Amain)，选择最近一次成功的运行，从 **Artifacts** 下载以 `-binary.zip` 结尾的压缩包。

## 启动

1. 将压缩包解压到 `spice64.exe` 所在目录（通常是 `contents`），合并 `modules` 文件夹。**升级时请保留原有的 `modules/gd-arena-fix.ini`。**
2. 打开 **`gd-arena.exe`**，选择游戏。单屏使用时只需启用 **中央显示器**。
3. 点击 **中央显示器**，将 **游戏刷新率** 设为与显示器一致。默认渲染设置为 **4K、120 Hz**。如果掉帧，可先将渲染分辨率降到 1080p。
4. 如需在单屏上登录和输入密码，请在 **按键绑定** 中勾选 **启用键盘导航**。点击 **启动游戏** 或 **保存并启动**。

设置会自动保存，重启游戏后生效。原有启动脚本中的额外参数需手动填入[启动选项](docs/config-gui.md#start-game)。密码请留在 SpiceCfg 中。

| GuitarFreaks | DrumMania |
| --- | --- |
| ![GuitarFreaks 已关闭触摸屏输出](docs/images/guitarfreaks.png) | ![DrumMania 已启用全部四路输出](docs/images/drummania.png) |

## 自动演奏

在 `gd-arena-fix.ini` 的 `[display]` 下设置 `AutoPlay=1` 即可启用内置自动演奏，默认为 `0`。鼓和吉他都会走游戏的 Perfect 判定，鼓会播放谱面音效，吉他长音会持续到谱面指定的终点。吉他 Wailing 在标记音符命中后延迟 15 个 60 Hz 逻辑帧（250 毫秒），提高刷新率也会保留这个延迟。

如果已通过 spice2x 在启动时完整应用 `patches.json` 中适用于 `M32-69435e80_ec980` 的 `AUTOPLAY`，保留 `AutoPlay=0` 即可，插件会自动识别。更改任一设置后请重启游戏。

## 常见问题

- **无法启动游戏？** 请在重启游戏前备份 `modules/gd-arena-fix.log`，每次启动都会重新生成日志。启动器需要安装 [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)。
- **帧率偏低？** 先玩一首歌，再打开[设置 → 显示诊断](docs/config-gui.md#display-diagnostics)。

[操作指南](docs/keyboard-navigation.md) · [多屏设置](docs/output-routing.md) · [自定义背景](docs/config-gui.md#backgrounds) · [角色替换](docs/config-gui.md#characters-experimental) · [INI 配置](gd-arena-fix.ini) · [构建与测试](docs/development.md#build)

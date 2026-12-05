---
title: 在 Windows 上安装
summary: 下载适用于 Windows 的 PokeDaisy，启动它，添加游戏，并从其他模拟器迁移存档。
section: start
order: 86
source_sha256: bb9783e3f5004f5c226212bc15e80a6a8073ff28990b316da6feaeac05411476
keywords: [windows, pc, windows 10, windows 11, exe, dll, zip, 解压, smartscreen, windows 已保护你的电脑, 仍要运行, sdl2, 桌面]
---

PokeDaisy 也能在 Windows PC 上运行：它与 [Linux 版本](linux.md) 是同一个程序，拥有相同的伴侣面板、HUD、快捷菜单和 `EXPAND`，并可在可调整大小或全屏的窗口中运行。本页带你从下载开始，直到第一次进入游戏。

> [!WARNING]
> Windows 版本是新版本，目前仅存在于测试版中。它的菜单为英文，而且只在少数 PC 上测试过。如果出现问题，请[告诉我们](https://pokedaisy.com/feedback/#bug)你使用的是哪个文件、哪台 PC。

## 你需要什么

- **一台 64 位 Windows PC。** Windows 10 或 11。
- **你自己的游戏。** PokeDaisy 不附带游戏。请使用从自己拥有的卡带中提取的 ROM：`.gba`、`.gb`、`.gbc` 或 `.nds` 文件，且需解压。

## 下载并启动

1. 打开 [PokeDaisy 发行版页面](https://github.com/lidor30/pokedaisy/releases)，在提供 Windows 文件的最新发行版下，下载 `PokeDaisy-<version>-windows-x86_64.zip`。
2. 右键点击 zip，选择 **全部解压缩**，然后解压到你可以写入的位置，例如“文档”中的 `PokeDaisy` 文件夹。不要直接从 zip 内部运行。
3. 在该文件夹中创建一个名为 `roms` 的文件夹，并将游戏复制进去。（如果你愿意先启动一次，PokeDaisy 首次启动时会自动创建它。）
4. 双击 `PokeDaisy.exe`。

首次运行时，Windows 可能会提示 **Windows 已保护你的电脑**，因为该程序未签名。请选择 **更多信息**，然后选择 **仍要运行**。

游戏列表会打开：用方向键或手柄的十字键选择游戏，然后按 A（键盘上为 Z），或点击它。PokeDaisy 会把 `roms`、`saves`、`states` 和设置保存在它自己的文件夹中，就在 `PokeDaisy.exe` 旁边。

该文件夹包含程序、它的三个核心和 SDL2：

- `pokedaisy_gba_libretro.dll` 用于游玩 Game Boy Advance 游戏。
- `pokedaisy_gbc_libretro.dll` 用于游玩 Game Boy 和 Game Boy Color 游戏。
- `pokedaisy_ds_libretro.dll` 用于游玩 DS 游戏。

请将它们放在一起：PokeDaisy 会从自身旁边加载这些核心。

控制、菜单和伴侣面板的工作方式与 Linux 上相同：请参见 [Linux、Steam Deck 和掌机](linux.md)。

## 迁移你的存档

游戏存档位于 `roms` 旁边的 `saves` 文件夹中，以完整的 ROM 文件名加上 `.sav` 命名：对于 `FireRed.gba`，就是 `saves\FireRed.gba.sav`。把其他模拟器的存档以该名称复制到这里即可使用，包括 RetroArch 的 `.srm`。以不带扩展名的 ROM 名称命名的存档也可以：当 `saves\FireRed.gba.sav` 不存在时，`saves\FireRed.sav` 会用于 `FireRed.gba`。请先在别处保留一份旧存档的副本。

在游戏打开之前，PokeDaisy 会将其存档复制到 `saves\pokedaisy-backups`，并保留最新的 10 份副本，因此需要时可以在那里找到较旧的副本。来自其他模拟器的即时存档无法加载。

## 更新

下载较新的 zip，并解压覆盖旧文件夹。你的游戏、存档、即时存档和设置不在 zip 中，因此会保持原样。

## 遇到问题时

- **Windows 提示缺少 `.dll`：** 文件被分开了。请将整个 zip 重新解压到一个文件夹中，并从那里启动 `PokeDaisy.exe`。
- **程序没有打开，或立刻关闭：** 请将 zip 解压到你可以写入的文件夹（不要放在 `Program Files` 中），以便 PokeDaisy 能创建它的 `roms` 和 `saves` 文件夹。
- **游戏没有列出：** 它必须直接放在 `roms` 中（不能放在其中的子文件夹里），已解压，并以 `.gba`、`.gb`、`.gbc` 或 `.nds` 结尾。
- **我的存档没有加载：** 存档需要放在 `saves` 中，并以 ROM 的完整文件名加上 `.sav`，或以不带扩展名的 ROM 名称命名。请检查 `saves\pokedaisy-backups` 中是否有较旧的副本。
- **手柄没有反应：** SDL 还不认识它。请将一个包含其映射的 `gamecontrollerdb.txt` 放到该文件夹中，就在 `roms` 旁边。

仍然无法解决？请[告诉我们](https://pokedaisy.com/feedback/#bug)你使用的是哪台 PC 和哪个文件。

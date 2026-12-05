---
title: 设置参考
summary: 逐项参考上屏 Settings 和伴侣面板 SETTINGS 标签中的每个设置，包括它的选项、默认值和相关阅读。
section: help
order: 2
source_sha256: a374fbd1bd4196748595d297540c55b3f3e55461ded37686aee1cfcbde50664b
keywords: [设置, 选项, 偏好, 配置, 默认值, 菜单, 参考, 列表]
---

PokeDaisy 有两个设置界面。上屏的 **Settings** 从游戏库打开（`SETTINGS`，就在你的游戏旁边），包含全部内容，包括需要键盘或文件选择器的项目。伴侣面板的 **SETTINGS** 是下屏的齿轮标签，游玩时一直都在；在那里做的修改会立即显示在游戏上。

工具（`PATCH A ROM`、`LINK PLAY`、`SAVE EDITOR`、`TRADE SAVES`）不是设置：它们在游戏库的 `TOOLS` 下，就在 `SETTINGS` 旁边（见[游戏、工具和设置](library.md#games-tools-and-settings)）。

许多行在两处都有。它们是同一个设置，在一屏修改会同步到另一屏。下表按应用显示的顺序列出每个界面的行，默认值用**粗体**表示。右端带箭头的行会打开自己的页面；其他行直接切换，或打开一个短列表供选择。屏幕足够宽时，两份列表都会把分组作为左侧的标签：点击可跳到该分组，当前分组的标签会保持点亮，并随着你在列表中移动光标而跟随。

> [!TIP]
> 上屏的 Settings 有搜索框。输入你要找的内容，甚至可以用其他模拟器的说法（“rebind”“box art”“turbo”），匹配的行就会显示。使用手柄时，方向键会停在搜索框上而不弹出键盘：按 A 开始输入。

## 上屏设置

### 列表本身

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `DESCRIPTIONS`（说明） | **`SHOWN`**、`HIDDEN` | 每个设置下方的灰色说明行。伴侣面板的 SETTINGS 中也有，是同一个开关。 | [伴侣面板](companion.md) |
| `GROUP TABS`（分组标签） | **`SHOWN`**、`HIDDEN` | 列表旁的分组按钮。隐藏后，列表会占满整个宽度。伴侣面板的 SETTINGS 中也有。 | [伴侣面板](companion.md) |

### 快进与速度

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `FF SPEED`（快进速度） | `INFINITE`、1.5x、**2x**、3x、4x、5x、6x、8x、10x | 快进运行的倍率。`INFINITE` 表示设备能达到的最快速度。 | [快进](fast-forward.md) |
| `REWIND`（倒退） | `ON`、**`OFF`** | 保留最近约 20 秒，让 `REWIND HOLD` 快捷键可以倒放。绝不修改你的存档文件。 | [快进](fast-forward.md) |
| `SPEED OPTIONS`（速度选项） | 一个页面 | `FF MODE` 和 `FF MUSIC`；见下表。 | [快进](fast-forward.md) |

`SPEED OPTIONS` 页面：

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `FF MODE`（快进模式） | **`SMART`**、`NORMAL` | `SMART` 在菜单、地区地图以及战斗等待你指令时降到正常速度，战斗其余部分保持快速。`NORMAL` 在所有地方都快。 | [快进](fast-forward.md) |
| `FF MUSIC`（快进音乐） | **`STEADY`**、`SPED-UP`、`OFF` | 快进时你听到什么：原速歌曲、加速的游戏声音，或静音。 | [快进](fast-forward.md) |

### 声音

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `GAME VOLUME`（游戏音量） | 一个滑块，**`100%`** 到 `0%` | 游戏有多响。`100%` 是设备自身的音量；其余都比它安静。拖动它、沿着它点击，或使用方向键左右。涵盖游戏的音乐和音效、`FF MUSIC` 以及伴侣面板的点击声。 | [快进](fast-forward.md#game-volume-and-mute-sound) |
| `MUTE GAME`（静音游戏） | `ON`、**`OFF`** | 完全没有游戏声音，并保留你的 `GAME VOLUME`，供重新开启时使用。`MUTE` 快捷键也会切换它。 | [快进](fast-forward.md#game-volume-and-mute-sound) |
| `AUDIO EFFECTS`（音效） | `ON`、**`OFF`** | 让 JamesDSP 之类的均衡器应用改变游戏声音，会有一点延迟。从下次开始游戏时生效。 | [快进](fast-forward.md#game-volume-and-mute-sound) |

### 屏幕

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `ASPECT`（画面比例） | **`ORIGINAL`**、`STRETCH`、`EXPAND` | GBA 的 3:2、拉伸填满屏幕，或在游戏边缘外绘制更多地图。会打开预览供选择。 | [屏幕](screen.md) |
| `AUTO ZOOM IN`（自动放大） | **`ON`**、`OFF` | 仅在 `ASPECT` 为 `EXPAND` 时：对话和告示牌会平滑放大回来。战斗和游戏的菜单画面始终如此。 | [屏幕](screen.md) |
| `LOOK AROUND`（环顾四周） | **`ON`**、`OFF` | 仅在 `ASPECT` 为 `EXPAND` 时：右摇杆移动视角。 | [屏幕](screen.md) |
| `DS CORE`（DS 核心） | **`AUTO`**、`MELONDS`、`DSPERATE`、`BANANADS` | 用哪个模拟器运行 DS 游戏：melonDS 功能最全，DSperate 对设备要求低得多，BananaDS 是 BananaOS 的那个。`AUTO` 在弱设备上选择 DSperate。 | [屏幕](screen.md#ds-core-ds-games-on-weaker-devices) |
| `DS RESOLUTION`（DS 分辨率） | **`ORIGINAL`**、`2x` 到 `8x` | 由设备图形芯片把 DS 游戏的 3D 画得更清晰。设备不支持，或使用 DSperate、BananaDS 时显示 `N/A`。 | [屏幕](screen.md#ds-resolution-sharper-3d) |
| `DS CPU BOOST`（DS CPU 加速） | `OFF`、**`ON`**（较慢设备上为 **`OFF`**） | DS 处理器速度翻倍，游戏本身的慢帧会消失。DSperate 上显示 `N/A`。 | [屏幕](screen.md#ds-cpu-boost-fewer-slowdowns) |
| `DS TOUCH SCREEN`（DS 触屏） | **`ORIGINAL`**、`STRETCH` | 仅在双屏设备上：DS 游戏的触屏保持自己的形状，并在下方显示 `COMPANION` 栏，或拉伸覆盖整个下屏并带一个小标签用于切换。 | [设备](devices.md#ds-games) |
| `DS LAYOUT`（DS 布局） | **`ONE SCREEN`**、`SIDE BY SIDE`、`LARGE + SMALL`、`PICTURE IN PICTURE`、`STACKED` | 仅在单屏设备上（或开启 `SINGLE SCREEN` 时）：横持设备时 DS 游戏的两个画面放在哪里。会打开一个列表，每项带一张示意图。 | [设备](devices.md#ds-layout-two-screens-on-one) |
| `HUD` | **`ON`**、`OFF`（一个页面） | 行走时在游戏上显示你的队伍、小地图、精灵球以及 `BAG` / `WILD` 按钮，并可设置 `LAYOUT`、`LOOK`、`SIZE` 和显示哪些部分。 | [HUD](hud.md) |
| `HIDE BATTLE MENU`（隐藏战斗菜单） | `OFF`、**`ON`** | 仅在双屏设备上：游戏自己的 `FIGHT` / `BAG` 菜单和招式列表不显示在游戏画面上，因为你在伴侣面板上选择。 | [对战](battle.md#on-two-screens-hide-battle-menu) |
| `BATTLE BUTTONS`（对战按钮） | **`ON`**、`OFF` | 仅在单屏设备上（或开启 `SINGLE SCREEN` 时）：`FIGHT`、`POKéMON` 和 `RUN` 显示在战斗旁右上方。 | [对战](battle.md) |
| `DISPLAY OPTIONS`（显示选项） | 一个页面 | `STATUS BAR`、`SHADERS`、`OVERLAY`、`LIGHT COMPANION`，以及在手机上还有 `COMPANION`；见下表。 | [屏幕](screen.md) |
| `COMPANION VIEW`（伴侣面板视图） | **`WINDOW`**、`SIDE PANEL` | 仅在单屏设备上（或开启 `SINGLE SCREEN` 时）：横持设备时，伴侣面板作为居中窗口覆盖游戏，或作为右侧面板。 | [设备](devices.md) |
| `FOLD LAYOUT`（折叠布局） | **`HALF OPEN`**、`ALWAYS`、`OFF` | 仅在折叠手机上：半开时游戏在折痕一侧、伴侣面板在另一侧，或（`ALWAYS`）完全展开时也这样。 | [设备](devices.md#folding-phones) |
| `TABLETOP CONTROLS`（桌面模式按键） | **`ON GAME`**、`BOTTOM SIDES` | 仅在折叠手机上，且 `FOLD LAYOUT` 开启时：折痕横贯屏幕时，触屏按键位于游戏旁或下半部分，分列伴侣面板两侧。 | [设备](devices.md#folding-phones) |
| `COMPANION BUTTON`（伴侣面板按钮） | **`ON`**、`OFF` | `COMPANION VIEW` 的显示位置：游戏画面上用于打开伴侣面板的按钮：屏幕右边缘底部的小按钮和 HUD 的 `COMPANION`。关闭后，`BACK`、`COMPANION` 快捷键和快捷菜单仍然可用。 | [设备](devices.md) |
| `SWAP SCREENS`（交换屏幕） | `ON`、**`OFF`** | 仅在双屏设备上：游戏放在第二屏，伴侣面板放在主屏。使用电视作为第二屏时默认为 `ON`：游戏显示在电视上。 | [设备](devices.md) |
| `SINGLE SCREEN`（单屏） | `ON`、**`OFF`** | 仅在双屏设备上：用一屏游玩，第二屏留给其他应用，伴侣面板作为窗口覆盖在游戏上。 | [设备](devices.md#single-screen) |
| `THEME`（主题） | **`POKéDAISY`**、`CHERRY`、`RAINBOW`、`OCEAN`、`MINT`、`LAVENDER`、`SUNSET`、`FOREST`、`LEMON`，以及节日期间对应的节日主题 | 两屏上应用和伴侣面板的颜色。 | [屏幕](screen.md#theme) |
| `COMPANION LOOK`（伴侣外观） | **`GAME`**、`CLASSIC` | `GAME`：在游戏有此风格时，伴侣面板和 HUD 使用该游戏的风格。`CLASSIC`：所有游戏都使用应用自己的外观。 | [屏幕](screen.md#game-look) |
| `DARK MODE`（深色模式） | **`OFF`**、`ON`、`AUTO` | 两屏使用深色窗口。`AUTO` 跟随设备。 | [屏幕](screen.md) |
| `FONT`（字体） | **`PIXEL SMALL`**、`PIXEL`、`SMOOTH`、`SMOOTH BOLD`、`SYSTEM` | 两屏上应用的字母：像素风或平滑字体。 | [屏幕](screen.md#font) |
| `FPS / CPU`（帧率 / CPU） | `ON`、**`OFF`** | 在游戏角落显示帧率和应用的 CPU 使用量。点击可查看更多。 | [屏幕](screen.md) |

`DISPLAY OPTIONS` 页面：

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `STATUS BAR`（状态栏） | **`OFF`**、`GAME`、`COMPANION` | 显示游戏、位置、金钱、时钟和电量的条带，位于游戏上方或伴侣面板标签上方。 | [屏幕](screen.md) |
| `SHADERS`（着色器） | 一个页面（显示当前滤镜） | `FILTER`、`GRID`、`SMOOTHING`、`GBA COLORS`、`UNLIT SCREEN` 和 `ON COMPANION`；见下表。 | [屏幕](screen.md) |
| `OVERLAY`（遮罩） | **`NONE`**、`DAISY`、`BEZEL`、你的导入项（一个页面） | 游戏周围的边框。可在这里用 `IMPORT FILE` 导入你自己的 RetroArch 遮罩。 | [屏幕](screen.md) |
| `LIGHT COMPANION`（轻量伴侣面板） | **`AUTO`**、`ON`、`OFF` | 面向慢设备：伴侣面板减少重绘并去掉动画，让你的按键不会迟到。`AUTO` 在需要的地方开启。 | [屏幕](screen.md#light-companion-for-slow-devices) |
| `COMPANION`（伴侣面板） | `AT BOTTOM`、**`UNDER GAME`** | 仅在单屏设备上：竖持设备时伴侣面板的位置。`UNDER GAME` 始终给触屏按键保留底部的独立空间，因此它们绝不会盖住游戏。使用 `EXPAND` 且没有触屏按键时，该项变灰。 | [设备](devices.md) |

`SHADERS` 页面：

| 设置 | 选项 | 作用 |
| --- | --- | --- |
| `FILTER`（滤镜） | **`NONE`**、`LCD`、`LCD PAPER`、`SCANLINES`、`CRT` | 覆盖在游戏上的屏幕效果。每次点击切换到下一个。 |
| `GRID`（网格） | `SOFT`、**`MEDIUM`**、`STRONG` | `LCD` 和 `LCD PAPER` 的网格强度。其他滤镜下变灰。 |
| `SMOOTHING`（平滑） | **`OFF`**、`xBRZ`、`xBR`、`SCALEFX` | 平滑游戏（绝不作用于伴侣面板）上像素画的边缘。无法运行它的设备显示 `N/A`。 |
| `GBA COLORS`（GBA 色彩） | `ON`、**`OFF`** | 按 GBA 原屏显示的颜色。可与任何滤镜搭配。 |
| `UNLIT SCREEN`（无背光屏幕） | `ON`、**`OFF`** | 第一代 GBA 没有背光的屏幕：白色显示屏幕的灰绿色背板，深色像素投下柔和阴影。可与任何滤镜搭配。 |
| `ON COMPANION`（在伴侣面板上） | **`ON`**、`OFF` | 把 `FILTER` 和 `GBA COLORS` 也应用到伴侣面板和状态栏（Android 13 及更新版本）。 |

### 游戏库

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `RESUME GAMES`（恢复游戏） | **`ON`**、`OFF` | 开启时，游戏从你离开的地方打开。关闭时，从标题画面开始并载入你的存档。 | [存档](saves.md) |
| `GAME NAMES`（游戏名称） | **`GAME TITLE`**、`FILE NAME` | 游戏库如何命名你的游戏。你用 `RENAME` 给游戏起的名字会保留。 | [游戏库](library.md#game-names) |
| `SUPPORTED ONLY`（仅显示支持的游戏） | `ON`、**`OFF`** | 把伴侣面板无法读取的游戏移出游戏库。你的文件仍留在原处。 | [游戏库](library.md) |
| `DUAL-SCREEN LAUNCHER`（双屏启动器） | **`ON`**、`OFF` | 双屏时，游戏库在一个屏幕显示游戏列表，在另一个屏幕显示所选游戏的素材。关闭后使用普通游戏库。 | [游戏库](library.md#the-dual-screen-launcher) |
| `COVER ART`（封面） | 保存密钥后为 `ON`，否则为 **`OFF`**（一个页面） | 你自己的免费密钥，用于 RetroAchievements 封面和 SteamGridDB 图标（`GET KEY` 打开页面申请）。`REPLACE ALL` 会重新获取所有封面。 | [游戏库](library.md) |
| `FOLDERS`（文件夹） | 一个页面 | 每一项各有一页：`ROMS FOLDERS`，你关联的 ROM 文件夹（`ADD FOLDER`、`RESCAN`、`REMOVE`）；`GAME SAVES`，存档存放的文件夹（`CHANGE FOLDER`、`USE DEFAULT`）；`ALSO LOOK IN`，其他模拟器的存档文件夹；`SAVE BACKUPS`，每次开始游戏时做的备份（`BACKUPS` 开或关、`KEEP PER GAME`，以及统一存放的文件夹）；`SAVE STATES`，即时存档的存放位置。 | [游戏库](library.md)、[存档](saves.md) |
| `HIDDEN GAMES`（隐藏的游戏） | **`NONE`**，或数量 | 你用 `HIDE` 从游戏库隐藏的游戏。点击一个可再次 `SHOW`，或选择 `SHOW ALL`。 | [游戏库](library.md) |
| `CHEATS`（金手指） | `ON`、**`OFF`**（一个页面） | 金手指代码的总开关，以及每个游戏的代码：`ADD CODE`、`IMPORT FILE`、`REMOVE`。 | [金手指](cheats.md) |

### 在线

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `RetroAchievements` | 你的用户名，或 **`OFF`**（标记为 `BETA`） | 登录以获得成就（softcore）。登录即开启；`SIGN OUT` 会关闭。其页面的 `NOTIFICATIONS` 部分有 `ACHIEVEMENT POPUPS` 和 `PROGRESS POPUPS`。 | [成就](achievements.md) |

### 控制

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `GAME BUTTONS`（游戏按键） | 一个页面 | 在每个游戏中，哪个按键按下 A、B、L、R、`START`、`SELECT`、`TURBO A` 和 `TURBO B`，DS 游戏的 `X` 和 `Y`，以及 GBA 和 Game Boy 游戏的 `START 2`、`SELECT 2` 和 `TO COMPANION`。在每一行按下你想要的按键。 | [控制](controls.md) |
| `HOTKEYS`（快捷键） | **`ON`**、`OFF`（一个页面） | 用于即时存档、快进、慢动作、倒退、`ZOOM`、静音游戏、打开伴侣面板和离开游戏的快捷键。每个都可以是按键组合，或用 `CLEAR` 清除。关闭后，所有按键都交给游戏。 | [控制](controls.md) |
| `QUICK MENU`（快捷菜单） | 一个页面 | 它的 `STYLE`（**`RING`**、`GRID`）、`LABELS`（**`ON`**、`OFF`）以及显示哪些操作（起初全部显示）。它的按钮是 `QUICK MENU` 快捷键。 | [控制](controls.md) |
| `TOUCH CONTROLS`（触屏按键） | 一个页面 | 屏幕上的按键：`SHOW`（**`AUTO`**、`ALWAYS`、`NEVER`）、`LAYOUT`（**`SIDES`**、`CLASSIC`、`COMPACT`、`MIRRORED`、`RAISED`、`CUSTOM`）、`EDIT LAYOUT`、`POSITION`（`TOP`、**`MIDDLE`**、`BOTTOM`）、`COMPANION`（单屏设备竖持时）、`SIZE`、`LOOK`（**`GLASS`**、`SOLID`、`OUTLINE`、`CONSOLE`）、`COLORS`（**`DARK`** 及另外八种）、`OPACITY`、`D-PAD`、`FADE WHEN IDLE`、`VIBRATION`（开启时的 `STRENGTH`）、皮肤（`GBA SKIN`、`GAME BOY SKIN`、`IMPORT SKIN`、`DELETE SKIN`）以及额外按键（`FF`、`QUICK MENU`、连发、保存和读取即时存档、`ZOOM`、`REWIND`、`X AND Y`）。预览会显示结果。 | [控制](controls.md#touch-controls) |

### 应用

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `VERSION`（版本） | 版本号 | 点击立即检查新版本。 | [安装](install.md) |
| `BETA UPDATES`（测试版更新） | `ON`、**`OFF`** | 更新提示也会包含测试版，在它们向所有人发布之前。 | [安装](install.md#beta-versions) |
| `RUN SETUP`（运行设置向导） |  | 返回游戏库并重新打开初次设置（ROM 文件夹、存档文件夹、游戏按键、封面）。 | [安装](install.md) |
| `CRASH REPORTS`（崩溃报告） | `ON`、**`OFF`** | 应用崩溃时发送一份简短报告，仅在你开启时发送。仅官方构建提供。 | [故障排查](troubleshooting.md#what-does-pokedaisy-send-over-the-internet) |
| `TIPS`（提示） | **`ON`**、`OFF` | 不时显示一张卡片，介绍你还没试过的功能，在你行走时显示在游戏中。 | [伴侣面板](companion.md#tips) |
| `LICENSES`（许可证） | 一个页面 | PokeDaisy 及其包含的所有内容的许可证。 | |
| `LANGUAGE`（语言 (LANGUAGE)） | **`AUTO`**、`ENGLISH`、`日本語`、`한국어`、`FRANÇAIS`、`DEUTSCH`、`ITALIANO`、`ESPAÑOL`、`PORTUGUÊS (BR)`、`PORTUGUÊS (PT)`、`简体中文` | 应用自己的文字。`AUTO` 在游戏内跟随游戏语言，在游戏库跟随设备语言；在简体中文或葡萄牙语设备上，运行英文游戏也会使用该语言。游戏名称（宝可梦、招式、道具）仍按游戏中的样子显示。简体中文还会翻译标准属性和已匹配的图鉴物种；昵称及其他游戏数据仍按游戏中的样子显示。 | [伴侣面板](companion.md) |
| `DISCORD` |  | 打开 PokeDaisy 的 Discord 服务器，你可以获取帮助、报告错误、分享想法或只是聊天。列表下方的 `Discord` 链接也会打开它。 | [故障排查](troubleshooting.md#how-do-i-report-a-bug-or-ask-for-a-game) |
| `HELP`（帮助） | 一个页面 | 本手册，带搜索框。它会保留一份副本供离线阅读。搜索接受中文，包括较长中文短语的一部分。 | [欢迎](welcome.md) |

## 伴侣面板设置

伴侣面板的列表把游玩中会改的内容放在前面：速度和 `SOUND`，然后是 `GAMEPLAY`（一个独立分组）、屏幕和伴侣面板本身，最后是按键和应用语言。`CLOSE GAME` 和 `RESTART GAME` 位于列表底部。从标签栏移走的标签在 `MORE` 标签中，位于齿轮左侧。

### 列表本身

`DESCRIPTIONS` 和 `GROUP TABS` 位于顶部，和上屏一样（两屏共用一个开关）。

### 游戏（未知 ROM）

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `PLAYS AS`（运行模式） | 它被读取为的游戏 | 仅适用于 PokeDaisy 不认识、但可按已知游戏读取的 ROM。打开 **WHICH GAME IS THIS?** 以选择另一个。 | [支持的游戏](supported-games.md#which-game-is-this) |

### 快进与速度

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `FF`（快进） | `ON`、**`OFF`** | 开启或关闭快进，和 `FF TOGGLE` 快捷键一样。 | [快进](fast-forward.md) |
| `FF SPEED`（快进速度） | 与上屏相同 | 快进运行的倍率。 | [快进](fast-forward.md) |
| `GAME SPEED`（游戏速度） | 0.25x、0.5x、**1x**、1.5x、2x、3x、4x | 一个持续保留的节奏，按游戏分别保存。低于 1x 时声音静音。快进开启时优先。 | [快进](fast-forward.md) |
| `REWIND`（倒退） | 与上屏相同 | 保留最近几秒以供倒放。 | [快进](fast-forward.md) |
| `SPEED OPTIONS`（速度选项） | 一个页面 | `SCENE SPEEDS`，然后是 `FF MODE` 和 `FF MUSIC`；见下表。 | [快进](fast-forward.md) |

`SPEED OPTIONS` 页面：

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `SCENE SPEEDS`（场景速度） | 每项 **`SAME`** | `BATTLE SPEED`、`TEXT SPEED`、`MENU SPEED`、`BIKE SPEED` 和 `SURF SPEED`：快进关闭时各自的速度。 | [快进](fast-forward.md) |
| `FF MODE`（快进模式） | 与上屏相同 | 快进在哪些地方减速。 | [快进](fast-forward.md) |
| `FF MUSIC`（快进音乐） | 与上屏相同 | 快进听起来是什么样。 | [快进](fast-forward.md) |

### 声音

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `GAME VOLUME`（游戏音量） | 与上屏相同 | 游戏有多响，从设备音量（`100%`）往下。你会立即听到变化。 | [快进](fast-forward.md#game-volume-and-mute-sound) |
| `MUTE GAME`（静音游戏） | 与上屏相同 | 关闭游戏声音，或重新开启。 | [快进](fast-forward.md#game-volume-and-mute-sound) |
| `AUDIO EFFECTS`（音效） | 与上屏相同 | 让均衡器应用作用于游戏声音，从下次开始游戏时生效。 | [快进](fast-forward.md#game-volume-and-mute-sound) |

### 换装

位于 SETTINGS 顶部，在蓝色边框中，仅在至少一项功能适用的游戏中显示。

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `PLAYER LOOK`（主角外观） | **`OFF`**、另一游戏的主角，或队伍中的宝可梦 | 扮演你拥有的另一款 FireRed、LeafGreen、Ruby、Sapphire 或 Emerald 游戏（或 Heart and Soul）的主角，从你自己的副本读取，用展示每个主角的方块选择。在宝可梦会跟随你的游戏中（Heart and Soul、R.O.W.E.、Recharged Yellow 或 Emerald Seaglass），也可选择队伍中的宝可梦。找到来源前显示 `N/A`。 | [伴侣面板](companion.md#player-look) |
| `RIVAL LOOK`（对手外观） | **`ON`**、`OFF` | 对手穿上你所选游戏的另一位主角。仅 Ruby、Sapphire 和 Emerald；选择 `PLAYER LOOK` 前显示 `N/A`。 | [伴侣面板](companion.md#rival-look) |
| `TEXT LOOK`（文本样式） | **`OFF`**，或另一游戏 | 在 Emerald 中使用 FireRed 的文本框和字母，或在 FireRed、LeafGreen 中使用 Emerald 的，来自你自己那款游戏的副本。找到该游戏后显示。 | [伴侣面板](companion.md#text-look) |
| `FOLLOWER`（跟随宝可梦） | `ON`、**`OFF`** | 你的第一只宝可梦在地图上跟在你身后，叠加绘制在游戏上。还需要 Heart and Soul、R.O.W.E.、Recharged Yellow 或 Emerald Seaglass（它们的精灵图）；已有宝可梦跟随功能的游戏不提供。 | [伴侣面板](companion.md#follower) |
| `RIDE ON`（骑乘） | **`BIKE`**、`MOTORCYCLE`、`SCOOTER` | 你骑上自行车时骑什么：游戏自己的，或我们提供的。所有游戏相同；在 `PLAYER LOOK` 有效的游戏中显示。 | [伴侣面板](companion.md#ride-on) |
| `FLY ON`（飞行） | **`BIRD`**、`AIR BALLOON`、`HELICOPTER`、`ZEPPELIN`、`PLANE` | 飞越地图时你骑什么：你的宝可梦的鸟，或一辆载着你的交通工具。所有游戏相同；在有 `TAKE OFF` 的游戏中显示。 | [伴侣面板](companion.md#fly-on) |
| `DAY AND NIGHT`（昼夜变化） | `ON`、**`OFF`** | 室外地图跟随时钟：黎明、黄昏和夜晚的色调。文本框、菜单、建筑和战斗保持原色。适用于除自带昼夜变化之外的所有 GBA 游戏。 | [伴侣面板](companion.md#day-and-night) |

### 游戏玩法

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `WILD ENCOUNTERS`（野生遭遇） | **`ON`**、`OFF` | 草丛、洞穴和水中是否跳出野生宝可梦，或者完全没有。无法生效的游戏中显示 `N/A`。 | [控制](controls.md) |
| `INSTANT TEXT`（即时文本） | `ON`、**`OFF`** | 文字框中的文字立即出现，其他什么都不加速。无法生效的地方显示 `N/A`。 | [快进](fast-forward.md#instant-text) |
| `FLY STYLE`（飞行风格） | `CLASSIC`、**`SCENIC`** | 飞往城镇的样子：游戏自己的动画，或飞越地图前往。无法生效的地方显示 `N/A`。 | [地图](map.md#the-scenic-way) |
| `FLIGHT AREA`（飞行范围） | **`VISITED`**、`ANYWHERE` | `TAKE OFF` 和风景路线可以飞到哪里：只飞过已经去过的地方，或游戏世界能到的任何地方（起飞后成就会暂停）。无法生效的地方显示 `N/A`。 | [地图](map.md#where-you-can-fly) |
| `REUSABLE TMS`（可重复使用招式学习器） | `ON`、**`OFF`** | 招式学习器教会招式后仍留在背包里，像秘传学习器一样。游戏本身已保留招式学习器时显示 `ON` 并变灰；无法生效的地方显示 `N/A`。 | [背包](bag.md) |
| `NO HMS NEEDED`（无需秘传招式） | `ON`、**`OFF`** | 你在场景中使用的招式只需徽章：队伍中没有宝可梦学会该招式时，第一只不是蛋的宝可梦会使用它。伴侣面板的 `FLY`、`TAKE OFF` 和 `FLASH` 也一样。无法生效的地方显示 `N/A`。 | [控制](controls.md#no-hms-needed) |
| `EXP SHARE`（学习装置） | **`OFF`**、`SPLIT`、`FULL EXP` | 整支队伍从胜利中获得经验：`SPLIT` 将其分摊，`FULL EXP` 让每只宝可梦获得单独一只时该得的量。开启时成就会暂停。无法生效的地方显示 `N/A`。 | [控制](controls.md#exp-share) |
| `AUTO REFILL`（自动补充） | `ON`、**`OFF`** | 当前驱赶野生宝可梦的道具用完前，自动从背包使用另一个。无法生效的地方显示 `N/A`。 | [背包](bag.md#auto-refill) |
| `LEVEL CAP`（等级上限） | `ON`、**`OFF`** | 没有宝可梦能超过下一位首领队伍中的最高等级；该行会显示当前上限。无法生效的地方显示 `N/A`。 | [控制](controls.md#level-cap) |
| `TRADE EVOS`（通信进化） | `ON`、**`OFF`** | 通过交换进化的宝可梦可从详情页的 `EVOLVE` 按钮进化，走游戏自己的进化过程。无法生效的地方显示 `N/A`。 | [队伍](party.md#trade-evolutions) |
| `SHINY ODDS`（异色概率） | **`NORMAL`**、`1 IN 4096`、`1 IN 1024`、`1 IN 512`、`1 IN 128` | 野生宝可梦是异色的频率。提高时成就会暂停。无法生效的地方显示 `N/A`。 | [控制](controls.md#shiny-odds) |
| `SHINY ALERT`（异色提醒） | `ON`、**`OFF`** | 统计本游戏中的野生战斗，并在异色宝可梦出现时停止快进和连发，并告诉你。无法生效的地方显示 `N/A`。 | [控制](controls.md#shiny-alert) |
| `LOW HP BEEP`（低 HP 提示音） | **`ON`**、`OFF` | `OFF` 会停止宝可梦生命值见红时的提示音。无法生效的地方显示 `N/A`。 | [控制](controls.md#low-hp-beep-and-field-poison) |
| `FIELD POISON`（野外中毒） | **`ON`**、`OFF` | `OFF` 会停止中毒在你行走时伤害宝可梦。无法生效的地方显示 `N/A`。 | [控制](controls.md#low-hp-beep-and-field-poison) |
| `BOSS RETRY`（Boss 重试） | `ON`、**`OFF`** | 每场训练家战斗开始时保存一个状态，失败后可选择回到那里。 | [控制](controls.md#boss-retry) |
| `NUZLOCKE`（NUZLOCKE 挑战） | `ON`、**`OFF`** | 记录本游戏中的 Nuzlocke 挑战：每个区域只能捕获一只，濒死即永久失去。会增加 `NUZLOCKE` 标签。Game Boy 和 DS 游戏以及 Emerald Rogue 中显示 `N/A`。 | [Nuzlocke](nuzlocke.md) |
| `AUTO-RUN`（自动跑步） | `ON`、**`OFF`** | 在场景中行走时无需按住 B 即跑步；按住 B 改为步行。游戏中自带该功能时变灰。 | [控制](controls.md) |
| `RUN INDOORS`（室内跑步） | `ON`、**`OFF`** | 允许在建筑内也跑步。Ruby 和 Sapphire 上显示 `N/A`。 | [控制](controls.md) |
| `RUNNING SHOES`（跑步鞋） | `ON`、**`OFF`** | Game Boy 游戏：行走时按住 B 以自行车的速度移动。无法生效的地方显示 `N/A`。 | [控制](controls.md#running-auto-run-and-run-indoors) |
| `CHEATS`（金手指） | **`OFF`**，或开启数量（一个页面） | 总开关，然后是本游戏的金手指，可实时切换。代码在上屏添加。 | [金手指](cheats.md) |

### 屏幕

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `ASPECT`（画面比例） | 与上屏相同 | 此处是选择列表。不支持该功能的游戏中，`EXPAND` 标记为 `NOT YET`。 | [屏幕](screen.md) |
| `ZOOM`（缩放） | **`1x`**，然后逐级缩小（`1.4x`、`1.7x`……） | 仅在 `ASPECT` 为 `EXPAND` 时：你看到多少地图，与 `ZOOM` 快捷键的档位相同。每个游戏保留自己的设置。 | [屏幕](screen.md) |
| `AUTO ZOOM IN`（自动放大） | 与上屏相同 | 仅在 `ASPECT` 为 `EXPAND` 时。 | [屏幕](screen.md) |
| `LOOK AROUND`（环顾四周） | 与上屏相同 | 仅在 `ASPECT` 为 `EXPAND` 时。 | [屏幕](screen.md) |
| `DS CORE`（DS 核心） | 与上屏相同 | 仅在 DS 游戏运行时。在 `RESTART GAME` 或游戏下次启动时生效。 | [屏幕](screen.md#ds-core-ds-games-on-weaker-devices) |
| `DS RESOLUTION`（DS 分辨率） | 与上屏相同 | 仅在 DS 游戏运行时。立即改变游戏。 | [屏幕](screen.md#ds-resolution-sharper-3d) |
| `DS CPU BOOST`（DS CPU 加速） | 与上屏相同 | 仅在 DS 游戏运行时。立即改变游戏。 | [屏幕](screen.md#ds-cpu-boost-fewer-slowdowns) |
| `DS TOUCH SCREEN`（DS 触屏） | 与上屏相同 | 仅在双屏设备上运行 DS 游戏时。立即改变游戏。 | [设备](devices.md#ds-games) |
| `DS LAYOUT`（DS 布局） | 与上屏相同 | 仅在单屏设备上运行 DS 游戏时。立即改变游戏。 | [设备](devices.md#ds-layout-two-screens-on-one) |
| `HUD` | 一个页面 | 与上屏相同的行；点击时游戏立即改变。 | [HUD](hud.md) |
| `HIDE BATTLE MENU`（隐藏战斗菜单） | 与上屏相同 | 仅在双屏设备上，且游戏支持时。立即改变游戏。 | [对战](battle.md#on-two-screens-hide-battle-menu) |
| `BATTLE BUTTONS`（对战按钮） | 与上屏相同 | 仅在单屏设备上（或开启 `SINGLE SCREEN` 时）：`FIGHT`、`POKéMON` 和 `RUN` 显示在战斗旁。 | [对战](battle.md) |
| `DISPLAY OPTIONS`（显示选项） | 一个页面 | 与上屏相同。 | [屏幕](screen.md) |
| `COMPANION VIEW`（伴侣面板视图） | 与上屏相同 | 仅在横持单屏设备时（或开启 `SINGLE SCREEN` 时）。立即切换。 | [设备](devices.md) |
| `FOLD LAYOUT`（折叠布局） | 与上屏相同 | 仅在折叠手机上。立即切换。 | [设备](devices.md#folding-phones) |
| `TABLETOP CONTROLS`（桌面模式按键） | 与上屏相同 | 仅在折叠手机上，且 `FOLD LAYOUT` 开启时。立即切换。 | [设备](devices.md#folding-phones) |
| `COMPANION BUTTON`（伴侣面板按钮） | 与上屏相同 | 配合 `COMPANION VIEW` 使用。立即切换。 | [设备](devices.md) |
| `SWAP SCREENS`（交换屏幕） | 与上屏相同 | 仅在双屏设备上。 | [设备](devices.md) |
| `SINGLE SCREEN`（单屏） | 与上屏相同 | 仅在双屏设备上。立即切换，伴侣面板会在游戏上打开。 | [设备](devices.md#single-screen) |
| `THEME`（主题） | 与上屏相同 | 两屏上应用和伴侣面板的颜色。 | [屏幕](screen.md#theme) |
| `COMPANION LOOK`（伴侣外观） | 与上屏相同 | 游戏自己的风格，或应用经典的外观。 | [屏幕](screen.md#game-look) |
| `DARK MODE`（深色模式） | 与上屏相同 | 两屏使用深色窗口。 | [屏幕](screen.md) |
| `FONT`（字体） | 与上屏相同 | 两屏上应用的字母。 | [屏幕](screen.md#font) |
| `FPS / CPU`（帧率 / CPU） | 与上屏相同 | 性能读数。 | [屏幕](screen.md) |

`DISPLAY OPTIONS` 页面：

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `STATUS BAR`（状态栏） | 与上屏相同 | 显示游戏、位置、金钱、时钟和电量的条带。 | [屏幕](screen.md) |
| `SHADERS`（着色器） | 一个页面 | 与上屏相同的五行；点击时游戏立即改变。 | [屏幕](screen.md) |
| `OVERLAY`（遮罩） | 与上屏相同 | 选择一个边框。导入在上屏进行。 | [屏幕](screen.md) |
| `COMPANION`（伴侣面板） | 与上屏相同 | 仅在竖持手机时。 | [设备](devices.md) |

### 伴侣面板

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `POKéMON PICTURES`（宝可梦图片） | **`GAME`**、`DETAILED` | 仅 Pokémon Crystal：`DETAILED` 在 `PARTY` 标签以及伴侣面板和 HUD 绘制宝可梦的所有其他地方，显示每只宝可梦自己的图片，而不是游戏共用的图标。 | [队伍](party.md) |
| `BATTLE INFO`（对战信息） | **`ON`**、`OFF` | 关闭后，`BATTLE` 标签只有战斗按钮：没有 `INFO`、`SUGGESTIONS` 或招式评分。 | [对战](battle.md) |
| `BATTLE HINTS`（对战提示） | **`ON`**、`OFF` | 战斗中的招式评分、对手弱点和建议。 | [对战](battle.md) |
| `BATTLE VIEW`（对战视图） | **`BUTTONS`**、`INFO`、`SUGGESTIONS` | `BATTLE` 标签打开时显示什么。 | [对战](battle.md) |
| `ONE-TAP MOVES`（一键使用招式） | `ON`、**`OFF`** | 把招式放到战斗的第一层菜单，一次点击即可选择战斗和招式。 | [对战](battle.md) |
| `LAST BALL`（最后一球） | **`ON`**、`OFF` | 野生战斗中你的回合画面上有一个按钮，可在不打开背包的情况下投出你上次投出的球。 | [对战](battle.md#last-ball) |
| `BATTLE STYLE`（对战风格） | **`GEN 4`**、`GEN 5` | 战斗按钮的外观，在 BATTLE 标签和单屏的 `BATTLE BUTTONS` 中：大号彩色按钮，或深色板块（标签上是红白球圆形）。两种工作方式相同。 | [对战](battle.md#battle-style) |
| `FOE IVS`（对手个体值） | `ON`、**`OFF`** | 战斗中的 STATS 页面，显示对手的个体值、努力值和性格。 | [对战](battle.md) |
| `BATTLE FOCUS`（对战焦点） | `ON`、**`OFF`** | 战斗 `INFO` 成为一页，无需滚动：一只宝可梦的特性、道具、能力、招式和相性，一个按钮可在对手和你之间切换，对手的队伍在侧边。那里没有 `SUGGESTIONS` 或 `STATS`。 | [对战](battle.md) |
| `TAB BAR`（标签栏） | **5 个标签**（一个页面） | 哪些标签位于齿轮旁：最多 5 个，`SHOWN` 或 `HIDDEN`。默认为 `PARTY`、`DEX`、`MAP`、`BAG` 和 `GUIDE`。游戏没有的标签会把位置让给该游戏的其他标签。其余从齿轮左侧的 `MORE` 打开。 | [伴侣面板](companion.md) |
| `CLICK SOUND`（点击音效） | **`ON`**、`OFF` | 每个伴侣面板按钮播放游戏自己的菜单点击声。 | [伴侣面板](companion.md) |
| `CHALLENGE ICONS`（挑战图标） | **`ON`**、`OFF` | 角落显示 RetroAchievements 的挑战徽章和排行榜数值。 | [成就](achievements.md) |
| `ACHIEVEMENT POPUPS`（成就弹窗） | **`ON`**、`OFF` | 所有 RetroAchievements 弹窗和解锁音效。关闭后成就仍会解锁。 | [成就](achievements.md) |
| `ITEM POPUPS`（道具弹窗） | **`ON`**、`OFF` | 背包获得道具时覆盖在游戏上的 `OBTAINED` 卡片。 | [背包](bag.md#item-gains) |
| `PROGRESS POPUPS`（进度弹窗） | **`ON`**、`OFF` | 只显示计数型成就接近完成时的提示。`ACHIEVEMENT POPUPS` 关闭时变灰。 | [成就](achievements.md) |
| `TWEAKS`（调整） | 一个页面，每项 **`ON`** | `PARTY ICONS MOVE`、`MAP CURSOR BLINK`、`TAB ANIMATIONS` 和 `JUMP TO BATTLE`（战斗会自动打开对战标签）。 | [伴侣面板](companion.md) |

### 控制

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `GAME BUTTONS`（游戏按键） | 一个页面 | 与上屏相同：在每一行按下你想要的按键。 | [控制](controls.md) |
| `HOTKEYS`（快捷键） | 一个页面 | 与上屏相同：开启或关闭快捷键，并为每个快捷键按下新按键。 | [控制](controls.md) |
| `QUICK MENU`（快捷菜单） | 一个页面 | 与上屏相同。 | [控制](controls.md) |
| `TOUCH CONTROLS`（触屏按键） | 一个页面 | 与上屏相同；它的 `EDIT LAYOUT` 在游戏上打开。皮肤在此选择，但从上屏导入。 | [控制](controls.md#touch-controls) |

### 应用

| 设置 | 选项 | 作用 | 更多 |
| --- | --- | --- | --- |
| `TIPS`（提示） | 与上屏相同 | 同一个开关：不时显示一张卡片，介绍你还没试过的功能。 | [伴侣面板](companion.md#tips) |
| `LANGUAGE`（语言 (LANGUAGE)） | 与上屏相同 | 应用自己的文字，同时作用于两屏。 | [伴侣面板](companion.md) |
| `DISCORD` |  | 在主屏打开 PokeDaisy 的 Discord 服务器，和上屏一样。 | [故障排查](troubleshooting.md#how-do-i-report-a-bug-or-ask-for-a-game) |
| `HELP`（帮助） | 一个页面 | 本手册，没有搜索框（下屏没有键盘）。 | [欢迎](welcome.md) |

### 底部按钮

| 按钮 | 作用 |
| --- | --- |
| `CLOSE GAME`（关闭游戏） | 返回游戏库。开启 `RESUME GAMES` 时保留你的位置；关闭时，自上次游戏内存档以来的内容会丢失。 |
| `RESTART GAME`（重新启动游戏） | 从存档文件重新启动游戏。未保存的进度会丢失。 |
| `CLOSE COMPANION`（关闭伴侣面板） | 双屏时：释放伴侣面板的屏幕（开启 `SWAP SCREENS` 时是上屏）供其他应用使用，游戏继续运行。在游戏上按 BACK 可让伴侣面板回来。开启 `SWAP SCREENS` 时，BACK 会让它改为覆盖在游戏上，且其 `SETTINGS` 在此处显示 `OPEN COMPANION`，用于放回上屏。 |

标签本身的说明见[伴侣面板](companion.md)。

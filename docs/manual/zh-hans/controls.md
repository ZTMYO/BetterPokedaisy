---
title: 控制、快捷键和触屏
summary: 重新映射游戏按键、设置连发与快捷键、配置触屏或外接手柄，并了解 BACK 按钮。
section: player
order: 2
source_sha256: 715603f4326623114b3e52b19ca5eff5881f4987242f3f882917b77b1bd2b000
keywords: [重新映射, 改键, 按键, 绑定, 手柄, 游戏手柄, 摇杆, 蓝牙, 8bitdo, gamesir, xbox, 键盘, 快捷键, 组合键, 连发, 扳机, l2, r2, 屏幕按键, 虚拟按键, 触屏, 编辑布局, 移动, 缩放, 不透明度, 振动, 野生遭遇, 遭遇率, 异色, 概率, 异色提醒, 学习装置, 等级上限, boss 重试, 无需秘传招式, 皮肤, 精灵图包]
---

PokeDaisy 在 AYN Thor 等掌机上开箱即用：面键、肩键、START 和 SELECT 都对应 GBA 按键，还有一些组合键执行即时存档等模拟器操作。本页讲的都是如何更改这些：哪个按键按下什么、有哪些快捷键，以及连接手柄或用触屏游玩时会发生什么。

按键设置位于两屏的 `CONTROLS` 分组：游戏库打开的上屏设置，以及伴侣面板的 `SETTINGS`。`AUTO-RUN`、`RUN INDOORS`、`RUNNING SHOES`、`WILD ENCOUNTERS`、`SHINY ODDS`、`SHINY ALERT`、`LOW HP BEEP`、`FIELD POISON`、`BOSS RETRY`、`EXP SHARE`、`LEVEL CAP` 和 `NO HMS NEEDED` 改变游戏本身，因此位于伴侣面板的 `GAMEPLAY` 分组，靠近顶部。

## 游戏按键

`GAME BUTTONS` 设置每个 GBA 按键由哪个实体按键按下。打开后会看到每个按键一行，显示当前绑定的键，分为三组：所有游戏共用的按键，然后是 DS 游戏专用以及 GBA 和 Game Boy 游戏专用。

| 分组 | 按钮 | 默认 |
| --- | --- | --- |
| `ALL GAMES` | `GBA A` 和 `GBA B` | A 和 B |
| | `GBA L` 和 `GBA R` | L1 和 R1 |
| | `GBA START` 和 `GBA SELECT` | START 和 SELECT |
| | `GBA TURBO A` 和 `GBA TURBO B` | 无 |
| | `D-PAD UP`、`D-PAD DOWN`、`D-PAD LEFT` 和 `D-PAD RIGHT` | 无 |
| `DS GAMES` | `X` 和 `Y` | X 和 Y |
| `GBA AND GAME BOY` | `START 2` 和 `SELECT 2` | X 和 Y |
| | `TO COMPANION` | X |

`X` 和 `Y` 是 DS 游戏自己的 X 和 Y。GBA 和 Game Boy 游戏没有 X、Y，因此同样的按键在那些游戏中另有一行：`START 2` 和 `SELECT 2` 是第二个 START 和 SELECT，所以 X 会打开菜单，Y 会使用你登记的道具，与 DS 游戏中一样。双屏掌机上，`TO COMPANION` 在场景中还有一个作用：见[按 X 将按键转交给伴侣面板](#x-takes-your-buttons-to-the-companion)。每个 GBA 按键也有一个键盘键（Z、X、A、S、Enter 等），供你只用键盘游玩时使用。

DS 游戏和 GBA 游戏不会同时运行，因此一个按键可以同时属于两组：X 既是 DS 游戏的 `X`，也是其他游戏的 `START 2`。修改一个不会改变另一个。所以你可以在 GBA 游戏中把 X 留给伴侣面板，同时把 `START 2` 放到另一个按键上；也可以清除 `TO COMPANION`，让 X 只作为第二个 START。

游戏运行时，伴侣面板的 `GAME BUTTONS` 会在 `ALL GAMES` 下显示你正在玩的游戏对应的分组。上屏设置会显示全部三组。

要修改，点击对应行（显示 `PRESS A BUTTON…`），然后按下设备上你想要的按键。上屏和伴侣面板的操作相同：在伴侣面板上等待时，游戏画面会显示一个窗口，询问按键并显示你按住的键。`CANCEL`、`BACK` 或 Escape 会保持原样。`TURBO A`、`TURBO B`、方向键各行以及 GBA 和 Game Boy 的各行还会提供 `CLEAR`，可再次移除它们的所有绑定。

新按键会替换该行原有的全部绑定，包括键盘键。一个按键在游戏中只能做一件事：把它放到新行上，它就会离开同一游戏中的旧行。`TO COMPANION` 是例外：它可以和该按键上的其他功能共用。

弄乱了，或者把 `A` 放到了够不着的地方？页面底部的 `RESET TO DEFAULTS` 会在询问后把所有游戏按键恢复原样。它可以点击，所以即使你的按键失灵也能用。

> [!NOTE]
> 按键名称采用 Android 的命名，遵循 Xbox 手柄布局。在 AYN 和 Retroid 设备上，即使印字不是这样，`A` 也指最下方的面键。如果觉得 A 和 B 反了，可在这里交换。

方向键和模拟摇杆始终负责移动，不能重新映射。方向键的四行用于给某个方向增加另一个按键，适用于方向键发送其他信号的控制器。8BitDo Micro 在键盘模式下就是这样，它的方向键会输入字母：把每个方向绑定到对应行，它们就能再次移动。某个方向的按键也会从任何只由该按键组成的快捷键中移除（Micro 的上方向是 C 键，也就是 `ZOOM` 的按键）。初次设置也有一个列出这些按键的页面，你可以在那里用同样的方式修改。

![上屏的 GAME BUTTONS 页面：ALL GAMES、DS GAMES 和 GBA AND GAME BOY 各组，每个按键一行并显示其绑定的键](shots/settings-buttons.png "上屏的 GAME BUTTONS")

## 按 X 将按键转交给伴侣面板

在双屏掌机上，或竖持并连接手柄的手机上，在 GBA 或 Game Boy 游戏中行走时按 `X`（`GAME BUTTONS` 中的 `TO COMPANION` 按键），你的按键就会下移到伴侣面板，类似 DS 游戏触摸屏上的菜单。游戏底部会滑出一条银色条带，箭头指向伴侣面板，伴侣面板标签栏两端会滑入 `L` 和 `R`。

按键转交期间，游戏继续运行，但不会收到它们：

- 方向键移动光标，`A` 选择当前所在的项目。按住某个方向可以持续移动。
- `L` 和 `R` 在标签之间切换。
- `B` 返回；没有可返回的内容时，它会把按键交回游戏。
- 在任何位置按 `X` 或 `START` 都会交回按键；点击银色条带也可以。

游戏需要按键时它们也会自动收回：战斗开始，或你在伴侣面板上选择的某项操作在游戏中打开，例如电脑或飞翔。

`X` 只在场景中没有其他操作时这样做。在文本框、菜单或战斗中，只要它同时是 `START 2`，它仍然是 `START`。DS 游戏保留自己的 X。

## A 和 B 连发

按住 `TURBO A` 和 `TURBO B` 时，它们会反复按下 A 或 B。适合快速翻过文字，或任何需要连续猛按按键的场合。在你于 `GAME BUTTONS` 中为它们绑定按键之前，它们不在任何按键上。

连发按游戏时间计算，因此开启快进时会随游戏一起加快。伴侣面板的对战按钮替你按游戏按键时，连发会暂停。

## 快捷键

快捷键是游戏之外操作的快捷方式：即时存档、快进、退出游戏等。快捷键可以是一个按键，也可以是多个按键同时按下的**组合键**。SELECT + R1 就是一个组合键：按住第一个键时，第二个键触发它。

组合键不会从游戏中夺走按键。单按 SELECT 在游戏中仍然有效；只有同时按 SELECT + R1 才会保存即时存档。

当 SELECT 或 START 是组合键的一部分时，游戏会在你松开时才收到它，而不是按下时。这样按住 SELECT 准备 SELECT + START 时，不会在离开游戏前向游戏发送 SELECT。如果在按住 SELECT 或 START 时按下另一个游戏按键（或本来就按着一个），它会立即传给游戏，因此游戏自己的组合键仍能使用。

| 快捷键 | 作用 | 手柄 | 键盘 |
| --- | --- | --- | --- |
| `SAVE STATE` | 保存当前槽位的即时存档 | SELECT + R1 | F1 |
| `LOAD STATE` | 读取当前槽位的即时存档 | SELECT + L1 | F2 |
| `UNDO SAVE` | 恢复上次保存所覆盖的即时存档 | | F3 |
| `UNDO LOAD` | 回到上次读取之前的位置 | | F4 |
| `SLOT NEXT` | 下一个即时存档槽位 | | ] |
| `SLOT PREV` | 上一个即时存档槽位 | | [ |
| `FF HOLD` | 按住时快进 | R2 | 空格 |
| `FF TOGGLE` | 开启或关闭快进 | | Tab |
| `SPEED CYCLE` | 在 1x、1.5x、2x、3x 和 4x 之间切换游戏速度 | L2 | = |
| `SLOWMO HOLD` | 按住时半速 | | 减号 |
| `REWIND HOLD` | 倒放最近的时刻（需要开启 `REWIND`） | | R |
| `ZOOM` | 逐级缩放（需要 `ASPECT` 设为 `EXPAND`） | R3（显示为 `THUMBR`） | C |
| `SOFT RESET` | 游戏自己的软重启：按住 A + B + SELECT + START，回到标题画面。上次游戏内存档后的内容会丢失，与主机上相同 | | H |
| `EXIT GAME` | 退出游戏，返回游戏库 | SELECT + START | Esc |
| `RESTART GAME` | 从存档重新启动游戏，与伴侣面板 `SETTINGS` 中的 `RESTART GAME` 相同 | | |
| `CLOSE APP` | 退出游戏（照常保存）并完全关闭 PokeDaisy，使其从最近应用中消失 | | |
| `QUICK MENU` | 打开或关闭[快捷菜单](#the-quick-menu) | L3（显示为 `THUMBL`） | |
| `COMPANION` | 在单屏游戏上打开伴侣面板，可用 `COMPANION BUTTON` 隐藏游戏画面上的按钮。在 `CLOSE COMPANION` 后也能恢复。竖持手机时隐藏或恢复伴侣面板。双屏 DS 游戏中在触摸屏和伴侣面板之间切换第二屏，按键也会随之切换 | | |
| `FREE FLIGHT` | 起飞[飞越地图](map.md#flying-over-the-map)，或降落 | | |
| `MUTE` | 静音游戏，或恢复声音（[SOUND](fast-forward.md#game-volume-and-mute-sound) 中的 `MUTE GAME`） | | |
| `TOUCH SCREEN` | 单屏 DS 游戏中：把触摸屏升到游戏上，或关闭它（见 [DS 布局](devices.md#ds-layout-two-screens-on-one)） | L2 | T |
| `DS LAYOUT` | 横持单屏 DS 游戏中：切换到下一个 `DS LAYOUT`（`ONE SCREEN`、`SIDE BY SIDE`、`LARGE + SMALL`、`PICTURE IN PICTURE`、`STACKED`，然后循环），游戏上会短暂显示其名称 | R2 | |

`RESTART GAME`、`CLOSE APP`、`COMPANION`、`FREE FLIGHT` 和 `MUTE` 在你为它们绑定按键之前没有按键。`TOUCH SCREEN` 和 `DS LAYOUT` 与 `SPEED CYCLE` 和 `FF HOLD` 共用 L2 和 R2：单屏 DS 游戏中扳机归它们，其他情况下归速度快捷键，因此修改一个从不会要求你移动另一个。

速度快捷键见[快进与游戏速度](fast-forward.md)，即时存档和倒带见[存档](saves.md)，缩放见[屏幕](screen.md)。

![上屏的 HOTKEYS 页面：HOTKEYS 开关，以及每个快捷键及其绑定的按键](shots/settings-hotkeys.png "上屏的 HOTKEYS")

### 更改快捷键

点击某个快捷键，位置在上屏的设置 > `HOTKEYS` 或伴侣面板的 `SETTINGS` > `HOTKEYS`；它会显示 `PRESS KEYS…`。按下一个按键，或同时按住几个再松开，即可设置。等待输入时：

- `CLEAR` 会让它完全没有按键（显示 `-`）。
- `CANCEL` 或 `BACK` 保持原样。

在伴侣面板上，快捷键等待输入时游戏画面会显示一个窗口，并显示你正按住的按键，因为按键会发往那里。期间游戏和其他快捷键都不会收到这些输入。

![伴侣面板等待快捷键时游戏画面上的窗口：SAVE STATE、目前已按住的按键、CLEAR SAVE STATE 和 CANCEL](shots/game-capture.png "伴侣面板等待输入时的游戏画面")

新按键会替换该快捷键的全部绑定，包括键盘键。绑定会在保存后生效；无效按键或保存失败不会改变当前生效的控制。

![伴侣面板的 HOTKEYS 页面，包含 HOTKEYS 开关和每个快捷键的按键](shots/companion-settings-hotkeys.png "伴侣面板的 HOTKEYS")

![伴侣面板的 HOTKEYS 页面中 LOAD STATE 正在等待输入：按住 SELECT + R1，列表上方有 CLEAR LOAD STATE 和 CANCEL](shots/companion-settings-hotkeys-capture.png "伴侣面板上等待输入")

### 按键已被占用

如果你选择的按键与另一个快捷键完全相同（同样的按键，顺序不限），会出现 `KEY IN USE`。点击 `MOVE` 从另一个快捷键那里取走它们，或取消以保持两者原样。只共用部分按键没有问题：SELECT + R1 和 SELECT + L1 可以同时存在，组合键就是这样工作的。

### 关闭快捷键

页面顶部的 `HOTKEYS` 开关会一次关闭所有快捷键。绑定保持不变（变灰），所有按键直接传给游戏。如果游戏需要的组合与快捷键冲突，而你不想重新绑定，这会很方便。

页面底部的 `RESET TO DEFAULTS` 会在询问后把所有快捷键恢复原样。`HOTKEYS` 开关保持你设置的状态。

## 快捷菜单

快捷菜单把原本需要翻找菜单的操作集中到一个按钮下。按 L3（按下左摇杆），操作会以圆环或行列表显示在游戏上方（见下文 `STYLE`）。打开期间其他 HUD 内容淡出，已打开的任何 HUD 面板（详情、地图、背包、野生列表）都会关闭：

| 操作 | 作用 |
| --- | --- |
| `PC` | 就在你站的位置打开游戏自己的电脑，与[背包](bag.md)中一样。 |
| `HEAL` | 治疗整个队伍，像宝可梦中心的护士一样。会先询问（`YES` / `NO`），然后显示每只宝可梦的生命值条逐渐填满。其他服务在宝可梦详情中：见 [CENTER](party.md#center-heal-relearn-forget-rename)。 |
| `FLY` | 列出可飞往的地点；选择一个就出发。队伍中需要有会该招式的宝可梦，或开启 [`NO HMS NEEDED`](#no-hms-needed) 后任意宝可梦都可以。在游戏自己的队伍菜单允许宝可梦不会招式也能飞的游戏中（Unbound），按游戏的规则。 |
| `TAKE OFF` | 骑上你的宝可梦的鸟起飞，并让你[飞越地图](map.md#flying-over-the-map)；在空中时它显示 `LAND`，带你降落。原版游戏的所有语言版本、Emerald Legacy 以及[地图](map.md#flying-over-the-map)中列出的改版。 |
| `FLASH` | 照亮黑暗的洞穴，与从游戏队伍菜单使用招式一样：会招式的宝可梦出现，洞穴亮起。只有当队伍中有宝可梦会 `FLASH` 时才显示（开启 [`NO HMS NEEDED`](#no-hms-needed) 后任意宝可梦都可以），在不需要照明的地方变灰。在 Emerald 中，站在游戏要求的位置时，它还会打开古代墓穴中的封印墙。需要与游戏中相同的徽章。 |
| 驱虫喷雾 | 使用背包中能驱赶野生宝可梦的道具（方块显示其图标和名称）。背包中有多种时会列出它们、你各有多少以及各自持续多少步，供你选择。仍在生效时会变灰，并显示剩余步数。 |
| `BIKE` | 骑上自行车。骑行时它显示 `GET OFF`，让你下车。 |
| `ROD` | 抛出你最好的钓竿。请先面向水面。 |
| `WILD` | 关闭 `WILD ENCOUNTERS`，下次再开启。角落的 `OFF` 标记表示已关闭。在 `WILD ENCOUNTERS` 可用的游戏中显示。 |
| `SAVE STATE`、`LOAD STATE` | 保存或读取当前即时存档槽位。 |
| `FF` | 开启或关闭快进。 |
| `TURBO A` | 把你的 A 键变成连发键：按住时反复按下 A，类似不绑定按键的 [`TURBO A`](#turbo-a-and-b)。再次点击可关闭；每次打开游戏时都是关闭状态。 |
| `TOUCH SCREEN` | 单屏 DS 游戏中：把触摸屏升到游戏上，或关闭它，类似 L2。在没有 L2 的手机上很方便。 |
| `COMPANION` | 打开伴侣面板（单屏设备上）。 |

按 L3 后菜单会保持打开：用方向键或左摇杆移动（在圆环上，把摇杆指向某个操作），按 `A` 使用，按 `B`（或再次按 L3）关闭。你也可以点击屏幕上的操作。菜单打开时，你的按键操作的是菜单而不是游戏，游戏仍在下方继续运行。

当前无法使用的操作会变灰并说明原因，例如正在战斗，或背包中没有对应物品。`BIKE` 和 `ROD` 使用游戏自己的登记道具方式，其余由游戏决定：不能骑行或钓鱼的地方，游戏会告诉你。它们适用于 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald，以及基于这些游戏的 Emerald Kaizo 和 Ultra Violet；在 SoulGold 中则通过它自己的 `SELECT` 轮盘实现（会暂时借用轮盘底部槽位，然后恢复你原来的设置）。在 DS 上，它们适用于 Platinum、HeartGold 和 SoulSilver，通过你登记到 `Y` 的道具实现（会暂时借用，然后恢复你的道具）。`PC`、`FLY` 和驱虫喷雾只在[背包](bag.md)和[地图](map.md)提供这些功能的游戏中显示。`FLASH` 适用于 PokeDaisy 支持的所有语言的 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald，以及 Unbound、Radical Red、Amethyst、Sword and Shield Ultimate Plus、GS Chronicles、Ultra Violet、Gaia、Odyssey、Orange Islands、Let's Go、Glazed、Emerald Kaizo、Emerald Legacy、Recharged Emerald、Lazarus、Emerald Imperium、Heart and Soul、SoulGold 和随机化游戏。它需要游戏自己的菜单所需的徽章（Unbound、Gaia 和 Orange Islands 不需要）。

在任一屏幕设置的 `CONTROLS` 分组中的 `QUICK MENU` 里，可以选择显示哪些操作并关闭其余操作：每个操作所在行都带有其方块的图标。游戏打开时，伴侣面板的页面只列出该游戏拥有的操作，因此你的游戏做不到的操作（例如某些 ROM 改版中的 `HEAL`）不会出现在那里供你开启。其中的 `STYLE` 选择布局方式（点击切换）：

- `RING`（初始设置）：操作围成一圈，类似现代游戏中的武器轮盘，彼此等距。用左摇杆指向某个操作时，它的名称显示在中央；每次移到另一个操作都会有轻微振动。方向键也可以逐项移动。屏幕太小放不下圆环时（小窗口、分屏），菜单会改为显示网格。
- `GRID`：大小相同的方块按行排列。方向键逐项移动。

`LABELS`（初始开启）会在每个图标下显示操作名称。关闭后只显示更小、更紧凑的图标；此时高亮的操作名称显示在行下方，或圆环中央。

要改用其他按键，请修改 `QUICK MENU` 快捷键。

即使关闭 `HOTKEYS`，也可以用 `QUICK MENU` 触屏按键打开它。开启快捷键时，L3 或你选择的按键可打开和关闭它。用方向键、硬件键盘的游戏绑定或圆环的左摇杆选择，然后按 `A`。`B` 会从目的地或道具列表返回，然后关闭菜单。按住不放的按键在菜单关闭后松开之前不会传给游戏。

## 触屏按键

`TOUCH CONTROLS` 会在游戏上叠加屏幕按键，适合没有实体按键的时候：手机，或没有手柄的平板。它是 `CONTROLS` 分组中两屏各自的独立页面。页面顶部有一张屏幕示意图，显示按键当前的样子，你一更改设置它就会更新。竖屏时只显示按键周围的屏幕区域，因此按键看起来更大。它下方的按钮显示图中手机的握持方向（`UPRIGHT` 或 `SIDEWAYS`）；点击可查看另一种。点击页面上的任何设置可切换到下一个选项。

![手机竖持时的 TOUCH CONTROLS：上方是带按键的屏幕预览，下方是各项设置](shots/settings-touch-phone.png "手机上的 TOUCH CONTROLS")

- **`SHOW`**：`AUTO`（默认）仅在没有连接手柄时显示，按下实体按键后立即隐藏。`ALWAYS` 始终显示，`NEVER` 从不显示。手机没有连接任何设备时，`AUTO` 会显示它们。
- **`LAYOUT`**：按键的位置。
  - `SIDES`（默认）：横持手机时把所有按键放在游戏两侧的黑边中，不遮挡画面。黑边太窄放不下按键时（较旧的 16:9 手机，或竖持手机），它按 `CLASSIC` 工作。
  - `CLASSIC`：方向键在左下，A 和 B 在右下，`START` 和 `SELECT` 在中间，L 和 R 在顶部两角。
  - `COMPACT`：类似 `CLASSIC`，但更小并收进角落，`SELECT` 在方向键上方，`START` 在 A 和 B 上方。
  - `MIRRORED`：把 `SIDES`（`SIDES` 放不下时用 `CLASSIC`）左右对调，方便左手：A 和 B 在左，方向键在右。L 和 R 留在各自一侧。
  - `RAISED`：类似 `CLASSIC`，但横持时方向键和 A、B 位置更高，正好在拇指自然放置处，L 和 R 就在它们上方，而不是顶部两角。
  - `CUSTOM`：你在 `EDIT LAYOUT` 中制作的布局。制作一个后才会出现；选择现成布局会把它保留下来供以后使用。
- **`EDIT LAYOUT`**：自行移动按键（见下文）。

在 DS 游戏中，按键还会多出 X 和 Y，按 DS 的方式围绕 A 和 B：X 在上，Y 在左。

- **`POSITION`**：竖持手机时，按键在其空间中的位置：`TOP`、`MIDDLE`（默认）或 `BOTTOM`。伴侣面板设为 `UNDER GAME` 时，按键空间在伴侣面板下方；设为 `AT BOTTOM` 时，空间是游戏和伴侣面板之间的空隙，没有空隙时就是游戏本身。它不会移动 `CUSTOM` 布局，自定义布局保留你设定的位置。开启 `EXPAND` 和 `UNDER GAME` 时，按键会获得正好适合它们的空间，因此该设置变灰。
- **`COMPANION`**：竖持手机时，让伴侣面板紧贴 `UNDER GAME`（默认），把屏幕底部空间留给按键（空间不够时，伴侣面板和游戏会依次稍微缩小以腾出空间）；或让它在屏幕 `AT BOTTOM`。这与 `DISPLAY OPTIONS` 中的设置相同，仅在手机等单屏设备上提供。开启 `EXPAND` 时，游戏填满伴侣面板上方，因此 `UNDER GAME` 会在伴侣面板下方、屏幕底部给按键一条独立区域，绝不遮挡游戏。屏幕上没有触屏按键时就没有可选项，该设置会变灰。
- **`SIZE`**：`SMALL`、`NORMAL`、`LARGE` 或 `X-LARGE`，同时作用于所有按键。
- **`LOOK`**：按键的绘制方式。`GLASS`（默认）是带浅色边缘的透明按键，`SOLID` 填充按键，`OUTLINE` 只绘制边缘和文字（按下时填充），`CONSOLE` 让按键看起来像掌机：凸起，按下时略微下沉；`MODERN` 绘制平滑的圆形按钮，使用普通字形而不是像素字。
- **`COLORS`**：按键颜色。`DARK`（默认）、`LIGHT`、`INDIGO`、`GLACIER`、`SPICE`、`KIWI` 和 `FUCHSIA` 会为所有按键上色；`RETRO` 是灰色机身配浆果色 A 和 B，`PRIMARY` 是深色机身配红色 A、黄色 B、蓝色 X 和绿色 Y，`OLD SCHOOL` 是老式主机的浅灰色配红色 A、蓝色 B、绿色 X 和黄色 Y。
- **`OPACITY`**：按键的不透明度，从 25% 到 100%。初始为 50%。
- **`D-PAD`**：`8-WAY`（默认）允许按斜向；`4-WAY` 一次只按一个方向，适合在菜单中总是走错方向时使用。
- **`FADE WHEN IDLE`**：停止触摸几秒后，按键会淡成浅色轮廓，下次触摸时恢复。
- **`VIBRATION`**：每次按下时振动一下，初始为 `OFF`。开启后其下方会显示 **`STRENGTH`**：`LIGHT`、`MEDIUM`（默认）或 `STRONG`。每次点击 `STRENGTH` 都会振动一次，让你感受所选强度。
- **`RESET LAYOUT`**：忘记 `CUSTOM` 并恢复现成布局。只有在你制作过自定义布局后才会显示。

竖持手机时，空间足够的话按键位于游戏和伴侣面板之间；见[屏幕与设备](devices.md)。你的拇指可以不抬起就从一键滑到另一键：在方向键上从一个方向滑到另一个，或从 B 滑到 A。触摸 A 和 B 之间会同时按下两者。

### 额外按键

`EXTRA BUTTONS` 分组添加 GBA 原本没有的按键。每个都可以开启或关闭：

- **`FF`**（初始开启）：点击可开启或关闭快进；按住则仅在按住期间快进。快进开启时其文字会亮起。离开游戏或打开按键捕获会取消触摸按住，且不计为一次点击。
- **`QUICK MENU`**（初始开启）：打开[快捷菜单](#the-quick-menu)。手机本来没有对应按键。点击方块执行；点击其他任何位置可关闭。
- **`TURBO A`** 和 **`TURBO B`**：按住时反复按下 A 或 B，与[连发按键](#turbo-a-and-b)相同。
- **`SAVE STATE`** 和 **`LOAD STATE`**：保存或读取当前槽位的即时存档，与快捷键相同。如果误读了，可用 `UNDO LOAD` 快捷键返回。
- **`ZOOM`**（初始开启）：逐级缩小和放大视野，与 `ZOOM` 快捷键相同。仅在 `ASPECT` 为 `EXPAND` 时显示，因为那时才有更多地图可看。
- **`REWIND`**（初始开启）：在 GBA 和 Game Boy 游戏中，按住多久就倒带多久。请先在设置中开启 `REWIND`；在此之前按下它会提示你在哪里开启。
- **`X AND Y`**（初始开启）：在 GBA 和 Game Boy 游戏中添加它们原本没有的 X 和 Y 按键，像 DS 一样围绕 A、B、X 和 Y 排列：X 在上，A 在右，B 在下，Y 在左。它们像手柄的 X 和 Y 一样工作，因此会执行你绑定给它们的功能：默认 X 是 `START 2` 和 `TO COMPANION`，Y 是 `SELECT 2`，你还可以在 `HOTKEYS` 下给它们绑定快捷键。DS 游戏始终显示自己的 X 和 Y。

### 皮肤

皮肤会用一整张手柄图片替换绘制的按键。PokeDaisy 可读取为 Delta 模拟器制作的皮肤：`.deltaskin` 文件，可在 Delta 的皮肤网站上找到。请使用为 GBA 或 Game Boy Color 制作的皮肤（Game Boy Color 皮肤也会用于 Game Boy 游戏）。DS 皮肤尚不可用。

- **`IMPORT SKIN`**（仅上屏设置提供）：选择一个 `.deltaskin` 文件，或包含多个皮肤的 zip。单个新皮肤会立即为其对应游戏启用。再次导入已有的皮肤会更新它。
- **`GBA SKIN`** 和 **`GAME BOY SKIN`**：这些游戏使用哪个皮肤，或 `NONE` 表示使用绘制的按键。也可以从伴侣面板选择。
- **`DELETE SKIN`**：从 PokeDaisy 中移除皮肤。你导入时所用的文件不会被改动。

横持时，皮肤填满屏幕，游戏移入皮肤自己的屏幕区域。竖持时，游戏和伴侣面板保持原位，只显示皮肤中按键的部分，位于按键空间。如果皮肤没有对应你握持方向的图片，则改用绘制的按键。开启皮肤时，更改绘制按键的设置（`LAYOUT`、`LOOK`、`COLORS`、`SIZE` 和额外按键）会变灰。`OPACITY` 对允许的皮肤有效；其他皮肤在游戏周围始终不透明。皮肤的菜单按钮会打开[快捷菜单](#the-quick-menu)，其快进、快速保存和快速读取按键与额外按键作用相同。

### 移动和调整按键：EDIT LAYOUT

`EDIT LAYOUT` 以实际大小和虚线轮廓显示所有按键。游戏运行时，它覆盖在实际游戏上（从伴侣面板的 `SETTINGS` 打开）；从上屏设置打开时，它覆盖在游戏画面的图片上。

![手机横持时的 EDIT LAYOUT：游戏两侧的按键带虚线轮廓，顶部栏包含 DONE、SNAP ON 和 RESET](shots/settings-touch-edit.png "EDIT LAYOUT")

- **移动按键：** 拖动它。
- **调整按键大小：** 用两指捏合缩放，或点击它后使用顶部栏中的 `-` 和 `+`。每个按键可在通常大小的半倍到两倍之间调整，并叠加在 `SIZE` 之上。
- **隐藏按键：** 点击它，然后选择 `HIDE`。`HIDDEN` 可将其恢复。
- **`SNAP ON`** 让按键对齐到小网格；点击切换为 `SNAP OFF` 可自由放置。
- **`RESET`** 将所有按键放回现成布局中的位置。
- **`DONE`** 或 `BACK` 会保留你的布局，并使 `LAYOUT` 显示为 `CUSTOM`。

编辑期间，[HUD](hud.md) 保持原位。它只会为顶部和底部边缘的按键让出空间，因此把按键移到屏幕侧边不会推动它。

竖持和横持的手机各有独立布局：你编辑的是当前握持方向的布局，旋转设备即可编辑另一个。换到另一部手机或开启状态栏后布局仍能保持：每个按键都保持与最近边缘的距离。

## 跑步：AUTO-RUN 和 RUN INDOORS

`AUTO-RUN` 会替你跑步。游戏允许跑步后，在场景中行走无需按住 B 就会跑，而按住 B 改为步行。冲浪或潜水时它不会插手，因为 B 是上浮的按键。SoulGold 和 Odyssey 自己会跑，因此那里该行显示 `ON` 并变灰：请改用游戏自己的选项。按住 A 也会步行，因此在按住 A 会让 DexNav 悄悄接近宝可梦的游戏中（例如 Seaglass），该功能仍然可用。在其他地方它不会动 B：菜单、战斗、对话，以及骑自行车时（B 在那里有自己的作用）。第一次玩一款游戏时，行走几秒后它才开始生效。在 Heart and Soul、SoulGold、Too Many Types 2、Emerald Rogue、Quetzal 和 Monomyth 中，它还不能总是判断你是否在骑自行车。Elite Redux 自带 R 键自动跑步：请使用其中一种，不要同时使用。

`RUN INDOORS` 让你也能在建筑内跑步，而游戏通常要求在那里步行。它适用于基于 FireRed 或 Emerald 的游戏。在 Ruby 和 Sapphire 中它显示 `N/A`：这些游戏决定可跑位置的方式无法被 PokeDaisy 安全修改。

在 PokeDaisy 还无法读取场景的游戏中，两者都显示 `N/A`。

`RUNNING SHOES` 用于 Game Boy 游戏，它们自身没有跑步功能：在场景中行走时按住 B，你就能以自行车的速度移动。松开后恢复步行。它只加快步行：冲浪保持自己的速度，自行车和冰面照常运作。它适用于 Red、Blue、Yellow、Gold、Silver 和 Crystal（英文版）以及保留了这些代码的改版；其他地方显示 `N/A`。游戏自己的文件永远不会改变：PokeDaisy 只在游戏运行时修改游戏。

如果在建筑内关闭室内跑步，请离开并重新进入，以恢复该地图的正常规则。

## 野生遭遇

`WILD ENCOUNTERS` 控制草丛、洞穴和水中的野生宝可梦是否会突然出现。它位于伴侣面板的 `GAMEPLAY` 分组：

- **`ON`**（默认）保留游戏自己的概率。
- **`OFF`** 完全关闭。

只有随机遭遇会改变。钓鱼、引出野生宝可梦的招式以及剧情安排的战斗仍会发生，驱赶野生宝可梦的道具也照常生效。修改立即应用，无需重启。

它适用于所有语言的 GBA 原版以及几乎所有受支持的改版，包括用较新源码重建的 SoulGold、Lazarus 和 Recharged Yellow。在 Game Boy 上，它适用于 Red、Blue、Yellow（所有语言）、Yellow Legacy、PureRed、PureBlue、Brown、Gold、Silver、Crystal 和 Crystal Legacy。在 Emerald Rogue、Quetzal、Monomyth 和其他 Game Boy 游戏中显示 `N/A`。

## 异色概率

`SHINY ODDS` 设置野生宝可梦出现异色的频率。它位于伴侣面板的 `GAMEPLAY` 分组，并会打开一个列表：

- **`NORMAL`**（默认）保留游戏自己的概率；原版游戏为 1/8192。
- **`1 IN 4096`**、**`1 IN 1024`**、**`1 IN 512`** 和 **`1 IN 128`** 会让异色越来越常见。

它适用于你在草丛、洞穴、水中和钓竿遇到的每只野生宝可梦，以及剧情安排在你道路上的特殊宝可梦。训练家的宝可梦、赠送、蛋和交换保持不变。修改会从你遇到下一只宝可梦时生效，无需重启。

把概率调回 `NORMAL` 后，已捕获的异色宝可梦仍然是异色，之前捕获的宝可梦也绝不会被改动。用这种方式生成的异色会保留性格、性别、特性、个体值和招式。唯一会暴露它的是其隐藏数值之间的一种关联：游戏自身生成的异色具有这种关联，存档检查器也会查找它，因此如果你把它转移到较新的游戏，检查器可能会标记它。

提高概率期间，[成就](achievements.md)会暂停，因为某些成就集奖励捕获异色。

它适用于所有语言和修订版的原版 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald，以及这些改版：Unbound（包括法语版）、Radical Red、Gaia、Odyssey、Amethyst、Sword and Shield Ultimate Plus、GS Chronicles、Emerald Kaizo、Emerald Legacy、Recharged Emerald（包括 Rebalanced）、Glazed、Ultra Violet、Orange Islands、FireRed Rocket Edition、Ash Gray、Recharged Yellow、Lazarus、Emerald Seaglass、Too Many Types 2、Emerald Imperium、Super Mariomon、SoulGold、Team Rocket Edition、Elite Redux 和 R.O.W.E.。许多改版本身有更高的概率（Unbound、Glazed、较新的 Amethyst 和大多数用较新源码重建的改版为 1/4096，Emerald Imperium 约为 1/1800，SoulGold 为 1/256，Odyssey 约为 1/257）：在那里 `NORMAL` 会保留它们的概率，选择没有更高的值不会改变任何东西。

在 DS 上，它适用于 Platinum（美版）、HeartGold 和 SoulSilver（美版和欧版），以及 Black、White、Black 2 和 White 2（美版和欧版）。在那里，它适用于草丛、洞穴、水中和钓竿遇到的野生宝可梦、狩猎地带、捕虫大赛以及剧情安排的特殊宝可梦。在 Platinum、HeartGold 和 SoulSilver 中，游荡的宝可梦保持不变：游戏每次遇到它们时都会重新生成一只，因此跑掉的异色再回来时会变回普通颜色。其他语言的 DS 游戏和 DS 改版目前显示 `N/A`。

在 Game Boy 上，它适用于 Gold、Silver 和 Crystal（英文版）。在那里，宝可梦是否异色取决于其隐藏的力量数值，因此用这种方式生成的异色会获得新的数值：它的能力值会略有不同，和任何异色一样，但性别保持不变。它适用于草丛、洞穴、水中、钓竿或摇树遇到的野生宝可梦、捕虫大赛以及剧情安排的特殊宝可梦。游荡的宝可梦和遗迹中的字母形状宝可梦保持不变；几乎总是雄性的种类中的雌性也保持不变，因为游戏无法让这种宝可梦变成异色。Red、Blue 和 Yellow 没有异色，因此显示 `N/A`。

## LOW HP BEEP 和 FIELD POISON

游戏的两个旧习惯，各自是伴侣面板 `GAMEPLAY` 分组中的一个开关。两者在关闭前都是 `ON`（游戏自己的方式）。

- **`LOW HP BEEP`** `OFF`：战斗中你的宝可梦生命值条变红时不再发出提示音。其他所有声音保持不变。
- **`FIELD POISON`** `OFF`：中毒的宝可梦在你行走时不再损失生命值，也不会因此在路上濒死。战斗中的中毒效果照常，且在你治疗前一直保持中毒状态。

它们适用于 PokeDaisy 支持的所有语言和版本的 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire，以及许多基于它们代码的改版。在 Game Boy 上，它们也适用于 Red、Blue、Yellow、Gold、Silver 和 Crystal 以及基于它们的改版。其他地方显示 `N/A`。修改立即应用，无需重启。

## BOSS RETRY

`BOSS RETRY` 让你可以重试输掉的训练家战斗，无需从宝可梦中心走回来。在伴侣面板的 `GAMEPLAY` 分组中开启后，每次训练家战斗开始时，PokeDaisy 都会保存那一刻的即时存档，独立于你的 `STATES` 槽位。如果输了，会出现一张卡片询问是否再次挑战：`RETRY` 会让你回到战斗开始，就像它从未发生过（金钱和宝可梦都保持当时的状态）。`NO THANKS`，或让卡片上的进度条耗尽，会让游戏保持现状。

战斗会以同样的方式重新开始，所以试试不同的打法。返回和其他即时存档读取一样：[`UNDO LOAD`](controls.md#hotkeys) 可以把你带回输掉之后。它适用于 GBA 游戏以及 Black、White、Black 2 和 White 2，只要伴侣面板能区分训练家战斗和野生战斗。

## SHINY ALERT

`SHINY ALERT` 用于异色狩猎。在伴侣面板的 `GAMEPLAY` 分组中开启后，它会统计你在这款游戏中的野生战斗；一旦出现异色，它会立刻提醒：快进和连发停止，播放游戏升级音乐，游戏画面上的一行文字会写出宝可梦名称以及经过了多少场战斗。战斗会停在菜单，因此你不会错过捕获机会。

开启期间，该行会显示目前的计数。开启时从 0 开始，每次出现异色后也会重新从 0 开始，每款游戏各自计数。训练家战斗不计入。它适用于伴侣面板知道异色规则的 GBA 游戏，也适用于 Gold、Silver、Crystal 和 DS 游戏。

它和 `SHINY ODDS` 很搭配。其他地方显示 `N/A`。

## EXP SHARE

通常只有参战的宝可梦在获胜时获得经验值，因此队伍其他成员会落后，除非你换它们上场。伴侣面板 `GAMEPLAY` 分组中的 `EXP SHARE` 会打开一个列表：

- **`OFF`**（默认）保留游戏自己的规则。
- **`SPLIT`** 把队伍中的每只宝可梦都算作参战：一场胜利的经验值会分给整个队伍，就像早期游戏中的这个功能一样。每只分到的更少，但没有人一无所得。
- **`FULL EXP`** 让队伍中的每只宝可梦都获得参战那只单独获得时会得到的经验值。游戏自身的加成仍然有效：分享或提升经验值的携带道具，以及交换来的宝可梦获得的加成。

蛋和濒死的宝可梦不包括在内。游戏会照常显示每只宝可梦获得的经验值，包括升级和学习新招式；战斗结束后，升级的宝可梦会进化。游戏中本就不给经验值的战斗（联机对战、对战开拓区）仍然不给。

开启期间，[成就](achievements.md)会暂停，因为某些成就集奖励达到某个等级。

它适用于 PokeDaisy 支持的所有语言和版本的 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire，以及许多基于它们代码的改版。在 Game Boy 上，它适用于 Red、Blue、Yellow、Gold、Silver 和 Crystal 以及基于它们的改版；在 Gold、Silver 和 Crystal 中，如果队伍中有宝可梦携带游戏自己的经验分享道具，它会暂时让位，由游戏按自己的方式分享经验。在 DS 上，它适用于美版 Platinum、HeartGold 和 SoulSilver，以及英文版 Black、White、Black 2 和 White 2，并且 DS 核心需设为 melonDS（`DS CORE`）。在那里，游戏自己的经验分享携带道具仍会与它一起生效：使用 `SPLIT` 时，携带者仍会在队伍分配之外获得自己的额外份额；使用 `FULL EXP` 时，每只宝可梦都获得完整经验值，携带者还额外获得其份额，因此携带该道具绝不会让其他宝可梦少拿。无法生效的地方（改变了经验值结算方式的改版，如 Unbound 和 Radical Red）该行显示 `N/A`。

## LEVEL CAP

等级上限可防止你的队伍等级超出剧情进度，就像许多困难模式改版那样。在伴侣面板的 `GAMEPLAY` 分组中开启 `LEVEL CAP` 后，任何宝可梦都不会超过下一个 Boss 队伍中的最高等级：也就是指南的 [NEXT BOSS](guide.md#next-boss-the-next-gym-leader) 页面显示的那个 Boss。该行会显示当前上限，例如 `LV 14`。

达到上限的宝可梦在击败那个 Boss 之前不会从胜利中获得任何经验。在胜利过程中达到上限的宝可梦会停在那里，该场胜利剩余的经验值会丢失。击败 Boss 后，上限会自动提高到下一个 Boss 的最高等级。所有 Boss 都被击败后就没有上限。

只有战斗获得的经验值受上限限制：提升等级的道具和寄放屋仍然有效。可与 `EXP SHARE` 搭配，让整个队伍都保持在上限。

它适用于 PokeDaisy 支持的所有语言和版本的 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire，以及许多基于它们代码的改版。无法生效的地方，或游戏没有可遵循的 NEXT BOSS 页面时，该行显示 `N/A`。关闭后游戏会恢复原样。

## NO HMS NEEDED

在游戏中，你在场景里使用的招式（砍小树、碎岩、推巨石、过水、攀瀑、潜水）需要两样东西：正确的徽章，以及队伍中有一只会该招式的宝可梦。后一项意味着要把这些招式教给你更想留作战斗用的宝可梦，或者专门带一只宝可梦只为它们。

在伴侣面板的 `SETTINGS` 的 `GAMEPLAY` 分组中开启 `NO HMS NEEDED` 后，只要有徽章就够了。走到树、岩石、巨石或水边照常按 A：游戏会询问，然后你的第一只宝可梦（第一只不是蛋的）会使用该招式，并带有它自己的图像等。如果队伍中确实有宝可梦会该招式，仍然由那只宝可梦出马。

伴侣面板自己的 `FLY`、`TAKE OFF` 和 `FLASH`（在[地图](map.md)和[快捷菜单](#the-quick-menu)中）也遵循这一点：有徽章后，它们不再需要会该招式的宝可梦。徽章仍然必需：没有对应徽章时，游戏会拒绝的招式仍然会被拒绝。

它适用于所有语言和修订版的原版 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire，以及许多基于它们代码的改版。无法生效的地方，该行显示 `N/A`。关闭后游戏会恢复原样：无论开关，存档中都不会有任何改变。

## 外接手柄

支持蓝牙和 USB 手柄（8BitDo、GameSir、Xbox 等），游戏运行中也可以连接，无需重启。连接或断开时游戏画面会短暂提示。手柄按键与内置按键一样遵循 `GAME BUTTONS` 和 `HOTKEYS`，方向键的斜向会同时按下两个方向。

手柄的 HOME 或向导键如果没有绑定其他功能，作用相当于点击 `BACK`（见下文）。

> [!NOTE]
> 外接手柄尚未经过广泛测试。如果某个手柄表现异常，请报告并附上它的名称。

## 模拟 L2 和 R2

部分掌机和手柄（例如 Retroid 的）会把 L2 和 R2 扳机作为模拟值而不是按键发送。PokeDaisy 会把按过一半的扳机视为按下 L2 或 R2。这意味着扳机像其他按键一样遵循你的设置：默认 R2 是 `FF HOLD`，L2 是 `SPEED CYCLE`；关闭 `HOTKEYS` 后它们不再触发，并且你可以把它们绑定到任何功能，包括 GBA 按键。快捷键优先处理，然后才传给游戏。

## BACK 按钮

`BACK` 根据按住时长执行两种不同操作：

- **点击**是伴侣面板的返回。它会关闭伴侣面板上打开的任何内容（选择列表、宝可梦详情、`SETTINGS` 的子页面）并逐级返回。没有可关闭的内容时它什么也不做，因此你不会意外退出游戏。如果你用 `CLOSE COMPANION` 关闭了伴侣面板，点击会把它带回来。
- **长按**退出游戏，返回游戏库（或启动它的前端）。

两屏都适用。在单屏设备上，点击还会滑入或收起伴侣面板；见[屏幕与设备](devices.md)。

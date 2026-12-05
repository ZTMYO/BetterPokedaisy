---
title: 伴侣面板概览
summary: 了解下屏内容、标签栏的使用方法以及伴侣面板设置。
section: companion
order: 1
source_sha256: 1171dc2f0c6271224a0815c25b8a1df11f345eb466ddb41668553c62147ac31b
keywords: [下屏, 第二屏, 标签, 标签栏, 概览, 返回, 点击, 声音, 语言, 翻译, 关闭, 重启, 重置, 齿轮, 更多, 应用, 隐藏标签, 额外标签, 网格, 主角外观, 人物, 服装, 皮肤, 精灵图, 扮演, 精灵图包, 换装, 交通工具, 骑乘, 热气球, 直升机, 飞艇, 飞机, 提示, 弹窗]
---

伴侣面板就是游戏运行时下屏上的全部内容。它会在游玩过程中读取游戏，因此无需打开上屏的菜单，队伍、背包、位置和战斗就始终是最新的。它的队伍和背包界面采用游戏自己的风格：FireRed 使用 FireRed 的队伍界面，Emerald 使用 Emerald 的，每个受支持的改版如有自己的外观也会使用。其他内容则采用第三世代详情页的外观，使用 PokeDaisy 的蓝色：淡蓝色窗口上有一条蓝色标题栏，蓝色分组色带，标签和按钮做成按键样式（当前标签呈按下状态），信息则放在带分隔线的框中。`THEME` 选择 `POKéDAISY` 以外的值时，它们会换成该主题的颜色。在 Unbound 中，同样的菜单带有 Unbound 自己的紫色和金色。

无需做任何操作即可启动。打开受支持的游戏，游戏加载完成后伴侣面板会自动填充。只有一块屏幕的设备上，它显示在游戏旁的面板中（见[屏幕与设备](devices.md)）。

## 标签页

伴侣面板底部是一排标签，右端是 `MORE`（九宫格）和设置齿轮。默认显示：

| 标签 | 内容 |
| --- | --- |
| `PARTY` | 队伍及每只宝可梦的完整详情。参见[队伍与详细信息](party.md)。 |
| `DEX` | 带已见和已捕获标记的图鉴。参见[图鉴](dex.md)。 |
| `MAP` | 显示当前位置的地区地图。参见[地图](map.md)。 |
| `BAG` | 背包的所有口袋。参见[背包](bag.md)。 |
| `GUIDE` | 提示、下一位首领和周围信息。参见[攻略](guide.md)。 |

还有几个标签起初不在栏上，位于 `MORE` 中：`BOXES`（你的[电脑盒子](boxes.md)，目前支持 FireRed）、`CARD`（你的[训练家卡](trainer-card.md)）、`STATES`（即时存档）和 `CHEEVOS`（[RetroAchievements](achievements.md)）。`NUZLOCKE` 也是如此，你可以在其中为游戏开启 [Nuzlocke](nuzlocke.md) 追踪。

有些标签只在游戏具备所需数据时显示。`DEX` 需要游戏的图鉴数据，`GUIDE` 需要该游戏的攻略，因此缺少这些数据的游戏标签较少。背包标签也采用游戏自己的叫法：Gold、Silver、Crystal、Crystal Clear 和 Prism 中为 `BAG`，Unbound 中为 `CUBE`，R.O.W.E. 中为 `INVENTORY`，Super Mariomon 中为 `POCKETS`，其他游戏为 `BAG`。

### 进入游戏之前

游戏仍在标题画面、开场或 CONTINUE 菜单时，`PARTY`、`BAG`、`MAP` 和 `CARD` 会等待：显示游戏自己的空队伍格位，并让 `PRESS START` 闪动，而不是游戏此时可能已加载的队伍。一旦你开始行走或进入战斗，它们就会填充。从上次位置恢复的游戏已经处于游戏中，因此会立即显示。`STATES`、`SETTINGS` 和其他标签始终可用，所以标题画面也能读取即时存档。

### 选择标签

齿轮旁最多能放五个标签。要选择它们，打开 `SETTINGS` 并在伴侣面板分组中点击 `TAB BAR`，或点击 `MORE` 底部的 `TAB BAR` 按钮。这里的每个标签都显示 `SHOWN` 或 `HIDDEN`，点击即可切换。标题会显示已放置的数量（例如 `5/5`）。如果栏已满，请先隐藏一个。无论你选择哪些，标签在栏上总是按相同顺序排列。当前游戏没有你选中的某个标签时（例如没有图鉴的游戏），它的位置会由游戏的其他标签补上，因此只要游戏有足够的标签，栏就会保持满的。

你的选择由所有游戏共享。当前游戏没有的标签显示 `N/A`，并会为支持该标签的游戏保留设置。

![伴侣面板设置中的标签栏页面，列出每个标签为已显示或已隐藏](shots/companion-settings-tabs.png "设置 > 标签栏")

### 不在栏上的标签

隐藏的标签仍只需点击一次即可打开。点击齿轮左侧的 `MORE`：你未放在栏上的每个标签都会作为应用显示在那里，带有彩色图标和名称。点击一个即可打开。它打开期间 `MORE` 保持高亮，按 BACK 会回到 `MORE`。

图标下方有一行提示，提醒你可以自行选择栏上的标签，`TAB BAR` 按钮会直接带你到设置中的该页面。当游戏的所有标签都在栏上时，`MORE` 不会显示。

![更多标签页，以应用图标显示即时存档和成就，下方是标签栏按钮](shots/companion-more.png "更多")

### 对战标签

战斗开始时，`BATTLE` 标签会出现在栏首并自动打开。为腾出空间，你选中的最后一个标签会暂时移开，直到战斗结束。战斗结束后，之前打开的标签会回来。有关战斗的一切都在[对战](battle.md)页面。

如果你希望在战斗开始时留在当前页面，请关闭下文的 `TWEAKS` 中的 `JUMP TO BATTLE`：`BATTLE` 标签仍会出现，但不会自动打开。

## BACK 按钮

设备的 BACK 按钮可从任一屏幕操作伴侣面板：

- **点击 BACK** 返回伴侣面板中的上一步：关闭详情、选择列表、弹窗或设置子页面，或从 `MORE` 打开的标签返回。
- **长按 BACK** 退出游戏。

在手柄上，HOME 或向导按钮的作用与点击 BACK 相同，除非你已将它绑定到其他功能。

## 按钮声音

伴侣面板按钮播放从 ROM 自身录制的游戏菜单点击声，因此听起来与游戏一致。代替你按游戏按键的按钮（例如对战按钮）保持静音，因为游戏会自行发声。没有振动。要关闭点击声，可在 `SETTINGS` 中将 `CLICK SOUND` 设为 `OFF`。

## 设置标签

齿轮会打开伴侣面板的设置，布局类似 FireRed 的 OPTION 画面。标题显示游戏名称和电量。点击一行即可更改：开关行会翻转，有更多选项的行会打开简短列表供你选择，右端带箭头的行会打开独立页面。设置会记住你所在的位置，因此切换到其他标签再回来时会停在原来的行。

![伴侣面板设置标签，顶部为快进与速度分组](shots/companion-settings.png "伴侣面板设置")

最上面的两行会改变这个列表在双屏上的外观：`DESCRIPTIONS` 会隐藏每个设置下方的灰线，`GROUP TABS` 会隐藏列表旁的分组按钮，让列表更宽。在你隐藏它们之前，两者都显示为 `SHOWN`。

选项按组排列，游玩时常用的在前：

- **换装**：`PLAYER LOOK`、`RIVAL LOOK`、`TEXT LOOK`、`FOLLOWER`、`RIDE ON`、`FLY ON` 和 `DAY AND NIGHT`，为游戏带来新的外观。它位于顶部独立的蓝色边框中，并且只在适用的游戏中显示。见下文[换装](#makeover)。
- **快进与速度**：`FF`、`FF SPEED`、`GAME SPEED`、`REWIND` 和 `SPEED OPTIONS`（包含 `SCENE SPEEDS`、`FF MODE` 和 `FF MUSIC` 的页面）。见[快进](fast-forward.md)。
- **游戏玩法**：`WILD ENCOUNTERS`、`INSTANT TEXT`、`FLY STYLE`、`FLIGHT AREA`、`REUSABLE TMS`、`AUTO REFILL`、`NO HMS NEEDED`、`EXP SHARE`、`LEVEL CAP`、`TRADE EVOS`、`SHINY ODDS`、`SHINY ALERT`、`BOSS RETRY`、`LOW HP BEEP`、`FIELD POISON`、`NUZLOCKE`、`AUTO-RUN`、`RUN INDOORS` 和 `CHEATS`。见[控制](controls.md)、[队伍](party.md#trade-evolutions)、[背包](bag.md)、[Nuzlocke](nuzlocke.md) 和[金手指](cheats.md)。
- **屏幕**：`ASPECT`、`HUD`、`DISPLAY OPTIONS`（包含 `STATUS BAR`、`SHADERS`、`OVERLAY` 和 `LIGHT COMPANION` 的页面）、`THEME`、`DARK MODE`、`FONT`、`FPS / CPU`，以及视设备而定的 `HIDE BATTLE MENU`、`BATTLE BUTTONS`、`COMPANION VIEW`、`COMPANION BUTTON`、`SWAP SCREENS` 或 `SINGLE SCREEN`。见[屏幕与显示](screen.md)。
- **伴侣面板**：`BATTLE INFO`、`BATTLE HINTS`、`BATTLE VIEW`、`ONE-TAP MOVES`、`LAST BALL`、`BATTLE STYLE`、`FOE IVS`、`BATTLE FOCUS`、`TAB BAR`、`CLICK SOUND`、`CHALLENGE ICONS`、`ACHIEVEMENT POPUPS`、`PROGRESS POPUPS`、`ITEM POPUPS` 和 `TWEAKS`。
- **控制**：`GAME BUTTONS`、`HOTKEYS`、`QUICK MENU` 和 `TOUCH CONTROLS`。见[控制](controls.md)。
- **应用**：`TIPS`、`LANGUAGE` 和 `HELP`（本手册）。

每个选项详见[设置参考](settings-reference.md)。上屏也有自己的设置，包含更多选项及搜索框。

### 调整

`TWEAKS` 包含默认全开的小型开关：

| 选项 | 功能 |
| --- | --- |
| `PARTY ICONS MOVE` | 队伍图标像游戏中一样跳动。 |
| `MAP CURSOR BLINK` | 地图光标在两种大小之间闪动。 |
| `TAB ANIMATIONS` | 标签滑入；关闭后立即切换。 |
| `JUMP TO BATTLE` | 战斗开始时打开 `BATTLE` 标签，结束后返回原页面。 |

![调整页面包含四个开关及各自的说明](shots/companion-settings-tweaks.png "设置 > 调整")

### 换装

`MAKEOVER` 是设置顶部的分组，带蓝色边框：它为当前游戏带来新的外观，下方有 `PLAYER LOOK`、`RIVAL LOOK`、`TEXT LOOK`、`FOLLOWER`、`RIDE ON`、`FLY ON` 和 `DAY AND NIGHT`。它只在其中至少一项可用的游戏中显示。

### 精灵图包

`PLAYER LOOK`、`TEXT LOOK` 和 `FOLLOWER` 的图片来自其他游戏。通常这意味着你的游戏库中要有那些游戏，但精灵图包也可以：一个文件包含主角、文本框和字母，以及跟随你的宝可梦。

如果你有精灵图包，打开游戏库中的 `TOOLS`，点击 `SPRITE PACK` 并选择文件。窗口会说明它添加了什么，此后这些外观会出现在每个游戏的 `MAKEOVER` 中，就像你玩过它们来自的游戏一样。再次加载同一个图包不会添加任何内容，你也可以继续同时使用游戏库中的游戏。

PokeDaisy 只从这些游戏中读取它已经认识的图片，并逐一检查，因此图包无法更改游戏中的其他任何内容。图包中 PokeDaisy 不认识的内容会被忽略，窗口会说明忽略了多少。

### 主角外观

想在 Emerald 中扮演 FireRed 的主角，或反过来？`PLAYER LOOK` 可以换成另一款游戏的主角。地图上的行走、跑步、自行车、冲浪和钓鱼形象会改变，战斗背面、训练家卡照片及地区地图头像也会改变。伴侣面板的 `MAP` 和 `CARD` 会跟随。

点击该行，你可以穿上的每位主角都会显示为方块，每个方块展示原地行走动画，就像他们在地图上的样子，名称下方标明来源游戏。第一个方块 `OFF` 是你自己的主角。点击方块即可换上。

PokeDaisy 不附带这些图片，而是从你自己的另一款游戏中读取。因此方块只显示来自 FireRed、LeafGreen、Ruby、Sapphire 或 Emerald 卡带，或来自 Heart and Soul，且你曾在此游玩过、位于游戏库中或来自[精灵图包](#sprite-packs)的主角。每款游戏提供两位主角（Ruby 和 Sapphire 的外观与 Emerald 略有不同，Heart and Soul 提供 Gold 和 Kris），你也可以选择当前游戏的另一位主角。Heart and Soul 的主角可用于其他游戏，但 Heart and Soul 本身保持自己的主角。找到可用主角前该行显示 `N/A`。默认 `OFF`（你自己的主角），每款游戏各自记住选择。

存档保持原样。变化只存在于游玩时的游戏内存，存档仅记录你是游戏的两位主角中的哪一位。关闭后立即恢复原主角，在其他模拟器打开存档也保持原样。

> [!NOTE]
> `PLAYER LOOK` 支持所有语言的 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald 原版，以及 Emerald Kaizo、Emerald Legacy、Emerald Imperium 和 Ultra Violet。仅某游戏有的姿势（如 Emerald 的翘轮和潜水）会使用另一主角最接近的姿势。

也可以扮演自己的一只宝可梦。如果曾在此游玩或游戏库中有宝可梦可跟随的游戏（Heart and Soul、R.O.W.E.、Recharged Yellow 或 Emerald Seaglass），方块也会显示队伍中的宝可梦及其在该游戏中跟随时的行走动画。有多个此类游戏时，每只宝可梦只取自其中一个，方块会标明来源。选中后，它会在地图上代替主角（行走、跑步、自行车和冲浪），也会出现在训练家卡上，并在战斗中背对你。只能选择前 386 种，其中少数体型最大的也不能选择。

### 对手外观

Ruby、Sapphire 和 Emerald 的对手是游戏的另一位主角。开启 `RIVAL LOOK`（默认开启）后，对手也会换成所选游戏的另一位主角，在地图和战斗中显示：例如你穿 FireRed 的男主角，对手就变为女主角。关闭后即使你换装，对手仍保持原样。选择 `PLAYER LOOK` 前显示 `N/A`；FireRed 和 LeafGreen 没有此项，因为对手不是主角之一。

### 文本样式

`TEXT LOOK` 将另一款游戏的文本框和字母带入当前游戏，例如在 Emerald 中使用 FireRed 圆角蓝白文本框，或在 FireRed、LeafGreen 中使用 Emerald 的蓝绿色文本框。人物对话、告示牌和存档询问都会使用该文本框，所有菜单字母也会改变。

与主角一样，文本框和字母来自你自己的另一款游戏，因此只有当你曾在此游玩过、它位于游戏库中，或它来自[精灵图包](#sprite-packs)时才显示该行。点击可在当前游戏外观（`OFF`）和另一游戏外观之间切换，不会修改存档。

> [!NOTE]
> 字母只能在相同语言的游戏之间替换（如英语 FireRed 和英语 Emerald），因为各语言字母不同。文本框支持所有语言。Emerald Imperium 保留自己的文本框，但使用另一游戏的字母。

### 跟随宝可梦

开启 `FOLLOWER` 后，队伍首位宝可梦在地图上跟在你身后一步，跟随转弯、跑步和骑车，冲浪时等待。它由 PokeDaisy 叠加在游戏上，不改变游戏或存档；不会阻挡人物，也无法与其对话。穿过门后，迈出第一步时它会重新出现。

精灵图来自支持宝可梦跟随的游戏（Heart and Soul、R.O.W.E.、Recharged Yellow 或 Emerald Seaglass），与 `PLAYER LOOK` 中可扮演的宝可梦相同。因此，在此游玩过或游戏库中存在这些游戏之一前，或由[精灵图包](#sprite-packs)带来了它的宝可梦前，该行显示 `N/A`。默认关闭，已有宝可梦跟随功能的游戏不提供此项。

### 骑乘

`RIDE ON` 会把你的自行车换成 `MOTORCYCLE` 或 `SCOOTER`。像平常一样骑上自行车，你就会骑上选中的那辆，侧面、正面和背面看起来都像游戏自己的自行车，而且不用再蹬踏板。车尾会冒出少量烟雾，骑行时更多。`BIKE` 是游戏自己的。

它适用于 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald（包括 Emerald 的两辆自行车），也适用于 `PLAYER LOOK` 可用的改版。无论谁骑，它都保持自己的颜色，并与 `PLAYER LOOK` 配合：另一款游戏的主角也会骑它。你的游戏和存档不会改变，而且你的选择在每个游戏中都相同。

### 飞行

`FLY ON` 决定你用 `TAKE OFF` [在地图上空飞行](map.md#flying-over-the-map)，或以观景方式飞往城镇时乘坐什么：你宝可梦的鸟（`BIRD`，游戏自己的）、`AIR BALLOON`、`HELICOPTER`、`ZEPPELIN` 或小型 `PLANE`。你坐在里面，头部和肩膀露出吊篮、驾驶舱玻璃或飞艇吊舱的窗户；它会空着飞来接你，在你降落后空着飞走。你面向飞行方向，向左或向右；乘坐热气球时，上升时背对前方，下降时面向前方。燃烧器闪烁，旋翼旋转，螺旋桨转动；直升机、飞艇和飞机转弯时会稍微倾斜，热气球则保持直立。

这些载具由 PokeDaisy 叠加在游戏上绘制，因此你的游戏和存档不会改变。该行在拥有 `TAKE OFF` 的游戏中显示，默认 `BIRD`，你的选择在每个游戏中都相同。在空中更改会立即更换载具。游戏自己的飞行动画（`FLY STYLE` 设为 `CLASSIC`）仍使用它的鸟。

### 昼夜变化

开启 `DAY AND NIGHT` 后，地图跟随设备时钟：黎明柔和粉色、白天游戏原色、黄昏橙色、夜晚深蓝。只在行走时改变室外画面；文本框和菜单保持原色，建筑保持明亮，战斗外观不变，场景切换时平滑过渡。

适用于所有 GBA 游戏，但本身已有昼夜变化的游戏除外（Unbound、Heart and Soul、Elite Redux）。默认关闭；只改变画面，不改变游戏或存档。

### 提示

PokeDaisy 功能很多，有些容易错过。游玩约半小时后，带 PokeDaisy 花朵的小卡片会不时介绍尚未尝试的功能，如 `EXPAND` 的缩放和环顾、`QUICK MENU`、`AUTO-RUN` 或随时打开电脑。双屏时卡片显示在伴侣面板，避免遮挡游戏；单屏时显示在游戏顶部。

大多数卡片在功能正好有帮助时出现：例如长按 B 跑步一段时间后提示 `AUTO-RUN`，连续几次野生战斗后提示 `WILD ENCOUNTERS`，招式学习器用完后提示 `REUSABLE TMS`。

有一张卡片不用等半小时：在单屏设备上第一次游玩 DS 游戏时，几秒后会出现一张卡片，说明那里的扳机键有什么作用（`L2` 调出触摸屏，`R2` 切换到下一个 `DS LAYOUT`）。在你回答它或自己按下任一扳机键后，它就不再出现。

- **`TRY IT`**（按钮上会写明操作，如 `TURN ON` 或 `SHOW ME`）会立即执行该操作。
- **`NO THANKS`** 表示该卡片不再出现。
- 不操作时，进度条结束后卡片自动消失，可能很久以后再出现一次。

卡片只在场景中行走时出现，不会出现在战斗、菜单或对话中。每两张卡片之间至少有 5 分钟游玩时间，已使用的功能不会出现提示。可在任一屏幕设置的应用分组中关闭 `TIPS`。

### 语言

应用自身文字支持英语、日语、韩语、法语、德语、意大利语、西班牙语、简体中文以及葡萄牙语，其中巴西和葡萄牙的葡萄牙语是两个选项。`LANGUAGE` 默认 `AUTO`，跟随游戏语言；选择其他语言后双屏立即切换。

没有游戏以葡萄牙语或简体中文发行，因此在设为其中任一语言的手机或掌机上，`AUTO` 运行英文游戏时也会显示该语言。韩语 DS 游戏会自动选择韩语；在设为韩语的设备上，游戏库和设置也使用韩语。葡萄牙语和韩语下，攻略的书面页面保持英文。简体中文下，已翻译的攻略文字显示中文；仍在翻译的文字保留原文并标记 `未译`。简体中文还翻译特定游戏的背包标签名称和前两世代战斗按钮。帮助手册包含简体中文页面及离线副本；尚未翻译的页面保留英文并标记 `未译`。

语言设置改变 PokeDaisy 的按钮、标签和提示等文字。简体中文还翻译标准属性名及已核验的图鉴物种名称；无法匹配的图鉴名称保留游戏文本并标记 `未译`。昵称、招式和道具保持游戏原文。

## 关闭与重启

设置最底部横线下方有两个按钮：

- `CLOSE GAME` 返回游戏库。开启 `RESUME GAMES`（上屏设置中默认开启）时，下次可从离开处继续；关闭时，自上次游戏内存档后的内容会丢失，确认框会说明。
- `RESTART GAME` 重新启动游戏并从存储重新读取存档。游戏中未保存的内容会丢失。复制进存档却没有显示时可用此方法。

两者执行前都会确认。

双屏设备还提供 `CLOSE COMPANION`，将面板屏幕交还 Android，游戏继续运行，可在该屏使用其他应用（开启 `SWAP SCREENS` 时是上屏）。在游戏上按 BACK 可恢复面板；开启 `SWAP SCREENS` 时 BACK 会让面板覆盖游戏，点击面板设置底部的 `OPEN COMPANION` 可将其放回上屏。

> [!TIP]
> 不确定某一行的功能？设置最后的 `HELP` 会直接在下屏打开本手册。

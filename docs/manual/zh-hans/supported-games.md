---
title: 支持的游戏
summary: 伴侣面板能读取哪些游戏、如何检查你的 ROM，以及遇到 PokeDaisy 不认识的改版或版本时会怎样。
section: help
order: 1
source_sha256: d2fb72db9d7ce9ad7b5f03ee151c38ef547c0983e1ae09cd6c99d48a6b9d6cc5
keywords: [随机化器, 随机化, universal randomizer, upr, upr zx, nds, nintendo ds, platinum, heartgold, soulsilver, black, unova, 第五世代, purered, pureblue, purergb, 兼容, 支持, 改版, 版本, sha1, sha-1, 校验, 不支持, 尽力匹配, 部分支持, 请求]
---

任何 GBA、Game Boy 或 DS 游戏都能在 PokeDaisy 中运行。“支持”指的是下屏的伴侣面板：要显示你的队伍、背包、地图和战斗，它必须准确知道你正在运行哪个游戏，以及该游戏把数据保存在哪里。它不认识的游戏仍可在上屏正常游玩；伴侣面板会显示一条提示，而不是你的队伍。

## 支持哪些游戏

**Game Boy Advance 原版游戏：**

- Pokémon FireRed、LeafGreen、Emerald、Ruby 和 Sapphire。
- 英语（美国／欧洲）发行版，以及西班牙语、德语、法语、意大利语和日语发行版，所有修订版本。
- 英语 FireRed（两个修订版）和 Emerald 在用 Universal Pokemon Randomizer ZX（4.6.1 版）处理过之后也算支持，任何设置、任何种子都行。游戏库称它们为 "Pokémon FireRed (Randomized)" 和 "Pokémon Emerald (Randomized)"。伴侣面板会从你的 ROM 读取随机化器改动了什么：每只宝可梦的属性、招式的威力和属性、属性相克表、训练家的队伍、野生宝可梦、进化、可学招式列表和招式学习器，以及散落的道具。[攻略](guide.md#randomized-games)会略过它无法知道的内容。另一款游戏的随机化副本，或用其他随机化器制作的副本，无法识别。
- 英语 FireRed 和 Emerald 即使来自稍作修改的合集也算支持：文件末尾的空白被删去或填入它自己的内容，或打过补丁以在烧录卡上运行（存档代码改变，使其无需原始闪存芯片也能存档，通常还会改写“内置电池电量耗尽”的提示）。对游戏本身的任何修改都会使它成为伴侣面板不认识的改版。

**Game Boy 和 Game Boy Color：**

- Pokémon Red 和 Blue：美国／欧洲发行版和德语发行版（Rote Edition 和 Blaue Edition），以游戏自己的风格绘制：它们在 Super Game Boy 上显示的颜色。德语副本显示自己的名称和图鉴文本。
- PureRed 和 PureBlue，即 Red 和 Blue 的 PureRGB 改版：2.7.6 版，以游戏自己的风格绘制（其默认 OG 设置的颜色），有自己的属性、招式、道具、地点和图鉴。原版 Red 或 Blue 的存档也可使用，但需先由游戏本身更新：选择 CONTINUE 并回答它的问题。
- Pokémon Yellow：美国／欧洲发行版以及德语、法语、意大利语和西班牙语发行版，以游戏自己的风格绘制。德语、法语、意大利语或西班牙语副本显示自己的名称和图鉴文本。道具描述仅在英语版中显示，因为这些游戏本身没有道具描述。
- Pokémon Brown，Koolboyman 以 Rijon 为舞台的 Red 改版：6.0.1 和 6.1.2 版，有自己的宝可梦（图鉴中共 252 只）、属性、招式、道具、地点、城镇地图和图鉴页面，以它在 Super Game Boy 上显示的颜色绘制。它还没有攻略。
- 打过 Gen II Graphics 补丁的 Pokémon Red 和 Yellow：Red 的 2.0 版和 Yellow 的 1.1 版，即游戏本身加上补丁的新图片，图鉴也会显示这些图片。
- Pokémon Yellow Legacy：1.0.10 版，以游戏自己的风格绘制，有自己的招式、训练家、野生宝可梦、队伍图标和城镇地图。用 `PATCH A ROM` 和你英语版 Yellow 及该发行版的补丁制作。开始新游戏：原版 Yellow 的存档在它里面无法正确载入。
- Pokémon Gold 和 Silver：美国／欧洲发行版和德语发行版（Goldene Edition 和 Silberne Edition），以游戏自己的风格绘制。德语副本显示自己的名称和图鉴文本。
- Pokémon Crystal：美国发行版、美国／欧洲修订版 1、澳大利亚发行版和德语发行版（Kristall），以游戏自己的风格绘制。德语副本显示自己的名称和图鉴文本。
- Pokémon Crystal Legacy：1.3.1 版，以游戏自己的风格绘制，有自己的招式、道具、训练家、野生宝可梦、彩色队伍图标和地图。用你的 Crystal（美国发行版或修订版 1）和该发行版对应的补丁，通过 `PATCH A ROM` 制作。原版 Crystal 的存档能启动，但背包会出错，所以请开始新游戏。
- Pokémon Crystal Clear，Crystal 的开放世界改版：2.5.11 和 2.6.0 版，各自的 Standard Colors 和 Color Filter 构建版，以游戏自己的风格绘制。
- Pokémon Prism，基于 Crystal 构建、拥有自己的地区：0.95 版 build 254（Hotfix 5），以游戏自己的风格绘制，有自己的图鉴。
- Polished Crystal：3.2.0 至 3.2.3 版，各自的普通版和 faithful 版（及其调试版），以游戏自己的风格绘制，有自己的图鉴。faithful 版保留原始属性和招式，伴侣面板也按此显示。

**Nintendo DS：**

- Pokémon Platinum：美国发行版（修订版 1），以及法语、西班牙语和德语发行版（修订版 0）。
- Pokémon HeartGold：美国、德语、法语、西班牙语、意大利语、日语和韩语发行版（修订版 0），以及欧洲销售的英语版（修订版 10）。
- Pokémon SoulSilver：美国、德语、法语、西班牙语、意大利语、日语和韩语发行版（修订版 0），以及欧洲销售的英语版（修订版 10）。
- Pokémon Black：美国／欧洲、法语、德语、西班牙语、意大利语、日语和韩语发行版。
- Pokémon White：美国／欧洲、法语、德语、西班牙语、意大利语、日语和韩语发行版。
- Pokémon Black 2：美国／欧洲、法语、德语、西班牙语、意大利语和韩语发行版，以及日语发行版（修订版 1）。
- Pokémon White 2：美国／欧洲、法语、德语、西班牙语、意大利语和韩语发行版，以及日语发行版（修订版 1）。

伴侣面板以你的卡带自己的语言显示每个游戏的宝可梦、招式、道具和地点，从卡带读取。
- Pokémon Origin HeartGold，改版：4.0.3 版及其英语补丁 1.0.0。
- Pokémon Heartfelt Gold，改版：1.0.15 版，及其 Zoomed In 补丁。
- Pokémon Sacred Gold 和 Storm Silver，改版：1.05 版（Sacred Gold 的 Classic 版也算）。
- Pokémon Renegade Platinum，改版：1.2.0 和 1.3.0 版，以及带附加补丁的 1.3.0（Classic、两种异色概率、Speed Up）。
- Pokémon Blaze Black 2 Redux 和 Volt White 2 Redux，改版：1.4.1 版，也包括它们的 Classic、EVless 和 Classic EVless 补丁。

伴侣面板读取它们的队伍、背包、地图、图鉴和攻略，图片、图鉴页面和地图从你的卡带读取。Platinum、Black、White、Black 2 和 White 2 的战斗显示在 `BATTLE` 标签中；HeartGold 和 SoulSilver 的还未显示。在 Black、White、Black 2 和 White 2 中，`MAP` 是游戏自己的城镇地图：你到过的城镇按游戏的方式标记，其他保持原样。`PARTY`、`BAG` 和 `DEX` 采用各游戏自己的配色：Black、White 及其续作深蓝网格上的切角格位，Black 和 White 的绿色图鉴网格，Black 2 和 White 2 的红色图鉴网格，Platinum 石板色条纹上的蓝色格位。Origin HeartGold 有自己的物种（每个地区的，以及它们的形态）、招式、妖精属性和战斗系统：伴侣面板读取它的队伍、背包、地图和图鉴（全部 1,025 只，有自己的能力、进化和招式），名称、属性和图片来自你的卡带，它的战斗显示在 `BATTLE` 标签中（`INFO` 和 `SUGGESTIONS`），并有用于其指令和招式的战斗按钮。它还没有攻略。Heartfelt Gold 像 HeartGold 一样游玩，有自己的物种（每个地区的）、招式、道具、妖精属性和从你的卡带读取的属性相克表：伴侣面板读取它的队伍、背包、地图和图鉴（全部 1,025 只，含页面、图片、进化和升级招式），以及它的战斗，战斗按钮会按下游戏自己的触屏。它的图鉴从一开始就打开全国列表，和游戏一样。它还没有攻略。Sacred Gold 和 Storm Silver 像 HeartGold 和 SoulSilver 一样游玩，物种的属性和招式从你的卡带读取；HeartGold 或 SoulSilver 的存档在它们中仍可使用。它们还没有攻略。Renegade Platinum 像 Platinum 一样游玩，自己的属性（包括妖精属性）、招式和属性相克表从你的卡带读取，因此 `BATTLE` 标签的建议和 `DEX` 会跟随改版的改动；它也没有攻略。Blaze Black 2 Redux 和 Volt White 2 Redux 像 Black 2 和 White 2 一样游玩，自己的属性（包括妖精属性）、招式、属性相克表和招式机从你的卡带读取，也还没有攻略。原版 Black 2 或 White 2 的存档在它们中仍可使用。[屏幕与设备](devices.md#ds-games)说明 DS 游戏如何使用你的屏幕。

**ROM 改版**，各自列出的版本：

| 改版 | 版本 |
| --- | --- |
| Pokémon Unbound | 2.1.1.1，及其法语和意大利语翻译版（意大利语版：补丁 v7） |
| Pokémon Radical Red | 4.1 |
| Pokémon Gaia | 3.2 |
| Pokémon Odyssey | 4.1.1 |
| Pokémon Heart and Soul | 2.0.6 |
| Pokémon Amethyst | 1.3.0 和 1.4.1 |
| Celia's Stupid Romhack | 1.1.4 |
| Pokémon Orange Islands | Beta 5.7，以及一个较早的测试版 |
| Pokémon Ultra Violet | 1.22 |
| Pokémon FireRed Rocket Edition | 唯一发布版 |
| Pokémon Ash Gray | 4.5.3，及其 Fork Bug Fix 1.0 构建版 |
| Pokémon Let's Go (both versions) | 其英语翻译版，以及每个版本的 Translation Only 构建版 |
| Pokémon Clover | 1.3.3 |
| Pokémon Elysium (Part A) | 2.5.0 |
| Pokémon Elysium (Part B) | 2.5.0 |
| Sword and Shield Ultimate Plus | 1.2.1.2，以及它的三个补丁 |
| Pokémon GS Chronicles | 2.7.6 |
| Pokémon Rhythm | 1.4.0 |
| Pokémon OAE (the "Oops All" Kanto hack) | 1.3.2 |
| Pokémon Ceruleum | 1.1.1 |
| Pokémon RecordKeepers | 1.2.1 |
| Pokémon Recharged Yellow | 1.8.0、1.9.0、1.9.4 和 1.9.7 |
| Pokémon Lazarus | 2.0 |
| Emerald Seaglass | 3.0 |
| Too Many Types 2 | 1.5.2 |
| Pokémon Glazed | 9.2.0 |
| Emerald Imperium | 1.3.1 |
| Pokémon Emerald Kaizo | 2.0 |
| Pokémon Emerald Legacy | 1.1.4 |
| Pokémon Quetzal | 英语和西班牙语 Alpha 9 v1、英语 Alpha 9 v0、西班牙语 Alpha 9 v0、英语和西班牙语 Alpha 0.8.4 |
| Moemon Quetzal | 英语和西班牙语 Alpha 0.8.4 Hotfix |
| Super Mariomon | 1.2.1 至 1.3、1.5.1 和 1.5.2 |
| Pokémon Recharged Emerald | 2.2.5 和 2.2.8，以及 Rebalanced 2.2.8 |
| Pokémon Modern Emerald | 3.6（属性遵循你开始游戏时选择的设置） |
| Pokémon Epsilon Emerald | 1.0.0（Emerald 的存档在它里面仍可使用） |
| Pokémon Elite Redux | 2.65.3b 和 2.65.4.1b |
| Pokémon Team Rocket Edition: Dragonsden Version | 1.5，以及 2026 版的西班牙语 3.0.9 和 3.1（其 START 菜单会显示版本） |
| Pokémon Wishes of Tomorrow | 1.2.6 |
| Pokémon Dreamstone Mysteries | 唯一发布版（游戏不显示版本） |
| Pokémon Monomyth | 1.0、1.1 和 1.2 |
| Emerald Rogue | 2.2.1-EX |
| Pokémon SoulGold | 1.1.4、1.2 的三个构建版，以及 1.2.1 的两个构建版 |
| Pokémon R.O.W.E. | 2.1.9.1 Experimental |

并非每个游戏都已有所有标签。一些改版只有攻略的实时页面，少数没有攻略；许多改版的战斗面板尚未在每种战斗中检查。逐标签的完整表格见[兼容性页面](https://pokedaisy.com/compatibility/)及 [README](https://github.com/lidor30/pokedaisy#supported-games)。

## 应制作者要求移除的游戏

有些游戏不被 PokeDaisy 读取，因为制作它们的人提出了这样的要求。它们仍可作为普通游戏游玩：没有伴侣面板，没有 `EXPAND`，没有 HUD，也没有其他附加功能。伴侣面板不会显示你的队伍，而是说明原因，并链接到你可以向游戏制作者询问的地方。

| 游戏 | 原因 |
|---|---|
| Pokémon Ghost Grey | 它的开发者要求移除它。如果你想让它回来，请在 Ghost Grey 的 Discord 上向他们询问。 |

## 支持针对精确版本

PokeDaisy 通过 ROM 的 SHA-1 校验值（每个字节的指纹）识别游戏。因此“Radical Red”指 Radical Red 4.1，即该版本补丁生成的精确文件。改版较旧或较新的版本会改变内存中的位置，用错误的映射读取它会显示错误名称、错误图像或乱码。

版本之所以重要：

- 自行打补丁时，请确保在正确的基础 ROM 上使用了正确的补丁（大多数改版需要干净、未修改的美版 FireRed 或 Emerald）。[给 ROM 改版打补丁](library.md#patch-a-rom-hack)会自行找到正确的基础 ROM。
- 如果改版的版本比列表中列出的更新，在加入支持前可能无法识别。[尽力匹配](#best-effort-for-games-pokedaisy-doesnt-know)仍可能读取它。

## 游玩前检查 ROM

网站的 [ROM 检查工具](https://pokedaisy.com/compatibility/)会告诉你文件是否受支持。选择 ROM 后，它会在浏览器中直接运行与应用相同的检查。**ROM 永远不会离开你的设备**：不会上传任何内容。

在应用中，游戏库会把伴侣面板无法读取的游戏标记为 `NOT SUPPORTED`，只能部分读取的标记为 `PARTIALLY SUPPORTED`。游戏的 `INFO`（在游戏库中长按它）会告诉你更多。

## 未知游戏的尽力匹配

当你运行 PokeDaisy 不认识、但文件头表明其基于 FireRed、LeafGreen、Emerald、Ruby 或 Sapphire 的 ROM 时，伴侣面板不会放弃。游玩期间，它会自动尝试按各个已知游戏读取，并将它要显示的内容（物种、招式和道具名称、地图、你的队伍）与 ROM 对照。

后续取决于匹配程度：

- **明确匹配。** 受支持游戏的不同构建版随后可得到完整支持。与受支持游戏共享内存布局的改版可获得队伍、背包、地图和战斗。未通过检查的内容（图鉴、攻略、道具描述、图像）会关闭，宁可不显示图像，也不显示错误图像。游戏库将其标记为 `PARTIALLY SUPPORTED`。
- **获得队伍前已有可能的匹配。** 伴侣面板先采用最佳猜测，能读取宝可梦后再确认。
- **没有明显结果。** 伴侣面板会询问你（见下文）。

匹配结果会针对该 ROM 保存。要撤销它，在游戏库长按游戏，打开 `INFO` 并点击 `FORGET MATCH`。

### 保留了 FireRed 或 Emerald 自己代码的改版

许多改版是直接用地图编辑器或补丁工具修改英语 FireRed 或 Emerald 制作的，没有动游戏自己的代码。PokeDaisy 会在启动时把这类 ROM 的代码与原版游戏对照。如果它仍包含下面这些功能所需的内容，即使 PokeDaisy 不知道它的名字，改版也能获得这些功能：

- [EXPAND](screen.md#expand-more-of-the-map) 以及读取主世界的场景功能（TEXT 和其他场景速度、AUTO-RUN、RUN INDOORS）。如果改版移动了站在更远处人物的表格，这些人物就不会被绘制到屏幕边缘之外。
- 快捷战斗点击（点击 `FIGHT`、`BAG`、`RUN` 或某个招式会直接进入），以及[战斗中的更换](battle.md#switching-during-a-battle)，前提是尽力匹配已将该游戏读取为 FireRed 或 Emerald。

从源代码重建游戏的改版无法通过这项检查，对它也不会有任何改变。

## 这是哪款游戏？

当不止一个游戏可能匹配，或没有一个明显匹配时，伴侣面板会用 **WHICH GAME IS THIS?** 取代你的队伍显示。可能的选项排在前面，标记为 `LIKELY`。请选择你的 ROM 是哪款游戏的版本，或改版所基于的原版游戏。

- 如果不确定，请继续游玩：队伍中有宝可梦后，PokeDaisy 会自行再次检查。
- `NONE OF THESE` 告诉它 ROM 不属于这些游戏。伴侣面板随后会显示它的 `NOT SUPPORTED` 页面。
- 选择后，PokeDaisy 在能读取你的队伍时会检查该选择。如果不匹配，`WRONG GAME?` 提示允许你 `PICK AGAIN` 或 `KEEP`。

你可以随时重新打开选择器：

- 在伴侣面板上：`SETTINGS` > `PLAYS AS`（位于顶部 `GAME` 分组，仅对以此方式读取的 ROM 显示）。
- 在游戏库中：长按游戏，打开 `INFO` 并点击 `PICK A GAME`。
- 从匹配提示中：`WRONG GAME?`。

## 不支持与请求支持

当伴侣面板完全无法读取游戏时，除 `SETTINGS` 外的每个标签都会显示 `NOT SUPPORTED` 页面。游戏本身仍在上屏正常运行；你失去的是伴侣面板，而不是游戏。

希望获得支持？点击该页面或游戏库中游戏 `INFO` 里的 `ASK FOR SUPPORT`。它会打开[反馈页面](https://pokedaisy.com/feedback/)的游戏请求表单，并预填文件名、游戏代码、大小和 SHA-1，便于找到正确版本。无需 GitHub 账号，也绝不会发送 ROM 本身。

每个请求都会发布到 GitHub 的 [Game requests](https://github.com/lidor30/pokedaisy/discussions/categories/game-requests)。为你想要的游戏投票；需求最高的游戏会帮助决定后续支持内容。

> [!TIP]
> 请求前请先用 [ROM 检查工具](https://pokedaisy.com/compatibility/)检查文件。如果受支持的改版只是版本不同，获取列表中的版本是最快的解决方法。

## 分享尽力匹配结果（可选）

尽力匹配找到 ROM 的匹配项后，提示可能会询问 **SHARE THIS MATCH?**。分享有助于未来版本正式支持该 ROM。这完全由你决定：只有点击 `SHARE` 才会发送，`NO THANKS` 不会发送任何内容。

提示列出了它将发送的每一个值，仅此而已：ROM 的 SHA-1、大小、游戏代码和修订版本，它按哪个游戏读取及匹配程度，以及应用版本。不含文件名、账号或设备详情。数据发送到 PokeDaisy 自己的数据库，任何人都无法通过应用或网站读回。如果离线，会在下次启动应用时发送。

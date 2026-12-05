---
title: 地图
summary: 游戏自己的地区地图上标出你的位置，你所在洞穴或建筑全楼层的地图，点击某个位置查看它的名称，以及从 PLACES 列表查找任何城镇或道路。
section: companion
order: 5
source_sha256: 045ae1b8544d062b1fc355688a2c885f5d1f7dba4946f3f2f0b09aea61aa8fa3
keywords: [城镇地图, 地区地图, 区域地图, 洞穴地图, 建筑地图, 楼层, 地下室, 楼上, 楼下, 室内, 位置, 我在哪里, 地点, 道路, 城市, 飞翔, 七岛, 岛屿, 查找, 自由飞行, 起飞, 降落, 风景, 飞行范围, 去过的地方, 去过哪里, 任何地方]
---

`MAP` 标签页就是游戏自己的城镇地图，始终打开。不用从背包里翻出地图，一眼就能看到“我在哪里”，两次点击就能查到“攻略提到的那个城镇在哪里”。

## 地图上的你

地图沿用游戏自己的绘制方式：显示地区自己的图片、游戏中对应位置上的角色头像，以及围绕你所在地点闪动的游戏光标。地点名称显示在游戏自己的标签中：FireRed 及相关游戏在左上方显示深色条，Emerald 及相关游戏在右下方显示带边框的窗口。FireRed 风格的游戏还会在该位置有洞穴或其他地点时，用第二条标签显示其名称。

在室内和地下时，头像会像游戏中一样停留在你上次所在的室外位置。在有此功能的游戏里，洞穴或建筑会改用各自的地图：见下文。

![地图标签页：岛屿地图上，玩家头像位于 DAISY TOWN，城镇名称显示在左上方的条带中，右上角是 PLACES](shots/companion-map.png "地图标签页")

光标会像游戏中一样在两种大小之间闪动。想让它保持静止，可在 `SETTINGS` 的 `TWEAKS` 中关闭 `MAP CURSOR BLINK`。

## 洞穴与建筑：AREA 地图

在 GBA 游戏（FireRed、LeafGreen、Emerald、Ruby、Sapphire 的所有语言版本，以及大多数改版）中，走进大型洞穴或建筑时，`MAP` 标签页会切换到该地点自己的地图：显示你所在楼层的全貌，由游戏本身绘制，你的头像就在你站的位置。地点名称和楼层显示在顶部条栏中。只要某个地点有一层至少两屏宽或两屏高，或总面积超过三屏，它就算“大”：洞穴、秘密基地、塔、船和机关道馆。

- 地图下方有一排按钮，每层一个。你所在的楼层按钮上有一枚图钉。点击另一层可查看该层，点 `ME` 回到自己所在层。你走楼梯时，地图会跟着你。楼层很多时，可滑动这一排查看其余楼层。
- 楼层按游戏自己的叫法命名（`B1F`、`1F`、`5F`，屋顶为 `RF`）。游戏没有命名时，按游戏自己的顺序编号。有些洞穴同一层有多个部分：显示为 `3F`、`3F-2` 等。
- 放大镜会以游戏自己的比例显示你周围的地图。拖动可四处查看，再点放大镜可查看整层。
- `REGION MAP` 带你前往地区地图，那边的 `AREA MAP` 再带你回来。你的选择会保持，直到你离开去别处；下一个洞穴或建筑会重新使用它自己的地图。

HUD 的小地图遵循同一选择：在大型洞穴或建筑中，它显示你周围的楼层，缩小到大约三屏范围，并在地点名称旁显示楼层名称。点它可查看整层。

宝可梦中心、商店、房屋、百货商店和小型道馆仍使用地区地图，无论有多少层。大型地点内的小房间也一样，比如船上的客舱或电梯：从那里在地区地图上点 `AREA MAP` 仍会打开该地点的地图。Game Boy 和 DS 游戏，以及少数改版，目前所有地方都使用地区地图。

## 点击位置查看名称

点击地图上任意位置，可将光标移到那里并查看它是什么。标签显示地点名称，光标框住整个地点，因此点击一条较长道路的一端时，整条道路都会高亮。点击海面或空白陆地不会显示名称。

光标不在你身上时，会出现 `ME` 按钮，在 Linux 或 3DS 上选中空白格后也一样。点它，或点角色头像，可把光标移回你所在的位置。

## PLACES：查找任何城镇或道路

点击 `PLACES`，可查看游戏地图上的每个地点：

- 顶部的 `YOUR LOCATION` 带你回到自己所在的位置。
- `TOWNS & CITIES`，按游戏列出的顺序。
- `ROUTES`，按编号。
- `OTHER PLACES`（洞穴、森林、塔之类），按字母顺序。

选择一项后，地图会显示该处，光标落在上面。当[攻略](guide.md)或游戏人物提到你还没去过的地方时，这是回答“那在哪里？”最快的方法。

## 多张地图

有些游戏有多张地图。例如 FireRed 和 LeafGreen 中，七岛就在各自的地图上。这些游戏会在 `PLACES` 旁边显示一个地区按钮，按钮以下一张地图命名（`SEVII 1-3`、`SEVII 4-5`、`SEVII 6-7`，然后回到 `KANTO`）；Gold、Silver、Crystal、Crystal Legacy 和 Crystal Clear 的是 `JOHTO` 和 `KANTO`；Prism 有六张：`NALJO`、`RIJON`、`JOHTO`、`KANTO`、`SEVII` 和 `TUNOD`；Polished Crystal 有 `JOHTO`、`KANTO` 和 `ISLANDS`（橘子群岛）；其他游戏的地图则以编号区分。点击按钮可依次切换。当你所在的地图与当前显示的不是同一张时，`ME` 会带你回家。

Crystal Clear 允许你自定义角色，Prism 可从六名角色中选择，因此地图不会绘制你：光标和地点名称仍会显示你的位置。Polished Crystal 会按你开始时选择的外观绘制你，和它自己的地图一样。

在 `PLACES` 列表中，不在第一张地图上的地点会标明它们在哪张地图上。

## 飞往城镇

队伍中有宝可梦学会城镇间移动的招式时，`PLACES` 下方会出现一个蓝色的招式按钮。点击后可查看当前能飞往的城镇，选择一处，游戏会用自己的动画带你前往，就像你从队伍菜单使用了招式一样。开启 [`NO HMS NEEDED`](controls.md#no-hms-needed) 后，有徽章就够了：即使没有宝可梦学会该招式，按钮也会显示，由你的第一只宝可梦带你飞。如果游戏自己的队伍菜单允许宝可梦在不学会招式的情况下飞翔（Unbound：一旦你能从队伍菜单飞往某处），按钮会跟随游戏，由它的菜单会选中的宝可梦带你飞。

游戏自己的规则仍然适用：你需要允许使用它的徽章，并且必须在室外行走，没有菜单或对话打开。如果缺少什么，按钮会说明原因，而不是带你飞。

此功能支持各语言版本的 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire，以及以下改版：Unbound、Radical Red、Ultra Violet、Let's Go、Gaia、Odyssey、Amethyst、Sword and Shield Ultimate Plus、Orange Islands、Glazed（第一个地区）、Emerald Legacy、Heart and Soul、SoulGold、Lazarus、Emerald Imperium、Emerald Seaglass、Too Many Types 2、R.O.W.E.、Super Mariomon（1.5.1 和 1.5.2）、Quetzal（Alpha 9，丰缘的城镇）、Epsilon Emerald（去过的道路也会出现在它的列表中，和游戏中一样）、Rocket Edition、Ash Gray 和 Emerald Kaizo（仅在地图上飞行，见下文）。Emerald Rogue 不允许任何宝可梦飞翔，因此没有按钮。

Game Boy 平台上支持各语言版本的 Red、Blue、Yellow，以及 Yellow Legacy、PureRed、PureBlue、Brown、Gold、Silver、Crystal 和 Crystal Legacy。列表就是游戏自己的地图会提供的：Red、Blue、Yellow、Yellow Legacy、PureRed 和 PureBlue 显示所有去过的城镇；Brown 按自己地图列出的顺序显示去过的地点；Gold、Silver、Crystal 和 Crystal Legacy 显示你所在地区去过的城镇（到达 Indigo Plateau 后也包括关都的）。

DS 平台上支持 Platinum、HeartGold、SoulSilver、Black、White、Black 2 和 White 2。Black、White 及其续作不要求徽章：只要有宝可梦学会该招式，你到过的每个城镇都会出现在列表中。

## 飞越地图

在 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald 的所有语言版本、Emerald Legacy，以及改版 Radical Red、Unbound、Glazed、Ultra Violet、Orange Islands、Let's Go、Odyssey、Gaia、Amethyst、Sword and Shield Ultimate Plus、GS Chronicles、Rocket Edition、Ash Gray、Emerald Kaizo、Emerald Imperium、Emerald Seaglass、Too Many Types 2、R.O.W.E.、Super Mariomon、Quetzal、Lazarus、Heart and Soul 和 SoulGold 中，第一个蓝色按钮下方还有第二个蓝色按钮：`TAKE OFF`。你的宝可梦的鸟会俯冲下来，你骑上去，就能用方向键飞到游戏世界的任何地方：越过树木、山脉、水面和建筑，从一条道路飞进下一个城镇。按住 `A` 会飞得更快。途中什么也不会发生：没有野生宝可梦，没有训练家发现你，也没有门把你拉进去。

想骑点别的？`SETTINGS` 的 `MAKEOVER` 中的 `FLY ON` 可以把鸟换成热气球、直升机、飞艇或小飞机，你坐在里面。见 [FLY ON](companion.md#fly-on)。

你的影子会跟随下方地面，云朵在你和地面之间飘过（比地面移动得快，因为它们离你更近），鸟还会朝你的飞行方向倾斜：向北飞时抬头，向南飞时低头，斜着飞时略微倾斜。斜向飞行的速度和直线飞行差不多。当 `ASPECT` 设为 `EXPAND` 时，斜向飞行会平滑滑行，而不是一格一格地移动。

按 `B`（或再次点击现在显示 `LAND` 的按钮）降落。鸟会找到附近可以行走的地点，飞过去并降落；如果附近没有地面，你会听到一声蜂鸣并继续飞行，所以请朝陆地飞再试一次。你无法飞过游戏世界的边缘：鸟只会掉头。

在宝可梦会跟在你身后的游戏中，起飞时它会回到精灵球里，和游戏自己的飞行一样；降落后你迈出第一步时，它会再次出来。

它需要游戏自己的飞行所需的条件：徽章、队伍中有一只学会该招式的宝可梦（开启 [`NO HMS NEEDED`](controls.md#no-hms-needed) 时任何宝可梦都行），并且要在室外步行（不是冲浪）。骑自行车时，你会先下车再起飞。它也是[快捷菜单](controls.md#the-quick-menu)中的一项，以及一个可在 `HOTKEYS` 中绑定按键的快捷键 `FREE FLIGHT`。在空中制作的即时存档会让你回到空中。

## 可以飞到哪里

`FLIGHT AREA`（在 `SETTINGS` 的 `GAMEPLAY` 下）会让飞行无法跳过剧情。默认的 `VISITED` 下，你只能飞过已经去过的地方。在没去过的地方边缘，鸟会掉头，并有一条提示说你还没去过那里。这样你就无法飞过守卫、挡住道路的沉睡巨物，或你还没穿过的洞穴。

PokeDaisy 会为每个存档保留一份去过地点的列表，并随着你行走自行增长。第一次遇到某个存档时，它会根据存档已经显示的内容填充列表：

- 每个你能飞往的城镇，
- 两个这样的城镇之间的道路，因为你是穿过它们到达那里的，
- 你击败过训练家的每个地点，只要它紧邻列表中已有的地点。

因此，游戏后期的存档几乎立刻就能飞往所有地方。没有城镇也没有训练家的地点，或你跳过的地点，需要走进去一次才能飞过。这份列表是 PokeDaisy 自己的：你的存档不会改变。

在 `ANYWHERE` 下，你可以飞到游戏世界能到的任何地方。如果你登录了 RetroAchievements，第一次以这种方式起飞时成就系统会暂停，因为提前飞行可能过早到达某个成就集的地点。切回 `VISITED` 后它们会恢复。

[风景路线](#the-scenic-way)遵循同样的规则：无法越过已去过的地方到达的城镇，会改用游戏自己的飞行。

## 风景路线

在有此功能的游戏中，飞往城镇不会切到游戏动画：你在原地起飞，飞越真实地图前往那里，途中跨入每个地点时显示地名，最后降落在该城镇的宝可梦中心前。`ASPECT` 设为 `EXPAND` 时，飞行中视角会拉远，让你看到更多掠过的土地，行程也会以双倍速度进行。

第一次这样飞行后，会有一张卡片询问是否保留。`KEEP IT`（或让卡片一直留到它消失）会保留；`USE CLASSIC` 会回到游戏自己的动画。你随时可以用 `FLY STYLE`（在 `SETTINGS` 的 `GAMEPLAY` 下）更改：`SCENIC` 飞越地图，`CLASSIC` 是游戏自己的方式。

在 Emerald Kaizo 中，无论 `FLY STYLE` 怎么设置，`FLY` 始终飞越地图（那里不提供游戏自己的飞行动画）；无法用这种方式到达的城镇会说明原因。

无法从你所在位置越过陆地和海洋到达的城镇（门房后面的城镇、只能潜水到达的城镇，或另一个岛群）会改用游戏自己的飞行。`SCENIC` 在拥有 `TAKE OFF` 的游戏中有效；其他游戏始终使用经典方式。

## 哪些游戏显示地图图片

PokeDaisy 不附带任何游戏美术。地图图片会在你第一次游玩某个游戏时，从你自己的 ROM 重建一次，之后保留。所以第一次时，地图可能需要一点时间才会出现。

- **FireRed、LeafGreen、Emerald、Ruby 和 Sapphire** 使用各自地区自己的地图。
- **许多改版**把自己的地区绘制进了 ROM，因此也能显示：Unbound、Radical Red、Gaia、Odyssey 等 FireRed 系改版，以及 Lazarus、SoulGold、Heart and Soul、Glazed、Quetzal 和 Wishes of Tomorrow 等改版。Monomyth 显示它的 PokeNav 中的地图。Quetzal Alpha 0.8.4（以及 Moemon Quetzal）只有丰缘，显示丰缘地图。
- **保留了原版地图的改版**使用 FireRed 或 Emerald 的地图。

Quetzal 显示你所在地区的地图：丰缘、城都、关都或七岛。它的地区按钮会在这些地图之间切换。

当某个游戏（或你所在的区域）没有图片时，标签页会改用文字显示地点名称和你的位置。

> [!NOTE]
> 少数改版复用了原版游戏的地图美术，却没有自行存储。如果其中之一显示的是文字而不是地图，请先在 PokeDaisy 中运行一次原版 FireRed 或 Emerald：它生成的图片会被所有需要它的游戏共享。

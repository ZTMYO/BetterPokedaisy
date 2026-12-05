---
title: 背包
summary: 查看背包各口袋、道具图标和说明、收藏、招式学习器适用对象、教授招式学习器、可重复使用招式学习器、自动补充，以及从下屏使用道具。
section: companion
order: 4
source_sha256: 890f7062e2b810f4a23a6c42bc4cfe5132c168dd5707759387d18dbd99e9e4bb
keywords: [道具, 物品栏, 立方包, 口袋, 招式学习器, 秘传学习器, 教授, 重复使用, 说明, 排序, 使用道具, 树果, 重要物品, 星标, 收藏, 道具获得, 自动补充, 驱避, 喷雾, 电脑]
---

背包标签页按口袋显示你当前携带的所有物品。进入长洞穴前可以快速清点数量，也可以不翻找游戏菜单就阅读道具说明。

标签名会随游戏变化：大多数游戏显示 `BAG`；Red、Blue、Yellow、Yellow Legacy、PureRed、PureBlue 和 Brown 显示 `ITEM`；Gold、Silver、Crystal、Crystal Legacy、Crystal Clear 和 Prism 显示 `BAG`；Unbound 显示 `CUBE`；R.O.W.E. 显示 `INVENTORY`；Super Mariomon 显示 `POCKETS`。HUD 的背包使用同一名称，界面本身也依照各游戏的背包绘制。

对于已识别的 Unbound 2.1.1.1 新汉化版本，立方包会读取游戏中的道具名称。其他版本使用原有名称来源。

## 口袋和排序

口袋像文件夹标签一样排列在左侧。`ALL` 一次显示所有物品；其他标签对应游戏自己的口袋，包括道具、球、招式学习器和秘传学习器、树果、重要物品，以及改版增加的口袋。只有有物品的口袋才会显示标签。

每行显示道具名称和持有数量。招式学习器和秘传学习器在编号后显示教授的招式，与游戏中的学习器盒一样。Prism 和 Polished Crystal 的招式学习器不会用完，因此每个都显示数量 1。Polished Crystal 的药品口袋与普通道具一起显示；Dreamstone Mysteries 的药品和战斗道具口袋，以及 Monomyth 的药品和携带道具口袋也一样。Elite Redux 完全不记录数量，拥有的道具可以反复使用，因此行中只显示名称。

口袋下方的按钮用于更改排序。每次点击依次切换：游戏原有顺序、按名称、按类型或按数量从多到少。

![背包标签页：左侧是口袋标签，右侧是道具列表](shots/companion-bag.png "背包标签页")

## 道具获得

背包获得道具时，一张小的 `OBTAINED` 卡片会从游戏画面顶部滑入：显示道具图标和名称，获得多个时还会显示 `×N`。任何会增加背包内容的情况都会显示，例如拾取、购买，或从宝可梦或电脑取回道具。使用或出售道具不会显示，读取即时存档也不会。卡片会停留几秒，然后自动淡出。可在 `SETTINGS`（伴侣面板分组）中用 `ITEM POPUPS` 关闭。

## 道具详情

点击道具可在屏幕底部打开说明和图标。点击其他道具可切换，点击同一道具可关闭。

![背包中选中一项道具，底部的框显示其图标和说明](shots/companion-bag-item.png "道具说明")

说明使用你 ROM 中游戏自己的文字和语言，因此改版修改过的道具会显示其正确的说明。简体中文下尚未核验的道具说明保留原文并标记 `未译`；使用或给予道具后的应用提示不加此标记。长说明可在详情栏中滚动，右侧细条显示阅读位置。如果这里没有文字，表示无法在该 ROM 中找到游戏说明。在 Gold、Silver、Crystal、Crystal Legacy、Crystal Clear、Prism 和 Polished Crystal 中，招式学习器会像游戏自己的学习器口袋一样，显示所教授招式的说明。

## 收藏

有些道具你会经常用到：最好的回复道具、最常投出的球。给它们加星，就能随时取用。

打开道具说明，点击说明栏中的星形按钮（有 `USE` 按钮时位于其旁）。道具名称前会出现金星，并在背包默认顺序中移到最前。收藏道具之间仍保持背包原有顺序；无论选择哪种排序，星标都会显示。

背包中至少有一个收藏道具时，`ALL` 下方会出现 `FAVORITES` 标签，只列出收藏的物品。再次点击星形按钮可取消收藏；取消最后一个后，标签消失并返回 `ALL`。

收藏按游戏分别保存：给一个 ROM 中的道具加星不会影响其他游戏。

## 招式学习器：谁可以学习

选择招式学习器或秘传学习器后，说明框还会显示全队头像，并标注每只宝可梦的状态：

- `ABLE`：可以学习该招式。
- `NOT ABLE`：不能学习。
- `LEARNED`：已经掌握。
- `BEST`：在能够学习的成员中最适合该招式。

头像下方会显示最适合的成员；如果它的招式已满，还会显示建议遗忘的招式。判断依据与宝可梦详情中的 `LEARN` 页面相同，见[队伍与详细信息](party.md)。

`BEST` 和遗忘建议受 `SETTINGS` 中的 `BATTLE HINTS` 控制。关闭提示后仍可看到谁 `ABLE`，但不显示推荐。

> [!NOTE]
> 招式学习器的队伍状态行目前适用于原版 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald。

## 教授招式学习器或秘传学习器

在 FireRed、LeafGreen 和 Emerald，以及 Ruby 和 Sapphire（英文版）中，对招式学习器或秘传学习器点击 `USE` 会打开游戏自己的对应界面，就像你在游戏背包中选择了它：画面淡出，游戏询问“要教哪只宝可梦？”，每只宝可梦标记为 `ABLE` 或 `NOT ABLE`。接下来的流程完全由游戏处理：遗忘招式腾出位置、学会时的音乐，以及招式学习器离开背包（除非开启了 `REUSABLE TMS`）。完成后你会回到刚才所在的场景。双屏时，伴侣面板会保持显示，并提示你在游戏画面上选择宝可梦；单屏时，伴侣面板窗口会让开。

和其他道具一样，只有在你四处行走、没有打开菜单、对话或战斗时才有效。

> [!NOTE]
> 此功能适用于 FireRed、LeafGreen 和 Emerald 的所有 PokeDaisy 支持语言，也适用于基于它们代码的改版：Unbound、Radical Red、Gaia、Odyssey、Orange Islands、Ultra Violet、FireRed Rocket Edition、Ash Gray、Let's Go、Sword and Shield Ultimate Plus、GS Chronicles、Glazed、Emerald Kaizo、Emerald Legacy、Recharged Emerald 和随机化游戏。每个改版保留自己的招式学习器规则（有些永远不会消耗招式学习器）。Ruby 和 Sapphire 在结束后会把你带回它们自己的背包，因此在那里以及其他游戏中，请从游戏自己的背包教授招式。

## 可重复使用招式学习器

通常，招式学习器教授一次招式后就会消耗，因此使用稀有的招式学习器前要三思。在伴侣面板的 `SETTINGS` 的 `GAMEPLAY` 分组中开启 `REUSABLE TMS` 后，招式学习器教授招式后会像秘传学习器一样留在背包中。该选项默认 `OFF`。

其他规则仍与游戏相同，包括哪些宝可梦可以学习、需要遗忘招式腾出位置，以及在商店出售。更改立即生效，无需重启；关闭后招式学习器恢复为一次性使用。

> [!NOTE]
> `REUSABLE TMS` 适用于 PokeDaisy 支持的所有语言和发行版本的 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire，也适用于 Emerald Kaizo、Emerald Legacy、Orange Islands、FireRed Rocket Edition、Ultra Violet 和 Celia's Stupid Romhack。在 Game Boy 上，它适用于 Red、Blue、Yellow、Gold、Silver 和 Crystal、Brown、Yellow Legacy、Crystal Clear 和 Crystal Legacy。在 DS 上，它适用于所有语言的 HeartGold、SoulSilver 和 Platinum（使用 `MELONDS` DS 核心）；Black、White 及其续作和 Origin HeartGold 原本就保留招式学习器，因此在那里显示为灰色的 `ON`。在 Radical Red、Unbound 和 SoulGold 中，招式学习器用后本来就会保留，因此该设置显示为灰色的 `ON`。Prism 和 Polished Crystal 也会保留招式学习器，Elite Redux 则完全不记录数量。其他游戏显示 `N/A`。

## 自动补充

在伴侣面板的 `SETTINGS` 的 `GAMEPLAY` 分组中开启 `AUTO REFILL` 后，用来驱赶野生宝可梦的道具就不会在洞穴中途用完。当正在生效的那个只剩最后几步时，背包中另一个同类道具会接上，其步数会加到剩余步数中，因此游戏绝不会停下来提示效果消失。游戏画面上会有一条简短提示说明这一点。如果该类道具用完，则使用你仍然拥有的最小一种。当一种都没有时，效果会像平常一样消失。该选项默认 `OFF`。

它只在你四处行走时发生：不会在战斗、菜单或对话中发生。开启时仍在生效的道具，在步数变少后也会以同样的方式补充。

> [!NOTE]
> `AUTO REFILL` 适用于伴侣面板可以从背包中使用这些道具的游戏（见[从伴侣面板使用道具](#using-an-item-from-the-companion)下的说明），包括 SoulGold，也适用于 Platinum、HeartGold、SoulSilver、Black、White、Black 2 和 White 2。其他游戏显示 `N/A`。

## 从伴侣面板使用道具

在许多游戏中，无需打开游戏自己的背包即可使用道具或交给宝可梦携带。可以操作的行带有小球标记，列表下方也会提示。打开道具说明后，说明栏会显示可用按钮：

- 对驱赶野生宝可梦的道具点击 `USE`，会像在游戏背包中选择它一样立即使用：背包数量减少一个，游戏照常按步数计时。如果上一次使用的效果仍在，会显示提示且不会消耗道具。
- 对回复道具、状态治疗道具、营养补剂或恢复 PP 的道具点击 `USE`，会要求选择宝可梦；部分恢复 PP 的道具还要求选择招式。无法受益的对象会变暗，与游戏判断“没有效果”一致。
- `GIVE` 将道具交给宝可梦携带。如果它已经携带其他道具，原道具会放回背包。

要取回携带道具，请在队伍标签页打开该宝可梦的详情并点击 `TAKE`，见[队伍与详细信息](party.md)。

只有在场景中行走时才能操作。如果打开了菜单、对话或战斗，应用会提示先关闭游戏菜单。需要游戏自身界面的道具，例如提升等级或使宝可梦进化的道具，以及信件，不在此处提供。

> [!NOTE]
> 此功能适用于 PokeDaisy 支持的各语言版本的 FireRed、LeafGreen、Ruby、Sapphire 和 Emerald，但日文版 Ruby、Sapphire 和 Emerald 除外；也适用于 Unbound、Radical Red、Gaia、Odyssey、Amethyst、Orange Islands、Ultra Violet、FireRed Rocket Edition、Ash Gray、Let's Go、Sword and Shield Ultimate Plus、GS Chronicles、Glazed、Emerald Kaizo 和 Recharged Emerald。SoulGold 可对驱赶野生宝可梦的道具使用 `USE`。其他游戏请照常在游戏中使用道具，背包标签页会自动更新。

## 随时打开电脑

在 FireRed、LeafGreen、Emerald、Ruby 和 Sapphire 中，背包标签页的排序按钮上方有一个 `PC` 按钮（小箭头表示它打开的是游戏自身界面，而不是伴侣面板页面）。点击后会在你站立的位置打开游戏自己的电脑，菜单与宝可梦中心的电脑相同：宝可梦存储系统、存放道具和邮件的个人电脑，以及随着解锁出现的游戏其他电脑。宝可梦存储系统可以取出、存放宝可梦，并在盒子之间移动它们（在 Ruby 和 Sapphire 以外还可以移动它们的道具）。按游戏原有方式退出后，你会回到场景。

此功能支持所有语言。保留了这些游戏代码的大多数改版只打开宝可梦存储系统，没有道具存储：Glazed、Emerald Kaizo、Emerald Legacy、Gaia、Odyssey、Orange Islands、Ultra Violet、Let's Go 和 CFRU 系改版（Unbound、Radical Red、Amethyst、Sword and Shield Ultimate Plus）。Heart and Soul、SoulGold、Lazarus、Emerald Imperium、Emerald Seaglass、R.O.W.E.、Super Mariomon（1.5.1 和 1.5.2）、Quetzal（Alpha 9）、Monomyth 和 Epsilon Emerald 也有 `PC` 按钮，但暂时还没有背包中的 `USE`、`GIVE` 和 `TAKE`（SoulGold 的驱避喷雾 `USE` 除外）。Game Boy 上的 Red、Blue、Yellow（各语言版本）、PureRed、PureBlue、Brown、Gold、Silver 和 Crystal 也支持；那里的电脑是宝可梦中心的完整电脑，包括存放道具的电脑等其他选项。

在 DS 上，它适用于 Platinum、HeartGold、SoulSilver、Black、White、Black 2 和 White 2，打开的同样是宝可梦中心的完整电脑。

与 `USE` 一样，只有在场景中行走时才能打开；如果菜单、对话或战斗正在进行，应用会提示原因。

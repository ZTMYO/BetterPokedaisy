---
title: RetroAchievements 成就
summary: 游玩时获得 RetroAchievements 成就，在伴侣面板上查看成就集和排行榜，并了解仅支持休闲模式的原因。
section: companion
order: 9
source_sha256: f54259c840a45fb187f16a57a421dede7cef7ed60ec52b4d61e85c16d4a6a8b3
keywords: [cheevos, ra, 成就, 奖杯, 登录, 账户, 积分, 硬核, 休闲, 排行榜, 异色概率]
---

[RetroAchievements](https://retroachievements.org) 是为旧游戏添加成就的免费社区网站，例如“未使用回复道具击败第一个道馆”或“捕获这条道路上的所有宝可梦”。PokeDaisy 内置此功能。登录一次后，成就会在游玩中解锁、在伴侣面板上弹出，并计入网站账户，与 RetroArch 中类似。

此功能可选，只有登录后才会运行成就。

## 登录

你需要在 [retroachievements.org](https://retroachievements.org) 注册免费账户，然后：

1. 在游戏库中打开设置（上屏的）。
2. 在 `ONLINE` 分组中点击 `RetroAchievements`，该项标记为 `BETA`。
3. 输入用户名和密码，点击 `SIGN IN`。

登录后，页面显示你的名字和积分；点击 `SIGN OUT` 可退出。应用不会保存密码：密码只发送给 RetroAchievements 一次，应用只保留网站返回的登录令牌。

登录在上屏进行，因为输入需要键盘，而下屏不适合显示键盘。

![上屏 RetroAchievements 设置页面：用户名和密码输入框以及 SIGN IN 按钮](shots/settings-retroachievements.png "上屏的 RetroAchievements 设置")

## 哪些游戏有成就

RetroAchievements 根据 ROM 的精确内容识别游戏，因此只有网站认识的 ROM 才有成就。原版游戏（FireRed、Emerald 等）有成就集，一些热门改版例如 Unbound 也有。经过补丁或重新构建的 ROM 通常没有成就，即使它基于有成就的游戏。

此功能适用于任何游戏，不局限于伴侣面板支持的游戏，也支持 Game Boy 和 DS 游戏。DS 游戏无论 ROM 是散装文件还是放在压缩包中，成就都相同。

游玩前可在游戏库中长按游戏并打开 `INFO`。其中的 RetroAchievements 部分会说明该 ROM 是否有成就集；登录后还会显示已解锁数量。详见[游戏库](library.md)。

## 仅支持休闲模式

RetroAchievements 有两种模式：**硬核模式**获得硬核积分并计入网站排名，但禁止即时存档、倒退、金手指、慢动作和代替玩家操作游戏的功能；**休闲模式**允许这些功能。

PokeDaisy 使用休闲模式，原因有二：

- RetroAchievements 只接受经过检查和批准的模拟器提交硬核成就，新应用的审核需要时间。在此之前，网站也会把来自 PokeDaisy 的硬核解锁按休闲解锁计算。
- 硬核模式需要关闭 PokeDaisy 的核心功能，包括读取即时存档（也包括重新打开游戏后接续上次位置）、倒退，以及代替玩家按游戏按键的伴侣面板战斗按钮。

休闲成就和积分有效，并会显示在你的个人资料中；它们与硬核成就分开列出。

## 成就标签页

伴侣面板有一个显示游戏完整成就集的标签页。它的标签文字是 `CHEEVOS`（完整单词放不下）。它默认不在标签栏中：点击齿轮左侧的 `MORE` 再点击 `CHEEVOS`，或在 `SETTINGS` > `TAB BAR` 中将它加入标签栏，见[伴侣面板](companion.md)。

![成就标签页：游戏成就按分组显示，每项包含徽章、标题、说明和积分](shots/companion-achievements.png "成就标签页")

标题显示已解锁数量，以及你所得积分占总积分的多少。列表按 RetroAchievements 的方式分组，例如最近解锁和接近完成的成就会排在前面。每项显示徽章（未解锁时为灰色）、完成条件和积分。需要累计数量的成就（例如捕获 10 只、赢得 5 场战斗）会显示进度条。

点击漏斗按钮可筛选 `SHOW ALL`、`LOCKED ONLY` 或 `UNLOCKED ONLY`。

如果标签页显示 `NO ACHIEVEMENTS FOR THIS ROM`，表示 RetroAchievements 不认识这个具体文件。页面会显示 ROM 的哈希值，可在网站上查询。

如果显示 `NO ACHIEVEMENTS YET`，表示 RetroAchievements 认识这个游戏，但到目前为止还没有人为它制作成就。

## 弹窗

成就消息会弹出在伴侣面板顶部，覆盖你当前所在的标签页：

- `ACHIEVEMENT UNLOCKED`，显示徽章和积分，并播放游戏中的升级音效。
- 成就集全部解锁时显示 `GAME COMPLETE`。
- 游戏开始时显示当前已解锁数量。
- 在累计型成就上超过以往进度时显示 `PROGRESS`（数量下降后再回到原值不算新进度）。
- 排行榜挑战开始或结束时显示 `LEADERBOARD`。
- 无法连接网站时显示连接通知。

![队伍标签页上方出现 ACHIEVEMENT UNLOCKED 弹窗](shots/companion-achievement-popup.png "弹窗可显示在任意标签页上方")

点击解锁或进度弹窗，会打开成就标签页并直接定位到该成就（高亮显示）。按 `BACK` 可回到你之前所在的标签页。

当伴侣面板不在屏幕上时（例如 DS 游戏的触摸屏占据了它的位置，或在单屏掌机上关闭了伴侣面板），弹窗会显示在游戏画面顶部，点击那里只会关闭弹窗。

### 关闭弹窗

上屏设置 > RetroAchievements 页面有一个 `NOTIFICATIONS` 分组，伴侣面板的 `SETTINGS` 在 COMPANION 分组中也有相同的两个开关，因此你可以在游戏中更改它们：

- `ACHIEVEMENT POPUPS`（默认 `ON`）会关闭游戏内和伴侣面板上的所有弹窗，并静音解锁音效。成就仍会解锁并计入你的账户，CHEEVOS 标签页仍会列出它们。
- `PROGRESS POPUPS`（默认 `ON`）只关闭进度通知（`PROGRESS`），解锁和其他通知仍会显示。在 `ACHIEVEMENT POPUPS` 关闭时，它显示为灰色。

## 排行榜与挑战

部分成就集有排行榜，例如最快时间或最高分。游戏包含排行榜时，成就标签页会出现 `LEADERBOARDS` 按钮。点击某个榜单可查看前十名和你自己附近的玩家，你的行会高亮。

当排行榜尝试进行时，其当前数值（计时或计数）显示在伴侣面板右下角。有些成就是必须在不违反规则的情况下完成的挑战；挑战进行时，其徽章也会显示在该角落，让你知道它仍在进行。伴侣面板不在屏幕上时，它们会显示在游戏画面右下角。不想看到它们？在 SETTINGS（COMPANION 分组）中关闭 `CHALLENGE ICONS`。

## 即时存档与成就进度

每个即时存档都会保存当时的成就进度。读取即时存档后，进度会回到创建该存档时的状态，使累计型成就与游戏保持一致。即时存档说明见[存档](saves.md)。

## 金手指会暂停成就

只要加载了任意金手指，成就就会暂停：无法解锁，成就标签页显示 `PAUSED: CHEATS ON`。开启或关闭金手指时会有弹窗。关闭所有金手指后，成就继续运行。详见[金手指](cheats.md)。

提高 `SHINY ODDS` 也会以同样方式暂停成就；在恢复为 `NORMAL` 之前，标签页显示 `PAUSED: SHINY ODDS`。详见[异色概率](controls.md#shiny-odds)。`EXP SHARE` 开启时也会如此（显示 `PAUSED: EXP SHARE`）：详见 [EXP SHARE](controls.md#exp-share)。

## 无法连接网站时

如果游戏开始时处于离线状态，登录状态会保留。通知会说明成就暂时关闭，让你知道在网站恢复前不会解锁任何成就。应用会自动重试（间隔逐渐增加，最长每几分钟一次），并在连接成功后重新开启成就；伴侣面板的标签页会提示无法连接 RetroAchievements。点击标签页或设置中的 `TRY AGAIN` 可立即尝试。

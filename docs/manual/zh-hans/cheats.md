---
title: 金手指
summary: 为 GBA 游戏添加 GameShark、Action Replay 和 CodeBreaker 代码，或为 DS 游戏添加 Action Replay 代码，并在游玩时开启或关闭。
section: player
order: 5
source_sha256: e2d25b83536e62e266dfda22f5d558b7ad009bfd689ea28539766d261e3f98ea
keywords: [金手指, 游戏代码, gameshark, action replay, codebreaker, cht, ar, gs, 金钱, 异色, 穿墙]
---

金手指代码可以跳过重复操作、尝试游戏通常不允许的事情，或绕过改版中的错误。PokeDaisy 支持经典 GBA 金手指设备：**GameShark**、**Action Replay** 和 **CodeBreaker**，以及用于 DS 游戏的 **Action Replay** 代码。Game Boy 游戏不支持金手指。

金手指默认关闭。代码在上屏添加（键盘在那里），游戏运行时可以从任一屏幕实时开启或关闭。

## 开启金手指

总开关是 `CHEATS`，默认 `OFF`。关闭时，即使你勾选了某些代码，也不会有任何代码发送到游戏。

有两个入口：

- **上屏：** 设置 > `CHEATS`，位于 `LIBRARY` 分组。
- **伴侣面板：** `SETTINGS` > `CHEATS`，位于 `GAMEPLAY` 分组。该行显示 `OFF`，或当前游戏已开启的代码数量（例如 `2 ON`）。

## 添加代码

1. 在上屏打开设置 > `CHEATS`，或在游戏库中长按游戏并从菜单选择 `CHEATS`。
2. 确认 `GAME` 一行显示正确的游戏。初始为上次游玩的游戏；点击它可从游戏库选择其他游戏。
3. 点击 `ADD CODE`。
4. 输入一个以后能认出的 `NAME`（例如 "MONEY 999999"）。
5. 输入或粘贴 `CODE`。可以是一行或多行，有无空格均可。
6. 将 `TYPE` 保持为 `AUTO`，由应用判断代码类型。如果代码不生效，可手动将其设为 `GAMESHARK`、`ACTION REPLAY` 或 `CODEBREAKER`。
7. 点击 `ADD`。

手动输入的代码初始为开启状态；只要总开关也开启，下次运行游戏时就会生效。

![添加代码页面：NAME 输入框、CODE 输入框、设为 AUTO 的 TYPE 行，以及 CANCEL 和 ADD 按钮](shots/settings-cheats-add.png)

> [!NOTE]
> GameShark 代码也覆盖 Action Replay v1 和 v2，因为它们使用相同格式。Action Replay v3 代码请选择 `ACTION REPLAY`。

### DS 游戏

DS 游戏使用 Action Replay DS 代码：每一行都是两组八位数字和字母，例如 `94000130 FCFF0000`。DS 游戏没有 `TYPE` 行，因为这是唯一的代码类型。请把整段代码（包括每一行）作为一条金手指粘贴。

## 导入金手指文件

如果已有其他模拟器的金手指文件，无需重新输入。在同一页面点击 `IMPORT FILE`，选择：

- RetroArch 的 `.cht` 文件；或
- mGBA 的 `.cheats` 文件。

对于 DS 游戏，其 DS 核心使用的 RetroArch `.cht` 也可以同样导入。空文件和大于 1 MiB 的文件不会被导入。

PokeDaisy 会显示导入的代码数量。文件可能包含数十条你不想同时使用的代码，因此导入项默认关闭；点击需要的项即可开启。

## 错误行会被报告

保存前会检查代码的每一行。如果某一行无法读取，PokeDaisy 会说明是哪一行，不会悄悄跳过：

- 手动添加时，代码不会被添加，界面会显示错误行。请修正笔误或尝试其他 `TYPE`。
- 导入文件时，有效的金手指会导入，并会提示有多少条被排除。

## 游玩时切换金手指

无需离开游戏。在伴侣面板中打开 `SETTINGS` > `CHEATS`：第一行是总开关，后面每行对应当前游戏的一条金手指。点击某行可在 `ON` 和 `OFF` 之间切换。游戏会在下一帧应用更改。

如果列表显示 `NO CHEATS FOR THIS GAME`，请先在上屏添加一些。

在上屏的 `CHEATS` 页面也可以用同样方式切换；`REMOVE` 可删除不再需要的金手指（完成后点击 `DONE`）。

![上屏 CHEATS 页面：总开关、GAME 行、每条金手指显示 ON 或 OFF 的 CODES 列表，以及 ADD CODE 和 IMPORT FILE 按钮](shots/settings-cheats.png)

## 金手指与游戏的对应关系

每个游戏都有独立列表，并绑定到该 ROM。一个游戏的代码不会加载到另一个游戏，即使是同一游戏的不同版本也一样；代码通常也不能跨版本使用。

重命名游戏文件或将其放入 zip 后，金手指仍会保留。金手指与存档分开保存，因此复制存档不会带走金手指，存档备份中也不包含它们。

## 关闭金手指会撤销代码

关闭单条金手指或总开关时，PokeDaisy 会完全移除相应代码。对游戏本身的补丁会被撤销；没有开启任何金手指时，游戏会按未使用金手指的方式运行。

但代码已经在游戏中造成的变化会保留。例如代码给了你 999 个道具并且你保存了游戏，这些道具仍然存在。即时存档也会保留金手指写入的内存内容，但不会保存金手指代码本身。

> [!WARNING]
> 金手指可能损坏存档，尤其是修改道具、宝可梦或剧情标志的代码。PokeDaisy 每次启动游戏时都会备份存档；可以在游戏库的游戏菜单中使用 `RESTORE BACKUP` 恢复。详见[存档](saves.md)。

## 金手指与 RetroAchievements

只要有金手指被加载，成就就会暂停：不会检查任何内容，也不会解锁。在有成就集的游戏中，应用会显示 `CHEATS ON` 通知，成就标签也会标记为暂停。关闭所有金手指（或总开关）后，成就继续，并显示 `CHEATS OFF` 通知。详见[成就](achievements.md)。

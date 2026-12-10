# 牧场物语 来吧！风之繁华集市 · 厨房与风车仓库选材（Switch）

**STORY OF SEASONS: Grand Bazaar · Kitchen and Windmill from House Storage (Nintendo Switch)**

[下载安装包 / Download ZIP](https://github.com/abcdefgjjyjj/SOSGB-CraftFromStorage-Switch/releases/latest/download/CraftFromStorage-Kitchen-Windmill-Switch-1.5.0.zip) · [Nexus Mods](https://www.nexusmods.com/storyofseasonsgrandbazaar/mods/172) · [English](#english)

在料理台和风车直接使用背包及已解锁的家中仓库材料。配方详情上排显示背包数量，下排显示仓库数量；批量制作会合计两处符合条件的库存。风车订单进入原有生产线。

**兼容性** · 需要 Nintendo Switch、Atmosphère 和游戏 1.5.0（v655360）。厨房烹饪、风车选材和入队已在 Switch 真机验证。

## 安装

1. 完全关闭游戏，下载并解压 `CraftFromStorage-Kitchen-Windmill-Switch-1.5.0.zip`。
2. 将解压出来的 `atmosphere` 文件夹复制到 SD 卡根目录，与已有的同名目录合并。可以使用读卡器，或通过 DBI 的 **Run MTP responder → 1: SD Card** 复制。
3. 如果其他模组占用了同一游戏的 `exefs/subsdk9`，请在覆盖前备份原文件并确认兼容性。
4. 重新启动游戏，在料理台或风车打开配方，看到两排库存数字即表示模组已加载。

## 使用与卸载

选材时按 **L / R** 翻页、**A** 选入材料、**B** 撤销上一次选材。厨房选齐必选材料后，按 **＋** 可以跳过剩余可选栏并开始烹饪。风车确认份数后，订单进入生产线。

卸载前请关闭游戏，移除下方列出的两个文件，再恢复安装前备份的文件。

## English

At the kitchen counter and windmill, use materials from your bag and unlocked house storage. Recipe details show bag stock on the top row and house storage on the bottom. Batch quantities count matching materials in both inventories. Windmill orders enter the normal production queue.

**Compatibility** · Requires Nintendo Switch, Atmosphère and game version 1.5.0 (v655360). Kitchen cooking and windmill selection and queuing have been tested on Nintendo Switch hardware.

### Install

1. Fully close the game. Download and extract `CraftFromStorage-Kitchen-Windmill-Switch-1.5.0.zip`.
2. Copy the extracted `atmosphere` folder to the root of your SD card and merge it with the existing folder. Use a card reader or DBI's **Run MTP responder → 1: SD Card**.
3. If another mod uses the same game's `exefs/subsdk9`, back up that file and check compatibility before overwriting it.
4. Relaunch the game and open a kitchen or windmill recipe. Two rows of inventory counts show that the mod loaded.

### Controls and uninstall

Press **L / R** to switch ingredient pages, **A** to select a material, and **B** to undo your last selection. In the kitchen, once all required ingredients are selected, press **+** to skip the remaining optional slots and start cooking. At a windmill, confirm the quantity to add the order to the production queue.

To uninstall, close the game, remove the two files listed below, and restore any file you backed up during installation.

## 安装文件 / Installed files

[浏览 `atmosphere` 目录 / Browse the `atmosphere` folder](atmosphere/)

```text
atmosphere/
├── contents/0100DAE01E4C8000/exefs/
│   └── subsdk9
└── exefs_patches/CFS-Kitchen-AutoFocus/
    └── 2EF3BB19EAC3B0A5697768F8A453953F00000000000000000000000000000000.ips
```

## Switch 实机截图 / Switch screenshots

![厨房配方显示两处库存 / Kitchen recipe showing both inventories](docs/pic/kitchen-storage.jpg)

![风车配方显示两处库存 / Windmill recipe showing both inventories](docs/pic/windmill-storage.jpg)

## 致谢 / Credits

感谢 Otakubuns 的 PC 模组 CraftFromStorage 提供功能参考。Switch 版使用 C 和 ARM64 汇编实现。开发与文案使用了 OpenAI Codex。[PC 模组源码](https://github.com/Otakubuns/GrandBazaarPlugins/tree/42c18e45c1273c06c596c185a257b0fab56cc484/CraftFromStorage)

Thanks to Otakubuns for the PC mod CraftFromStorage, which served as a gameplay reference. The Switch version was implemented in C and ARM64 assembly. OpenAI Codex was used during development and to draft the documentation. [PC mod source](https://github.com/Otakubuns/GrandBazaarPlugins/tree/42c18e45c1273c06c596c185a257b0fab56cc484/CraftFromStorage)

## 支持作者 / Support

<img src="docs/pic/alipay-qr.png" width="220" alt="支付宝收款码 / Alipay QR code">

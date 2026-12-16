# huamingyuan_bullet_break

《Timeless & Classics Guns: Zero——枪械物理穿透》的配套数据包。

- 作者：华铭苑
- 适用版本：Minecraft 1.20.1 / Forge 47.x
- 前置：TaCZ 1.2.0+、TaCZ Tweaks 2.15.0+
- 必须搭配：`hmarmorpen` 模组
- 许可证：GPL-3.0-only

## 内容

- `data/tacztweaks/bullet_interactions/`：木镐、石镐、铁镐、钻石镐、爆炸五档枪械的方块交互数据。
- 各档位的 `blocks` 列表覆盖 `#minecraft:mineable/pickaxe`、`#minecraft:mineable/shovel`、`#minecraft:mineable/axe`、`#minecraft:mineable/hoe` 和 `#minecraft:wool`。
- `data/minecraft/recipes/`：木炭制火药、煤制火药的配方补充。
- `data/lrtactical/index/throwable/`：m67 与 rgn 的投掷物定义。
- `data/huamingyuan/functions/load.mcfunction` 与 `data/minecraft/tags/functions/load.json`：加载函数。

动态档位判定、贯穿次数和伤害衰减由 `hmarmorpen` 模组实现，本数据包只提供枪械分组和方块列表。

## 安装

1. 安装 TaCZ、TaCZ Tweaks 与 `hmarmorpen`。
2. 将 `枪械物理穿透数据包-1.1.zip` 放入 `saves/<存档>/datapacks/`；或放入 `config/openloader/data/` 作为全局数据包。
3. 进入世界后执行 `/reload`，或重启游戏。

## 许可证

本项目使用 **GPL-3.0-only** 许可证，完整文本见 [LICENSE](LICENSE)。

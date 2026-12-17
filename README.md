# huamingyuan_bullet_break

《Timeless & Classics Guns: Zero——枪械物理穿透》的配套数据包。

- 作者：华铭苑
- 适用版本：Minecraft 1.20.1 / Forge 47.x
- 前置：TaCZ 1.2.0+、TaCZ Tweaks 2.15.0+
- 必须搭配：[hmarmorpen](https://github.com/huamingyuan668/hmarmorpen) 模组
- 许可证：GPL-3.0-only

## 内容

本数据包包含枪械穿透数据和配套手雷定义：

```text
data/tacztweaks/bullet_interactions/
├── tier_wood.json
├── tier_stone.json
├── tier_iron.json
├── tier_diamond.json
└── tier_explosive.json

data/lrtactical/index/throwable/
├── m67.json
└── rgn.json
```

- 五档枪械分组：木镐、石镐、铁镐、钻石镐、爆炸。
- 各档位的 `blocks` 列表覆盖 `#minecraft:mineable/pickaxe`、`#minecraft:mineable/shovel`、`#minecraft:mineable/axe`、`#minecraft:mineable/hoe` 和 `#minecraft:wool`。
- `data/lrtactical/index/throwable/`：m67 与 rgn 的手雷定义。
- 动态档位判定、贯穿次数和伤害衰减由 [hmarmorpen](https://github.com/huamingyuan668/hmarmorpen) 模组实现。

本数据包不包含枪械配方、加载函数、空投、背包或其他整合包玩法内容。

## 安装

1. 安装 TaCZ、TaCZ Tweaks 与 `hmarmorpen`。
2. 将 `枪械物理穿透数据包-1.1.zip` 放入 `saves/<存档>/datapacks/`；或放入 `config/openloader/data/` 作为全局数据包。
3. 进入世界后执行 `/reload`，或重启游戏。

## 许可证

本项目使用 **GPL-3.0-only** 许可证，完整文本见 [LICENSE](LICENSE)。

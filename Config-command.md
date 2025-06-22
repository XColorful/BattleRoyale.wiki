# 切换配置
_/battleroyale config [loot/game/effect] [subType] [id/switch] [fileName]_

## 切换配置文件
_/battleroyale config [loot/game/effect] [subType] switch [fileName]_

更改使用的配置文件
- 不带 _fileName_ 则按文件名顺序切换至下一个
- 带 _fileName_ 则直接跳转到指定位置

### 物资刷新配置
_/battleroyale config loot [loot_spawner/entity_spawner/airdrop/airdrop_special/secret_room] switch [fileName]_

- 物资刷新器配置文件：_/battleroyale config loot loot_spawner switch [fileName]_
- 实体生成器配置文件：_/battleroyale config loot entity_spawner switch [fileName]_
- 补给箱配置文件：_/battleroyale config loot airdrop switch [fileName]_
- 特殊补给箱配置文件：_/battleroyale config loot airdrop_special switch [fileName]_
- 神秘点位配置文件：_/battleroyale config loot secret_room switch [fileName]_

### 大逃杀游戏配置
_/battleroyale config game [bot/gamerule/spawn/zone] switch [fileName]_

- 人机配置文件：_/battleroyale config game bot switch [fileName]_
- 游戏规则配置文件：_/battleroyale config game gamerule switch [fileName]_
- 出生配置文件：_/battleroyale config game spawn switch [fileName]_
- 区域配置文件：_/battleroyale config game zone switch [fileName]_

> 区域配置文件可以用 _区域控制器_ 切换，无需权限等级

### 效果配置
_/battleroyale config effect [particle] switch [fileName]_

- 粒子配置文件：_/battleroyale config effect particle switch [fileName]

## 切换大逃杀选中配置
_/battleroyale config game [bot/gamerule/spawn] [id]_

更改大逃杀配置文件中选用的配置id
- 默认均使用配置0
- 如不存在相应id的配置则不切换

- 人机配置： _/battleroyale config game bot [id]_
- 游戏规则配置： _/battleroyale config game gamerule [id]_
- 出生配置： _/battleroyale config game spawn [id]_

# English
_/battleroyale config [loot/game/effect] [subType] [id/switch] [fileName]_

## Switch config file
_/battleroyale config [loot/game/effect] [subType] switch [fileName]_

Change the config file used
- Without _fileName_, switch to the next one in the order of file names
- With _fileName_, jump directly to the specified location

### Loot config
_/battleroyale config loot [loot_spawner/entity_spawner/airdrop/airdrop_special/secret_room] switch [fileName]_

- Loot spawner config file: _/battleroyale config loot loot_spawner switch [fileName]_
- Entity spawner config file: _/battleroyale config loot entity_spawner switch [fileName]_
- Airdrop config file: _/battleroyale config loot airdrop switch [fileName]_
- Airdrop (Special) config file: _/battleroyale config loot airdrop_special switch [fileName]_
- Secret room config file: _/battleroyale config loot secret_room switch [fileName]_

### BattleRoyale config
_/battleroyale config game [bot/gamerule/spawn/zone] switch [fileName]_

- Bot config file: _/battleroyale config game bot switch [fileName]_
- Gamerule config file: _/battleroyale config game gamerule switch [fileName]_
- Spawn config file: _/battleroyale config game spawn switch [fileName]_
- Zone config file: _/battleroyale config game zone switch [fileName]_

> Zone config file can be switched with _Zone Controller_ , no permission level requried

### Effect config
_/battleroyale config effect [particle] switch [fileName]_

- Particle config file: _/battleroyale config effect particle switch [fileName]

## Switch BattleRoyale selected config
_/battleroyale config game [bot/gamerule/spawn] [id]_

Change the configuration id used in the BattleRoyale game
- By default, configuration 0 is used
- If there is no configuration with the corresponding id, it will not be switched

- Bot config: _/battleroyale config bot [id]_
- Gamerule config: _/battleroyale config gamerule [id]_
- Spawn config: _/battleroyale config spawn [id]_

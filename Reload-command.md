# 重载配置
_/battleroyale reload [loot/game] [subclass]_

从 _./minecraft/config/battleroyale_ 重新读取配置文件
- 不保存读取前的配置
- 跳过无效的词条
- 跳过无效的配置
- 跳过无效的文件
- 对于每个读取的配置类别，如最终没有已读取的配置则创建示例配置并再次读取

## 物资刷新配置
_/battleroyale reload loot_

从 _./minecraft/config/battleroyale/loot_ 重新读取配置文件

### 物资刷新器
_/battleroyale reload loot loot_spawner_

从 _./minecraft/config/battleroyale/loot/loot_spawner_ 重新读取配置文件
- 不更改世界中已有物资刷新器的lootId，不立即处理物资刷新

### 实体生成器
_/battleroyale reload loot entity_spawner_

从  _./minecraft/config/battleroyale/loot/entity_spawner_ 重新读取配置文件
- 不更改世界中已有实体生成器的lootId，不立即处理实体生成

### 补给箱
_/battleroyale reload loot airdrop_

从  _./minecraft/config/battleroyale/loot/airdrop_ 重新读取配置文件

### 特殊补给箱
_/battleroyale reload loot airdrop_special_

从  _./minecraft/config/battleroyale/loot/airdrop_special_ 重新读取配置文件

### 神秘点位
_/battleroyale reload loot secret_room_

从  _./minecraft/config/battleroyale/loot/secret_room_ 重新读取配置文件

## 大逃杀游戏配置
_/battleroyale reload game_

从 _./minecraft/config/battleroyale/game_ 重新读取配置文件

### 游戏规则配置
_/battleroyale reload game gamerule_

从 _./minecraft/config/battleroyale/game/gamerule_ 重新读取配置文件


### 出生配置
_/battleroyale reload game spawn_

从 _./minecraft/config/battleroyale/game/spawn_ 重新读取配置文件

### 区域配置

_/battleroyale reload game zone_

从 _./minecraft/config/battleroyale/game/zone_ 重新读取配置文件

# English
_/battleroyale reload [loot/game] [subclass]_

Re-read config files from _./minecraft/config/battleroyale_
- Do not save previous config
- Skip invalid entries
- Skip invalid configs
- Skip invalid config files
- For each config category read, if there is no config read in the end, create example configs and read again

## Loot Refresh Config
_/battleroyale reload loot_

Re-read config files from _./minecraft/config/battleroyale/loot_

### Loot spawner
_/battleroyale reload loot loot_spawner_

Re-read config files from _./minecraft/config/battleroyale/loot/loot_spawner_
- Do not change the lootId of existing loot spawners in the world, and do not process loot refreshes immediately

### Entity spawner
_/battleroyale reload loot entity_spawner_

Re-read config files from _./minecraft/config/battleroyale/loot/entity_spawner_

- Does not change lootId of existing entity spawners in the world, does not process entity spawns immediately

### Airdrop
_/battleroyale reload loot airdrop_

Re-read config files from _./minecraft/config/battleroyale/loot/airdrop_

### Special airdrop
_/battleroyale reload loot airdrop_special_

Re-read config files from _./minecraft/config/battleroyale/loot/airdrop_special_

### Secret room
_/battleroyale reload loot secret_room_

Reread config files from _./minecraft/config/battleroyale/loot/secret_room_

## BattleRoyale game config
_/battleroyale reload game_

Re-read config files from _./minecraft/config/battleroyale/game_

### Gamerule config
_/battleroyale reload game gamerule_

Re-read config files from _./minecraft/config/battleroyale/game/gamerule_

### Spawn config
_/battleroyale reload game spawn_

Re-read config files from _./minecraft/config/battleroyale/game/spawn_

### Zone config

_/battleroyale reload game zone_

Re-read config files from _./minecraft/config/battleroyale/game/zone_
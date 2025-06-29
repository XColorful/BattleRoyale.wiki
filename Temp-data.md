# 临时数据

临时数据位于 _./minecraft/battleroyale/temp_ 下的所有json文件

- 模组的临时数据独立于Minecraft的存档数据，全存档统一
- 所有临时数据均可以删除，通常不需要手动修改

## 配置类
该类别的临时数据可当作配置项，但通常都有提供游戏内修改的方式

### 注册项
_./minecraft/battleroyale/temp/registry.json_

- pubgmcCommand：是否启用[PUBGMC兼容](https://github.com/XColorful/BattleRoyale/wiki/PUBGMC-compatibility)
```json
{
	"pubgmcCommand": true
}
```

## 读取类
该列别的临时数据相当于写入Minecraft存档数据并读取，但本模组并没有这么做，因此有了读取类临时数据，通常不需要手动修改

### 游戏管理器
_./minecraft/battleroyale/temp/gameManager.json_

- globalOffset：大逃杀游戏开始时自动备份上一局大逃杀游戏使用的[区域偏移](https://github.com/XColorful/BattleRoyale/wiki/Game-command#区域偏移)，重启Minecraft时会读取
```json
{
	"globalOffset": "0.500000,0.000000,-8191.500000"
}
```

# English

Temporary data directory located in all json files under _./minecraft/battleroyale/temp_

- The mods' temporary data is separate from Minecraft's save data, all saves are unified
- All temporary data is deletable and usually doesn't require manual editing

## Configuration category
This category's temporary data acts like configuration settings, but in-game modification options are typically available.

### Registry Entry
_./minecraft/battleroyale/temp/registry.json_

- pubgmcCommand: Enables/disables [PUBGMC compatibility](https://github.com/XColorful/BattleRoyale/wiki/PUBGMC-compatibility#English)
```json
{
	"pubgmcCommand": true
}
```

## Read-Only data
This category's temporary data is similar to writing to and reading from Minecraft's save data, but this mod doesn't do that.  Therefore, this read-only data usually doesn't need manual modification.

### Game Manager
_./minecraft/battleroyale/temp/gameManager.json_

- globalOffset: Automatically backs up the [Zone offset](https://github.com/XColorful/BattleRoyale/wiki/Game-command#Zone-offset) used in the previous BattleRoyale game when the BattleRoyale game starts, and will be read when restarting Minecraft
```json
{
	"globalOffset": "0.500000,0.000000,-8191.500000"
}
```
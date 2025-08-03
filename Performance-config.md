# 性能配置

## 单个配置

- id：显示配置唯一id
- name：为该配置命名，可重复
- color：暂时没有功能
- generator：物资刷新器词条
```json
{
	"id": 0,
	"name": "Default performance",
	"color": "#FFFFFF",
	"generator": {
		物资刷新器词条
	}
}
```

## 物资刷新器

- common：公共设置
- normal：指令刷新设置
- game：游戏刷新设置

### 公共设置

- lootVanillaChest：是否刷新原版箱子
- removeLootTable：是否移除原版战利品刷新
- removeNoGameidEntity：是否清除未添加游戏ID的掉落物/实体
```json
"common": {
	"lootVanillaChest": true,
	"removeLootTable": false,
	"removeNoGameidEntity": false
}
```

### 指令刷新设置

- maxNormalTickLootChunk：每tick最多刷新的区块数
```json
"normal": {
	"maxNormalTickLootChunk": 1000
}
```

### 游戏刷新设置

- maxGameTickLootChunk：每tick最多刷新的区块数，范围[5, 100000]
- maxLootDistance：最远刷新区块的曼哈顿（区块）距离，范围[3, 128]
- bfsTolerantCenterDistance：中心容忍距离，使玩家在上次刷新位置一定范围内不立即完整刷新，范围[0, 10]
- maxCachedCenter：缓存记录的中心数量，达到上限自动清理30%，范围[0, 50000]
- maxQueuedChunk：最大待处理区块数，范围[100, 200000]
- bfsFrequency：完整刷新的频率，范围[100, 2147483647]
- instantNextBfs：在bfsFrequency内刷新完成，是否立即开始下一次刷新
- maxCachedLootChunk：缓存记录的刷新区块数量，范围[100, 300000]
- cleanCachedChunk：清理记录的刷新区块的数量，范围[10, 10000]
```json
"game": {
	"maxGameTickLootChunk": 1000,
	"maxLootDistance": 20,
	"bfsTolerantCenterDistance": 3,
	"maxCachedCenter": 1000,
	"maxQueuedChunk": 50000,
	"bfsFrequency": 100,
	"instantNextBfs": false,
	"maxCachedLootChunk": 100000,
	"cleanCachedChunk": 10000
}
```

# English

## Single Configuration

- id: unique performance id
- name: name the config, can be repeated
- color: no function for noww
- generator: The loot generator entry.
```json
{
	"id": 0,
	"name": "Default performance",
	"color": "#FFFFFF",
	"generator": {
		// LOOT GENERATOR ENTRY
	}
}
```

## Loot Generator

- common: general settings
- normal: settings for command-based refreshing
- game: settings for in-game refreshing

### General Settings

- lootVanillaChest: Whether to loot vanilla chests.
- removeLootTable: Whether to remove vanilla loot table.
- removeNoGameidEntity: Whether to clear dropped items or entities that do not have a game ID.
```json
"common": {
	"lootVanillaChest": true,
	"removeLootTable": false,
	"removeNoGameidEntity": false
}
```

### Command loot Settings

- maxNormalTickLootChunk: The maximum number of chunks to loot per tick.
```json
"normal": {
	"maxNormalTickLootChunk": 1000
}
```

### In-game loot Settings

- maxGameTickLootChunk: The maximum number of chunks to loot per tick, with a range of [5, 100000]
- maxLootDistance: The maximum Manhattan (chunk) distance for refreshing, with a range of [3, 128]
- bfsTolerantCenterDistance: The tolerant center distance for BFS, which prevents a full refresh for players within a certain range of their last refresh location, with a range of [0, 10]
- maxCachedCenter: The maximum number of cached center chunks. When the limit is reached, 30% are automatically cleared. The range is [0, 50000]
- maxQueuedChunk: The maximum number of chunks in the queue waiting to be processed, with a range of [100, 200000]
- bfsFrequency: The frequency of a full loot, with a range of [100, 2147483647]
- instantNextBfs: Determines whether to start the next loot immediately if the current one finishes within the bfsFrequency
- maxCachedLootChunk: The maximum number of processed chunks to cache, with a range of [100, 300000]
- cleanCachedChunk: The number of cached chunks to remove during cleanup, with a range of [10, 10000].
```json
"game": {
	"maxGameTickLootChunk": 1000,
	"maxLootDistance": 20,
	"bfsTolerantCenterDistance": 3,
	"maxCachedCenter": 1000,
	"maxQueuedChunk": 50000,
	"bfsFrequency": 100,
	"instantNextBfs": false,
	"maxCachedLootChunk": 100000,
	"cleanCachedChunk": 10000
}
```
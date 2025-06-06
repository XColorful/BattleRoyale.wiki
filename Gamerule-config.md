# 游戏规则配置

## 单个配置

- gameId：大逃杀游戏配置唯一id
- gameName：为该配置命名，可重复
- color：暂时没有功能
- battleroyale：大逃杀规则配置
- minecraft：原版规则配置
```json
{
	"gameId": 0,
	"gameName": "Custom BattleRoyale gamerule",
	"color": "#FFFFFFAA",
	"battleroyale": {
		大逃杀规则配置
	},
	"minecraft": {
		原版规则配置
	}
}
```

### 大逃杀规则配置

- playerTotal：玩家+人机总数
- teamSize：队伍最大人数
- aiTeammate：是否允许人机队友
- aiEnemy：是否允许人机敌人
- maxGameTime：最大游戏时长
- lobbyCenter：大厅坐标
- lobbyDimension：大厅的规模，以lobbyCenter为中心向x、y、z正负方向扩展，最终为长方体
- lobbyMuteki：大厅内是否无敌，对未被淘汰的玩家无效
- recordGameStats：是否记录大逃杀游戏统计数据
- autoJoinGame：是否在游戏初始化后自动加入游戏（加入任意队伍，如无法创建新队伍则改为发送邀请）
```json
"battleroyale": {
	"playerTotal": 100,
	"teamSize": 4,
	"aiTeammate": true,
	"aiEnemy": true,
	"maxGameTime": 12000,
	"lobbyCenter": "128.0,-60.0,128.0",
	"lobbyDimension": "10.0,10.0,10.0",
	"lobbyMuteki": true,
	"recordGameStats": false,
	"autoJoinGame": true
},
```

### 原版规则配置

- adventureMode：是否以冒险模式开始大逃杀游戏，false则使用生存模式
- autoSaturation：每10秒自动补充饱和度
- timeSet：等价于游戏开始时执行一次_/time set [int]_
- 其余选项等价于原版指令_/gamerule 配置 [true/false]_
```json
"minecraft": {
	"adventureMode": true,
	"mobGriefing": false,
	"autoSaturation": true,
	"naturalRegeneration": false,
	"doMobSpawning": false,
	"doFireTick": false,
	"doDaylightCycle": false,
	"doWeatherCycle": false,
	"fallDamage": false,
	"tntExplodes": false,
	"spectatorGenerateChunks": false,
	"timeSet": 5000
}
```

# English

## Single gamerule config

- gameId: unique gamerule id
- gameName: name for this configuration, can be repeated
- color: no function for now
- battleroyale: BattleRoyale gamerule config
- minecraft: Vanilla gamerule config
```json
{
	"gameId": 0,
	"gameName": "Custom BattleRoyale gamerule",
	"color": "#FFFFFFAA",
	"battleroyale": {
		BATTLEROYALE GAMERULE
	},
	"minecraft": {
		MINECRAFT GAMERULE
	}
}
```

### BattleRoyale gamerule

- playerTotal: total number of players + AI
- teamSize: maximum number of team members
- aiTeammate: whether AI teammates are allowed
- aiEnemy: whether AI enemies are allowed
- maxGameTime: maximum BattleRoyale game time
- lobbyCenter: lobby coordinates
- lobbyDimension: the size of the lobby, which expands in the positive and negative directions of x, y, and z with lobbyCenter as the center, and finally becomes a rectangular block
- lobbyMuteki: whether player is invulnerable in lobby, has no effect on not eliminated game player
- recordGameStats: whether to record the statistics of the BattleRoyale game
- autoJoinGame: whether to automatically join the game after initializing game (join any team, if a new team cannot be created, send an invitation instead)
```json
"battleroyale": {
	"playerTotal": 100,
	"teamSize": 4,
	"aiTeammate": true,
	"aiEnemy": true,
	"maxGameTime": 12000,
	"lobbyCenter": "128.0,-60.0,128.0",
	"lobbyDimension": "10.0,10.0,10.0",
	"lobbyMuteki": true,
	"recordGameStats": false,
	"autoJoinGame": true
},
```

### Vanilla gamerule
- adventureMode: whether to start the BattleRoyale game in adventure mode, set _false_ to use survival mode
- autoSaturation: automatically replenish saturation every 10 seconds
- timeSet: equivalent to executing _/time set [int]_ once at the start of the game
- The rest of the options are equivalent to the vanilla command _/gamerule OPTION [true/false]_
```json
"minecraft": {
	"adventureMode": true,
	"mobGriefing": false,
	"autoSaturation": true,
	"naturalRegeneration": false,
	"doMobSpawning": false,
	"doFireTick": false,
	"doDaylightCycle": false,
	"doWeatherCycle": false,
	"fallDamage": false,
	"tntExplodes": false,
	"spectatorGenerateChunks": false,
	"timeSet": 5000
}
```
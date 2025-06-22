### 简单功能词条

#### 安全区

形状范围外周期毒伤，默认1秒1次
- zoneFuncType："safe"
- damage：单次造成的区域伤害量
```json
{
	"zoneFuncType": "safe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200,
	"tickFrequency": 20,
	"tickOffset": -1
}
```

#### 不安全区

与安全区的区别仅为形状范围内周期毒伤
- zoneFuncType："unsafe"
- damage：单次造成的区域伤害量
```json
{
	"zoneFuncType": "unsafe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200,
	"tickFrequency": 20,
	"tickOffset": -1
}
```

#### 烟花区

等价于[烟花指令](https://github.com/XColorful/BattleRoyale/wiki/Firework-command)
- zoneFuncType："firework"
- trackPlayer：烟花生成是否持续追踪玩家，设置为false则在玩家触发烟花区域的位置继续生成
- outside：若设置为true，则将对区域内的玩家生成烟花
```json
{
	"zoneFuncType": "firework",
	"moveDelay": 600,
	"moveTime": 1200,
	"tickFrequency": 20,
	"tickOffset": -1,
	"trackPlayer": true,
	"amount": 1,
	"interval": 20,
	"verticalRange": 5,
	"horizontalRange": 3,
	"outside": false
}
```

#### 无敌区

等价于[无敌指令](https://github.com/XColorful/BattleRoyale/wiki/Muteki-command)
大厅无敌效果优先于无敌区
- zoneFuncType："muteki"
```json
{
	"zoneFuncType": "muteki",
	"moveDelay": 200,
	"moveTime": 400,
	"tickFrequency": 20,
	"tickOffset": -1,
	"mutekiTime": 200
}
```

#### 能量区

等价于[能量指令](https://github.com/XColorful/BattleRoyale/wiki/Boost-command)
- zoneFuncType："boost"
```json
{
	"zoneFuncType": "boost",
	"moveDelay": 200,
	"moveTime": 400,
	"tickFrequency": 20,
	"tickOffset": -1,
	"boost": 80
}
```

#### 无功能区

- zoneFuncType："noFunc"
```json
{
	"zoneFuncType": "noFunc",
	"moveDelay": 0,
	"moveTime": 0
}
```

# English

### Simple function entry

- moveDelay: delay in area movement, the movement path is a straight line segment between two points
- moveTime: duration of area movement, 0 means immediate movement to the end position
- tickFrequency: zone function trigger frequency
- tickOffset: zone function trigger delay, set to -1 to randomly select [0, tickFrequency)

#### Safe zone

Periodic zone damage outside the shape range, default is once per second
- zoneFuncType："safe"
- damage: the amount of zone damage caused in a single time
```json
{
	"zoneFuncType": "safe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200,
	"tickFrequency": 20,
	"tickOffset": -1
}
```

#### Unsafe zone

The only difference from the safe zone is the periodic zone damage within the shape range
- zoneFuncType："unsafe"
- damage: the amount of zone damage caused in a single time
```json
{
	"zoneFuncType": "unsafe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200,
	"tickFrequency": 20,
	"tickOffset": -1
}
```

#### Firework zone

Equivalent to [firework command](https://github.com/XColorful/BattleRoyale/wiki/Firework-command#English)
- zoneFuncType: "firework"
- trackPlayer: Whether the fireworks will continue to track the player. If set to false, the fireworks will continue to be generated at the location where the player triggers the fireworks zone
- outside: If set to true, fireworks will be generated for players in the zone
```json
{
	"zoneFuncType": "firework",
	"moveDelay": 600,
	"moveTime": 1200,
	"tickFrequency": 20,
	"tickOffset": -1,
	"trackPlayer": true,
	"amount": 1,
	"interval": 20,
	"verticalRange": 5,
	"horizontalRange": 3,
	"outside": false
}
```

#### Muteki zone

Equivalent to [Muteki time](https://github.com/XColorful/BattleRoyale/wiki/Muteki-command#English)
The lobby muteki effect takes precedence over the muteki zone
- zoneFuncType: "muteki"
```json
{
	"zoneFuncType": "muteki",
	"moveDelay": 200,
	"moveTime": 400,
	"tickFrequency": 20,
	"tickOffset": -1,
	"mutekiTime": 200
}
```

#### Boost zone

Equivalent to [Boost effect](https://github.com/XColorful/BattleRoyale/wiki/Boost-command#English)
- zoneFuncType: "boost"
```json
{
	"zoneFuncType": "boost",
	"moveDelay": 200,
	"moveTime": 400,
	"tickFrequency": 20,
	"tickOffset": -1,
	"boost": 80
}
```

#### No function zone

- zoneFuncType: "noFunc"
```json
{
	"zoneFuncType": "noFunc",
	"moveDelay": 0,
	"moveTime": 0
}
```
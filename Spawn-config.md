# 出生配置

## 单个配置

- id：出生配置唯一id
- name：为该配置命名，可重复
- color：暂时没有功能
- preZoneCenterOffset：（可选）以指定区域的起始中心为原点进行偏移
- entry：出生词条
```json
{
	"id": 0,
	"name": "Random ground spawn",
	"color": "#FFFFFFAA",
	"preZoneCenterOffset": -1,
	"entry": {
		出生词条
	}
}
```

## 出生词条

### 原版出生类型

#### 传送
- spawnType："teleport"
- spawnShapeType：传送区域形状，"square"方形，"rectangle"矩形，"circle"圆形
- center：传送区域底面的中心点坐标
- dimension：方形和圆形取dimension.x作为半边长/半径，确定传送区域的水平范围（忽略y方向）
- detailType："fixed"固定传送点，"random"范围随机取传送点
- fixedPos： _（detailType为"fixed"时可用）_ 可用的固定传送点坐标
- teamTogether：同队伍玩家是否一起传送
- findGround：是否传送至该点的地面，模组会在游戏前 _hangTime_ tick不断尝试寻找地面，超时则从该点1145.14高度处下落
- randomRange：确定传送点后，随机往x、z方向偏移[-randomRange, randomRange]，往y方向偏移[0, randomRange]
- hangTime：当传送位置区块未加载时，让玩家停留在空中的时间

_随机传送_
```json
{
	"spawnType": "teleport",
	"spawnShapeType": "square",
	"center": "0.0,-60.0,0.0",
	"dimension": "128.0,0.0,128.0",
	"detailType": "random",
	"teamTogether": false,
	"findGround": true,
	"randomRange": 0.0,
	"hangTime": 300
}
```
_固定点位传送_
```json
{
	"spawnType": "teleport",
	"spawnShapeType": "square",
	"center": "0.0,-60.0,0.0",
	"dimension": "128.0,0.0,128.0",
	"detailType": "fixed",
	"fixedPos": [
		"0.0,-60.0,0.0",
		"-50.0,-60.0,-50.0",
		"50.0,-60.0,-50.0",
		"50.0,-60.0,-50.0",
		"-50.0,-60.0,50.0"
	],
	"teamTogether": true,
	"findGround": true,
	"randomRange": 0.0
}
```

### 特殊出生类型

#### 飞机
暂未实现

- spawnType："plane"
- spawnShapeType：飞行区域形状，"square"方形，"rectangle"矩形，"circle"圆形
- center：飞行区域底面的中心点坐标
- dimension：方形和圆形取dimension.x作为半边长/半径，确定飞行区域的水平范围（忽略y方向）
- detailType："fixed"固定航线，"random"随机航线
- planeHeight：飞行高度
- planeSpeed：飞行速度（单位：格/tick）
- fixedFlightTime：是否固定飞行时长，因飞行区域形状不同而不同
- routeRatio：暂未实现
其他：暂未实现

# English

## Single spawn config

- id: unique spawn id
- name: name the config, can be repeated
- color: no function for now
- preZoneCenterOffset: (optional) offset from the specified zone start center
- entry: spawn entry
```json
{
	"id": 0,
	"name": "Random ground spawn",
	"color": "#FFFFFFAA",
	"preZoneCenterOffset": -1,
	"entry": {
		SPAWN ENTRY
	}
}
```

## Spawn entry

### Vanilla spawn types

#### Teleport
- spawnType: "teleport"
- spawnShapeType: shape of the teleport area, "square", "rectangle", "circle"
- center: coordinates of the center point of the bottom of the teleport area
- dimension: square and circle take dimension.x as half length/radius to determine the horizontal range of the teleport area (ignore y direction)
- detailType: "fixed" for fixed teleport point, "random" for range random teleport point
- fixedPos: _ (available when detailType is "fixed")_ Available fixed teleport point coordinates
- teamTogether: whether players on the same team are teleported together
- findGround: whether to teleport to the ground at the teleport point. The mod will try to find the ground continuously in the first _hangTime_ tick of the game. If it times out, it will fall from the height of 1145.14 at the point
- randomRange: After determining the teleport point, randomly offset to [-randomRange, randomRange] in the x and z directions, and to [0, randomRange] in the y direction
- hangTime: How long to keep the player in the air when the teleport point chunk is not loaded

_Random teleport_
```json
{
	"spawnType": "teleport",
	"spawnShapeType": "square",
	"center": "0.0,-60.0,0.0",
	"dimension": "128.0,0.0,128.0",
	"detailType": "random",
	"teamTogether": false,
	"findGround": true,
	"randomRange": 0.0,
	"hangTime": 300
}
```
_Fixed point teleport_
```json
{
	"spawnType": "teleport",
	"spawnShapeType": "square",
	"center": "0.0,-60.0,0.0",
	"dimension": "128.0,0.0,128.0",
	"detailType": "fixed",
	"fixedPos": [
		"0.0,-60.0,0.0",
		"-50.0,-60.0,-50.0",
		"50.0,-60.0,-50.0",
		"50.0,-60.0,-50.0",
		"-50.0,-60.0,50.0"
	],
	"teamTogether": true,
	"findGround": true,
	"randomRange": 0.0
}
```

### Special spawn types

#### Plane
Not implemented yet

- spawnType: "plane"
- spawnShapeType: flight area shape, "square", "rectangle", "circle"
- center: center point coordinates of the bottom of the flight area
- dimension: square and circle take dimension.x as half side length/radius to determine the horizontal range of the flight area (ignore y direction)
- detailType: "fixed" for fixed route, "random" for random route
- planeHeight: flight altitude
- planeSpeed: flight speed (unit: grid/tick)
- fixedFlightTime: whether to fix the flight time, which varies depending on the shape of the flight area
- routeRatio: not yet implemented
Others: not yet implemented
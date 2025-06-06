# 区域配置

游戏开始时，区域配置按“先zoneDelay，后zoneId”的方式排序

## 单个配置

- zoneId：区域配置唯一id
- zoneName：为该区域命名，可重复
- zoneColor：区域在客户端渲染的颜色
- zoneDelay：区域生成延迟
- zoneTime：区域持续时间
- zoneFunc：区域功能词条
- zoneShape：区域形状词条
```json
{
"zoneId": 0,
"zoneName": "Blue opaque border",
"zoneColor": "#0000FFFF",
"zoneDelay": 0,
"zoneTime": 12000,
"zoneFunc": {
	"zoneFuncType": 区域功能类型
	区域功能属性
},
"zoneShape": {
	"zoneShapeType": 区域形状类型
	区域形状属性
}
},
```

## 区域功能词条

### 安全区

形状范围外周期毒伤，默认1秒1次
- zoneFuncType："safe"
- damage：单次造成的区域伤害量
- moveDelay：区域移动延迟，移动路径为两点间直线段
- moveTime：区域移动时长，0表示立即移动至结束位置
```json
{
	"zoneFuncType": "safe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200
}
```

### 不安全区

与安全区的区别仅为形状范围内周期毒伤
- zoneFuncType："unsafe"
```json
{
	"zoneFuncType": "unsafe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200
}
```

### 实体刷新区
暂未实现

目前设计为：刷新补给箱，轰炸区，空降boos等

### 强制刷新区
暂未实现

强制在区域内再次处理物资刷新

### 撤离区
暂未实现

提供特殊胜利条件

### 无敌区
暂未实现

提供与大厅同款的无敌效果

### 占领区
暂未实现

提供特殊胜利条件

## 区域形状词条

### 二维判定形状

- zoneShapeType：形状类型
- start：起始位置词条
- end：终点位置词条
- center：区域底面中心点
- dimension：因形状而异
```json
{
	"zoneShapeType": 形状类型
	"start": {
		"center": {
			起始中心词条
		},
		"dimension": {
			起始维度词条
		}
	},
	"end": {
		"center": {
			终点中心词条
		},
		"dimension": {
			终点维度词条
		}
	}
}
```

#### 起止中心

- centerType："fixed"固定点位，"previous"先前区域点位，"relative"取先前区域点位再偏移
- fixed：_（centerType为"fixed"时可用）_ 区域底面中心坐标
- previousZoneId：_（centerType为"previous"或"relative"时可用）_ start、end词条分别使用区域id获取先前区域的终点/起始坐标
- relative：_(centerType为"relative"时可用)_ 在获取到先前区域坐标后加上该向量
- randomRange：确定坐标后，x、z方向速记偏移[-randomRange, randomRange]

#### 起止维度

- dimensionType："fixed"固定维度，"previous"先前区域维度，"relative"先前区域维度再调整
- fixed：_（dimensionType为"fixed"时可用）_ 区域维度，y方向为中心点起往上的高度
- previousZoneId：_（dimensionType为"previous"或"relative"时可用）_ start、end词条分别使用区域id获取先前区域的终点/起始维度
- relative：_(dimensionType为"relative"时可用)_ 在获取到先前区域维度后加上该向量
- randomRange：确定维度后，x、z方向随机调整[-randomRange, randomRange]
- scale：_（dimensionType为"previous"或"relative"时可用）_ 在随机调整维度后，x、z方向缩放scale倍，scale不小于0

#### 圆形

- zoneShapeType: "circle"
- "dimension"：取dimension.x作为半径
```json
{
	"zoneShapeType": "circle",
	"start": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 0,
			"scale": 1.4142135623730951,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 1,
			"randomRange": 64.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 1,
			"scale": 0.5,
			"randomRange": 0.0
		}
	}
}
```

#### 方形

- zoneShapeType："square"
- dimension：取dimension.x作为半边长
```json
{
	"zoneShapeType": "square",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
			"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.000000,255.000000,128.000000",
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.000000,255.000000,128.000000",
			"randomRange": 0.0
		}
	}
}
```

#### 矩形

- zoneShapeType："rectangle"
- dimension：取dimension.x，dimension.z作为x、z方向半边长
```json
{
	"zoneShapeType": "rectangle",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-30.000000,0.000000",
			"randomRange": 128.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.000000,20.000000,50.000000",
			"randomRange": 10.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-50.000000,0.000000",
			"randomRange": 64.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.000000,20.000000,50.000000",
			"randomRange": 20.0
		}
	}
}
```

#### 平顶正六边形

- zoneShapeType："hexagon"
- dimension：取dimension.x作为外接圆半径
```json
{
	"zoneShapeType": "hexagon",
	"start": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 0,
			"relative": "0.000000,0.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "relative",
			"previousZoneId": 0,
			"scale": 1.0,
			"relative": "-100.000000,-240.000000,-100.000000",
			"randomRange": 10.0
		}
	},
	"end": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 4,
			"relative": "0.000000,-10.000000,0.000000",
			"randomRange": 100.0
		},
		"dimension": {
			"dimensionType": "relative",
			"previousZoneId": 4,
			"scale": 1.0,
			"relative": "0.000000,10.000000,0.000000",
			"randomRange": 0.0
		}
	}
}
```

#### 尖顶正多边形

- zoneShapeType："polygon"
- dimension：取dimension.x作为外接圆半径
- segments：多边形边数，不小于3
```json
{
	"zoneShapeType": "polygon",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "80.000000,2.000000,80.000000",
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "15.000000,4.000000,15.000000",
			"randomRange": 0.0
		}
	},
	"segments": 5
}
```

#### 星形
暂未实现

#### 椭圆
暂未实现

#### 正三角形
暂未实现

#### 不规则多边形
暂未实现

### 立体判定形状
暂未实现

#### 球

#### 半球

#### 正方体

#### 长方体

#### 椭球

# English

At the start of the game, the zone configs are sorted in the order of "zoneDelay first, then zoneId"

## Single zone config

- zoneId: unique zone id
- zoneName: name the zone, can be repeated
- zoneColor: color of the zone rendered on the client side
- zoneDelay: zone generation delay
- zoneTime: zone duration
- zoneFunc: zone function entry
- zoneShape: zone shape entry
```json
{
"zoneId": 0,
"zoneName": "Blue opaque border",
"zoneColor": "#0000FFFF",
"zoneDelay": 0,
"zoneTime": 12000,
"zoneFunc": {
	"zoneFuncType": ZONE FUNCTION TYPE
	ZONE FUNC PROPERTY
},
"zoneShape": {
	"zoneShapeType": ZONE SHAPE TYPE
	ZONE SHAPE PROPERTY
}
},
```

## Zone function entry

### Safe zone

Periodic zone damage outside the shape range, default is once per second
- zoneFuncType："safe"
- damage: the amount of zone damage caused in a single time
- moveDelay: delay in area movement, the movement path is a straight line segment between two points
- moveTime: duration of area movement, 0 means immediate movement to the end position
```json
{
	"zoneFuncType": "safe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200
}
```

### Unsafe zone

The only difference from the safe zone is the periodic zone damage within the shape range
- zoneFuncType："unsafe"
```json
{
	"zoneFuncType": "unsafe",
	"damage": 1.0,
	"moveDelay": 600,
	"moveTime": 1200
}
```

### Entity loot area
Not yet implemented

Currently designed to: loot airdrop, bombing area entity, airborne boos, etc.

### Forced loot area
Not yet implemented

Forced to process loot generation again in the area

### Extraction area
Not yet implemented

Provide special victory conditions

### Muteki area
Not yet implemented

Provide the same invulnerable effect as the lobby

### Capture area
Not yet implemented

Provide special victory conditions

## Zone shape entry

### 2D shape

- zoneShapeType: shape type
- start: starting position entry
- end: end position entry
- center: center point of the bottom surface of the zone
- dimension: varies according to the shape
```json
{
	"zoneShapeType": ZONE SHAPE TYPE
	"start": {
		"center": {
			START CENTER ENTRY
		},
		"dimension": {
			START DIMENSION ENTRY
		}
	},
	"end": {
		"center": {
			END CENTER ENTRY
		},
		"dimension": {
			END DIMENSION ENTRY
		}
	}
}
```

#### Start/End center

- centerType: "fixed" for fixed point, "previous" for previous zone point, "relative" for previous zone point and then offset
- fixed: _(available when centerType is "fixed")_ The coordinates of the center of the bottom surface of the zone
- previousZoneId: _(available when centerType is "previous" or "relative")_ The start and end entries use the zoneId to get the end/start coordinates of the previous zone respectively
- relative: _(available when centerType is "relative")_ Add this vector after getting the coordinates of the previous zone
- randomRange: After determining the coordinates, the x and z directions are offset in shorthand [-randomRange, randomRange]

#### Start/End dimension

- dimensionType: "fixed" for fixed dimension, "previous" for previous zone dimension, "relative" for previous zone dimension adjusted
- fixed: _(available when dimensionType is "fixed")_ Zone dimension, y direction is the height from the center point upwards
- previousZoneId: _(available when dimensionType is "previous" or "relative")_ The start and end entries use the zoneId to get the end/start dimension of the previous zone respectively
- relative: _(available when dimensionType is "relative")_ Add this vector after getting the previous zone dimension
- randomRange: After determining the dimension, randomly adjust the x and z directions [-randomRange, randomRange]
- scale: _(available when dimensionType is "previous" or "relative")_ After randomly adjusting the dimension, scale the x and z directions by scale times, scale is not less than 0

#### Circle

- zoneShapeType: "circle"
- "dimension": take dimension.x as the radius
```json
{
	"zoneShapeType": "circle",
	"start": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 0,
			"scale": 1.4142135623730951,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 1,
			"randomRange": 64.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 1,
			"scale": 0.5,
			"randomRange": 0.0
		}
	}
}
```

#### Square

- zoneShapeType: "square"
- dimension: take dimension.x as the half side length
```json
{
	"zoneShapeType": "square",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
			"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.000000,255.000000,128.000000",
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.000000,255.000000,128.000000",
			"randomRange": 0.0
		}
	}
}
```

#### 矩形

- zoneShapeType: "rectangle"
- dimension: take dimension.x, dimension.z as the half-length in the x and z directions
```json
{
	"zoneShapeType": "rectangle",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-30.000000,0.000000",
			"randomRange": 128.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.000000,20.000000,50.000000",
			"randomRange": 10.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-50.000000,0.000000",
			"randomRange": 64.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.000000,20.000000,50.000000",
			"randomRange": 20.0
		}
	}
}
```

#### Flat top regular hexagon

- zoneShapeType: "hexagon"
- dimension: take dimension.x as the radius of the circumscribed circle
```json
{
	"zoneShapeType": "hexagon",
	"start": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 0,
			"relative": "0.000000,0.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "relative",
			"previousZoneId": 0,
			"scale": 1.0,
			"relative": "-100.000000,-240.000000,-100.000000",
			"randomRange": 10.0
		}
	},
	"end": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 4,
			"relative": "0.000000,-10.000000,0.000000",
			"randomRange": 100.0
		},
		"dimension": {
			"dimensionType": "relative",
			"previousZoneId": 4,
			"scale": 1.0,
			"relative": "0.000000,10.000000,0.000000",
			"randomRange": 0.0
		}
	}
}
```

#### Spike regular polygon

- zoneShapeType: "polygon"
- dimension: take dimension.x as the radius of the circumscribed circle
- segments: the number of polygon edges, no less than 3
```json
{
	"zoneShapeType": "polygon",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "80.000000,2.000000,80.000000",
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.000000,-60.000000,0.000000",
			"randomRange": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "15.000000,4.000000,15.000000",
			"randomRange": 0.0
		}
	},
	"segments": 5
}
```

#### Star
Not implemented yet

#### Ellipse
Not implemented yet

#### Regular triangle
Not implemented yet

#### Irregular polygon
Not implemented yet

### 3D shape
Not implemented yet

#### Sphere

#### Hemisphere

#### Cube

#### Cuboid

#### Ellipse
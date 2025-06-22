### 二维判定形状

- zoneShapeType：形状类型
- start：起始位置词条
- end：终点位置词条
- center：区域底面中心点
- dimension：因形状而异
- rotation：在水平平面旋转区域
- allowBadShape：是否允许负维度，因形状而异
```json
{
	"zoneShapeType": 形状类型
	"start": {
		"center": {
			起始中心词条
		},
		"dimension": {
			起始维度词条
		},
		"rotation": {
			起始旋转词条
		}
	},
	"end": {
		"center": {
			终点中心词条
		},
		"dimension": {
			终点维度词条
		},
		"rotation": {
			终点旋转词条
		}
	},
	"allowBadShape": 启用坏形状
}
```

#### 起止中心

- centerType："fixed"固定点位，"previous"先前区域点位，"relative"取先前区域点位再偏移，"lockPlayer"锁定玩家位置
- fixed：_（centerType为"fixed"时可用）_ 区域底面中心坐标
- previousZoneId：_（centerType为"previous"或"relative"时可用）_ start、end词条分别使用区域id选定先前区域
- progress：_（centerType为"previous"或"relative"时可用）_ 范围[0,1]，选定区域开始到结束进度中某时刻
- relative：_(centerType为"relative"时可用)_ 在获取到先前区域坐标后加上该向量
- playerId：_(centerType为"lockPlayer"时可用)_ 在玩家列表里选定该id的玩家，0则表示随机，没找到则该区域生成失败
- selectStanding：_(centerType为"lockPlayer"时可用)_ 是否在未被淘汰玩家列表里锁定玩家位置
- randomRange：确定坐标后，x、z方向速记偏移[-randomRange, randomRange]
- playerCenterLerp：取坐标到玩家中心点的向量，将坐标加上该倍数的向量（例如设置为1，则等价于玩家中心点，设置为0.5，则为距离中点）

#### 起止维度

- dimensionType："fixed"固定维度，"previous"先前区域维度，"relative"先前区域维度再调整
- fixed：_（dimensionType为"fixed"时可用）_ 区域维度，y方向为中心点起往上的高度
- previousZoneId：_（dimensionType为"previous"或"relative"时可用）_ start、end词条分别使用区域id选定先前区域
- progress：_（centerType为"previous"或"relative"时可用）_ 范围[0,1]，选定区域开始到结束进度中某时刻
- relative：_(dimensionType为"relative"时可用)_ 在获取到先前区域维度后加上该向量
- randomRange：确定维度后，x、z方向随机调整[-randomRange, randomRange]
- scale：_（dimensionType为"previous"或"relative"时可用）_ 在随机调整维度后，x、z方向缩放 _scale_ 倍
- randomRange：确定坐标后，x、z方向速记偏移[-randomRange, randomRange]

#### 起止旋转
- rotationType："fixed"固定角度，"previous"先前区域角度，"relative"取先前区域角度再旋转，"lockPlayer"锁定玩家视角
- fixed：_（rotationType为"fixed"时可用）_ 区域Y轴旋转角度，正值为顺时针旋转
- previousZoneId：_（rotationType为"previous"或"relative"时可用）_ start、end词条分别使用区域id选定先前区域
- progress：_（rotationType为"previous"或"relative"时可用）_ 范围[0,1]，选定区域开始到结束进度中某时刻
- relative：_(rotationType为"relative"时可用)_ 在获取到先前区域旋转后加上该角度
- playerId：_(rotationType为"lockPlayer"时可用)_ 在玩家列表里选定该id的玩家，0则表示随机，没找到则该区域生成失败
- scale：_（rotationType为"previous"或"relative"时可用）_ 在随机调整角度后，角度缩放 _scale_ 倍
- randomRange：确定角度后，随机旋转[-randomRange, randomRange]

#### 坏形状
值为 _true_ 或 _false_ ，默认为false
- 若在生成区域时的预计算期间判断会出现维度为负，且不允许坏形状，则会至少进行正值校正

#### 圆形

- zoneShapeType: "circle"
- "dimension"：取dimension.x作为半径
> allowBadShape: 正值校正额外使用dimension.x绝对值作为dimension.z绝对值，dimension.x * dimension.z < 0时反转
```json
{
	"zoneShapeType": "circle",
	"start": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"progress": 1.0,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 0,
			"progress": 1.0,
			"scale": 1.414,
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 1,
			"progress": 0.0,
			"randomRange": 64.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 1,
			"progress": 0.0,
			"scale": 0.5,
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
double dimSq = dimension.x * dimension.z;  
boolean isZoneInverted = dimSq < 0;  
double xDist = center.x - checkPos.x;  
double zDist = center.z - checkPos.z;  
return (xDist * xDist + zDist * zDist) <= Math.abs(dimSq) != isZoneInverted;  
}
```

#### 方形

- zoneShapeType："square"
- dimension：取dimension.x作为半边长
> allowBadShape：正值校正额外使用dimension.x绝对值作为dimension.z绝对值，其余同矩形
```json
{
	"zoneShapeType": "square",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
			"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.0,255.0,128.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.0,255.0,128.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```

#### 矩形

- zoneShapeType："rectangle"
- dimension：取dimension.x，dimension.z作为x、z方向半边长
> allowBadShape：dimension.x和dimension.z各自反转一半区域，先判断dimension.x
```json
{
	"zoneShapeType": "rectangle",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-30.0,0.0",
			"randomRange": 128.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.0,20.0,50.0",
			"randomRange": 10.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-50.0,0.0",
			"randomRange": 64.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.0,20.0,50.0",
			"randomRange": 20.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
boolean invertX = dimension.x < 0;
boolean invertZ = dimension.z < 0;
boolean isWithinAbsX = Math.abs(finalCheckX) <= Math.abs(dimension.x); 
boolean isWithinAbsZ = Math.abs(finalCheckZ) <= Math.abs(dimension.z);
return (isWithinAbsX != invertX)  
        && (isWithinAbsZ != invertZ);
```

#### 平顶正六边形

- zoneShapeType："hexagon"
- dimension：取dimension.x作为外接圆半径
> allowBadShape：正值校正额外使用dimension.x绝对值作为dimension.z绝对值，取dimensin.x判断是否反转
```json
{
	"zoneShapeType": "hexagon",
	"start": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 0,
			"progress": 1.0,
			"relative": "0.0,0.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.2
		},
		"dimension": {
			"dimensionType": "relative",
			"previousZoneId": 0,
			"progress": 1.0,
			"scale": 1.0,
			"relative": "-100.0,-240.0,-100.0",
			"randomRange": 10.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 4,
			"progress": 0.0,
			"relative": "0.0,-10.0,0.0",
			"randomRange": 100.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "0.0,0.0,0.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
double rawRadius = dimension.x;
boolean isZoneInverted = rawRadius < 0;
if (effectiveRadius <= EPSILON) {
    return false;
}
if (distSq < effectiveApothem * effectiveApothem) { // 内接圆判断
    return !isZoneInverted;
}
if (distSq > effectiveRadius * effectiveRadius) { // 外接圆判断
    return isZoneInverted;  
}
// 立方体坐标系判定 (Cube Coordinates)
return (rq == 0 && rr == 0 && rs == 0) != isZoneInverted;
```

#### 尖顶正多边形

- zoneShapeType："polygon"
- dimension：取dimension.x作为外接圆半径
- segments：多边形边数，不小于3
> allowBadShape：正值校正额外使用dimension.x绝对值作为dimension.z绝对值，取dimensin.x判断是否反转
```json
{
	"zoneShapeType": "polygon",
	"start": {
		"center": {
			"centerType": "lockPlayer",
			"playerId": 0,
			"selectStanding": true,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "80.0,2.0,80.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "15.0,4.0,15.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false,
	"segments": 5
}
```
```java
double rawRadius = dimension.x;
boolean isZoneInverted = rawRadius < 0;
int expectedCrossProductSign = isZoneInverted ? -1 : 1;
if (effectiveRadius <= EPSILON) {
    return false;
}
if (distSq < effectiveApothem * effectiveApothem) { // 内接圆判断
    return !isZoneInverted;
}
if (distSq > effectiveRadius * effectiveRadius) { // 外接圆判断
    return isZoneInverted;
} 
// 遍历多边形的每条边，检查点是否始终位于所有边的同一侧
// 如果顶点是逆时针排列，点应始终位于所有边的“左侧”（期望叉积 >= 0）
// 如果是反转区域，点应始终位于所有边的“右侧”（期望叉积 <= 0）
	if (crossProduct * expectedCrossProductSign < -EPSILON) {
        return false;
    }
}
return true;
```

#### 星形

- zoneShapeType："star"
- dimension：取dimension.x作为外接圆半径，取dimension.z作为内接圆半径
- segments：多边形边数，不小于2
> allowBadShape：在dimension进行正值校正的基础上使用dimension.x和dimension.z较大者作为外接圆半径，取dimensin.x判断是否反转
```json
{
	"zoneShapeType": "star",
	"start": {
		"center": {
			"centerType": "lockPlayer",
			"playerId": 0,
			"selectStanding": true,
			"randomRange": 10.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "20.0,5.0,10.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": -360.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "15.0,4.0,15.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "relative",
			"previousZoneId": 7,
			"progress": 0.0,
			"scale": 1.0,
			"relative": 720.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false,
	"segments": 5
}
```
```java
double rawOuterRadius = dimension.x;
double rawInnerRadius = dimension.z;
if (effectiveOuterRadius <= EPSILON) {
	return false;
}
boolean isZoneInverted = rawOuterRadius < 0;
if (distSq > effectiveOuterRadius * effectiveOuterRadius + EPSILON) { // 外接圆判断
    return isZoneInverted;
}
if (distSq < effectiveInnerRadius * effectiveInnerRadius - EPSILON) { // 内接圆判断
    return !isZoneInverted;
}
// 卷绕数法判断点是否在星形内部
return (windingNumber == 0) == isZoneInverted;
```

#### 椭圆

- zoneShapeType："ellipse"
- dimension：取dimension.x作为半长轴，dimension.z作为半短轴
> allowBadShape：正值校正同矩形，dimension.x与dimension.z异号则反转
```json
{
	"zoneShapeType": "ellipse",
	"start": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"progress": 0.0,
			"randomRange": 10.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.0,1.5,12.8",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": -360.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"progress": 0.0,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 6,
			"progress": 0.0,
			"scale": 1.0,
			"randomRange": 0.0
		},
		"rotation": {
			"dimensionType": "relative",
			"previousZoneId": 6,
			"progress": 0.0,
			"scale": 1.0,
			"relative": 720,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
boolean isDimXNegative = dimension.x < 0;
boolean isDimZNegative = dimension.z < 0;
boolean isZoneInverted = isDimXNegative != isDimZNegative;
// 处理退化情况：点或线段
if (effectiveA <= EPSILON && effectiveB <= EPSILON) {
	return distFromCenterSq < EPSILON * EPSILON) != isZoneInverted;
} else if (effectiveA <= EPSILON) {
	return (Math.abs(x_rotated) < EPSILON) && (Math.abs(z_rotated) <= effectiveB) != isZoneInverted;
} else if (effectiveB <= EPSILON) { // 退化为X轴线段
	return (Math.abs(z_rotated) < EPSILON) && (Math.abs(x_rotated) <= effectiveA) != isZoneInverted;
if (distFromCenterSq <= minRadiusSq) { // 内接圆判断
    return !isZoneInverted;
}
if (distFromCenterSq >= maxRadiusSq) { // 外接圆判断
    return isZoneInverted;
}
return (result <= 1.0 + EPSILON) != isZoneInverted;
```

#### 不规则多边形
暂未实现

# English

### 2D shape

- zoneShapeType: shape type
- start: starting position entry
- end: end position entry
- center: center point of the bottom surface of the zone
- dimension: varies according to the shape
- rotation: rotate zone in horizontal plane
- allowBadShape: whether allow negative dimension, varies according to the shape
```json
{
	"zoneShapeType": ZONE SHAPE TYPE
	"start": {
		"center": {
			START CENTER ENTRY
		},
		"dimension": {
			START DIMENSION ENTRY
		},
		"rotation": {
			START ROTATION ENTRY
		}
	},
	"end": {
		"center": {
			END CENTER ENTRY
		},
		"dimension": {
			END DIMENSION ENTRY
		},
		"rotation": {
			END ROTATION ENTRY
		}
	},
	"allowBadShape": ALLOW BAD SHAPE
}
```

#### Start/End center

- centerType: "fixed" for fixed point, "previous" for previous zone point, "relative" for previous zone point and then offset
- fixed: _(available when centerType is "fixed")_ The coordinates of the center of the bottom surface of the zone
- previousZoneId: _(available when centerType is "previous" or "relative")_ The start and end entries use the zoneId to select the previous zone respectively
- progress: _(available when centerType is "previous" or "relative")_ The range is [0,1], the selected zone starts and ends at a certain moment in the progress
- relative: _(available when centerType is "relative")_ Add this vector after getting the coordinates of the previous zone
- playerId: _(available when centerType is "lockPlayer")_ Select the player with this id in the player list, 0 means random, if not found, the zone generation fails
- selectStanding: _(available when centerType is "lockPlayer")_ Whether to select the player's position in the list of non-eliminated players
- randomRange: After determining the coordinates, the x and z directions are offset in shorthand [-randomRange, randomRange]
- playerCenterLerp: Takes the vector from the current coordinate to the player center point, and adds that vector multiplied by this value to the coordinate (e.g., set to 1 is equivalent to the player center point, set to 0.5 is the midpoint).

#### Start/End dimension

- dimensionType: "fixed" for fixed dimension, "previous" for previous zone dimension, "relative" for previous zone dimension adjusted
- fixed: _(available when dimensionType is "fixed")_ Zone dimension, y direction is the height from the center point upwards
- previousZoneId: _(available when dimensionType is "previous" or "relative")_ The start and end entries use the zoneId to select the previous zone respectively
- progress: _(available when centerType is "previous" or "relative")_ The range is [0,1], the selected zone starts and ends at a certain moment in the progress
- relative: _(available when dimensionType is "relative")_ Add this vector after getting the previous zone dimension
- randomRange: After determining the dimension, randomly adjust the x and z directions [-randomRange, randomRange]
- scale: _(available when dimensionType is "previous" or "relative")_ After randomly adjusting the dimension, scale the x and z directions by _scale_ times

#### Start/End rotation
- rotationType: "fixed" for fixed angle, "previous" for previous zone angle, "relative" for previous zone angle and then rotate, "lockPlayer" to lock player's view direction
- fixed: _(available when rotationType is "fixed")_ The Y-axis rotation angle of the zone; positive values rotate clockwise
- previousZoneId: _(available when rotationType is "previous" or "relative")_ The start and end entries use the zoneId to select the previous zone respectively
- progress: _(available when rotationType is "previous" or "relative")_ The range is [0,1], the selected zone starts and ends at a certain moment in the progress
- relative: _(available when rotationType is "relative")_ Add this angle after getting the previous zone's rotation
- playerId: _(available when rotationType is "lockPlayer")_ Select the player with this id in the player list, 0 means random, if not found, the zone generation fails
- scale: _(available when rotationType is "previous" or "relative")_ After randomly adjusting the angle, scale the angle by _scale_ times
-  randomRange: After determining the angle, randomly rotate [-randomRange, randomRange]

#### Bad Shape
The value is _true_ or _false_, default it false
- During the pre-calculation phase of zone generation, if a negative dimension is found and _allowBadShape_ set to _false_, at least a positive correction will be performed

#### Circle

- zoneShapeType: "circle"
- "dimension": take dimension.x as the radius
> allowBadShape: Positive correction additionally uses the absolute value of dimension.x as the absolute value of dimension.z, Invert when dimension.x * dimension.z < 0
```json
{
	"zoneShapeType": "circle",
	"start": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"progress": 1.0,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 0,
			"progress": 1.0,
			"scale": 1.414,
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 1,
			"progress": 0.0,
			"randomRange": 64.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 1,
			"progress": 0.0,
			"scale": 0.5,
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
double dimSq = dimension.x * dimension.z;  
boolean isZoneInverted = dimSq < 0;  
double xDist = center.x - checkPos.x;  
double zDist = center.z - checkPos.z;  
return (xDist * xDist + zDist * zDist) <= Math.abs(dimSq) != isZoneInverted;  
}
```

#### Square

- zoneShapeType: "square"
- dimension: take dimension.x as the half side length
> allowBadShape: Positive correction additionally uses the absolute value of dimension.x as the absolute value of dimension.z. The others are same as rectangle
```json
{
	"zoneShapeType": "square",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
			"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.0,255.0,128.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.0,255.0,128.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```

#### Rectangle

- zoneShapeType: "rectangle"
- dimension: take dimension.x, dimension.z as the half-length in the x and z directions
> allowBadShape: Half of the zones for dimension.x and dimension.z are inverted.  Start by checking dimension.x.
```json
{
	"zoneShapeType": "rectangle",
	"start": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-30.0,0.0",
			"randomRange": 128.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.0,20.0,50.0",
			"randomRange": 10.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-50.0,0.0",
			"randomRange": 64.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "30.0,20.0,50.0",
			"randomRange": 20.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
boolean invertX = dimension.x < 0;
boolean invertZ = dimension.z < 0;
boolean isWithinAbsX = Math.abs(finalCheckX) <= Math.abs(dimension.x); 
boolean isWithinAbsZ = Math.abs(finalCheckZ) <= Math.abs(dimension.z);
return (isWithinAbsX != invertX)  
        && (isWithinAbsZ != invertZ);
```

#### Flat top regular hexagon

- zoneShapeType: "hexagon"
- dimension: take dimension.x as the radius of the circumscribed circle
> allowBadShape: Positive correction additionally uses the absolute value of dimension.x as the absolute value of dimension.z. Use dimensin.x to decide whether to invert
```json
{
	"zoneShapeType": "hexagon",
	"start": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 0,
			"progress": 1.0,
			"relative": "0.0,0.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.2
		},
		"dimension": {
			"dimensionType": "relative",
			"previousZoneId": 0,
			"progress": 1.0,
			"scale": 1.0,
			"relative": "-100.0,-240.0,-100.0",
			"randomRange": 10.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "relative",
			"previousZoneId": 4,
			"progress": 0.0,
			"relative": "0.0,-10.0,0.0",
			"randomRange": 100.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "0.0,0.0,0.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
double rawRadius = dimension.x;
boolean isZoneInverted = rawRadius < 0;
if (effectiveRadius <= EPSILON) {
    return false;
}
if (distSq < effectiveApothem * effectiveApothem) { // 内接圆判断
    return !isZoneInverted;
}
if (distSq > effectiveRadius * effectiveRadius) { // 外接圆判断
    return isZoneInverted;  
}
// 立方体坐标系判定 (Cube Coordinates)
return (rq == 0 && rr == 0 && rs == 0) != isZoneInverted;
```

#### Spike regular polygon

- zoneShapeType: "polygon"
- dimension: take dimension.x as the radius of the circumscribed circle
- segments: the number of polygon edges, no less than 3
> allowBadShape: Positive correction additionally uses the absolute value of dimension.x as the absolute value of dimension.z. Use dimensin.x to decide whether to invert
```json
{
	"zoneShapeType": "polygon",
	"start": {
		"center": {
			"centerType": "lockPlayer",
			"playerId": 0,
			"selectStanding": true,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "80.0,2.0,80.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "15.0,4.0,15.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": 0.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false,
	"segments": 5
}
```
```java
double rawRadius = dimension.x;
boolean isZoneInverted = rawRadius < 0;
int expectedCrossProductSign = isZoneInverted ? -1 : 1;
if (effectiveRadius <= EPSILON) {
    return false;
}
if (distSq < effectiveApothem * effectiveApothem) { // 内接圆判断
    return !isZoneInverted;
}
if (distSq > effectiveRadius * effectiveRadius) { // 外接圆判断
    return isZoneInverted;
} 
// 遍历多边形的每条边，检查点是否始终位于所有边的同一侧
// 如果顶点是逆时针排列，点应始终位于所有边的“左侧”（期望叉积 >= 0）
// 如果是反转区域，点应始终位于所有边的“右侧”（期望叉积 <= 0）
	if (crossProduct * expectedCrossProductSign < -EPSILON) {
        return false;
    }
}
return true;
```

#### Star

- zoneShapeType: "star"
- dimension: dimension.x is used as the radius of the circumscribed circle, and dimension.z is used as the radius of the inscribed circle
- segments: the number of polygon edges, must be no less than 2
> allowBadShape: Based on positive value correction in dimension, the larger of dimension.x and dimension.z is used as the radius of the circumscribed circle. Use dimensin.x to decide whether to invert
```json
{
	"zoneShapeType": "star",
	"start": {
		"center": {
			"centerType": "lockPlayer",
			"playerId": 0,
			"selectStanding": true,
			"randomRange": 10.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "20.0,5.0,10.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": -360.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "fixed",
			"fixed": "0.0,-60.0,0.0",
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "15.0,4.0,15.0",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "relative",
			"previousZoneId": 7,
			"progress": 0.0,
			"scale": 1.0,
			"relative": 720.0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false,
	"segments": 5
}
```
```java
double rawOuterRadius = dimension.x;
double rawInnerRadius = dimension.z;
if (effectiveOuterRadius <= EPSILON) {
	return false;
}
boolean isZoneInverted = rawOuterRadius < 0;
if (distSq > effectiveOuterRadius * effectiveOuterRadius + EPSILON) { // 外接圆判断
    return isZoneInverted;
}
if (distSq < effectiveInnerRadius * effectiveInnerRadius - EPSILON) { // 内接圆判断
    return !isZoneInverted;
}
// 卷绕数法判断点是否在星形内部
return (windingNumber == 0) == isZoneInverted;
```

#### Ellipse
- zoneShapeType: "ellipse"
- dimension: dimension.x is used as the semi-major axis, and dimension.z is used as the semi-minor axis.
> allowBadShape: Positive value correction is the same as for rectangles; if dimension.x and dimension.z have different signs, the shape is inverted.
```json
{
	"zoneShapeType": "ellipse",
	"start": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"progress": 0.0,
			"randomRange": 10.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "128.0,1.5,12.8",
			"randomRange": 0.0
		},
		"rotation": {
			"rotationType": "fixed",
			"fixed": -360.0,
			"randomRange": 0.0
		}
	},
	"end": {
		"center": {
			"centerType": "previous",
			"previousZoneId": 0,
			"progress": 0.0,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 6,
			"progress": 0.0,
			"scale": 1.0,
			"randomRange": 0.0
		},
		"rotation": {
			"dimensionType": "relative",
			"previousZoneId": 6,
			"progress": 0.0,
			"scale": 1.0,
			"relative": 720,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
boolean isDimXNegative = dimension.x < 0;
boolean isDimZNegative = dimension.z < 0;
boolean isZoneInverted = isDimXNegative != isDimZNegative;
// 处理退化情况：点或线段
if (effectiveA <= EPSILON && effectiveB <= EPSILON) {
	return distFromCenterSq < EPSILON * EPSILON) != isZoneInverted;
} else if (effectiveA <= EPSILON) {
	return (Math.abs(x_rotated) < EPSILON) && (Math.abs(z_rotated) <= effectiveB) != isZoneInverted;
} else if (effectiveB <= EPSILON) { // 退化为X轴线段
	return (Math.abs(z_rotated) < EPSILON) && (Math.abs(x_rotated) <= effectiveA) != isZoneInverted;
if (distFromCenterSq <= minRadiusSq) { // 内接圆判断
    return !isZoneInverted;
}
if (distFromCenterSq >= maxRadiusSq) { // 外接圆判断
    return isZoneInverted;
}
return (result <= 1.0 + EPSILON) != isZoneInverted;
```

#### Irregular polygon
Not implemented yet
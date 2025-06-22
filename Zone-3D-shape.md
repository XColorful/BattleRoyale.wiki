### 立体判定形状

#### 球

- zoneShapeType："sphere"
> allowBadShape：正值校正额外使用dimension.y绝对值作为dimension.x和dimension.z绝对值，维度含有奇数个负值则反转
```json
{
	"zoneShapeType": "sphere",
	"start": {
		"center": {
			"centerType": "lockPlayer",
			"playerId": 1,
			"selectStanding": true,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "10.0,10.0,10.0",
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
			"centerType": "relative",
			"previousZoneId": 0,
			"progress": 0.0,
			"relative": "0.0,5.0,0.0",
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 10,
			"progress": 0.0,
			"scale": 1.0,
			"randomRange": 0.0
		},
		"rotation": {
			"dimensionType": "fixed",
			"fixed": 0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
boolean isZoneInverted = Mth.sign(dimension.x) * Mth.sign(dimension.y) * Mth.sign(dimension.z) < 0;
return (xDist*xDist + yDist*yDist + zDist*zDist <= Math.abs(radiusSq)) != isZoneInverted;
```

#### 半球

#### 正方体

#### 长方体

```java
boolean invertX = dimension.x < 0;
boolean invertY = dimension.y < 0;
boolean invertZ = dimension.z < 0;
return (isWithinAbsX != invertX) && (isWithinAbsY != invertY) && (isWithinAbsZ != invertZ);
```

#### 椭球

# English

### 3D shape

#### Sphere

- zoneShapeType: "sphere"
> allowBadShape: Positive value correction additionally uses the absolute value of dimension.y as the absolute values for dimension.x and dimension.z. If the dimension contains an odd number of negative values, the shape is inverted.
```json
{
	"zoneShapeType": "sphere",
	"start": {
		"center": {
			"centerType": "lockPlayer",
			"playerId": 1,
			"selectStanding": true,
			"randomRange": 0.0,
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "fixed",
			"fixed": "10.0,10.0,10.0",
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
			"centerType": "relative",
			"previousZoneId": 0,
			"progress": 0.0,
			"relative": "0.0,5.0,0.0",
			"playerCenterLerp": 0.0
		},
		"dimension": {
			"dimensionType": "previous",
			"previousZoneId": 10,
			"progress": 0.0,
			"scale": 1.0,
			"randomRange": 0.0
		},
		"rotation": {
			"dimensionType": "fixed",
			"fixed": 0,
			"randomRange": 0.0
		}
	},
	"allowBadShape": false
}
```
```java
boolean isZoneInverted = Mth.sign(dimension.x) * Mth.sign(dimension.y) * Mth.sign(dimension.z) < 0;
return (xDist*xDist + yDist*yDist + zDist*zDist <= Math.abs(radiusSq)) != isZoneInverted;
```

#### Hemisphere

#### Cube

#### Cuboid

```java
boolean invertX = dimension.x < 0;
boolean invertY = dimension.y < 0;
boolean invertZ = dimension.z < 0;
return (isWithinAbsX != invertX) && (isWithinAbsY != invertY) && (isWithinAbsZ != invertZ);
```

#### Ellipsoid
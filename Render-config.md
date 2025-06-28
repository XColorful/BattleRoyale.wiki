# 渲染配置

## 单个配置

- id：渲染配置唯一id
- name：为该配置命名，可重复
- color：暂时没有功能
```json
{
	"id": 0,
	"name": "No limit",
	"color": "#FFFFFFAA",
	"block": {
		方块渲染配置
	},
	"zone": {
		区域渲染配置
	}
}
```

### 方块渲染配置

- itemRenderDistance：物资刷新方块渲染物品的最大距离
```json
"block": {
	"itemRenderDistance": 16.0
}
```

### 区域渲染配置

- useClientColor：所有区域使用固定颜色渲染，不影响透明度
- fixedColor：_(useClientColor为"true"时可用)_ 区域颜色，格式#RRGGBB
```json
"zone": {
	"useClientColor": true,
	"fixedColor": "#0000FF"
}
```

# English

## Single render config

- id: unique render id
- name: name the config, can be repeated
- color: no function for now
```json
{
	"id": 0,
	"name": "No limit",
	"color": "#FFFFFFAA",
	"block": {
		BLOCK RENDER CONFIG
	},
	"zone": {
		ZONE RENDER CONFIG
	}
}
```

### Block render config

- itemRenderDistance: The furthest distance at which items within loot block are rendered
```json
"block": {
	"itemRenderDistance": 16.0
}
```

### Zone render config

- useClientColor: All zones are rendered with fixed colors, has no impact on transparency
- fixedColor：_(available when useClientColor is "true")_ Zone color, format \#RRGGBB
```json
"zone": {
	"useClientColor": true,
	"fixedColor": "#0000FF"
}
```
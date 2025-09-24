### 特殊功能词条

#### 通用事件区

该区域功能仅为发送事件，供其他模组开发者监听事件
- zoneFuncType："event"
- protocol：自定义协议名称，建议优先通过该字符串筛选要处理的事件
- tag：自定义NBT数据
> UUID类型请**不要**使用 CompoundTag#putUUID()。应使用 **CompoundTag#putString(key, UUID#toString())** 写入，并用 **UUID.fromString(CompoundTag#getString(key))** 读取。
```json
{
	"zoneFuncType": "event",
	"moveDelay": 0,
	"moveTime": 20,
	"tickFrequency": 20,
	"tickOffset": -1,
	"protocol": "cbr:0.3.8",
	"tag": {
		"description": "Create event for other mod to subscribe",
		"boolTrue": "1b",
		"boolFalse": "0b",
		"float": "0.333f",
		"doubleType2": "0.8888888d",
		"longType1": "4294967294L",
		"int": "666666",
		"short": "25565s",
		"randomUUID": "a76d9652-a38a-42bf-a7df-0b307fdeb0ec",
		"tagInTag": {
			"additional data": "some structured data"
		}
	}
}
```

#### 实体刷新区
暂未实现

目前设计为：刷新补给箱，轰炸区，空降boos等

#### 强制刷新区
暂未实现

强制在区域内再次处理物资刷新

#### 撤离区
暂未实现

提供特殊胜利条件

#### 占领区
暂未实现

提供特殊胜利条件

# English

### Zone special function

#### Common event zone

This zone's function is only for sending events, allowing other mod developers to listen for them.
- zoneFuncType: "event"
- protocol: A custom protocol name. It's recommended to use this string to filter events to be processed.
- tag: Custom NBT data
> For UUID types, **do not** use CompoundTag#putUUID(). Instead, use **CompoundTag#putString(key, UUID#toString())** to write and **UUID.fromString(CompoundTag#getString(key))** to read.
```json
{
	"zoneFuncType": "event",
	"moveDelay": 0,
	"moveTime": 20,
	"tickFrequency": 20,
	"tickOffset": -1,
	"protocol": "cbr:0.3.8",
	"tag": {
		"description": "Create event for other mod to subscribe",
		"boolTrue": "1b",
		"boolFalse": "0b",
		"float": "0.333f",
		"doubleType2": "0.8888888d",
		"longType1": "4294967294L",
		"int": "666666",
		"short": "25565s",
		"randomUUID": "a76d9652-a38a-42bf-a7df-0b307fdeb0ec",
		"tagInTag": {
			"additional data": "some structured data"
		}
	}
}
```

#### Entity loot zone
Not yet implemented

#### Forced loot zone
Not yet implemented

Forced to process loot generation again in the area

#### Extraction zone
Not yet implemented

Provide special victory conditions

#### Capture zone
Not yet implemented

Provide special victory conditions
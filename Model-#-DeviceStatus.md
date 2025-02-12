# 定位设备状态

```json
{
    "t": 1716203731892,
    "battery": {
        "batteryLevel": 80
    },
    "connection": {
        "status": "ESTABLISHED"
    }
}
```

|参数名|类型|说明|
|---|---|---|
|t|timestamp(3)|状态采集时间|
|battery|object|电池信息|
|battery.batteryLevel|int|设备电量|
|connection|object|设备与平台间的连接信息, 如果设备状态未返回该属性, 说明该设备从未与平台通讯过|
|connection.status|enum|连接状态, 详见[连接状态表](#连接状态表)|

## 连接状态表
|状态码|状态含义|
|---|---|
|ESTABLISHED|连接已建立并正常工作中|
|CLOSED|连接已关闭|


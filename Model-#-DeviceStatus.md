# 定位设备状态

```json
{
    "t": 1716203731892,
    "battery": {
        "batteryLevel": 80
    },
    "connection": {
        "protocol": "jtt808-2013",
        "status": "ESTABLISHED"
    }
}
```

|参数名|类型|说明|
|---|---|---|
|t|timestamp(3)|状态采集时间|
|battery|object|电池信息, 如果该属性为```null```或不存在, 则表示该设备不使用电池供电或不支持电量上报, 也可能是因为该设备从未与平台通讯过, 如果是因为后者, ```connection```属性也为```null```或不存在|
|battery.batteryLevel|int|设备电量百分比|
|connection|object|设备与平台间的连接信息, 如果该属性```null```或不存在, 说明该设备从未与平台通讯过|
|connection.protocol|string|连接协议|
|connection.status|enum|连接状态, 详见[连接状态表](#连接状态表)|

## 连接状态表
|状态码|状态含义|
|---|---|
|ESTABLISHED|连接已建立并正常工作中|
|CLOSED|连接已关闭|


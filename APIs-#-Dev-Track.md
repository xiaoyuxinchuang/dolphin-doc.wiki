## Reqeust

### URL

```url
GET https://api.dolphin.xiaoyuxinchuang.com/device/track?deviceId=1[ &accpetType=GCJ02 ][ &after=1716046604171 | &before=1716046604171 ][ &limit=1000 ]
```

```url
wss://api.dolphin.xiaoyuxinchuang.com/ws/device/track?deviceId=1[ &accpetType=GCJ02 ][ &after=1716046604171 ][ &limit=1000 ]
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|deviceId|string|定位设备ID|是|无|
|accpetType|enum|要查询的轨迹类型, 即坐标类型, 参考[坐标](Model-%23-Coordinate)|否|GCJ02|
|after|timestamp(3)|时间戳, 用于返回指定时刻(不含)之后的轨迹, 不可与```before```共存|否|无|
|before|timestamp(3)|时间戳, 用于返回指定时刻(不含)之前的轨迹, 不可与```after```共存|否|无|
|limit|number|用于限制返回的数据量|否|1000|

* GET模式时,  若```before```和```after```都不传值则使用```before```模式, 查询当前时刻之前```limit```条历史轨迹
* WebSocket模式时, 仅支持```after```模式, 若不传值则```after```的默认值为当前时刻
* WebSocket模式时, 当有新轨迹数据时会自动推送, 为防止长时间没有轨迹数据导致链接关闭, 客户端可以定期发送文本`ping`以保持链接, 发送间隔应大于1分钟

## Response

```json
{
    "type": "GCJ02",
    "track": [
        {
            "t": 1716046704171,
            "c": "122.234567,34.452123,12.001",
            "v": "0.000",
            "d": "0.000000"
        },
        {
            "t": 1716046714171,
            "c": "122.234567,34.452123,12.001",
            "v": "0.000",
            "d": "0.000000"
        },
        {
            "t": 1716046724171,
            "c": "122.234567,34.452123,12.001",
            "v": "0.000",
            "d": "0.000000"
        },
        {
            "t": 1716046734171,
            "c": "122.234567,34.452123,12.001",
            "v": "0.000",
            "d": "0.000000"
        }
    ]
}
```

 参考: [轨迹对象](Model-%23-Track)
 
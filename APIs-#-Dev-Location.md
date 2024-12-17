## Reqeust

### URL

```http
GET https://api.dolphin.xiaoyuxinchuang.com/device/location?deviceId=1
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|deviceId|string|定位设备ID|是|无|

## Response

```json
{
    "t": 1716046704171,
    "c": "122.234567,34.452123,12.001",
    "ct": "GCJ02",
    "v": "0.000",
    "d": "0.000000"
}
```

参考[位置对象](Model-%23-Location)
 
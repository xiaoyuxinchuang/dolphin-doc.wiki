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
    "c": "122.23,34.452,12",
    "ct": "GCJ02",
    "v": 1000,
    "d": 90000000
}
```

参考[位置对象](Model-%23-Location)
 
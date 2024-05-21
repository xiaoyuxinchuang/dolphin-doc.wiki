## Reqeust

### URL

```http
POST https://api.dolphin.xiaoyuxinchuang.com/asset/bindDevice
```

### Body

```
application/x-www-form-urlencoded or multipart/form-data
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|assetId|number|待绑定设备的监控对象ID|是|无|
|deviceId|number|待绑定的设备ID|是|无|

## Response

```json
{
    "id": 1,
    "name": "手持北斗终端",
    "model": "A123456"
}
```

参考: [定位设备对象](Model-%23-DEV-Device)

## Reqeust

### URL

```http
GET https://api.dolphin.xiaoyuxinchuang.com/device?deviceId=1
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|deviceId|string|定位设备ID|是|无|

## Response

```json
{
    "id": "1",
    "name": "手持北斗终端",
    "model": "A123456",
    "description": "备注",
    "tenantId": "1",
    "createdBy": "user123",
    "lastModifiedBy": "user123",
    "createdDate": 1715861439000,
    "lastModifiedDate": 1715863016750,
    "status": {
        "batteryLevel": 80,
        "t": 1716203731892
    }
}
```

参考: [定位设备对象-基础属性](Model-%23-Device#基础属性) ([基础属性](Model-%23-Device#基础属性) + [详情属性](Model-%23-Device#详情属性))

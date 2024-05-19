## Reqeust

### URL

```http
GET https://api.dolpin.xiaoyunxinchuang.com/device?deviceId=1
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
}
```

参考: [定位设备对象](Model-%23-DEV-Device)

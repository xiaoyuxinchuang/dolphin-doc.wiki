## Reqeust

### URL

```http
GET https://api.dolphin.xiaoyuxinchuang.com/asset?assetId=1
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|assetId|string|监控对象ID|是|无|

## Response

```json
{
    "id": "1",
    "type": "person",
    "name": "小美",
    "deviceId": "1",
    "avatarId": "1",
    "description": "场内工作人员",
    "fullName": "韩梅梅",
    "gender": "FEMALE",
    "mobile": "18812345678",
    "deviceId": "1",
    "tenantId": "1",
    "createdBy": "user123",
    "lastModifiedBy": "user123",
    "createdDate": 1715861439000,
    "lastModifiedDate": 1715863016750
}
```

 参考: [监控对象](Model-%23-Asset)
 
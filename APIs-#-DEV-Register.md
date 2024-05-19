## Reqeust

### URL

```http
POST https://api.dolpin.xiaoyunxinchuang.com/device/register
```

### Body

```json
{
    "name": "手持北斗终端",
    "model": "A123456",
    "description": "备注",
}
```

参考: [定位设备对象](Model-%23-DEV-Device)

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

## Reqeust

### URL

```http
POST https://api.dolphin.xiaoyuxinchuang.com/deviceType
```

### Body

```json
{
    "id": "1",
    "type": "手持终端",
}
```

* ```id```不传表示新增, 传表示修改
* 更多信息请参考: [设备类型](Model-%23-DeviceType)

## Response

```json
{
    "id": "1",
    "type": "手持终端",
    "tenantId": "1",
    "createdBy": "root",
    "lastModifiedBy": "root",
    "createdDate": 1735406603833,
    "lastModifiedDate": 1735406603833
}
```

参考: [设备类型](Model-%23-DeviceType)

## Reqeust

### URL

```http
POST https://api.dolpin.xiaoyunxinchuang.com/asset
```

### Body

```json
{
    "id": "1",
    "type": "person",
    "name": "小美",
    "deviceId": "1",
    "description": "场内工作人员",
    "fullName": "韩梅梅",
    "gender": "FEMALE",
    "mobile": "18812345678",
    "deviceId": "1"
}
```
* 如希望直接绑定或换绑定位设备, 则直接在```deviceId```传入要绑定的设备ID
* 如果不传```deviceId```, 则不会变更绑定的定位设备
* 解绑定位设备请使用[解绑定位设备](APIs-%23-ASSET-UnbindDevice)
* 其他属性参考: [监控对象](Model-%23-ASSET-Asset)

## Response

```json
{
    "id": "1",
    "type": "person",
    "name": "小美",
    "deviceId": "1",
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

* 对于已绑定定位设备的监控对象, 即使请求不传入```deviceId```, 响应也会返回当前绑定的```deviceId```
* 其他属性参考: 参考: [监控对象](Model-%23-ASSET-Asset)

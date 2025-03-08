## Reqeust

### URL

```http
GET https://api.dolphin.feiyustar.com/device?deviceId=1
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|deviceId|string|定位设备ID|是|无|

## Response

```json
{
    "id": "1",
    "registryId": "TESTDEV001",
    "name": "便携式北斗定位终端",
    "typeId": "1",
    "coordinateType": "WGS84",
    "description": "测试用, 终端ID: TESTDEV001",
    "allowDuplicateRegistration": false,
    "allowRegisterByPhoneNumber": false,
    "allowAnonymousRequest": false,
    "pingWithPositionRequest": false,
    "tenantId": "1",
    "createdBy": "root",
    "lastModifiedBy": "root",
    "createdDate": 1735406603833,
    "lastModifiedDate": 1735406603833,
    "status": {
        "t": 1716203731892,
        "battery": {
            "batteryLevel": 80
        },
        "connection": {
            "protocol": "jtt808-2013",
            "status": "ESTABLISHED"
        }
    }
}
```

参考: [定位设备对象](Model-%23-Device) ([基础属性](Model-%23-Device#基础属性) + [详情属性](Model-%23-Device#详情属性))

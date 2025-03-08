## Reqeust

> * 本接口用于将定位设备的基础信息录入系统, 并非注册, 注册由设备通过JTT808协议自行完成
> * 设备必须先由本接口录入, 才能注册

### URL

```http
POST https://api.dolphin.feiyustar.com/device
```

### Body

```json
{
    "registryId": "TESTDEV001",
    "typeId": 1,
    "coordinateType": "WGS84",
    "name": "便携式北斗定位终端",
    "description": "测试用, 终端ID: TESTDEV001",
    "allowDuplicateRegistration": false,
    "allowRegisterByPhoneNumber": false,
    "allowAnonymousRequest": false,
    "pingWithPositionRequest": false
}
```

* 更多信息请参考: [定位设备对象](Model-%23-Device)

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
    "lastModifiedDate": 1735406603833
}
```

参考: [定位设备对象](Model-%23-Device)

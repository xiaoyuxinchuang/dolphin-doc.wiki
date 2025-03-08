# 定位设备

## 基础属性

> 返回值类型为 ```Devide``` 的接口, 只有基础属性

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

|参数名|类型|说明|
|---|---|---|
|id|string|设备ID|
|registryId|string|设备注册码(即JTT808标准中的终端ID, 由终端制造商提供, 用于终端注册)|
|name|string|设备名称|
|typeId|string|设备类型ID, 参考[设备类型](Model-%23-DeviceType)|
|coordinateType|enum|该设备上报位置坐标的格式, 参考[坐标-系统支持的大地坐标系类型](Model-%23-Coordinate#系统支持的大地坐标系类型)|
|description|string|设备的一些附加说明|
|allowDuplicateRegistration|boolean|允许终端重复注册|
|allowRegisterByPhoneNumber|boolean|允许终端通过手机号注册|
|allowAnonymousRequest|boolean|允许终端匿名报文(必需开启允许终端通过手机号注册)|
|pingWithPositionRequest|boolean|允许设备不发送Ping请求, 而是通过位置上报请求更新心跳数据|
|tenantId|string|所属租户ID|
|createdBy|string|创建人|
|lastModifiedBy|string|最后修改人|
|createdDate|timestamp(3)|创建时间|
|lastModifiedDate|timestamp(3)|最后修改时间|

## 详情属性

> 返回值类型为 ```DevideDetails``` 的接口, 在基础属性的基础上增加以下属性, 如果设备详情未返回该属性, 说明该设备从未与平台通讯过

```json
{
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

|参数名|类型|说明|
|---|---|---|
|status|object|[定位设备状态](Model-%23-DeviceStatus)|

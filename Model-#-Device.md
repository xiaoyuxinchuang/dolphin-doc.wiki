# 定位设备

## 基础属性

> 返回值类型为 ```Devide``` 的接口, 只有基础属性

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
    "lastModifiedDate": 1715863016750
}
```

|参数名|类型|说明|
|---|---|---|
|id|string|设备ID|
|name|string|设备名称|
|model|string|设备型号|
|description|string|设备的一些附加说明|
|tenantId|string|所属租户ID|
|createdBy|string|创建人|
|lastModifiedBy|string|最后修改人|
|createdDate|timestamp(3)|创建时间|
|lastModifiedDate|timestamp(3)|最后修改时间|
|status.batteryLevel|timestamp(3)|最后修改时间|
|lastModifiedDate|timestamp(3)|最后修改时间|

## 详情属性

> 返回值类型为 ```DevideDetails``` 的接口, 在基础属性的基础上增加以下属性

```json
{
    "status": {
        "batteryLevel": 80,
        "t": 1716203731892
    }
}
```

|参数名|类型|说明|
|---|---|---|
|status|object|[定位设备状态](Model-%23-DeviceStatus)|

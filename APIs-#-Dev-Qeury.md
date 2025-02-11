## Reqeust

### URL

```http
GET https://api.dolphin.feiyustar.com/device/query?pageNum=0&pageSize=10[&name=北斗&model=A123456]
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|name|string|定位设备名称, 模糊匹配|否|无|
|model|string|定位设备型号, 模糊匹配|否|无|

## Response

```json
{
    "rows": [
        {
            "id": "1",
            "registryId": "TESTDEV001",
            "name": "便携式北斗定位终端",
            "typeId": "1",
            "coordinateType": "WGS84",
            "description": "测试用, 终端ID: TESTDEV001",
            "allowDuplicateRegistration": false,
            "tenantId": "1",
            "createdBy": "root",
            "lastModifiedBy": "root",
            "createdDate": 1735406603833,
            "lastModifiedDate": 1735406603833
        }
    ],
    "pageNum": 0,
    "pageSize": 10,
    "total": 1
}
```

参考: [定位设备对象](Model-%23-Device)

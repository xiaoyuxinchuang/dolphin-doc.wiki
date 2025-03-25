## Reqeust

### URL

```http
GET https://api.dolphin.feiyustar.com/geofence/list?pageNum=0&pageSize=10
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|pageNum|int|页码, 从0开始|是|无|
|pageSize|int|每页数据量|是|无|

## Response

```json
{
    "rows": [
        {
            "id": "1",
            "name": "安全区",
            "description": "一块可以供人员休息的区域",
            "type": "INCLUSION",
            "vertices": [
                "120.000001,22.182934",
                "121.000001,22.182934",
                "121.000001,24.182934",
                "120.000001,24.182934"
            ],
            "tenantId": "1",
            "createdBy": "root",
            "lastModifiedBy": "root",
            "createdDate": 1716822033787,
            "lastModifiedDate": 1716822407827
        }
    ],
    "pageNum": 0,
    "pageSize": 10,
    "total": 1
}
```

参考: [定位设备对象](Model-%23-Device)

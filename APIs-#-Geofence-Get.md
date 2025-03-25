## Reqeust

### URL

```http
GET https://api.dolphin.feiyustar.com/geofence?geofenceId=1
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|geofenceId|string|地理围栏ID|是|无|

* 更多信息请参考: [地理围栏对象](Model-%23-Geofence)

## Response

```json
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
```

参考: [地理围栏对象](Model-%23-Geofence)

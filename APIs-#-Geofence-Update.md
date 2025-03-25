## Reqeust

### URL

```http
PUT https://api.dolphin.feiyustar.com/geofence
```

### Body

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
    ]
}
```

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

## Reqeust

### URL

```http
GET https://api.dolpin.xiaoyunxinchuang.com/device/query?pageNum=0&pageSize=10[&name=北斗&model=A123456]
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
            "name": "手持北斗终端",
            "model": "A123456",
            "description": "备注",
            "tenantId": "1",
            "createdBy": "user123",
            "lastModifiedBy": "user123",
            "createdDate": 1715861439000,
        }
    ],
    "pageNum": 0,
    "pageSize": 10,
    "total": 1
}
```

参考: [定位设备对象](Model-%23-DEV-Device)

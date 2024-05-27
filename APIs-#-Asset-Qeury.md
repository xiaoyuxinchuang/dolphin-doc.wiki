## Reqeust

### URL

```http
GET https://api.dolphin.xiaoyuxinchuang.com/asset/query?pageNum=0&pageSize=10[&name=小美&type=person,plane]
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|name|string|监控对象名称, 模糊匹配|否|无|
|type|string[]|监控对象类型, 精确匹配, 多个```,```分隔, 不传查所有|否|无|

## Response

```json
{
    "rows": [
        {
            "id": "1",
            "type": "person",
            "name": "小美",
            "avatarId": "1",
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
    ],
    "pageNum": 0,
    "pageSize": 10,
    "total": 1
}
```

 参考: [监控对象](Model-%23-Asset)
 
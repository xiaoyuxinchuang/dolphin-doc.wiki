# 地理围栏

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

|参数名|类型|说明|
|---|---|---|
|id|string|地理围栏ID|
|name|string|名称|
|description|string|描述|
|type|enum|地理围栏类型,参考[围栏类型表](#围栏类型表)|
|vertices|string[]|地理围栏的顶点坐标, 仅支持WGS84坐标系|
|tenantId|string|所属租户ID|
|createdBy|string|创建人|
|lastModifiedBy|string|最后修改人|
|createdDate|timestamp(3)|创建时间|
|lastModifiedDate|timestamp(3)|最后修改时间|

## 围栏类型表
|参数名|类型|说明|
|---|---|---|
|INCLUSION|包容型围栏|代表“禁出区”|
|EXCLUSION|排斥型围栏|代表“禁入区”|
 

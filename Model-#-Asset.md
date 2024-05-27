# 监控对象

本系统支持多种类型的监控对象, 不同监控对象用```type```区分, 下文将分别介绍基础属性和各类对象特用的属性.

## 基础属性

```json
{
    "id": "1",
    "type": "person",
    "name": "小帅",
    "avatarId": "1",
    "deviceId": "1",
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
|id|string|监控对象ID|
|type|string|监控对象类型|
|name|string|监控对象名称|
|avatarId|string|监控对象图标, 为空时前端自行按`type`显示各类型的默认图标|
|deviceId|string|监控对象绑定的定位设备ID, 如为```null```或无此字段表示尚未绑定定位设备|
|description|string|监控对象的一些附加说明|
|tenantId|string|所属租户ID|
|createdBy|string|创建人|
|lastModifiedBy|string|最后修改人|
|createdDate|timestamp(3)|创建时间|
|lastModifiedDate|timestamp(3)|最后修改时间|

## 人员

```json
{
    "type": "person",
    "fullName": "韩梅梅",
    "gender": "FEMALE",
    "mobile": "18812345678"
}
```

|参数名|类型|说明|
|---|---|---|
|fullName|string|姓名|
|gender|enum|性别, ```MALE```, ```FEMALE```, ```NAN```|
|mobile|string|手机号|

## 固定翼飞机

```json
{
    "type": "plane",
    "tailNumber": "B-1732"
}
```

|参数名|类型|说明|
|---|---|---|
|tailNumber|string|航空器注册号|

## 无人机

```json
{
    "type": "drone",
    "tailNumber": "B-1732"
}
```

|参数名|类型|说明|
|---|---|---|
|tailNumber|string|航空器注册号|

## 无法分类的其他物品

```json
{
    "type": "item"
}
```

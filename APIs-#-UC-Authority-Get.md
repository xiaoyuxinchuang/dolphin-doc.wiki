## Request

### Url

```http
GET https://uc.dolpin.xiaoyunxinchuang.com/user/authority
```

## Response

```json
[
    {
        "authority": "ASSERT_RW",
        "name": "监控对象读写权限",
        "description": "可以新增, 修改和删除监控对象"
    },
    {
        "authority": "DEV_R",
        "name": "定位设备只读权限",
        "description": "可以使用已绑定的定位设备, 但不可新增, 修改和删除"
    }
]
```

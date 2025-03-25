# 身份验证

系统采用OAuth2.0作为身份验证方式, 首先通过获取Token接口获取Token, Token是一个字符串, 如```e25a052c-2ac2-44f1-a4a2-4ffa52f54636```, 访问其他接口时, 在请求头添加

```http
Authorization: bearer e25a052c-2ac2-44f1-a4a2-4ffa52f54636
```

GET请求时, 如果不方便使用请求头, 也可使用query参数`access_token`来传递Token, 使用此方式传递Token时无需```bearer```前缀

```url
GET https://example.com/path?access_token=e25a052c-2ac2-44f1-a4a2-4ffa52f54636
```

# 国际化

在请求头中包含```Accept-Language:zh-cn```即可实现国际化, 可接受的语言代码有```zh-cn```, ```en-us```

# 数据模型定义

* [定位设备](Model-%23-Device)
* [定位设备状态](Model-%23-DeviceStatus)
* [监控对象](Model-%23-Asset)
* [轨迹对象](Model-%23-Track)
* [位置对象](Model-%23-Location)
* [坐标](Model-%23-Coordinate)
* [头像](Model-%23-Avatar)
* [设备类型](Model-%23-DeviceType)
* [地理围栏对象](Model-%23-Geofence)

# APIs

## OAuth 2.0

* [获取Token](APIs-%23-OAuth2-Grant)
* [检查Token](APIs-%23-OAuth2-Introspect)

## 用户中心

* [用户注册](APIs-%23-UC-Sign-Up)
* [获取短信验证码](APIs-%23-UC-SMS-Code-Get)
* [获取用户权限列表](APIs-%23-UC-Authority-Get)

## 文件服务

* [上传文件](APIs-%23-File-Upload)
* [下载文件](APIs-%23-File-Download)

## 头像

* [创建头像](APIs-%23-Avatar-Create)
* [下载头像](APIs-%23-Avatar-Get)
* [更新头像](APIs-%23-Avatar-Update)
* [删除头像](APIs-%23-Avatar-Delete)

## 定位设备管理

* [创建定位设备](APIs-%23-Dev-Create)
* [按ID查询定位设备](APIs-%23-Dev-Get)
* [修改定位设备](APIs-%23-Dev-Update)
* [删除定位设备](APIs-%23-Dev-Delete)
* [分页查询定位设备](APIs-%23-Dev-Qeury)
* [按ID获取位设备当前定位信息](APIs-%23-Dev-Location)
* [按ID获取位设备活动轨迹(支持WebSocket)](APIs-%23-Dev-Track)

## 监控对象管理

* [创建监控对象](APIs-%23-Asset-Create)
* [按ID查询监控对象](APIs-%23-Asset-Get)
* [修改监控对象](APIs-%23-Asset-Update)
* [删除监控对象](APIs-%23-Asset-Delete)
* [分页查询监控对象](APIs-%23-Asset-Qeury)
* [上传/更新监控对象图标](APIs-%23-Asset-Avatar-Update)
* [移除监控对象图标](APIs-%23-Asset-Avatar-Remove)
* [绑定/更换绑定定位设备](APIs-%23-Asset-Device-Bind)
* [解绑定位设备](APIs-%23-Asset-Device-Unbind)
* [按ID获取监控对象当前定位信息](APIs-%23-Asset-Location)
* [按ID获取监控对象活动轨迹(支持WebSocket)](APIs-%23-Asset-Track)


## 设备类型管理

* [创建设备类型](APIs-%23-DevType-Create)
* [按ID查询设备类型](APIs-%23-DevType-Get)
* [修改设备类型](APIs-%23-DevType-Update)
* [删除设备类型](APIs-%23-DevType-Delete)
* [列出所有设备类型](APIs-%23-DevType-List)

## 地理围栏

* [创建地理围栏](APIs-%23-Geofence-Create)
* [按ID查询地理围栏](APIs-%23-Geofence-Get)
* [修改地理围栏](APIs-%23-Geofence-Update)
* [删除地理围栏](APIs-%23-Geofence-Delete)
* [分页查询地理围栏](APIs-%23-Geofence-Qeury)

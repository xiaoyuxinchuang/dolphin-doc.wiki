# Token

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

* [定位设备对象](Model-%23-DEV-Device)
* [监控对象](Model-%23-ASSET-Asset)
* [轨迹对象](Model-%23-Track)
* [位置对象](Model-%23-Location)
* [坐标](Model-%23-Coordinate)

# APIs

## OAuth 2.0

* [获取Token(支持一键注册)](APIs-%23-OAuth2-Grant)
* [检查Token](APIs-%23-OAuth2-Introspect)

## 用户中心

* [用户注册](APIs-%23-UC-Sign-Up)
* [获取短信验证码](APIs-%23-UC-SMS-Code-Get)
* [获取用户权限列表](APIs-%23-UC-Authority-Get)

## 文件服务

* [上传文件](APIs-%23-File-Upload)
* [下载文件](APIs-%23-File-Download)

## 定位设备管理

* [新增定位设备](APIs-%23-DEV-Register)
* [删除定位设备](APIs-%23-DEV-Unregister)
* [分页查询定位设备](APIs-%23-DEV-Qeury)
* [按ID查询定位设备](APIs-%23-DEV-Get)
* [按ID获取位设备当前定位信息](APIs-%23-DEV-Location)
* [按ID获取位设备活动轨迹(支持WebSocket)](APIs-%23-DEV-Track)

## 监控对象管理

* [新增/修改监控对象(可直接绑定/更换绑定定位设备)](APIs-%23-ASSET-SaveOrUpdate)
* [分页查询监控对象](APIs-%23-ASSET-Qeury)
* [按ID查询监控对象](APIs-%23-ASSET-Get)
* [删除查询监控对象](APIs-%23-ASSET-Delete)
* [绑定/更换绑定定位设备](APIs-%23-ASSET-BindDevice)
* [解绑定位设备](APIs-%23-ASSET-UnbindDevice)
* [按ID获取监控对象当前定位信息](APIs-%23-ASSET-Location)
* [按ID获取监控对象活动轨迹(支持WebSocket)](APIs-%23-ASSET-Track)

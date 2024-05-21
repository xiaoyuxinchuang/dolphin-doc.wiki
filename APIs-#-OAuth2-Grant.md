## Request

### Url

```http
POST https://uc.dolphin.xiaoyuxinchuang.com/oauth2/token
```

### Authorization

Client Basic Auth, 在```Authorization```头传入验证信息, 验证信息格式: ```Basic Base64({clientId}:{clientSecret})```

例如
```http
Authorization: Basic ZGVmYXVsdDoxMjM=
```

### Body

```
application/x-www-form-urlencoded or multipart/form-data
```

#### 初次获取

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|grant_type|enum|验证模式, 此处固定为```password```|是|无|
|username|string|用户名、邮箱、手机号任意一种|是|无|
|password|string|密码或短信验证码|是|无|
|scope|string|申请的权限范围, 多个空格分隔, 目前无需传值|否|无|

#### 续期

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|grant_type|enum|验证模式, 此处固定为```refresh_token```|是|无|
|refresh_token|string|尚未过期的```refresh_token```|是|无|
|scope|string|续期的权限范围, 多个空格分隔, 且不可超出初次获取时的权限范围, 目前无需传值|否|无|

## Response

```json
{
    "access_token": "3aebdf85-27fb-4455-80d5-009626b6d6b0",
    "token_type": "Bearer",
    "refresh_token": "a872f3a8-d44a-4dc2-a495-bb1a63b33a09",
    "expires_in": 299,
    "scope": "DEFAULT"
}
```

|属性名|类型|说明|
|---|---|---|
|access_token|string|用于调用业务接口的```AccessToken```|
|token_type|enum|```AccessToken```类型, 调用业务接口时作为```Authorization```头的前缀, 例如上面```Response```示例在请求业务接口时应传递 ```Authorization: Bearer 3aebdf85-27fb-4455-80d5-009626b6d6b0```|
|access_token|string|用于续期的```RefreshToken```|
|expires_in|int|```AccessToken```的有效期, 单位: 秒|
|scope|string|```AccessToken```的权限范围, 多个用空格分隔, 如果申请Token时没有传入```scope```参数, 则响应中也不会有此属性|

* 未注册的用户使用短信验证码申请token时, 如系统开启手机一键注册功能, 则会自动注册新用户并颁发token.
* ```AccessToken```的有效期很短, 目前设置为5分钟; ```RefreshToken```的有效期很长, 目前设置为7天. 所以每次使用```AccessToken```前都应检查```AccessToken```有效期, 若已过期或剩余有效时间小于1分钟, 则应及时续期.
* 更多说明请参考[RFC6749 Section-4 Obtaining Authorization](https://datatracker.ietf.org/doc/html/rfc6749#section-4)
## Request

### Url

```
POST https://uc.dolpin.xiaoyunxinchuang.com/oauth2/token
```

### Body

```
application/x-www-form-urlencoded or multipart/form-data
```

* 初次获取

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|grant_type|enum|验证模式, 此处固定为```password```|是|无|
|username|string|用户名、邮箱、手机号任意一种|是|无|
|password|string|密码或短信验证码|是|无|

> 未注册的用户使用短信验证码申请token时, 如系统开启手机一键注册功能, 则会自动注册新用户并颁发token

* 续期

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|grant_type|enum|验证模式, 此处固定为```refresh_token```|是|无|
|refresh_token|string|尚未过期的```refresh_token```|是|无|

## Response

```json
{
    "access_token": "3aebdf85-27fb-4455-80d5-009626b6d6b0",
    "token_type": "bearer",
    "refresh_token": "a872f3a8-d44a-4dc2-a495-bb1a63b33a09",
    "expires_in": 86399,
    "scope": "DEFAULT"
}
```
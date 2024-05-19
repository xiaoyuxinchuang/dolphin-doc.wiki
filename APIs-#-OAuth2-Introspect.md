> <b>【注意】</b>客户端应通过[获取Token](APIs-%23-OAuth2-Grant)接口的调用时间 + ```expires_in```来自行计算Token过期时间, 所以通常情况下不应使用此接口.

## Request

### Url

```http
POST https://uc.dolpin.xiaoyunxinchuang.com/oauth2/introspect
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

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|token|string|待检查的Token, 可以是```AccessToken```或```RefreshToken```|是|无|

## Response

### AccessToken

```json
{
    "active": true,
    "sub": "org",
    "aud": [
        "default"
    ],
    "nbf": 1716105560,
    "iss": "http://localhost:8080",
    "exp": 1716105861,
    "iat": 1716105561,
    "jti": "ae4ede4e-39f5-48d7-b00b-ddf1f65fa6fe",
    "client_id": "default",
    "token_type": "Bearer"
}
```
### RefreshToken


```json
{
    "active": true,
    "client_id": "default",
    "iat": 1716094595,
    "exp": 1716699395
}
```

响应格式请参考: [RFC7662 Section 2.2 Introspection Response](https://datatracker.ietf.org/doc/html/rfc7662#section-2.2)

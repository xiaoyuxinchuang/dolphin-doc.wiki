# Token

系统采用OAuth2.0作为身份验证方式, 首先通过获取Token接口获取Token, Token是一个字符串, 如```e25a052c-2ac2-44f1-a4a2-4ffa52f54636```, 访问其他接口时, 在请求头添加```Authorization:bearer e25a052c-2ac2-44f1-a4a2-4ffa52f54636```

# 国际化

在请求头中包含```Accept-Language:zh-cn```即可实现国际化, 可接受的语言代码有```zh-cn```, ```en-us```

# APIs

## User Center

* [获取短信验证码](APIs-%23-Get-SMS-Code)
* [用户注册](APIs-%23-Sign-Up)
* [获取Token(登录, 持一键注册)](APIs-%23-OAuth2-Grant)
* [检查Token](APIs-%23-OAuth2-Introspect)

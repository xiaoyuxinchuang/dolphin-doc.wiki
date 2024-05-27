## Reqeust

### URL

```http
GET https://api.dolphin.xiaoyuxinchuang.com/file/{fileId}[.{extension}]
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|fileId|string|文件ID|是|无|
|extension|string|文件扩展名, 可选参数, 如果传入文件扩展名, 则会校验待下载文件的原始扩展名与传入扩展名一致, 不一致则接口报文件找不到|否|无|

## Response

文件, 若文件不存在接口`Response Status`为`404`
 
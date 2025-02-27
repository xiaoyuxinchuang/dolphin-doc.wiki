## Reqeust

### URL

```http
POST https://api.dolphin.feiyustar.com/avatar
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|file|file|头像文件, 暂时限制不超过256KB|是|无|

## Response

```json
{
    "id": "1",
    "type": "file",
    "fileId": "29d97464-e496-48a0-a008-685fb245eccb",
    "createdBy": "root",
    "lastModifiedBy": "root",
    "createdDate": 1716822033787,
    "lastModifiedDate": 1716822407827
}
```

参考: [头像](Model-%23-Avatar)
 
## Reqeust

### URL

```http
POST https://api.dolphin.xiaoyuxinchuang.com/asset/updateAvatar
```

### Body

```
application/x-www-form-urlencoded or multipart/form-data
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|assetId|number|待更新图标的监控对象ID|是|无|
|avatarId|number|待更新的图标ID, 调用[上传头像](APIs-%23-Avatar-Upload)后获得|是|无|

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

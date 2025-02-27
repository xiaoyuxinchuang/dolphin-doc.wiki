## Reqeust

### URL

```http
GET https://api.dolphin.feiyustar.com/avatar/{avatarId}
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|avatarId|string|头像ID|是|无|

## Response

<img src="IDR_PROFILE_AVATAR_33@2x.png" alt="avatar file" width="48" height="48">

此请求会直接下载头像文件, 若文件不存在接口`Response Status`为`404`

> 但是, 当请求头的`accept = application/json`时, 会返回与创建头像接口相同的头像数据
> 
> ```json
> {
>     "id": "1",
>     "type": "file",
>     "fileId": "29d97464-e496-48a0-a008-685fb245eccb",
>     "createdBy": "root",
>     "lastModifiedBy": "root",
>     "createdDate": 1716822033787,
>     "lastModifiedDate": 1716822407827
> }
> ```
>
> 参考: [头像](Model-%23-Avatar)
 
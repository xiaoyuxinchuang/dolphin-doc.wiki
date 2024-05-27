## Reqeust

### URL

```http
POST https://api.dolphin.xiaoyuxinchuang.com/avatar[/{avatarId}]
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|avatarId|string|头像ID, 用于更新已存在的头像, 没有`/{avatarId}`这一节表示新建头像|否|无|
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

|参数名|类型|说明|
|---|---|---|
|id|string|头像ID|
|type|string|头像类型, 目前固定为`file`|
|fileId|string|`file`类型头像的文件ID|
|createdBy|string|创建人|
|lastModifiedBy|string|最后修改人|
|createdDate|timestamp(3)|创建时间|
|lastModifiedDate|timestamp(3)|最后修改时间|
 
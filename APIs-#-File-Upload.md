## Reqeust

### URL

```http
POST https://api.dolphin.xiaoyuxinchuang.com/file
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|file|file|待上传的文件|是|无|

## Response

```json
{
    "fileId": "5fbc52b7-5994-4566-b237-9eb1e4e28b3d",
    "filename": "install-info-redis.txt",
    "extension": "txt",
    "storageType": "jdbc",
    "storageIndex": "18",
    "tenantId": "1",
    "createdBy": "1",
    "lastModifiedBy": "1",
    "createdDate": 1716739200000,
    "lastModifiedDate": 1716739200000,
    "attributes": {
        "fileSize": 385
    }
}
```

|参数名|类型|说明|
|---|---|---|
|fileId|string|文件ID|
|filename|string|原始文件名|
|extension|string|原始文件扩展名|
|storageType|string|存储类型|
|storageIndex|string|存储索引|
|attributes|map|附加参数, 不同存储类型可用用的附加参数不同|
|tenantId|string|所属租户ID|
|createdBy|string|创建人|
|lastModifiedBy|string|最后修改人|
|createdDate|timestamp(3)|创建时间|
|lastModifiedDate|timestamp(3)|最后修改时间|
 
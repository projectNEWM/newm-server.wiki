# Get Cardano Wallet NFTs

Allows the mobile app to retrieve all music NFTs from the user's wallet.


## Request

**URL**: `/v1/cardano/nfts`

**Method**: `GET`

**Path Parameters**:

| Parameter |   Type  | Description |
| --- | --- | --- |
| xpub | string | bech32-encoded xpub key from the user's wallet. |


**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |

**Headers**:

`Authorization: Bearer {accessToken}`

`Accept: application/json`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`


**Content**:

 string key_type = 1;
  string key = 2;
  string value_type = 3;
  string value = 4;
  int32 nest_level = 5;
  repeated LedgerAssetMetadataItem children = 6;

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| keyType | string | [array|map|string|bytestring|integer] | Always |
| key | string | metadata key name | Only if not array or map |
| valueType | string | [array|map|string|bytestring|integer] | Always |
| value | string | metadata value | Only if available |
| nestLevel | integer | number of levels deep in the metadata | Always |
| children | LedgerAssetMetadataItem array | child records of this metadata | Only if available |

**Content example**:

```json
[
    [
        {
            "keyType": "string",
            "key": "name",
            "valueType": "string",
            "value": "Vibrate",
            "nestLevel": 0
        },
        {
            "keyType": "string",
            "key": "image",
            "valueType": "string",
            "value": "ar://Sefp3IYGAGHkvDOCXXwEjbi-ZZB3oVvPZ2gz55_q5mE",
            "nestLevel": 0
        },
        {
            "keyType": "string",
            "key": "mediaType",
            "valueType": "string",
            "value": "image/webp",
            "nestLevel": 0
        },
        {
            "keyType": "string",
            "key": "music_metadata_version",
            "valueType": "integer",
            "value": "2",
            "nestLevel": 0
        },
        {
            "keyType": "string",
            "key": "release",
            "valueType": "map",
            "nestLevel": 0,
            "children": [
                {
                    "keyType": "string",
                    "key": "release_type",
                    "valueType": "string",
                    "value": "Single",
                    "nestLevel": 1
                },
                {
                    ...
                }
            ]
        },
    ],
    [
        {
            "keyType": "string",
            "key": "name",
            "valueType": "string",
            "value": "Top 40s",
            "nestLevel": 0
        },
        {
            ...
        }
        ...
    ]
]
```

## ❌ Error Responses

### 1. Unauthorized

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.

**Headers**:

`Content-Type: application/json`



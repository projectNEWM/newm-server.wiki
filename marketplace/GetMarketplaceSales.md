# Get Marketplace Sales

Allows to get Marketplace Sales. This endpoint supports pagination and filtering.


## Request

**URL**: `/v1/marketplace/sales`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| offset | integer | Start offset of paginated results to retrieve. Default is 0.  | Optional |
| limit | integer | Maximum number of paginated results to retrieve. Default is 25.  | Optional |
| sortOrder | string | Sort order of the results based on `createdAt` field. Valid values are **desc** (newest first) and **asc** (oldest first). Default is **asc**.  | Optional |
| phrase | string | Case-insensitive phrase to filter out sales by searching the associated song's title and artist's stage name. If the parameter is missing, defaults to no filtering out.| Optional |
| ids | string list | Comma-separated list of sale UUIDs for filtering results. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| songIds | string list | Comma-separated list of song UUIDs for filtering results. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| artistIds | string list | Comma-separated list of song artist UUIDs for filtering results. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| addresses | string list | Comma-separated list of Cardano stake or payment addresses for filtering results. The stake-key is extracted from each address and is used to compare against the stake-key of the `ownerAddress` given when the Sale was created. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| genres | string list | Comma-separated list of song genres for filtering results. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| moods | string list | Comma-separated list of song moods for filtering results. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| saleStatuses | string list | Comma-separated list of sale statuses for filtering results. Prefix each value with `-` to exclude and `+` (optional) to include. Defaults to inclusion if no prefix is specified.| Optional |
| olderThan | string | ISO-8601 formated oldest (maximum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |
| newerThan | string | ISO-8601 formated newest (minimum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |

**Headers**:


`Accept: application/json`

`g-recaptcha-platform: {Web|Android|iOS}`

`g-recaptcha-token: {reCAPTCHA Token for "get_sales" action}`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`


**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| id | string | UUID of the Sale. | Always |
| createdAt | string | Date and time when the Song was created (ISO-8601 format). | Always |
| status | string | Sale status. Valid valid values are: *Started*, *SoldOut* & *Ended*. | Always |
| pointerPolicyId | string | Policy ID of the pointer token. | Always |
| pointerAssetName | string | Asset Name (hex-encoded) of the pointer token. | Always |
| bundlePolicyId | string | Policy ID of the bundle token. | Always |
| bundleAssetName | string | Asset Name (hex-encoded) of the bundle token. | Always |
| bundleAmount | int64 | Amount of tokens in one unit of sale. | Always |
| costPolicyId | string | Policy ID of the cost token, or *555344* if USD. | Always |
| costAssetName | string | Asset Name (hex-encoded) of the cost token, or empty if USD. | Always |
| costAmount | int64 | Token amount (12 decimal-places if USD or 6 otherwise) in one unit of cost. | Always |
| costAmountUsd | string | USD amount in one unit of cost. | Always |
| costAmountNewm | string | NEWM Token amount in one unit of cost. | Always |
| maxBundleSize | int64 | Maximum bundle size allowed. | Always |
| totalBundleQuantity | int64 | Total quantity of bundles originally for sale. | Always |
| availableBundleQuantity | int64 | Available quantity of bundles for sale. | Always |
| song | object | Song object (see details bellow) | Always |

*Song Object:*

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| id | string | UUID of the Song. | Always |
| artistId | string | UUID of the song artist. | Always |
| artistName | string | Stage name of the song artist. | Always |
| artistPictureUrl | string | Valid URL of the song artist picture file. | Only if available |
| title | string | Song title. | Always |
| description | string | Song description. | Only if available |
| parentalAdvisory | string | Song parental advisory. | Only if available |
| genres | string array | Song genres. | Always |
| moods | string array | Song moods. | Only if available |
| coverArtUrl | string | Valid URL of cover art picture file. | Always |
| clipUrl | string | Valid URL of song audio clip file. | Always |
| tokenAgreementUrl | string | Valid URL of song token agreetment document. | Always |
| assetUrl | string | Valid URL of song asset at `pool.pm` or `cardanoscan.io`. | Always |
| collaborators | object array | Song collaborator objects (see details bellow). | Always |
| smartLinks | object array | Song smart-link objects (see details bellow). | Always |

*SongCollaborator Object:*

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| id | string | UUID of the song collaborator. | Always |
| name | string | Stage name of the song collaborator. | Always |
| pictureUrl | string | Valid URL of the song colaborator picture file. | Only if available |
| roles | string array | Roles of the song collaborator. | Always |

*SongSmartLink Object:*

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| id | string | UUID of the Smart Link. | Always |
| storeName | string | The store name. | Always |
| url | string | The smart link URL. | Always |

**Content example**:

```json
[
    {
        "id": "7bd2862f-8deb-4814-8943-156d9dab80dd",
        "createdAt": "2022-04-22T20:47:55.738918",
        "status": "Started",
        "bundlePolicyId": "3333c8022c24d2014f02236c082105ebceb73c46c45f94eb99136f92",
        "bundleAssetName": "001bc280022c6aa9b521e86f0df5f762c9b908de4d0606a7ce1f0220ae3b22d0",
        "bundleAmount": 1,
        "pointerPolicyId": "f5cb10641e282c4a18084e51bd717475d6984978b0e32d624b4b1c32",
        "pointerAssetName": "ca11ab1e01053c4232c1189f00613aa65f3a5bf33fedb92f41ff445e241764e0",
        "costPolicyId": "682fe60c9918842b3323c43b5144bc3d52a23bd2fb81345560d73f63",
        "costAssetName": "4e45574d",
        "costAmount": 10000000,
        "costAmountUsd": "0.1234456",
        "costAmountNewm": "10.123456",
        "maxBundleSize": 1000000,
        "totalBundleQuantity": 100000000,
        "availableBundleQuantity": 400000,
        "song": {
           "id": "85d286ee-8deb-4813-2943-446d9dab80dd",
           "artistId": "55286ee-77eb-6813-2943-546d966b8067",
           "artisName": "The Weeknd",
           "artistPictureUrl": "https://www.example.com/theweeknd.png",
           "title": "Blinding Lights",
           "description": "Song by The Weeknd",
           "genres": ["Synthwave", "Synthpop"],
           "moods": ["Cool", "Upbeat"],
           "coverArtUrl": "https://www.example.com/bindinglights/cover.png",
           "clipUrl": "https://www.example.com/bindinglights/clip.mp3",
           "tokenAgreementUrl": "https://www.example.com/bindinglights/agreement.pdf",
           "assetUrl": "https://www.example.com/asset85d286eede48132943446d9dab80dd",
           "collaborators": [
              {
                 "id": "78d286ee-87eb-4613-2943-78889dab80dd",
                 "name": "John Doe",
                 "pictureUrl": "https://www.example.com/johndoe.png",
                 "roles": ["Artist", "Producer"]
              },
              {
                 "id": "57d286ee-97eb-3613-5943-44449dab80dd",
                 "name": "Jane Doe",
                 "pictureUrl": "https://www.example.com/janedoe.png",
                 "roles": ["Lyrics"]
              }
           ],
           "smartLinks": [
              {
                 "id": "8038e46d-c3c2-4197-8f5a-7bf9c2db98f4",
                 "storeName": "Spotify",
                 "url": "https://open.spotify.com/album/0MeKAJYCC9DCZnt4Nz6HLV"
              },
              {
                 "id": "80c7c027-d8d5-496f-bdae-b70444c3aa41",
                 "storeName": "Apple Music",
                 "url": "https://geo.music.apple.com/us/album/1773721964?app=music&ls=1"
              }
           ]
        }
    },
    {
        "id": "5cd11788-4cc1-4768-b4fa-4c0f519a94c5",
        "createdAt": "2022-05-22T20:46:46.738741",
        "status": "SoldOut",
        "pointerPolicyId": "f5cb10641e282c4a18084e51bd717475d6984978b0e32d624b4b1c32",
        "pointerAssetName": "ca11ab1e017fd7696dfe7ac5dd575381eb8b9ae34c6363869db8b4d1ce5e158e",
        "bundlePolicyId": "3333c8022c24d2014f02236c082105ebceb73c46c45f94eb99136f92",
        "bundleAssetName": "0044c280022c6aa9b521e86f0df5f762c9b908de4d0606a7ce1f0220ae3b22d0",
        "bundleAmount": 1,
        "costPolicyId": "682fe60c9918842b3323c43b5144bc3d52a23bd2fb81345560d73f63",
        "costAssetName": "4e45574d",
        "costAmount": 5000000,
        "costAmountUsd": "10.1234456",
        "costAmountNewm": "100.123456",
        "maxBundleSize": 1000000,
        "totalBundleQuantity": 50000000,
        "availableBundleQuantity": 80000,
        "song": {
           "id": "85d286ee-8deb-4813-2943-446d9dab80dd",
           "artistId": "55286ee-77eb-6813-2943-546d966b8067",
           "artisName": "The Weeknd",
           "artistPictureUrl": "https://www.example.com/theweeknd.png",
           "title": "Save Your Tears",
           "description": "Song by The Weeknd",
           "genres": ["Synthwave", "Synthpop"],
           "moods": ["Cool", "Upbeat"],
           "coverArtUrl": "https://www.example.com/saveyourtears/cover.png",
           "clipUrl": "https://www.example.com/saveyourtears/clip.mp3",
           "tokenAgreementUrl": "https://www.example.com/saveyourtears/agreement.pdf",
           "assetUrl": "https://www.example.com/asset87544eede48132943446d9dab80de",
           "collaborators": [
              {
                 "id": "78d286ee-87eb-4613-2943-78889dab80dd",
                 "name": "John Doe",
                 "pictureUrl": "https://www.example.com/johndoe.png",
                 "roles": ["Artist", "Producer"]
              },
              {
                 "id": "57d286ee-97eb-3613-5943-44449dab80dd",
                 "name": "Jane Doe",
                 "pictureUrl": "https://www.example.com/janedoe.png",
                 "roles": ["Lyrics"]
              }
           ],
           "smartLinks": [
              {
                 "id": "4378e46d-c3c2-4197-8f5a-7bf9c2db98f4",
                 "storeName": "Spotify",
                 "url": "https://open.spotify.com/album/0kHEXJYCC9DCZnt4Nz6HLV"
              },
              {
                 "id": "aafd4ce4-47fe-4ccd-94b4-4a6952e9a0fd",
                 "storeName": "Amazon Prime Music",
                 "url": "https://music.amazon.com/albums/B0DK2JMVL4?ref=dm_ff_amazonmusic.3p"
              }
           ]           
        }
    }
]
```
## ❌ Error Responses

### 1. Forbidden

**Code**: `403 FORBIDDEN`

**Condition**: If reCAPTCHA fails.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 403,
    "description": "Forbidden",
    "cause": "Recaptcha failed"
}
```
### 2. Unprocessable Entity

**Code**: `422 UNPROCESSABLE ENTITY`

**Condition**: If any of the UUID query parameters is malformed.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 422,
    "description": "Unprocessable Entity",
    "cause": "Invalid UUID string: 123456789"
}
```

## See Also

[Get Marketplace Sale Count](GetMarketplaceSaleCount)

[Get Marketplace Sale](GetMarketplaceSale)


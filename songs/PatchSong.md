# Patch Song

Allows to update an existing Song. Only allowed if the requestor is the Song owner.

## Request

**URL**: `/v1/songs/{songId}`

**Method**: `PATCH`

**Path Parameters**:

| Parameter |   Type  | Description |
| --- | --- | --- |
| songId | string | UUID of the Song to update. |

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| title | string | Song title. | Optional |
| genres | string array | Song genres. | Optional |
| moods | string array | Song moods. | Optional |
| coverArtUrl | string | Valid URL of covert art picture file. | Optional |
| description | string | Song description. | Optional |
| credits | string | Song production credits. | Optional |
| duration | integer | Song duration in milliseconds. This field is automatically updated after the song audio file is uploaded. | Optional |
| streamUrl | string | Song streaming URL. This field is automatically updated after the song audio file is uploaded. | Optional |
| nftPolicyId | string | Song NFT Policy ID. | Optional |
| nftName | string | Song NFT Name. | Optional |
| mintingStatus | string | Song minting status. Valid values are: *Undistributed*, *StreamTokenAgreementApproved*, *MintingPaymentRequested*, *MintingPaymentReceived*, *ReadyToDistribute*, *SubmittedForDistribution*, *Distributed*, *Declined*, *Pending* &  *Minted* | Optional |
| marketplaceStatus | string | Song marketplace status. Valid valid values are: *NotSelling* & *Selling*. | Optional |

**Content example**:

```json
{
    "title": "Blinding Lights",
    "genres": ["Synthwave", "Synthpop"],
    "coverArtUrl": "https://somewebsite/weeknd-cover.png",
    "description": "Song by The Weeknd",
    "credits": "Produced by Max Martin and Oscar Holter"
}
```

## ✅ Success Response

**Code**: `204 NO CONTENT`

**Headers**: None

## ❌ Error Responses

### 1. Unauthorized

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.

### 2. Forbidden

**Code**: `403 FORBIDDEN`

**Condition**: If the requestor is not the Song owner.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 403,
    "description": "Forbidden",
    "cause": "operation allowed only by owner"
}
```

### 3. Not Found

**Code**: `404 NOT FOUND`

**Condition**: If the specified Song is not found.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 404,
    "description": "Not Found",
    "cause": "Entity SongEntity, id=d0907e3d-a9a7-43b1-93dc-f3b0ee929021 not found in the database"
}
```

### 4. Unprocessable Entity

**Code**: `422 UNPROCESSABLE ENTITY`

**Condition**: If `{songId}` is malformed.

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

[Post Song (Add New Song)](PostSong)

[Get Song](GetSong)

[Get Songs](GetSongs)

[Get Song Count](GetSongCount)

[Delete Song](DeleteSong)

[Request Song Audio Upload](RequestSongAudioUpload)

[Process Song Stream Token Agreement](ProcessSongStreamTokenAgreement)

[Get Song Genres](GetSongGenres)

[Get Song Genre Count](GetSongGenreCount)

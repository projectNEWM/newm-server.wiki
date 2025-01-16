# Upload Song Audio

Allows uploading the Song audio file.


## Request

**URL**: `/v1/songs/{songId}/audio`

**Method**: `POST`

**Path Parameters**:

| Parameter |   Type  | Description |
| --- | --- | --- |
| songId | string | UUID of the Song to upload audio file. |


**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`


**Content**: 

*Audio file binary content*

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| url | string | URL of the uploaded audio file. | Always |
| mimeType | string | The detected MIME type of the uploaded audio file. | Always |
| fileSize | integer | The size in bytes of the uploaded audio file. | Always |
| duration | integer | The duration in seconds of the uploaded audio file. | Always |
| sampleRate | integer | The sample rate in Hz of the uploaded audio file. | Always |

**Content example**:

```json
{
	"url": "s3://newm-audio/e377f5f9-4265-4af0-8636-1348fce7e693/audio.aiff",
	"mimeType": "audio/x-aiff",
	"fileSize": 5319693,
	"duration": 133,
	"sampleRate": 44100
}
```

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

**Condition**: If the audio file doesnt meet any of the requirememts for file size, supported MIME type, duration or sample rate.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 422,
    "description": "Unprocessable Entity",
    "cause": "Duration is too short: 25 secs"
}
```

## See Also

[Post Song (Add New Song)](PostSong)

[Patch Song (Update Song)](PatchSong)

[Get Song](GetSong)

[Get Songs](GetSongs)

[Get Song Count](GetSongCount)

[Delete Song](DeleteSong)

[Get Song Genres](GetSongGenres)

[Process Song Stream Token Agreement](ProcessSongStreamTokenAgreement)

[Get Song Smart Links](GetSongSmartLinks)

[Get Song Genre Count](GetSongGenreCount)

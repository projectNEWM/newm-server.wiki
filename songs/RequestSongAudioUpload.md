# Request Song Audio Upload

Allows to request uploading the Song audio file.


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

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| fileName | string | Audio file name. | Required |


**Content example**:

```json
{
    "fileName": "blinding_lights.m4a"
}
```

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| uploadUrl | string | URL to upload the audio file. | Always |

**Content example**:

```json
{
    "uploadUrl": "https://www.example.com/blinding_lights.m4a?signature=12345678"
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

[Patch Song (Update Song)](PatchSong)

[Get Song](GetSong)

[Get Songs](GetSongs)

[Get Song Count](GetSongCount)

[Delete Song](DeleteSong)

[Get Song Genres](GetSongGenres)

[Process Song Stream Token Agreement](ProcessSongStreamTokenAgreement)

[Get Song Genre Count](GetSongGenreCount)

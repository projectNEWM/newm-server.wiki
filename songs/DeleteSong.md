# Delete Song

Deletes an existing Song. Only allowed if the requestor is the Song owner.

## Request

**URL**: `/v1/songs/{songId}`

**Method**: `DELETE`

**Path Parameters**:

| Parameter |   Type  | Description |
| --- | --- | --- |
| songId | string | UUID of the Song to delete. |

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`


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
    "cause": "Entity UserSong, id=d0907e3d-a9a7-43b1-93dc-f3b0ee929021 not found in the database"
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

[Patch Song](PatchSong)

[Upload Song Audio](UploadSongAudio)

[Process Song Stream Token Agreement](ProcessSongStreamTokenAgreement)

[Get Song Smart Links](GetSongSmartLinks)

[Get Song Genres](GetSongGenres)

[Get Song Genre Count](GetSongGenreCount)

# Get Song Genres

Allows to get Song Genres, ordered from most to less common, by all owners or a specific owner. This endpoint supports pagination.


## Request

**URLs**: `/v1/songs/genres`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| ownerId | string | UUID of the User/Owner of the song genres to retrieve or "me" to retrieve the caller's song genres. If missing, defaults to all owners. | Optional || ownerId | string | UUID of the User/Owner of the song genres to retrieve. Required only to retrieve songs by an owner other than the requester.  | Optional |
| offset | integer | Start offset of paginated results to retrieve. Default is 0.  | Optional |
| limit | integer | Maximum number of paginated results to retrieve. Default is 25.  | Optional |

**Headers**:

`Authorization: Bearer {accessToken}`

`Accept: application/json`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
[
    "Alternative",
    "Hip Hop",
    "R&B"
]
```
## ❌ Error Responses

### 1. Unauthorized

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.

### 2. Unprocessable Entity

**Code**: `422 UNPROCESSABLE ENTITY`

**Condition**: If `ownerId` is malformed.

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

[Delete Song](DeleteSong)

[Upload Song Audio](UploadSongAudio)

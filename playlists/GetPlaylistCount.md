# Get Playlist Count

Allows to get a playlist count based on filters.

## Request

**URLs**: `/v1/playlists`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| ids | string list | Comma-separated list of playlist UUID's to filter-out results. If missing, defaults to no filtering out.| Optional |
| ownerIds | string list | Comma-separated list of owner UUID's to filter-out results.  A value of "me" can be used instead of the caller's UUID.  If missing, defaults to no filtering out.  | Optional |
| olderThan | string | ISO-8601 formated oldest (maximum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |
| newerThan | string | ISO-8601 formated newest (minimum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |


**Headers**:

`Authorization: Bearer {accessToken}`

`Accept: application/json`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| id | string | UUID of the Playlist. | Always |
| ownerId | string | UUID of the Playlist owner (creator). | Always |
| createdAt | string | Date and time when the Playlist was created (ISO-8601 format). | Always |
| name | string | Playlist name. | Always |

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| count | long | Playlist count. | Always |

**Content example**:

```json
{
    "count": 300
}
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

[Post Playlist (Add New Playlist)](PostPlaylist)

[Patch Playlist (Update Playlist)](PatchPlaylist)

[Get Playlists](GetPlaylists)

[Get Playlist](GetPlaylist)

[Delete Playlist](DeletePlaylist)

[Put Playlist Song](PutPlaylistSong)

[Get Playlist Songs](GetPlaylistSongs)

[Delete Playlist Song](DeletePlaylistSong)

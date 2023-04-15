# Patch Playlist

Allows to update an existing Playlist. Only allowed if the requestor is the Playlist owner.

## Request

**URL**: `/v1/playlists/{playlistId}`

**Method**: `PATCH`

**Path Parameters**:

| Parameter |   Type  | Description |
| --- | --- | --- |
| playlistId | string | UUID of the Playlist to update. |

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`

`Content-Type: application/json`

**Content**:


| Field |   Type  | Description | Requirement Type |
| --- | --- | --- |
| name | string | Playlist name. | Optional |

**Content example**:

```json
{
    "name": "The Best of The Weeknd"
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

**Condition**: If the requestor is not the Playlist owner.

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

**Condition**: If the specified Playlist is not found.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 404,
    "description": "Not Found",
    "cause": "Entity PlaylistEntity, id=d0907e3d-a9a7-43b1-93dc-f3b0ee929021 not found in the database"
}
```

### 4. Unprocessable Entity

**Code**: `422 UNPROCESSABLE ENTITY`

**Condition**: If `{playlistId}` is malformed.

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

[Get Playlist](GetPlaylist)

[Get Playlists](GetPlaylists)

[Get Playlist Count](GetPlaylistCount)

[Delete Playlist](DeletePlaylist)

[Put Playlist Song](PutPlaylistSong)

[Get Playlist Songs](GetPlaylistSongs)

[Delete Playlist Song](DeletePlaylistSong)

# Delete User

Deletes an existing User. Only allowed if the requestor is the same as the target User.


## Request

**URLs**:

`/v1/users/me`

`/v1/users/{userId}`

**Method**: `DELETE`

**Path Parameters**: None

| Parameter |   Type  | Description |
| --- | --- | --- |
| userId | string | UUID of the User to delete (notice that only requester ID is allowed). |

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

**Condition**: If requestor is not the same as target User.

## See Also

[Post User (Add New User)](PostUser)

[Patch User (Update User)](PatchUser)

[Get User](GetUser)

[Get Users](GetUsers)

[Get User Count](GetUserCount)

[Put User Password (Reset Password)](PutUserPassword)

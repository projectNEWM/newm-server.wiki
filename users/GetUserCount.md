# Get User Count

Allows to an user count based on filters.

## Request

**URLs**:

`/v1/users/count`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| ids | string list | Comma-separated list of user UUID's to filter-out results. If missing, defaults to no filtering out.| Optional |
| roles | string list | Comma-separated list of user roles to filter-out results. If missing, defaults to no filtering out.| Optional |
| genres | string list | Comma-separated list of user genres to filter-out results. If missing, defaults to no filtering out.| Optional |
| olderThan | string | ISO-8601 formated oldest (maximum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |
| newerThan | string | ISO-8601 formated newest (minimum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |


**Headers**:

`Accept: application/json`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Authorization: Bearer {accessToken}`

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| count | long | User count. | Always |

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

[Post User (Add New User)](PostUser)

[Patch User (Update User)](PatchUser)

[Get User (Get User)](GettUser)

[Get Users](GetUsers)

[Delete User](DeleteUser)

[Put User Password (Reset Password)](PutUserPassword)

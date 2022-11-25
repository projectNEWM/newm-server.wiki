# Get Users

Allows to get Users. This endpoint supports pagination and filtering.


## Request

**URLs**:

`/v1/users`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| offset | integer | Start offset of paginated results to retrieve. Default is 0.  | Optional |
| limit | integer | Maximum number of paginated results to retrieve. Default is 25.  | Optional |
| ids | string list | Comma-separated list of user UUID's to filter-out results. If missing, defaults to no filtering out.| Optional |
| roles | string list | Comma-separated list of user roles to filter-out results. If missing, defaults to no filtering out.| Optional |
| genres | string list | Comma-separated list of user genres to filter-out results. If missing, defaults to no filtering out.| Optional |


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
| id | string | UUID of the User. | Always |
| firstName | string | User first name. | Only if available |
| lastName | string | User last name. | Only if available |
| nickname | string | User nickname. | Only if available |
| pictureUrl | string | Valid URL of image file. | Only if available |
| role | string | User role. | Only if available |
| genre | string | User genre. | Only if available |

**Content example**:

```json
[
   {
       "id": "7bd2862f-8deb-4814-8943-156d9dab80dd",
       "firstName": "John",
       "lastName": "Doe",
       "nickname": "Johnny"
       "pictureUrl": "https://somewebsite/john-doe.png",
       "role": "Producer",
       "genre": "Pop"
   },
   {
       "id": "46550a07-31f3-48b1-8e12-b7c2a9fcde93",
       "firstName": "Jane",
       "lastName": "Dow",
       "nickname": "J"
       "pictureUrl": "https://somewebsite/jane-doe.png",
       "role": "Singer",
       "genre": "R&B"
   }	
]
```
## ❌ Error Responses

### 1. Unauthorized

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.


## See Also

[Get User (Get User)](GettUser)

[Put User (Add New User)](PutUser)

[Patch User (Update User)](PatchUser)

[Delete User](DeleteUser)

[Put User Password (Reset Password)](PutUserPassword)

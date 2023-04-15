# Patch Collaboration

Allows to update an existing Song Collaboration. This operation is only allowed when the requestor is the Collaboration owner and the Song's `mintingStatus` is  `Undistributed`.

## Request

**URL**: `/v1/collaorations/{collaorationId}`

**Method**: `PATCH`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`

`Content-Type: application/json`

**Content**:


| Field |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| email | string | Email of the Collaborator. | Optional |
| role | string | Collaborator role. | Optional |
| royaltyRate | decimal | Percentage of total royalties owned to the Collaborator. | Optional |
| credited | boolean | Indicates whether or not the Collaboration shoud be credited to the Collaborator. | Optional |

**Content example**:

```json
{
    "email": "john.doe@email.com",
    "role": "Composer",
    "royaltyRate": 10.5,
    "credited": true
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

**Condition**: If the requestor is not the Collaboration owner.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 403,
    "description": "Forbidden",
    "cause": "Operation allowed only by owner"
}
```

### 3. Not Found

**Code**: `404 NOT FOUND`

**Condition**: If the specified Collaboration is not found.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 404,
    "description": "Not Found",
    "cause": "Entity CollaborationEntity, id=d0907e3d-a9a7-43b1-93dc-f3b0ee929021 not found in the database"
}
```

### 4. Unprocessable Entity

**Code**: `422 UNPROCESSABLE ENTITY`

**Condition**: If any field is malformed, exceeds maximum length allowed or operation attempted when  `mintingStatus` is other than`Undistributed`. 

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 422,
    "description": "Unprocessable Entity",
    "cause": "Operation only allowed when mintingStatus = Undistributed"
}
```

## See Also

[Post Collaboration (Add New Collaboration)](PostCollaboration)

[Get Collaboration](GetCollaboration)

[Get Collaborations](GetCollaborations)

[Get Collaboration Count](GetCollaborationCount)

[Delete Collaboration](DeleteCollaboration)

[Get Collaborators](GetCollaborators)

[Get Collaborator Count](GetCollaboratorCount)

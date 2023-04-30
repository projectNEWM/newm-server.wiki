# Login using OAuth

Allows login using an OAuth2 provider. Currently supported providers are Google, Facebook and Linked-In OAuth2. Login can be done by using OAuth2 access token or OAuth2 authorization code and redirect URI. On success, provides a JWT access token that can be used to access protected resources and a refresh token.


## Request

**URLs**: 

`/v1/auth/login/google`

`/v1/auth/login/facebook`

`/v1/auth/login/linkedit`

`/v1/auth/login/apple`

**Method**: `POST`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Content-Type: application/json`

`Accept: application/json`

**Content**:

| Field |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| accessToken | string | OAuth2 access token (refresh token for Apple). | Required only if `code` and `redirectUri` not specified. |
| code | string | OAuth2 authorization code. | Required only if `accessToken` not specified. |
| redirectUri | string | OAuth2 redirection URI. | Required only if `accessToken` not specified. |

**Content example (using OAuth2 access token)**:

```json
{
    "accessToken": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d"
}
```
**Content example (using OAuth2 authorization code & redirect URI)**:

```json
{
    "code": "46d6fc0f293144b288eb1fdccbe41a51766ecd3d",
    "redirectUri": "https://somehost.com:3000/facebook"
}
```

## ✅ Success Response


**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| accessToken | string | JWT token usable to access protected resources. | Always |
| refreshToken | string |  JWT token usable one-time only to refresh an expired `accessToken`. | Always |

**Content example**:

```json
{
    "accessToken": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d",
    "refreshToken": "6d6fc0f241a51766ecd3d93144b288eb1fdccbe4"
}
```

## ❌ Error Responses

### 1. Bad Request

**Code**: `400 BAD REQUEST`

**Condition**: If missing `accessToken` and `code` or `redirectUri`.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 400,
    "description": "Bad Request",
    "cause": "missing redirectUri"
}
```

### 2. Conflict

**Code**: `409 CONFLICT`

**Condition**: If the user email is already registered for login using a different OAuth provider or login using password.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 409,
    "description": "Conclict",
    "cause": "Already exists: john.doe@gmail.com"
}
```

## See Also

[Login using Email/Password](LoginEmailPassword)

[Refresh JWT Access Token](RefreshJwt)

[Decode JWT Access Token](DecodeJwt)

[Request 2FA Code](Request2FACode)

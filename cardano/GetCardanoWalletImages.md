# Get Cardano Wallet Images

Allows to get the image URL's for all assets in a given wallet. 


## Request

**URLs**: `/v1/cardano/images`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| xpub | string | Extended Public Key of the Cardano Wallet.  | Mandatory |

**Headers**:

`Authorization: Bearer {accessToken}`

`Accept: application/json`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

JSON list of image URL's.

**Content example**:

```json
[
    "https://arweave.net/CuPFY2Ln7yUUhJX09G530kdPf93eGhAVlhjrtR7Jh5w",
    "https://arweave.net/P141o0RDAjSYlVQgTDgHNAORQTkMYIVCprmD_dKMVss",
    "https://ipfs.io/ipfs/QmVducHNiciVKEhQ6tabXWRTrC83B6GKaPN632MZrqPkdP",
    "https://ipfs.io/ipfs/QmdJDuPGbiLZiCRHxyECZXcP6f4R1EuvA3Wfj8AM7skfaK"
]
```
## ❌ Error Responses

### 1. Bad Request

**Code**: `400 Bad Request`

**Condition**: If any of the  mandatory query parameters is missing.

**Headers**:

Content-Type: application/json`

**Content example**:

```json
{
    "code": 400,
    "description": "Bad Request",
    "cause": "Missing query param: xpub"
}
```

### 2. Unauthorized

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.

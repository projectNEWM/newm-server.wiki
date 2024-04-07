# Get Wallet Connections

Allows to retrieve all connections of the requesting User from a Mobile device.


## Request

**URL**: `/v1/wallet-connections`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`

`Content-Type: application/json`


**Content**: None

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| id | string | UUID of the Connection. | Always |
| createdAt | string | Date and time when the Connection was created (ISO-8601 format). | Always |
| stakeAddress | string | Stake address of the connected wallet. | Always |

**Content example**:

```json
{
    {
        "id": "7bd2862f-8deb-4814-8943-156d9dab80dd",
        "createdAt": "2024-03-17T20:47:55.738918",
        "stakeAddress": "stake1uyqnx5kzvrqkm437xsqat8defa4je5coyptl1m3hp94xs6t2ngh6c"
    },
    {
        "id": "7bd2862f-8deb-4814-8943-156d9dab80dd",
        "createdAt": "2024-04-17T19:37:23.147388",
        "stakeAddress": "stake1qkm437xsqat8deuyqn1m3hp94xs6t2ngh6cx5kzvrfa4je5coyptl"
    }
}
```

## ❌ Error Responses

### 1. Unauthorized

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.

## See Also

[Generate Wallet Connection Challenge](GenerateChallenge)

[Answer Wallet Connection Challenge](AnswerChallenge)

[Generate Wallet Connection QR Code](GenerateQRCode)

[Connect Wallet](ConnectWallet)

[Disconnect Wallet](DisconnectWallet)

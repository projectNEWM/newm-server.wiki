# Get Wallet Connections

Retrieve a list of all wallet connections associated with the authenticated user.


## Request

**URL**: `/v1/wallet-connections`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`

`Accept: application/json`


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
| address| string | The primary/on-chain address of the connected wallet (e.g. `0x...` for EVM, `stake1...` for Cardano) | Always |
| chain | string | The blockchain network of the connected wallet (`"Ethereum"`, `"Cardano"`, etc.) | Always |
| name | string | Human-readable / display name for the connection (defaults to `{chain}-{address suffix}`) | Always |

**Content example**:

```json
[
  {
    "id": "cf6d7b1c-50ca-40ea-8e7b-9b775d33858e",
    "createdAt": "2026-01-26T08:42:36.104900",
    "address": "0x89fd6e1e7a737293dc9ecaee118753b7abdf5e37",
    "chain": "Ethereum",
    "name": "Ethereum-df5e37"
  },
  {
    "id": "708a41b7-9a46-4f18-9a86-7ae3b5b89c26",
    "createdAt": "2025-11-15T14:30:22.987654",
    "address": "stake1uyqnf6kzvrqkm439xsqat8pefa3je5cryptl2m3hp99ws5s2ngh6c",
    "chain": "Cardano",
    "name": "Cardano-2ngh6c"
  },
  {
    "id": "fcce1ac8-ab63-46b0-80d6-445b9ad09945",
    "createdAt": "2026-01-10T09:15:47.123456",
    "address": "stake1u85exafu4rm58xe5g7rl6fdh0txrvq0x8zq6usp2t5zryfqgj9vaf",
    "chain": "Cardano",
    "name": "Cardano-gj9vaf"
  }
]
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

[Update Wallet Connection](UpdateWalletConnection)
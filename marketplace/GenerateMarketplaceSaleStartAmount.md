# Generate Marketplace Sale-Start Amount

Allows to generate a Marketplace Sale-Start Amount.


## Request

**URL**: `/v1/marketplace/sales/start/amount`

**Method**: `POST`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Content-Type: application/json`

`Accept: application/json`

`g-recaptcha-platform: {Web|Android|iOS}`

`g-recaptcha-token: {reCAPTCHA Token for "generate_sale_start_amount" action}`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| ownerAddress | string | The owner address (valid payment address) of the caller. | Always |
| bundlePolicyId | string | Policy ID of the bundle token. | Always |
| bundleAssetName | string | Asset Name (hex-encoded) of the bundle token. | Always |
| bundleAmount | int64 | Amount of tokens in one unit of sale. | Always |
| costPolicyId | string | Policy ID of the cost token. If missing, defaults to USD. | Optional |
| costAssetName | string | Asset Name (hex-encoded) of the cost token. If missing, defaults to USD. | Optional |
| costAmount | int64 | Token amount (12 decimal-places if USD or 6 otherwise) in one unit of cost. | Always |
| totalBundleQuantity | int64 | Total quantity of bundles for sale. | Always |

**Content example**:

```json
{
    "ownerAddress": "addr_test1vq0mu8kz2k99dl6d3srs2hhxfd2nnxz0llkj48d0sm9zzlql7hpx7",
    "bundlePolicyId": "3333c8022c24d2014f02236c082105ebceb73c46c45f94eb99136f92",
    "bundleAssetName": "001bc280022c6aa9b521e86f0df5f762c9b908de4d0606a7ce1f0220ae3b22d0",
    "bundleAmount": 1,
    "costPolicyId": "682fe60c9918842b3323c43b5144bc3d52a23bd2fb81345560d73f63",
    "costAssetName": "4e45574d",
    "costAmount": 10000000,
    "totalBundleQuantity": 100000000
}
```

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| saleId | string | UUID of the pending sale associated with the generate amount. This value is ONLY useful to later invoke [Generate Marketplace Sale-Start Transaction](GenerateMarketplaceSaleStartTransaction).  | Always |
| amountCborHex | string | CBOR format-encoded generated amount. | Always |

**Content example**:

```json
{
  "saleId": "662f5460-86f8-21d8-3dd9-c043a7a3845e",
  "txCborHex": "7567ab8282582006443fd5b04bbce0ca9e64b4311376d85bad947303f193dbfa905024b91913b1008258208d0ecf25f177810407c5bb650bb60bb3a13cc590cd67c76ae45f9b1edf1729770001818258390189a5b59cc40dddad7b4630fc864e93842e44566cd0deee83fb150e36d75963997337046befa69a4777244b5be77bfb6cba370de0c4cef5cf1a000f4240021a000f4240031a04d9f523a10081825820d32d3e261186eec6c3e49f5d3db9fda6ce8c8f7caa6865f43ccd819ef174b8c35840604aa8c83096dee85094e23c374079e6d509426d2d9713459bf22638192fce62e4e6f231f2cdaabcf2b57674ed8b4260069c598665c93e0fa7a2efd3753787007dfe"
}
```

## ❌ Error Responses

### 1. Forbidden

**Code**: `403 FORBIDDEN`

**Condition**: If reCAPTCHA fails.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 403,
    "description": "Forbidden",
    "cause": "Recaptcha failed"
}
```

### 2. Unprocessable Entity

**Code**: `422 UNPROCESSABLE ENTITY`

**Condition**: If any of the request payload values is unacceptable.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 422,
    "description": "Unprocessable Entity",
    "cause": "Malformatted address"
}
```
## See Also

[Generate Marketplace Sale-Start Transaction](GenerateMarketplaceSaleStartTransaction)

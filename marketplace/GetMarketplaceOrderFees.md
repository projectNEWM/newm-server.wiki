# Get Marketplace Order Fees

Allows to query the fees on a Marketplace Order transaction.


## Request

**URL**: `/v1/marketplace/orders/fees`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Accept: application/json`

`g-recaptcha-platform: {Web|Android|iOS}`

`g-recaptcha-token: {reCAPTCHA Token for "get_order_fees" action}`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| serviceFeePercentage | decimal | The service fee percentage applied to the order cost. | Always |
| profitAmountUsd | decimal | The fixed profit amount in USD added to the total order cost. | Always |

**Content example**:

```json
{
    "serviceFeePercentage": 2.5,
    "profitAmountUsd": 0.5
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

## See Also

[Generate Marketplace Order Amount](GenerateMarketplaceOrderAmount)

[Generate Marketplace Order Transaction](GenerateMarketplaceOrderTransaction)

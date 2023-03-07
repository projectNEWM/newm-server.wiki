# Report iDenfy Verification Result (Callback)

Allows the iDenfy platform to callback to report the result of a verfication session. For details, refer to the [iDenfy Platform documentation](https://documentation.idenfy.com/callbacks/ResultCallback).

## Request

**URL**: `/v1/idenfy/callback`

**Method**: `POST`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Idenfy-Signature: {value}`

**Content**:

Refer to the [iDenfy Platform dcumentation](https://documentation.idenfy.com/callbacks/ResultCallback).

## ✅ Success Response

**Code**: `200 OK`

**Headers**: None.

**Content**: None.

## ❌ Error Response

**Code**: `401 UNAUTHORIZED`

**Condition**: If the `Idenfy-Signature` header is missing or its value is invalid.

## See Also

[Create iDenfy Verification Session](CreateIdenfyVerificationSession)

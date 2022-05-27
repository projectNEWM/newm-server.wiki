# Request Cloudinary Signature

Allows to request the authentication signature and other parameters needed to upload images into Cloudinary.

## Request

**URL**: `/v1/cloudinary/sign`

**Method**: `POST`

**Path Parameters**: None

**Query Parameters**: None

**Headers**:

`Authorization: Bearer {accessToken}`

`Content-Type: application/json`

**Content**:

Any Cloudinary [Upload Optional Parameter](https://cloudinary.com/documentation/image_upload_api_reference#upload_optional_parameters).

**Content example**:

```json
{
    "public_id": "7bd2862f-8deb-4814-8943-156d9dab80dd",
    "eager": "w_400,h_300,c_pad",
    "overwrite": true,
    "auto_tagging": 0.5
}
```

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`

**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| signature | string | Generated signature. | Always |
| timestamp | number | UNIX time in seconds. | Always |
| cloudName | string | Cloudinary Cloud Name. | Always |
| apiKey | string | Cloudinary API Key. | Always |

**Content example**:

```json
{
    "signature": "eceb5b5e22bdfafd5bd7b036b10aa94152b534bc",
    "timestamp": 1653336779,
    "cloudName": "newm",
    "apiKey": "1234567890"
}
```
## ❌ Error Response

**Code**: `401 UNAUTHORIZED`

**Condition**: If `{accessToken}` is invalid or expired.

## See Also

[Login using Email/Password](LoginEmailPassword)

[Login using OAuth](LoginOAuth)

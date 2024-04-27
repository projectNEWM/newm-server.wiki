# Get Marketplace Sale Count

Allows to get Marketplace Sale count based on filters.


## Request

**URLs**: `/v1/marketplace/sales/count`

**Method**: `GET`

**Path Parameters**: None

**Query Parameters**:

| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| phrase | string | Case-insensitive phrase to filter out sales by searching the associated song's title and artist's stage name. If the parameter is missing, defaults to no filtering out.| Optional |
| ids | string list | Comma-separated list of sale UUID's to filter-out results. If missing, defaults to no filtering out.| Optional |
| songIds | string list | Comma-separated list of song UUID's to filter-out results. | Optional |
| artistIds | string list | Comma-separated list of song artist UUID's to filter-out results. | Optional |
| genres | string list | Comma-separated list of song genres to filter-out results. If missing, defaults to no filtering out.| Optional |
| moods | string list | Comma-separated list of song moods to filter-out results. If missing, defaults to no filtering out.| Optional |
| statuses | string list | Comma-separated list of sale statuses to filter-out results. If missing, defaults to no filtering out.| Optional |
| olderThan | string | ISO-8601 formated oldest (maximum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |
| newerThan | string | ISO-8601 formated newest (minimum) timestamp to filter-out results. If missing, defaults to no filtering out.| Optional |

**Headers**:


`Accept: application/json`

`g-recaptcha-platform: {Web|Android|iOS}`

`g-recaptcha-token: {reCAPTCHA Token for "get_sale_count" action}`

## ✅ Success Response

**Code**: `200 OK`

**Headers**:

`Content-Type: application/json`


**Content**:

| Field |   Type  | Description | Condition |
| --- | --- | --- | --- |
| count | long | Song count. | Always |

**Content example**:

```json
{
    "count": 300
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

**Condition**: If any of the UUID query parameters is malformed.

**Headers**:

`Content-Type: application/json`

**Content example**:

```json
{
    "code": 422,
    "description": "Unprocessable Entity",
    "cause": "Invalid UUID string: 123456789"
}
```

## See Also

[Get Marketplace Sales](GetMarketplaceSales)

[Get Marketplace Sale](GetMarketplaceSale)



# Token Post 200 Response

Response object for a successful token request.

*This model accepts additional fields of type Any.*

## Structure

`TokenPost200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `access_token` | `str` | Required | JWT access token with the allowed scope.<br><br>Token should be used as the value in `Authorization: Bearer TOKEN_HERE` request headers for future API calls. |
| `scope` | `str` | Optional | Scope of access for the token. |
| `expires_in` | `int` | Optional | How long the token is valid in seconds. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
  "scope": "orders:write transactions:write",
  "expiresIn": 9000,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```


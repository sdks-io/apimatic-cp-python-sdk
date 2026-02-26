
# Client Assertion

Defines the requested permissions for the client.

*This model accepts additional fields of type Any.*

## Structure

`ClientAssertion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_type` | `str` | Optional | The type of grant requested. This must be `client_credentials`. |
| `client_assertion_type` | `str` | Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. |
| `client_id` | `str` | Optional | The client ID, as provided by Cellpoint. |
| `audience` | [`Audience`](../../doc/models/audience.md) | Optional | The intended audience for the client assertion. |
| `scope` | `str` | Optional | The requested permissions for the client. A space separated list of permissions. |
| `client_assertion` | `str` | Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "grant_type": "client_credentials",
  "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
  "client_id": "abc93563",
  "audience": "payments",
  "scope": "orders:read orders:write",
  "client_assertion": "jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```


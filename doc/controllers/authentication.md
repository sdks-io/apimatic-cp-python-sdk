# Authentication

CellPoint Digital's REST APIs use [OAuth 2.0](https://oauth.net/2/), via the [Private Key JWT flow](https://oauth.net/private-key-jwt/).

```python
authentication_api = client.authentication
```

## Class Name

`AuthenticationApi`


# Get-Access-Token

Retrieve an Access Token for desired scope using Private Key JWT Flow.

Prerequisites for Private Key JWT Flow:

1. CellPoint must be configured to use merchant's `jwks` (JSON Web Key Set) endpoint to validate Private JWT.

***Flow Diagram***

![diagram_001](media/diagram_001.png)

For more details, see Authorizations for this endpoint below:

```python
def get_access_token(self,
                    grant_type=None,
                    client_assertion_type=None,
                    client_id=None,
                    audience=None,
                    scope=None,
                    client_assertion=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_type` | `str` | Form, Optional | The type of grant requested. This must be `client_credentials`. |
| `client_assertion_type` | `str` | Form, Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. |
| `client_id` | `str` | Form, Optional | The client ID, as provided by Cellpoint. |
| `audience` | [`Audience`](../../doc/models/audience.md) | Form, Optional | The intended audience for the client assertion. |
| `scope` | `str` | Form, Optional | The requested permissions for the client. A space separated list of permissions. |
| `client_assertion` | `str` | Form, Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`TokenPost200Response`](../../doc/models/token-post-200-response.md).

## Example Usage

```python
grant_type = 'client_credentials'

client_assertion_type = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer'

client_id = 'abc93563'

scope = 'orders:read orders:write'

client_assertion = 'jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4'

result = authentication_api.get_access_token(
    grant_type=grant_type,
    client_assertion_type=client_assertion_type,
    client_id=client_id,
    scope=scope,
    client_assertion=client_assertion
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |

